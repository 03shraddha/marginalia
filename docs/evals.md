# Reference: evals

Two evals live in `scripts/`. Each folder keeps its results. Both need the app running with `npm run dev` and Google Chrome. See [CONTRIBUTING](../.github/CONTRIBUTING.md) for the commands.

## Image eval

Does an imported link keep the article's pictures, and do they load? The eval opens each page in headless Chrome, counts its pictures, imports it through `/api/import` and checks that each kept picture loads.

| File | Holds |
|---|---|
| `scripts/image-eval/urls.json` | One article per publishing platform, picked with Exa. |
| `scripts/image-eval/find-urls.mjs` | Builds that list. Run once. |
| `scripts/image-eval/run.mjs` | Runs the eval. |
| `scripts/image-eval/results.md` | The latest table. |

Run `node scripts/image-eval/run.mjs [baseUrl] [--keep-reference] > scripts/image-eval/results.md`. The `--keep-reference` flag reuses the page counts from the last run and skips Chrome.

## PDF eval

How well does each reader turn hard PDF pages into Markdown? It covers 15 pages, read five ways and scored blind from 1 to 10 against the page image.

| File | Holds |
|---|---|
| `scripts/pdf-eval/pages.json` | The 15 pages. |
| `scripts/pdf-eval/run.py` | Runs four readers: the text layer, Qwen3.5-9B, LlamaParse cost effective and LlamaParse agentic. |
| `scripts/pdf-eval/app-import.mjs` | Runs the app's own import as the fifth reader. |
| `scripts/pdf-eval/results.md` | Scores, per-page tables and notes. |

The results file records, for the 2026-10-10 run, 3.9 for the app's import at that time and 8.3 for LlamaParse agentic. A later round with background page upgrades raised the app's mean from 4.3 to 6.6 over the same 15 pages.
