---
name: notebooklmthis
description: Generate a NotebookLM Audio Overview from a URL, a file, multiple files, or a folder, then return the private notebook URL. Triggers on "/notebooklmthis", "notebooklm this", or asking to turn files into a NotebookLM audio.
argument-hint: "[URL, file, files, or folder — optionally + focus instructions]"
user-invocable: true
---

<!--
========================================================================
READ ME FIRST — this is a shareable skill spec, not a finished install.
========================================================================
This is a Claude Code skill that turns sources into a NotebookLM Audio
Overview by driving NotebookLM in your own browser (nothing is uploaded
to any third party).

TO SET THIS UP, hand this file to Claude (Claude Code) and say:
  "Implement this as a skill for me. Walk me through the prerequisites
   first, then install it under ~/.claude/skills/notebooklmthis/SKILL.md
   and replace the placeholders with my details."

You (or Claude) must fill in three placeholders before it works:
  • <YOUR_GOOGLE_EMAIL>  — the Google account logged into NotebookLM
                           (NotebookLM is Google-only; no Outlook/M365).
  • <GWS>                — path to your Google Workspace CLI wrapper,
                           ONLY needed for local file/folder inputs.
                           URL-only inputs need NO CLI. See Prerequisites.
  • The "NotebookLM Uploads" Drive folder id is looked up / created at
    run time (step 4b) — there is no hard-coded id to fill in.

Prerequisites Claude should confirm with you up front:
  1. Chrome + the claude-in-chrome browser extension connected.
  2. A Google account logged into https://notebooklm.google.com/.
  3. (Local files only) a working Google Workspace CLI that can upload to
     Drive — e.g. @googleworkspace/cli ("gws"). If you only ever feed
     URLs, you can skip this and delete section 4b.
Delete this comment block once the skill is installed.
========================================================================
-->

# /notebooklmthis — Sources → NotebookLM Audio Overview

Turn a URL, a file, several files, or a whole folder into a NotebookLM Audio Overview (the
two-host podcast). Drives your real NotebookLM in the browser — nothing is uploaded to any
third party. Returns the **private notebook URL**; the audio finishes generating in the
background (~5 min).

**Account:** your Google account (`<YOUR_GOOGLE_EMAIL>`). NotebookLM is Google-only — an
Outlook / Microsoft 365 account cannot be used.

## Capabilities

- ✅ **URL inputs** — added via NotebookLM's "Websites" source.
- ✅ **Local file / folder inputs** — uploaded to Google Drive via your Workspace CLI, then
  added through NotebookLM's "Drive" source picker.

## Usage

```
/notebooklmthis https://example.com/report.pdf            # a URL
/notebooklmthis https://en.wikipedia.org/wiki/Example      # a web page
/notebooklmthis ~/Desktop/deck.pdf                         # a local file
/notebooklmthis ~/Desktop/project/ focus on the strategy   # a folder + focus text
```

If no input is given, ask the user for the URL / file(s) / folder — never default to the
current directory (it may be a broad folder like the Desktop and would scoop up everything).

## What it does

1. Parses `$ARGUMENTS` into inputs (URLs vs local paths) plus any optional focus text.
2. Opens NotebookLM in Chrome, creates a new notebook, adds the sources.
3. Triggers an Audio Overview.
4. Returns the private notebook URL **immediately** — does not wait for the audio to finish.

## Prerequisites

- **Chrome extension connected.** This skill uses the `claude-in-chrome` MCP. Load the tools
  first (they are deferred) with a single `ToolSearch` call:
  ```
  select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__find,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__gif_creator
  ```
  If the extension isn't connected, stop and ask the user to enable it — do **not** fall back to
  computer-use (browsers are read-only there).
- **Logged into NotebookLM** as `<YOUR_GOOGLE_EMAIL>`. Google login can't be automated (2FA).
  Verify the account before doing anything (see step 2). If wrong account or logged out,
  pause and ask the user to fix it in the tab, then continue.
- **A Google Workspace CLI that can upload to Drive** (referred to below as `<GWS>`) — only for
  local file / folder inputs. Not needed for URL-only inputs. Any CLI that can create a Drive
  folder and upload a file works; if you don't have one, use whatever Drive upload method you
  prefer, or restrict the skill to URL inputs and remove section 4b.

## Procedure

### 1. Parse the inputs

Split `$ARGUMENTS` into:
- **URLs** — anything starting with `http://` or `https://`.
- **Local paths** — files and folders. Expand `~`, resolve relative paths against the cwd.
- **Focus text** — free text that is neither a URL nor a path (e.g. "focus on the strategy").
  Optional.

For each **folder**, recurse and collect supported files. NotebookLM's uploader natively
accepts: `.pdf .txt .md .docx .csv .pptx .epub`, audio (`.mp3 .m4a .wav .aac .ogg .opus .aiff`
and more), and images (`.png .jpg .jpeg .gif .webp .bmp .tif .heic .heif .avif`). Anything
else (`.doc .ppt .pages .key .rtf .xlsx`) needs converting to PDF first via LibreOffice
(`soffice --headless --convert-to pdf --outdir <tmp> <file>`); if LibreOffice isn't installed,
list those files and ask the user how to proceed. Skip `.DS_Store`, hidden files, zero-byte
files, and files >200 MB.

Show the user the resolved input list (URLs + filenames + count) before opening the browser. If
the list is empty, stop and report why. NotebookLM's free tier allows 50 sources, Plus 300 —
if over 50, confirm with the user first.

### 2. Open NotebookLM & verify the account

- `tabs_context_mcp` to see tabs. Use the conversation's fresh tab, or `tabs_create_mcp` a new
  one — don't hijack an unrelated tab.
