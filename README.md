# Digital Sentry

**Check every number in your draft against your source — before you publish.**

Digital Sentry is a single-file tool that reconciles a draft against its source text. Paste both in, and it:

- **Checks every number digit by digit.** Magnitude errors (the killer kind: a figure copied 1,000× too big or too small) are flagged in red, with the exact ×/÷ factor spelled out. Same value in a different unit gets a yellow flag instead.

- **Checks quotes word by word.** Every quoted passage is compared against the source; if a word differs, you see the diff.

- **Watches your style.** Em dashes are counted (zero tolerance by default) and a customizable banned-phrase list catches the openers and constructions you have sworn off. Edit the list to fit your own rules.

## Why this exists

This tool was born from a real accident: a source figure of $250,000,000,000 was copied into a draft as $250,000,000 — a 1,000× error that the eye simply slides past, because the digits look right. Digital Sentry ships with that exact case built in as a demo. Try the "Load the accident case" button.

## How to use

1. Download `digital-sentry-en.html` (one file, that's the whole tool).

2. Open it in any browser. No install, no account, no build step.

3. Paste your draft on the left, the source text on the right, and hit **Run check**.

Green means numbers, quotes and style all pass. Yellow means items to verify. Grey means nothing checkable was found — which is **not** a pass.

## Local. Private. Offline.

Everything runs in your browser, on your machine. The file makes **zero network requests** and uploads **nothing** — your unpublished draft never leaves your computer. It works fully offline: save the file, open it on a plane, it behaves exactly the same.

## Notes

- v1.1 works on pasted text only; it does not fetch URLs.

- Chinese magnitude units (yi / wan) are understood, so mixed-language sources reconcile correctly.

## License

MIT — free to use and share. The tool itself stays a single file you can keep forever.

---

Built by [MiaoBuilds](https://github.com/MiaoBuilds) — small tools, built with AI, in public. Shelf: [miaobuilds.com](https://miaobuilds.com)
