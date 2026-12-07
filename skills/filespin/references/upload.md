# Uploading local files to FileSpin

The FileSpin MCP server runs remotely and can't read the user's disk. You can:
FileSpin gives you a presigned URL per file, and you send each file straight
to the user's FileSpin storage with an HTTP PUT from your shell. The file's
bytes never pass through you or the MCP server.

You need the FileSpin MCP tools `create_upload_url`, `complete_upload` and
`get_upload_status`, and a shell that can make HTTP requests (curl is fine).
If the tools are missing, the MCP server isn't connected or is out of date:
see https://developers.filespin.io/api-reference/tools/mcp-server/.

Use an upload page instead (`create_upload_link`, then `get_upload_link_status`
when the user says they're done) when:

- your shell can't see the user's files (for example it runs in a cloud
  sandbox), or you have no shell;
- your shell can't reach FileSpin at all (see step 5);
- the user asks for an upload page, or would rather pick the files themselves.

The page needs no FileSpin sign-in: the user drags in or picks files or whole
folders and presses Done, and the files go into their account. Anyone with the
link can upload until it closes (Done) or expires (30 minutes by default), so
show it only to the user and never put it anywhere else. Don't look for open
links first: just create one.

## 1. Decide exactly which files

Upload only what the user asked for. If they haven't said which files, ask
once and offer both: tell you the paths, or an upload page to pick them in the
browser.

- For a folder, list its files first. Don't descend into hidden folders.
- Always skip hidden files and OS clutter (`.DS_Store`, `Thumbs.db`,
  `desktop.ini`, `._*`).
- Never upload keys, credentials or config secrets (`.env`, `*.pem`, `*.key`,
  `id_rsa`, `~/.ssh/`, `~/.aws/`) unless the user names that exact file.
- If the request is vague, or there are more than 20 files or more than 1 GB in
  total, show the count, total size and a few names, and ask before uploading.

## 2. Get the upload URLs

Call `create_upload_url` with each file's `filename` and exact `size` in bytes
(up to 20 files per call; for more, work in batches of 20). If it says the
upload quota is used up, stop and tell the user. Each file gets an `asset_id`,
a `url`, `headers` and `expires_at`; `transfer` says how to send it.

The result's `schema` lists the fields new uploads get: name, type, whether it
is required, and the allowed `options` for choice fields. If there is no
`schema` (an older FileSpin server), call `get_schemas` and ask which one to
use when the account has several. To use another schema than the one given,
pass its id as `schema_id` in the metadata (step 4).

If the user asked for a collection, find it with `search_collections`, or make
one with `create_collection`.

## 3. Fill in the metadata

Always fill in metadata, even when the user only said "upload this folder"
and didn't mention it. Fill the schema's fields from what you know locally:

- folder and file names (`~/Shoots/Spring 2026/hero-red-dress.jpg`: project
  "Spring 2026", tags "red", "dress");
- documents next to the files (a shot list, a brief, a README);
- what the user said in this conversation.

Rules:

- Fill only fields you have evidence for. Leave the rest empty; never guess or
  invent values.
- A field with `options` takes one of them exactly.
- Don't copy secrets or personal data from files into metadata.
- Never fill `embargo_until` or `expiration_date` from what you find: an
  embargo hides the asset and an expiry ends its use. Set them only when the
  user asked, after confirming the exact dates: `embargo_until` as a date and
  time with a time zone (`2026-12-01T09:00:00Z`), `expiration_date` as the last
  usable day (`2026-12-31`, usable until midnight UTC at its end). Setting
  them needs the Scale or Enterprise plan and permission to set them. If the
  upload is refused for them, upload nothing and tell the user why: without the
  dates an embargoed asset would be visible and served at once. Upload without
  them only if the user says so.

The user's upload request covers the values you have evidence for, so you
needn't ask about each one: upload with them, then show the user a short table
(file, field, value, where it came from) and offer to change any of them with
`update_metadata`. Ask **before** uploading when:

- a value would be a guess you can't support from what you see; or
- a required field has no evidence.

Skip metadata only when the user said not to add any.

## 4. Upload

For each file:

1. Send one HTTP PUT to its `url` with exactly its `headers` and the file's raw
   bytes as the body. `url` goes straight to the account's storage. Use HTTP/1.1
   with `Expect: 100-continue` (with curl: `--http1.1 -L -T <file>`). The URL is
   signed for that exact size and Content-Type: add nothing else. Write the
   request yourself, quoting the path safely. If `url`'s host can't be resolved
   or reached but FileSpin's can, send the same PUT to `fallback_url`, which
   redirects (307) to the same storage URL.
2. Compute the file's MD5 as 32 lowercase hex characters.
3. Call `complete_upload` with `asset_id`, `size`, `checksum` (the MD5),
   `source_path` (the absolute path with your home directory as `~`, so the
   user can find assets by folder names they know), `metadata` (`{"data":
   {...}}`, plus `"schema_id": N` only for another schema than `schema`) and
   `collection_id` when the user asked for one.

**Keep the URLs out of the chat.** They are short-lived credentials: use them,
but don't paste or log them. If the user asks to see the request, show it with
the URL replaced by `<url>`. If one has expired (`expires_at`, or a 403), call
`create_upload_url` again for that file.

Files over 5 GB can't go through one URL (`PUT_TOO_LARGE`): ask the user to
upload those in the FileSpin dashboard.

## 5. If an upload fails

- `complete_upload` says nothing was uploaded: the PUT didn't succeed. Check
  its status code, send it again, then call `complete_upload` again.
- The checksum doesn't match: recompute the MD5 of the same file, or upload it
  again.
- The size doesn't match: the file changed since you measured it. Get a new
  URL with the right size.
- `UPLOAD_LIMIT_EXCEEDED`: the upload quota is used up. Stop and tell the user.

If neither `url` nor `fallback_url` can be resolved or reached (curl exit code
6 "Could not resolve host" or 7 "Failed to connect"), the cause is almost always
your own sandbox, not FileSpin: many agents run commands with network access off by
default, and then every host name fails to resolve. Ask the user once to let
that command use the network (approve it, or run it outside the sandbox), and
run it again. Say that the files haven't left their computer yet; don't say
FileSpin's host is down.

If it still can't connect, your shell can't reach FileSpin at all, for example
in a sandbox that only allows some hosts. Don't retry: use `import_from_url` if
the files are at public links, otherwise give the user an upload page
(`create_upload_link`) and say why.

## 6. Confirm

Call `get_upload_status` with the batch's asset ids every few seconds until
none is `queued` or `processing`. Then tell the user:

- how many files are in FileSpin, with their names;
- which failed and why, using the `explanation` given. Offer to retry them.

Don't say the upload is done until `get_upload_status` reports the files as
`ready`.

## Into an asset that already exists

The same steps put a file from the computer into an existing asset. Confirm
which asset first.

- **As a format** (captions, a transcript, a cut): `create_conversion_upload_url`
  with `asset_id`, `name` (lowercase, digits, `-`, `_`, up to 30 characters),
  `filename` and `size`; PUT the file to its `url` as in step 4; compute the
  MD5; then `complete_conversion_upload` with `asset_id`, `name`, `size`, `checksum` and
  `public` if the user wants a public link. The format shows under conversions
  in `get_asset_info` a few seconds later.
- **As a replacement** of the asset's own file: `create_replace_upload_url`
  with `asset_id`, `filename` and `size`; PUT the file to its `url` as in
  step 4; compute the MD5; then `complete_replace_upload` with `asset_id`, `size` and
  `checksum`. The asset keeps its ID, links and metadata. If the result is
  `pending_approval`, the new version waits for approval and the asset shows
  the old file until it is released. If the URL step says a version is
  already waiting, tell the user it must be released or rejected first.
  **A replace removes the formats someone added** (captions, a transcript, a
  cut), because they belong to the old file; FileSpin's own renditions are
  made again. Before replacing, list them with `get_asset_info` and tell the
  user; afterwards, add back the ones that still apply to the new file.

The rules above apply: keep the URLs out of the chat, and get a new URL if one
has expired. If `complete_*` says nothing was uploaded, send the PUT first; if
the checksum doesn't match, recompute it for the same file.