- `navigate` to `https://notebooklm.google.com/`.
- Verify the logged-in account with `javascript_tool`:
  ```js
  [...document.querySelectorAll('[aria-label]')].map(e=>e.getAttribute('aria-label')).filter(a=>a&&a.includes('@'))[0]
  ```
  It must contain `<YOUR_GOOGLE_EMAIL>`. If not, pause and ask the user to sign in / switch
  accounts, then re-check.

### 3. Create the notebook

- Click **"Create new notebook"** (the `+` tile on the home screen).
- A new notebook opens with the **"Add sources"** dialog. The browser URL is now
  `https://notebooklm.google.com/notebook/<id>` — **capture it now** via `javascript_tool`
  returning `window.location.href`. Strip any `?addSource=true`. This is the deliverable.

### 4. Add the sources

**4a. URL sources.**
- In the "Add sources" dialog, click the **"Websites"** button.
- A "Website and YouTube URLs" dialog opens with a "Paste any links" textarea.
- Click the textarea, `type` the URL(s) — multiple URLs separated by newlines or spaces.
- Click **"Insert"**. The dialog closes; NotebookLM fetches and ingests each URL (it handles
  direct PDF URLs and normal web pages). Wait ~3-5s and confirm the source appears in the left
  "Sources" panel with a checkmark.

**4b. Local file sources (Drive route).**
The browser `file_upload` tool fails against NotebookLM's uploader (see Gotchas), so local
files go in via Google Drive:

1. **Upload to Drive** with your Workspace CLI (`<GWS>`). Keep files in a dedicated folder
   `NotebookLM Uploads`. Look it up by name, and create it if missing (note the single quotes
   *inside* the Drive query):
   ```bash
   GWS=<path to your gws-secure / Workspace CLI>
   # find the folder:
   $GWS personal drive files list --params "{\"q\":\"name='NotebookLM Uploads' and mimeType='application/vnd.google-apps.folder' and trashed=false\",\"fields\":\"files(id,name)\"}"
   # create it if missing:
   $GWS personal drive files create --json "{\"name\":\"NotebookLM Uploads\",\"mimeType\":\"application/vnd.google-apps.folder\"}" --params "{\"fields\":\"id,name\"}"
   ```
   Capture the folder id from the lookup/create, then upload each resolved file (MIME type is
   auto-detected):
   ```bash
   $GWS personal drive +upload "<absolute path>" --parent <NOTEBOOKLM_UPLOADS_FOLDER_ID>
   ```
   (If your CLI uses different verbs, adapt — the only requirement is "create a folder, then
   upload files into it.")
2. **Add via the Drive picker.** In the "Add sources" dialog click **"Drive"**. The Google
   Drive picker ("Select items") opens — it's a cross-origin iframe, so drive it with
   screenshots + `computer` clicks (`find`/`read_page`/`javascript_tool` can't see inside it).
   - Just-uploaded files appear at the top under **Recent → Today**. Click each file's
     thumbnail to select it; multi-select works — the bottom bar shows "N selected".
   - If a file isn't visible, type its name into "Search in Drive or paste URL".
   - Click **"Insert"**.
3. Wait ~3-5s and confirm each source appears in the left "Sources" panel with a checkmark.

Files stay in the `NotebookLM Uploads` folder after import (NotebookLM keeps its own copy of
the content, so the source still works). No need to delete them — the dedicated folder keeps
Drive tidy. Mention to the user that the files were uploaded there.

### 5. (Optional) Set focus

If the user passed focus text, click **"Customize"** on the Audio Overview card and enter it
before generating. Otherwise skip.

### 6. Generate the Audio Overview

- Confirm all sources are loaded (checkmarks in the "Sources" panel — not spinners).
- In the **Studio** panel (right side), click the **"Audio Overview"** card (top-left card,
  labeled "Audio…"; tooltip "Generate an AI podcast based on your sources").
- Confirm it started — the Studio panel shows **"Generating Audio Overview… Come back in a few
  minutes"**. **Do not wait for it to finish.**

### 7. Respond

Reply to the user with:
- The private notebook URL captured in step 3.
- The notebook title (NotebookLM auto-titles it from the sources) and source count.
- A note that the audio is generating (~5 min) and the link is private to their account.

Example:
> 🎧 NotebookLM notebook created — **"State of AI in Business 2025"** (1 source).
> Audio Overview is generating now (~5 min).
> https://notebooklm.google.com/notebook/abc-123-def

## Gotchas

- **Don't block on audio.** The notebook URL is valid the instant the notebook exists
  (step 3). The user opens it when the audio is ready. If they later ask "is it done?", reopen
  the URL and check the Audio Overview card.
- **`file_upload` fails on NotebookLM.** NotebookLM has no static file input — clicking
  "Upload files" runs JS that creates an `<input type="file">` and `.click()`s it to open a
  native picker. Even after intercepting `HTMLInputElement.prototype.click` to keep the input
  in the DOM, the browser `file_upload` tool (CDP `setFileInputFiles`) returns
  `{"code":-32000,"message":"Not allowed"}`. In-page fetch from a local server is also blocked
  (CSP / Private Network Access). Hence step 4b. Don't burn time re-attempting these.
- **Google login is manual.** Never type Google credentials. Pause and hand off to the user.
- **UI labels drift.** NotebookLM's UI changes often — match buttons by visible text
  ("Create new notebook", "Add sources", "Websites", "Insert", "Audio Overview"), not brittle
  selectors. Use `find` and screenshots to locate elements.
- **Privacy.** Sources stay in the user's own NotebookLM. Never use third-party "NotebookLM API"
  services — they upload files off-device.
- Optionally record the run with `gif_creator` if the user wants to review the steps later.
