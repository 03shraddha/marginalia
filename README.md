<h1 align="center">📝 Marginalia</h1>

<p align="center"><b>Select a line, ask a question, and get a short answer in the margin.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The Marginalia home page with a box for a link, a drop zone for a PDF and a box for pasted text"></p>

<p align="center"><a href="https://github.com/03shraddha/marginalia"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/marginalia?logo=github&label=stars"></a> <a href="https://03shraddha.github.io/marginalia/"><img alt="Live page status" src="https://img.shields.io/website?url=https%3A%2F%2F03shraddha.github.io%2Fmarginalia%2F&label=live&logo=githubpages"></a> <a href="https://www.sarvam.ai"><img alt="works with Sarvam AI" src="https://img.shields.io/badge/works_with-Sarvam_AI-1e1b4b"></a></p>

An AI reader for articles and PDFs.

## Features

- 🔗 **Paste a link** or drop a PDF to open it in a clean reader.
- 💬 **Select any line** and ask about it. The answer shows up in the margin.
- 🔍 **Answers cite** the paragraph they come from, so you can check them.
- ⚡ **Quick actions**: Explain, Define, Simplify, Fact-check, Related, Counterpoint.
- 🎙️ **Ask by voice**. Hold the mic button and speak your question.
- 🔊 **Read aloud**. Pick a voice and listen to the article.
- 📄 **Get a short brief** of the whole piece.
- 🖍️ **Highlight lines** and keep notes. Export them as Markdown.

## In action

<p align="center"><img src="design-shots/desktop-reader-answer.png" width="800" alt="Marginalia open on an essay by Schopenhauer, with an answer to the question What is the main argument in the right margin"></p>

## How it is built

- Answers come from DeepSeek V4.1 Flash on the Sarvam v2 chat completions API.
- Thinking is off and the article sits in a fixed system prompt, so answers start fast and follow-ups hit the cache.
- Read aloud uses Sarvam Bulbul. Ask by voice uses Sarvam Saaras.
- Next.js app router with Tailwind.
- Optional: Clerk for accounts, Neon for sync, Exa for web search.

## Fit

Use it when:

- You read long articles or PDFs and want each answer tied to a paragraph.
- You want your highlights and notes out as Markdown.

Look elsewhere when:

- You want a browser extension that works on any page you already have open: [Phineas1500/Onhand](https://github.com/Phineas1500/Onhand) or [worldtheater/aside](https://github.com/worldtheater/aside).
- You want to annotate research papers in Chrome: [Dai0-2/margino](https://github.com/Dai0-2/margino).

Answers need a Sarvam key, so without one the reader opens but cannot answer. Clone the repository and follow the steps in [CONTRIBUTING](.github/CONTRIBUTING.md), or open the [live page](https://03shraddha.github.io/marginalia/) and add your key in Settings.

Accounts, sync and web search are optional. The app runs with only a Sarvam key.

## How it compares

| | [03shraddha/marginalia](https://github.com/03shraddha/marginalia) | [Dai0-2/margino](https://github.com/Dai0-2/margino) | [Phineas1500/Onhand](https://github.com/Phineas1500/Onhand) | [worldtheater/aside](https://github.com/worldtheater/aside) |
|---|---|---|---|---|
| Form | Web app | Extension | Extension | Extension |
| Opens | Links, PDFs | PDFs | Pages, PDFs | Web pages |
| Model | Sarvam key | Sign-in or key | Free or key | Your key |
| Licence | None | Apache 2.0 | Apache 2.0 | MIT |

## Security and limits

One credential is needed, a Sarvam API key. You set it in the environment file or paste it in the app, and it travels in a request header only.

- ❌ stores your key on the server. It stays in your browser.
- ❌ logs your key.

By default the hosted site counts page views with Plausible, without cookies. Local runs never count. On the live page, a pasted link opens through the r.jina.ai service, and your key stays in the browser.
