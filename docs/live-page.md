# Guide: the live page

The page at https://03shraddha.github.io/marginalia/ is a separate, browser-only build. It lives in `docs/index.html`, `docs/app.js` and `docs/styles.css`, and GitHub Pages serves the `docs` folder from `main`. The Next.js app in the rest of the repo does not run on it. The [README](../README.md) describes the app.

## Settings

Open Settings and fill three fields.

| Field | Default | Note |
|---|---|---|
| API key | Empty | Stored in the browser's localStorage. |
| API base URL | `https://api.sarvam.ai/v1` | Any OpenAI-compatible chat completions endpoint works. |
| Model | `sarvam-m` | Sent as the `model` field. |

The page posts to the base URL plus `/chat/completions`. If the endpoint blocks browser requests, the page says it failed to fetch and points to the base URL setting.

## What it does

- Opens a pasted link through `r.jina.ai`, a third-party reader service.
- Reads a PDF with pdf.js from the jsDelivr CDN, up to 80 pages. A PDF with no text layer fails with a message.
- Takes pasted text.
- Keeps the document, highlights and notes in localStorage.
- Exports notes with the Export notes button.

## Edit the page

Edit the three files in `docs/` and push to `main`. There is no build step. The `.nojekyll` file turns Jekyll off, so Pages serves every file as it is, including the Markdown pages next to the site.
