# Plan for the first version of Stainless

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Stainless: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Stainless is a Chromium-based browser for Apple Silicon Macs
([repository](https://github.com/stainless-browser/stainless)). Executable: macos `/usr/bin/open` with
`["-a", <appPath>, <url>...]`. Starting the browser binary itself would be
killed by the 30 second process limit when Stainless is not running; `open`
returns at once. Only `http` and `https` URLs, at most 2,000 characters.

Commands: open the links of the current note (distinct external links, at
most `maxLinks`, says how many were left out); open the source of the current
note (frontmatter `source`, `url`, or `link`); list the links of the current
note (sidebar plus one dynamic "open <label>" command per link, at most 20);
open the link on the clipboard (one http(s) URL); search the web for the
title of the current note (setting `searchUrl`, default
`https://duckduckgo.com/?q={query}`).
Link extraction: inline links, autolinks, bare URLs, reference definitions;
skip code; remove duplicates.
Settings: `appPath` (default `/Applications/Stainless.app`), `maxLinks`
(number, default 10), `searchUrl`.
Permissions: commands, sidebar, note-events, workspace-read, clipboard-read,
process (macos only).
Not yet possible: clipping the current Stainless tab into a note (Stainless
has no command-line or URL-scheme way to report its tabs), Linux and Windows,
opening links clicked in a note with Stainless (the host owns link opening).
