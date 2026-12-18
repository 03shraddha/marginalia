# Guide: read and ask

How to use the reader in the app. The [README](../README.md) lists what it does. This page says how.

## Open a text

| Source | How |
|---|---|
| Link | Paste an article link. The app fetches the page and reads it in. |
| PDF | Drop a PDF on the landing page. The app reads it in the browser. A page with no text layer goes to a vision model. |
| Sample | Open one of the three bundled essays in `content/`: On a Piece of Chalk, On Thinking for Oneself, Walden. |

## Ask about a line

Select a line. The lens offers these actions, defined in `lib/actions.ts`.

| Action | What it asks |
|---|---|
| Ask | Type any question about it. |
| Explain | What it means here, and why it is here. |
| Define | The word, as this author uses it. Shown for selections of four words or fewer. |
| Simplify | The same idea in plain words. Shown for longer selections. |
| Fact-check | Does it still hold up? Searches the web. Needs `EXA_API_KEY`. |
| Related | Where else the text takes this up. |
| Counterpoint | The strongest objection to it. |

The answer appears in the margin. Type in the follow-up box to keep the thread going.

## Other ways in

- Ask by voice: hold the mic button and speak. `app/api/transcribe` sends the audio to Sarvam Saaras.
- Read aloud: pick a voice and play. `app/api/speak` streams a passage from Sarvam Bulbul.
- Brief: `app/api/brief` writes a short brief of the whole text.

## Keep notes

Highlight a line to keep it. Open the notebook to see questions, answers, highlights and your own notes in reading order. Copy one text as Markdown, or export every text from the shelf as a zip of Markdown files that open in Obsidian. The code is in `lib/export.ts`.

## Free allowance

A reader on the shared Sarvam key has a daily allowance in `lib/quota.ts`: 0.10 dollars signed out and 0.20 dollars signed in, with 1000 dollars across all readers. A reader who pastes their own key skips it.
