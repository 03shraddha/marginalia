# Contributing

This page holds the commands, the settings and how the pieces fit. The [README](../README.md) says what Marginalia does.

## How it is built

The stack and the model calls are in the [README](../README.md#how-it-is-built). The section "How the pieces fit" below maps the folders.

## Run it

1. Clone the repo.
2. Copy `.env.example` to `.env.local` and add your `SARVAM_API_KEY`.
3. Run `npm install`.
4. Run `npm run dev` and open `http://localhost:3100`.

Accounts, sync and web search are optional. The app runs with only a Sarvam key.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Starts the dev server on port 3100. |
| `npm run build` | Builds the app. |
| `npm run start` | Serves the build on port 3100. |
| `npm run lint` | Type-checks with `tsc --noEmit`. |
| `npm run db:migrate` | Applies `db/schema.sql` to `DATABASE_URL`. Safe to run more than once. |
| `node scripts/build-samples.mjs` | Rebuilds the bundled samples in `content/` from Project Gutenberg text. Set `GUTENBERG_DIR` to the folder that holds `pg10060.txt`, `pg10714.txt` and `pg205.txt`. |

The repo has no test suite. `npm run lint` is the check to run before a change.

## Settings

Copy `.env.example` to `.env.local`. Keys without the `NEXT_PUBLIC_` prefix are read on the server only.

| Variable | Needed | Used for |
|---|---|---|
| `SARVAM_API_KEY` | Yes | Answers, read aloud and ask by voice. A reader can also paste their own key in the app. |
| `TOGETHER_API_KEY` | No | Generated shelf covers and page OCR for scanned PDFs. |
| `DATABASE_URL` | No | Neon Postgres for sync. Create the tables with `npm run db:migrate`. |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | No | Accounts. Signed in, notes and highlights sync across devices. |
| `NEXT_PUBLIC_SITE_URL` | No | The public origin for canonical and social card URLs. |
| `EXA_API_KEY` | No | Web search for Fact-check and for questions asked with Web on. Without it answers stay inside the text. |
| `LLAMA_CLOUD_API_KEY` | No | LlamaParse, behind "Read it more carefully" on hard PDFs. Only readers with their own Together key can use it. |

## How the pieces fit

| Path | Role |
|---|---|
| `app/` | Next.js routes: the landing page, `library`, `read`, `mcp` and the API routes. |
| `app/api/` | One folder per server job: `ask`, `brief`, `import`, `pdf-page`, `pdf-careful`, `speak`, `transcribe`, `key`, `sync`, `shelve`, `covers`, `articles` and `agent-tokens`. |
| `components/` | The screens: `landing`, `library`, `reader`, `account`, `brand` and `ui`. |
| `lib/` | Server and shared logic: the Sarvam client (`llm.ts`), prompts, quick actions, PDF and HTML import, the free allowance (`quota.ts`), sync, and the MCP server (`mcp.ts`). |
| `db/schema.sql` | The tables for synced shelves, highlights, glosses, briefs, progress, free usage, covers and agent tokens. |
| `content/` | Three bundled public-domain samples, built by `scripts/build-samples.mjs`. |
| `scripts/` | The migration script, the sample builder and two evals, `pdf-eval` and `image-eval`. |
| `docs/` | The static page served at https://03shraddha.github.io/marginalia/, plus the pages for agents. |
| `design-shots/`, `landing-shots/` | Screenshots of the app. |

A question travels from the reader screen to `app/api/ask`, which builds the prompt from the article in `lib/prompts.ts`, streams the answer from Sarvam through `lib/llm.ts` and charges the free allowance when the reader uses the shared key.

## Order of work

1. Change the code.
2. Run `npm run lint`.
3. Start `npm run dev` and try the change in the browser.
4. Keep the README, `AGENTS.md` and the pages in `docs/` true to the code.
