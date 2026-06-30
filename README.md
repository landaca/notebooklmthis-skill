# notebooklmthis — a Claude Code skill

Turn a URL, a file, several files, or a whole folder into a [NotebookLM](https://notebooklm.google.com/)
**Audio Overview** (the two-host podcast) — by driving NotebookLM in *your own* browser.
Nothing is uploaded to any third-party service; your sources stay in your own Google account.

The skill returns the **private notebook URL** immediately; the audio finishes generating in
the background (~5 min).

## What this repo is

[`SKILL.md`](./SKILL.md) is a [Claude Code](https://docs.claude.com/en/docs/claude-code)
skill definition. It's fully anonymized — fill in a couple of placeholders and it's yours.

## How to install it

Hand `SKILL.md` to Claude Code and say:

> "Implement this as a skill for me. Walk me through the prerequisites first, then install it
> under `~/.claude/skills/notebooklmthis/SKILL.md` and replace the placeholders with my details."

Or do it manually:

1. Copy `SKILL.md` to `~/.claude/skills/notebooklmthis/SKILL.md`.
2. Replace `<YOUR_GOOGLE_EMAIL>` with the Google account you use for NotebookLM.
3. (Local files only) Replace `<GWS>` with the path to a Google Workspace CLI that can upload
   to Drive. If you only ever feed URLs, you can skip this and delete section **4b**.
4. Delete the `READ ME FIRST` comment block at the top.

## Prerequisites

- **Chrome + the `claude-in-chrome` browser extension** connected to Claude Code (the skill
  drives your real browser).
- **A Google account logged into NotebookLM** (NotebookLM is Google-only — no Outlook / M365).
  Google login can't be automated; you stay logged in yourself.
- **(Local file/folder inputs only)** a Google Workspace CLI that can upload to Drive — e.g.
  [`@googleworkspace/cli`](https://www.npmjs.com/package/@googleworkspace/cli). Not needed for
  URL-only inputs.

## Usage

```
/notebooklmthis https://example.com/report.pdf            # a URL
/notebooklmthis https://en.wikipedia.org/wiki/Example      # a web page
/notebooklmthis ~/Desktop/deck.pdf                         # a local file
/notebooklmthis ~/Desktop/project/ focus on the strategy   # a folder + focus text
```

## How it works

1. Parses your input into URLs vs. local paths, plus optional focus text.
2. Opens NotebookLM in Chrome, verifies you're on the right account, creates a new notebook.
3. Adds sources — URLs via the "Websites" picker, local files via Google Drive (NotebookLM's
   direct file uploader doesn't cooperate with browser automation; see the Gotchas in `SKILL.md`).
4. Triggers the Audio Overview and returns the private notebook URL immediately.

## Privacy

Sources stay in your own NotebookLM. The skill never uses third-party "NotebookLM API"
services (those upload your files off-device).

## License

MIT
