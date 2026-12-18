# Reference: MCP server

The app serves an MCP server so an agent can fill a reader's library. The code is `lib/mcp.ts` and the routes are `app/mcp/route.ts` and `app/mcp/[token]/route.ts`. It needs accounts and `DATABASE_URL`. See [CONTRIBUTING](../.github/CONTRIBUTING.md) for settings.

## Connect

A signed-in reader makes a token in the library under Connect an agent. `app/api/agent-tokens` lists, creates and revokes tokens, up to 10 per reader. The token is shown once. Send it as `Authorization: Bearer gls_...`, or as the last part of the URL.

## Tools

| Tool | What it does | Limits |
|---|---|---|
| `save_articles` | Fetches each URL, keeps the full text and sorts it onto a topic. Skips links already saved. | 25 URLs per call. |
| `save_text` | Saves a text the agent read itself, as Markdown. Takes `text`, and optionally `title`, `author`, `url`, `source` and `published`. | One text per call, 400,000 characters. |
| `search_library` | Finds texts by words in the title, author, source or tags, by topic or by status: `unread`, `reading` or `finished`. | 1 to 50 results, 20 by default. |
| `list_topics` | Lists the topic keys that `search_library` accepts. | None. |

Saves from agents stop at 1000 in 24 hours across both save tools.

## Not supported

The server cannot fetch posts on X and other social sites, videos or pages behind a login. For those, the agent reads the text and sends it with `save_text`.
