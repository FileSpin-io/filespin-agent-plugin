# Changelog

All notable changes to the FileSpin plugin are listed here. Versions follow
[Semantic Versioning](https://semver.org/).

## 0.8.0 - 2026-12-04

- Uploads from a chat app (ChatGPT, Claude on the web, Le Chat, Grok): the
  upload page your agent gives you no longer asks you to sign in to FileSpin.
  Drag in files or whole folders, or pick them, and press Done; they go
  straight into your account. Anyone with the link can upload until it closes
  or expires (30 minutes), so your agent shows it only to you.
- Uploads from your computer go straight to your FileSpin storage in one step,
  without passing FileSpin's upload server first. The storage address shows in
  the commands your agent runs; it is still a short-lived, single-file address.
- If your agent's command can't reach FileSpin because its sandbox has no
  network access, it asks you to allow the network for that command before
  offering the upload page, instead of saying FileSpin can't be reached.

## 0.7.0 - 2026-12-03

- Uploads from your computer: FileSpin now gives your agent an upload
  address for each file, and your agent sends the file itself. FileSpin no
  longer hands your agent a ready-made script to run. Your agent still fills
  in metadata as files upload, and keeps the upload addresses out of the chat.
- Adding a format to an asset, or replacing an asset's file, works the same
  way.
- Your agent can no longer send feedback to FileSpin support for you. Email
  support@filespin.io instead.

## 0.6.0 - 2026-11-27

- Embargo and rights expiry: your agent can hide assets until a launch date
  and end their use when a licence expires, on one asset, many, or at upload.
  It explains that an expiry date is the last day an asset may be used, asks
  you to confirm the exact dates first, and won't share, link or make public
  an asset that is embargoed or expired.
- Your agent can find embargoed, expired and soon-to-expire assets, if your
  role can see them.
- The ChatGPT listing describes uploads from your computer, embargo and
  rights expiry, and asking before changes.

## 0.5.0 - 2026-11-23

- The `filespin` and `filespin-developer` skills are now also served by the
  FileSpin MCP server itself (the `get_guide` tool), so chat apps that only
  connect the server get the same guidance. You no longer need to upload the
  skill to Claude or ChatGPT.
- The `filespin` skill covers more: finding duplicates, changing metadata
  safely, shares versus collections, which links are public, Adobe files, and
  a new reference, `references/bulk-changes.md`, for jobs across many assets.
- Your agent shows you a plan and waits for your OK before any change to your
  assets, not only large ones.

## 0.4.0 - 2026-11-18

- Uploads from your computer are quicker and more reliable: your agent gets
  one script for the whole batch and runs it. There are no sizes or checksums
  to work out and no step to finish each file, so a folder takes one command
  instead of several per file. Each file goes straight to your FileSpin
  storage, without the redirect that made some curl versions stall; if the
  storage address can't be reached, the script sends that file through
  FileSpin's upload server instead. Running it again doesn't upload a file
  twice.
- Your agent fills in your metadata as it uploads, even when you only ask
  it to "upload this folder": it reads your default upload schema and fills
  the fields it has evidence for (folder and file names, documents next to the
  files, what you told it), then shows you what it set and offers to change
  it. It never guesses, and asks first only when a value would be a guess or
  a required field can't be filled. Values that don't fit the schema don't
  stop the upload; the agent is told so it can fix them.
- If your agent's environment can't reach FileSpin, it says so and offers an
  upload page instead of retrying.

## 0.3.2 - 2026-11-14

- The FileSpin MCP server no longer offers face search (`search_by_face`),
  and the ChatGPT listing no longer mentions finding assets by face.

## 0.3.1 - 2026-11-12

- Listing details and icon for the ChatGPT plugin directory. Nothing changes
  for Claude Code, Codex or Cursor.

## 0.3.0 - 2026-11-09

- New `filespin` skill for working with your media library from your agent:
  find images, videos and documents and see thumbnails; save files and the
  things your agent made to FileSpin with clear names, metadata, tags and a
  collection; prepare social sizes, formats, watermarks and video renditions;
  and create review and share links, notify a teammate, and report back what
  the reviewer decided. It confirms before changing many assets, says plainly
  that it can't delete files, and points you to Agent activity and Connected
  apps in the dashboard when you ask what it did.
- It includes a workflow for a finished render ("save the launch video to
  FileSpin and send it to Priya for review"): upload it, add its metadata,
  link it to the source assets it was made from, and send it for review.
- Uploads from your computer: ask your agent to upload files or folders
  ("upload ~/Desktop/shoot to FileSpin"). Each file goes straight from your
  disk to your FileSpin storage over a short-lived signed URL, using the MCP
  server's `create_upload_url`, `complete_upload` and `get_upload_status`
  tools. Hidden files, keys and credentials are skipped unless you name
  them, and each file keeps its folder path so you can find it in FileSpin by
  folder name. When your agent can't see your files, or you'd rather pick
  them yourself, it gives you a FileSpin upload page instead.
- From the computer, the agent can also put a file into an asset that is
  already in FileSpin: add captions, a transcript or a cut to it as a named
  format, or replace its file while it keeps its ID, links and metadata (a
  replacement may wait for approval when your account uses content
  versioning). Replacing a file removes the formats added for the old one,
  so the agent tells you which and offers to add them again. It uses the MCP server's `create_conversion_upload_url`,
  `complete_conversion_upload`, `create_replace_upload_url` and
  `complete_replace_upload` tools.
- The skill is also a download for chat apps that accept skills: each release
  attaches `filespin.zip`, a single `filespin/` skill folder. See "Install the
  skill without the plugin" in the README.
- The Claude Code install steps now show one command per step, so each can be
  pasted on its own, plus the same install from a terminal.

## 0.1.1 - 2026-10-28

First public release.

- The FileSpin MCP server (`https://mcp.filespin.io/mcp`) for Claude Code,
  Codex and Cursor, with OAuth sign-in to your FileSpin account.
- The `filespin-developer` skill. It looks up FileSpin endpoints, parameters
  and URL syntax with the docs tools instead of writing them from memory,
  carries over the allowed values, defaults and limits the docs state, cites
  the page it used, and keeps API keys out of code.
- How-to questions are answered with the documented REST API or URL, not with
  the MCP server's account tools.
