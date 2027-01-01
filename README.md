# Twitter VSCode extension and MCP server for X (Twitter)

This Twitter VSCode extension brings X (Twitter) post search, profile lookup, and the hosted Xquik MCP server (`https://xquik.com/mcp`) into VS Code, VSCodium, Cursor, and Windsurf.
Public reads need no X developer account and no connected X account. Posting and other writes need a connected X account.

Want zero-build hosted MCP in VS Code, Cursor, or Windsurf right now? Use [`x-twitter-mcp`](https://github.com/Xquik-dev/x-twitter-mcp) until this extension is listed on the VS Code Marketplace and Open VSX.

## Install the Twitter VSCode extension from source

The extension is not on the VS Code Marketplace or Open VSX yet, so build and install the `.vsix` package locally (requires Node.js 22 or newer and VS Code 1.101 or newer).

```sh
git clone https://github.com/Xquik-dev/xquik-vscode.git
cd xquik-vscode
npm ci
npm run package
code --install-extension dist/xquik-*.vsix
```

For VSCodium, Cursor, or Windsurf, replace `code` with `codium`, `cursor`, or `windsurf`, or select **Install from VSIX** in the Extensions menu.

Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup), copy an API key from [dashboard.xquik.com/en/api-keys](https://dashboard.xquik.com/en/api-keys), open the Command Palette, run `Sign In With API Key` under Xquik, and paste your key.

## Search X (Twitter) posts and profiles in Markdown

Run `Search X Posts` from the Command Palette and enter a query such as `from:NASA since:2026-10-01` to open up to 20 matching tweets in a Markdown tab.
Run `Look Up X Profile` with a username or profile URL to open bio and follower counts in a Markdown tab (`GET /api/v1/x/users/{id}`).

![Search results for X (Twitter) posts in a Markdown tab](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/search-posts.png)

![An X (Twitter) profile in a Markdown tab](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/look-up-profile.png)

Next, check [Cursor Twitter MCP setup](#cursor-twitter-mcp-and-windsurf-setup), the [command table](#commands), or the [VS Code and Windsurf MCP workflow guide](https://docs.xquik.com/guides/twitter-mcp-vscode-cline-windsurf-workflows).

## Cursor Twitter MCP and Windsurf setup

The hosted X (Twitter) MCP server at `https://xquik.com/mcp` works with VS Code MCP servers, GitHub Copilot, Cursor, and Windsurf.
Code Mode loads 4 tools (`docs`, `search`, `execute`, and `whoami`) in about 2,000 tokens, and `https://xquik.com/mcp?codemode=false` exposes native MCP tools when a client needs them.

![The Xquik MCP server in the editor](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/mcp-server.png)

- **VS Code and VSCodium.** The extension registers `xquik` automatically after sign-in (restart the server after signing in or out, and in VSCodium select **Turn On AI Features** or set `chat.disableAIFeatures` to `false`).
- **Cursor Twitter MCP.** The extension adds the server automatically under **Cursor Settings**, **Tools & MCP**, updating it whenever you sign in or out.
- **Windsurf.** Run `Copy MCP Config`, open `mcp_config.json` from the Cascade MCP menu, paste the snippet below, and enable Xquik (Cascade runs Xquik OAuth automatically with no stored secret).

```json
{ "mcpServers": { "xquik": { "serverUrl": "https://xquik.com/mcp" } } }
```

Read the [MCP overview](https://docs.xquik.com/mcp/overview) and [coding agents guide](https://docs.xquik.com/mcp/coding-agents) for full client configs.

## Commands

| Command                | What it does                                                   |
| ---------------------- | -------------------------------------------------------------- |
| `Sign In With API Key` | Saves your key in editor secret storage once Xquik accepts it. |
| `Sign Out`             | Removes your key from this editor.                             |
| `Search X Posts`       | Opens up to 20 matching posts in a Markdown tab.               |
| `Look Up X Profile`    | Opens a profile in a Markdown tab.                             |
| `Copy MCP Config`      | Copies the server config in editors that need manual setup.    |

`Search X Posts` and `Look Up X Profile` accept 1 optional `args` string for keybindings.

```json
{ "key": "ctrl+alt+x", "command": "xquik.searchPosts", "args": "from:NASA" }
```

The editor commands read public data only, keep your key in editor secret storage, send it only to `xquik.com`, and send zero telemetry.

## Demo and benchmarks

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This Twitter VSCode extension connects your editor to Xquik's X (Twitter) MCP server.

Xquik is the world's fastest and cheapest X (Twitter) data API with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.00015 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![X (Twitter) Skill installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fskill-installs.json)](https://xquik.com/en/benchmarks#skill-installs)

- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- 1,700+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1712 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## X (Twitter) API pricing and rate limits

Xquik charges only for unique, delivered, filter-matching results, with no subscription required and no free tier on xquik.com or marketplaces.

| Plan or operation                | Price or credit cost                              | Effective rate                                                           | Notes                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pay-as-you-go (PAYG) top-up      | USD 10 for 66,666 credits                         | USD 0.15 per 1,000 (USD 0.00015 per credit)                              | Credits never expire.                                                                                                                                                                                                                                                                                                                       |
| Starter plan                     | USD 20 a month for 140,000 credits                | USD 0.143 per 1,000 (USD 0.000143)                                       | Saves 4% versus PAYG. Unused credits carry over.                                                                                                                                                                                                                                                                                            |
| Pro plan                         | USD 99 a month for 770,000 credits                | USD 0.129 per 1,000 (USD 0.000129)                                       | Saves 14% versus PAYG. Unused credits carry over.                                                                                                                                                                                                                                                                                           |
| Business plan                    | USD 199 a month for 1,670,000 credits             | USD 0.120 per 1,000 (USD 0.00012)                                        | Saves 20% versus PAYG. Unused credits carry over.                                                                                                                                                                                                                                                                                           |
| Bank transfer                    | Over USD 1,000                                    | USD 0.10 per 1,000 (USD 0.00010 per credit)                              | Saves 33% versus PAYG.                                                                                                                                                                                                                                                                                                                      |
| Public reads and trends          | 1 credit per result or trend call                 | USD 0.00015 PAYG                                                         | Tweets, profiles, followers, replies, and trends. AI analysis costs 2 credits, and X Articles cost 5 credits.                                                                                                                                                                                                                               |
| Writes and DMs                   | 30 credits post or reply, 10 credits other writes | USD 0.0045 or USD 0.0015 PAYG                                            | Posts add 2 credits per started MB of media across the 26 write endpoints.                                                                                                                                                                                                                                                                  |
| Active account or post monitor   | Flat 40 credits per hour (960 credits a day)      | USD 0.0060 per hour (USD 0.144 a day PAYG, USD 0.0048 per hour Business) | Flat rate at any monitor count. Active account monitors check every 1 to 3 seconds (`<= 2h` active) or about every 10 seconds (quieter), and post monitors check every 2 to 4 seconds. Checks, stored events, SSE, and signed webhooks included.                                                                                            |
| Active keyword monitor           | Flat 60 credits per hour (1,440 credits a day)    | USD 0.0090 per hour (USD 0.216 a day PAYG, USD 0.0072 per hour Business) | Flat rate at any monitor count. Keyword searches can take an hour or more between checks. Checks, stored events, SSE, and signed webhooks included.                                                                                                                                                                                         |
| Empty, filtered, or failed calls | 0 credits                                         | USD 0                                                                    | Bad inputs, estimates, exports in all 7 formats (CSV, HTML, JSON, Markdown, PDF, TXT, and XLSX), empty searches, and failed reads cost 0 credits. Failed write actions cost 0 credits, while a completed X sign-in before a failed write stays charged in `signInCredits` (10 credits for 1 sign-in or 20 for 2, failed sign-ins refunded). |

Standard rate limits allow 500 reads per second and 6,000 changes per minute per account, including connected X write actions.
Requests over a limit return HTTP `429` with a `Retry-After` header.
See the [billing guide](https://docs.xquik.com/guides/billing), [billing](https://dashboard.xquik.com/en/billing), and [rate limits guide](https://docs.xquik.com/guides/rate-limits).

Outside the editor, prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) fund from USD 10 to USD 250 without signup at USD 0.00015 per credit for eligible paid-read routes, and direct [MPP](https://docs.xquik.com/mpp/quickstart) HTTP 402 covers the 21 fixed-price `x-payment-info` GET routes (USD 0.00075 for X Articles, USD 0.00015 for the other 20 routes, excluding search and timelines).

## Migrate from TwitterAPI.io

TwitterAPI.io permanently discontinued its API on 2026-12-19 and returns HTTP `410` (`service_discontinued`).
Replace discontinued TwitterAPI.io editor workflows with `Search X Posts`, `Look Up X Profile`, and `https://xquik.com/mcp` at USD 0.00015 per result PAYG, with 0 credits on empty or failed reads.

| Discontinued TwitterAPI.io workflow       | VS Code, Cursor, and Windsurf workflow             | Xquik target                     |
| ----------------------------------------- | -------------------------------------------------- | -------------------------------- |
| `GET /twitter/tweet/advanced_search`      | Run `Search X Posts` or ask your MCP agent         | `GET /api/v1/x/tweets/search`    |
| `GET /twitter/user/info`                  | Run `Look Up X Profile` or ask your MCP agent      | `GET /api/v1/x/users/{id}`       |
| Timelines, replies, followers, and trends | Ask your editor agent over `https://xquik.com/mcp` | Code Mode `search` and `execute` |
| Posting and connected-account writes      | Confirm and run over `https://xquik.com/mcp`       | `POST /api/v1/x/tweets`          |

Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for every route mapping.

## Create a support ticket

Open support tickets with a full-access API key via `POST https://xquik.com/api/v1/support/tickets` (`subject` 1 to 500 characters, `body` 1 to 10,000 characters, random UUID v4 `Idempotency-Key`) or `https://xquik.com/mcp`.
Save `publicId` (`public_id` in MCP) as `{id}`, poll `GET /api/v1/support/tickets/{id}`, and reply via `POST /api/v1/support/tickets/{id}/messages`.
Remove API keys, credentials, cookies, and private data before sending.

## Questions

### Should I build this extension or connect x-twitter-mcp directly?

If you only want hosted MCP tools in VS Code, Cursor, or Windsurf without building a `.vsix` file, connect [`x-twitter-mcp`](https://github.com/Xquik-dev/x-twitter-mcp) (`https://xquik.com/mcp`) directly.
Install this extension when you also want the Command Palette Markdown tabs (`Search X Posts` and `Look Up X Profile`) and automatic VS Code and Cursor MCP registration.

### How do I add the Xquik MCP server in VS Code and Cursor?

Install the `.vsix` package and run `Sign In With API Key` from the Command Palette.
The extension registers `https://xquik.com/mcp` automatically in VS Code, VSCodium, and Cursor.

### Do I need an X (Twitter) developer account?

No. Public reads need only an Xquik API key or OAuth sign-in.
Posting and other writes need a connected X account.

### How much does the X (Twitter) API cost in VS Code?

PAYG top-ups cost USD 0.15 per 1,000 results (USD 0.00015 per credit, USD 10 minimum for 66,666 credits), Business drops to USD 0.120 per 1,000 (USD 199 for 1,670,000 credits) with rollover, and bank transfers over USD 1,000 cost USD 0.10 per 1,000.
Empty, filtered, and failed reads cost 0 credits, and no free tier is offered.

### Is this the official X (Twitter) API?

No. Xquik runs an independent [X API alternative](https://docs.xquik.com/alternatives/x-api), and this extension calls Xquik's REST API and MCP server rather than X Corp's official API.

## More Xquik tools

- [X (Twitter) MCP server](https://github.com/Xquik-dev/x-twitter-mcp) (zero-build hosted MCP setup for VS Code, Cursor, Claude, and Codex).
- [X API alternative skill](https://github.com/Xquik-dev/x-api), [Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search), [OpenClaw plugin](https://github.com/Xquik-dev/tweetclaw), [Hermes Agent plugin](https://github.com/Xquik-dev/hermes-tweet), and [Xquik docs source](https://github.com/Xquik-dev/xquik-docs).
- Integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik), and [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API](https://xquik.com), [Xquik docs](https://docs.xquik.com), [Xquik API reference](https://docs.xquik.com/api-reference/overview), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt).

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
