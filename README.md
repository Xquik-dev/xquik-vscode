# MCP X (Twitter) extension for VSCode, Cursor, and Windsurf by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This MCP VSCode extension connects your editor to Xquik's X (Twitter) MCP server.

Use this MCP X (Twitter) VSCode extension for X (Twitter) search and tweet lookup.
Search tweets, run X (Twitter) user lookup, and add the hosted X (Twitter) MCP server.
Connect VS Code, GitHub Copilot, Cursor, and Windsurf to an X (Twitter) REST API.

Xquik is the cheapest X (Twitter) data API per unique, delivered, filter-matching result.
Pay-as-you-go top-ups start at USD 0.00015 per result, and Business plans drop the rate to USD 0.00012 per result.
Public reads and search run on Xquik's own infrastructure with no X (Twitter) developer account, no cookies, and no connected X account.
Connected X (Twitter) accounts serve only posting and write actions.

Xquik is the world's fastest and cheapest X (Twitter) data API with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.00015 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the X (Twitter) MCP for VSCode

The extension isn't on the VS Code Marketplace or Open VSX yet.
Build it from its source, then install the `.vsix` file.
You need Node.js 22 or newer and VS Code 1.101 or newer.

```sh
git clone https://github.com/Xquik-dev/xquik-vscode.git
cd xquik-vscode
npm ci
npm run package
code --install-extension dist/xquik-*.vsix
```

VSCodium, Cursor, and Windsurf use their own command in place of `code`.

```sh
codium --install-extension dist/xquik-*.vsix
cursor --install-extension dist/xquik-*.vsix
windsurf --install-extension dist/xquik-*.vsix
```

You can also select **Install from VSIX** in the Extensions view menu.

## Sign in with your X (Twitter) API key

1. Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup) and create an X (Twitter) API key at [dashboard.xquik.com](https://dashboard.xquik.com/en/api-keys).
2. Open the Command Palette.
3. Run `Sign In With API Key` from the Xquik category.
4. Paste your Xquik API key.

A command needing an X (Twitter) API key asks you to sign in first.
Top up pay-as-you-go credits anytime on the [billing page](https://dashboard.xquik.com/en/billing).

## Search X (Twitter) tweets and posts

Run `Search X Posts` from the Xquik category.
Type a query such as `from:NASA` to search tweets by date or keyword.
Use X (Twitter) advanced search operators like `since:` and `until:` for date windows.
Run X (Twitter) search without an X account in a Markdown tab.

![Search results for X (Twitter) posts in a Markdown tab](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/search-posts.png)

Next, read the [MCP setup](#use-the-x-twitter-mcp-server) or the [command table](#commands).
See the [MCP docs](https://docs.xquik.com/mcp/overview) and [coding agents guide](https://docs.xquik.com/mcp/coding-agents) for full client examples.

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![X (Twitter) Skill installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fskill-installs.json)](https://xquik.com/en/benchmarks#skill-installs)

- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- 1,700+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1712 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Open an X (Twitter) profile viewer in VS Code

Run `Look Up X Profile` with a username or profile link.
The extension runs an X (Twitter) user lookup through the Xquik X (Twitter) REST API (`GET /api/v1/x/users/{id}`).
The X (Twitter) profile opens in a Markdown tab with bio and follower counts.

![An X (Twitter) profile in a Markdown tab](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/look-up-profile.png)

## Use the X (Twitter) MCP server

The hosted X (Twitter) MCP server URL is `https://xquik.com/mcp`.
It works with VS Code MCP servers, GitHub Copilot, Cursor, and Windsurf.
Code Mode loads 4 tools, `docs`, `search`, `execute`, and `whoami`, in about 2,000 tokens.
Connect `https://xquik.com/mcp?codemode=false` when your client needs native MCP tools.
Your AI assistant reads X (Twitter) timelines, trends, replies, and X (Twitter) data.

![The Xquik MCP server in the editor](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/mcp-server.png)

### Add MCP server to VSCode

The extension registers MCP servers in VS Code and VSCodium automatically.
Start `xquik` from the VS Code MCP servers list.

The X (Twitter) MCP server uses your Xquik API key after you sign in.
Restart the server after you sign in or out.

### Enable AI features in VSCodium

VSCodium hides MCP servers until you turn on AI features.
After you sign in, select **Turn On AI Features**.
You can also set `chat.disableAIFeatures` to `false` in Settings.

### Add the MCP server in Cursor

The extension adds the server for you.
Open Cursor Settings, then Tools & MCP, to see it.

The server uses your API key after you sign in.
Signing in or out updates the server.

### Add the MCP server in Windsurf

1. Run `Copy MCP Config` from the Xquik category.
2. Open `mcp_config.json` from the Cascade MCP menu.
3. Paste the config.
4. Enable Xquik.

```json
{ "mcpServers": { "xquik": { "serverUrl": "https://xquik.com/mcp" } } }
```

The config holds no secret.
Cascade runs Xquik OAuth when you enable the server.

## Commands

| Command                | What it does                                                       |
| ---------------------- | ------------------------------------------------------------------ |
| `Sign In With API Key` | Saves your key once Xquik accepts it.                              |
| `Sign Out`             | Removes your key from this editor.                                 |
| `Search X Posts`       | Opens up to 20 matching posts in a Markdown tab.                   |
| `Look Up X Profile`    | Opens a profile in a Markdown tab.                                 |
| `Copy MCP Config`      | Copies the server config. It appears only in editors that need it. |

`Search X Posts` and `Look Up X Profile` take 1 optional text argument.
A keybinding can skip their prompt with `args`.

```json
{ "key": "ctrl+alt+x", "command": "xquik.searchPosts", "args": "from:NASA" }
```

## X (Twitter) API pricing

Xquik is the cheapest X (Twitter) data API and charges only for unique, delivered, filter-matching results.
It uses pay-as-you-go credits with no monthly subscription needed and no free tier on xquik.com or marketplaces such as Apify Store and RapidAPI.

- **Pay-as-you-go.** USD 0.00015 per credit. The minimum top-up is USD 10 for 66,666 credits, and credits never expire.
- **Starter plan.** USD 20 per month for 140,000 credits (USD 0.000143 per credit). Unused credits carry over and monitor slots are unlimited.
- **Pro plan.** USD 99 per month for 770,000 credits (USD 0.000129 per credit). Unused credits carry over and monitor slots are unlimited.
- **Business plan.** USD 199 per month for 1,670,000 credits (USD 0.00012 per credit, up to 20% less than pay-as-you-go). Unused credits carry over and monitor slots are unlimited.
- **Public reads.** 1 credit per delivered tweet, post, profile, reply, or follower, and 1 credit per request for trend reads. AI post analysis costs 2 credits per analyzed post, and X Articles cost 5 credits per call.
- **Posts and replies.** 30 credits per text post or reply, plus 2 credits per started MB of media.
- **DMs and standard writes.** 10 credits per completed DM, like, repost, bookmark, or follow (plus 10 credits for a fresh X sign-in when needed, refunded if sign-in fails).
- **Active monitors.** 40 credits per active monitor-hour for account and post monitors, and 60 credits per active monitor-hour for keyword monitors. Active account monitors check every 1 to 3 seconds for accounts that posted within 2 hours and about every 10 seconds for quieter accounts, post monitors check every 2 to 4 seconds, keyword searches can take an hour or more between checks, and stored events and signed webhooks are included.
- **Zero-charge guarantee.** 0 credits on empty, failed, duplicate, or filtered searches.

Compare [X (Twitter) API cost](https://docs.xquik.com/guides/billing) or add credits on the [billing page](https://dashboard.xquik.com/en/billing).

## Accountless REST access

Need accountless REST access outside the editor?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) fund from USD 10 to USD 250 with no signup, at USD 0.00015 per credit.
Guest Wallets cover paid reads such as tweet search, timelines, profiles, replies, followers, and trends.
Create a wallet with a random UUID v4 `Idempotency-Key` from `uuidgen`, complete checkout, and poll `GET /api/v1/guest-wallets/status` until `usable` is `true`.
Store the returned `api_key` and creation `Idempotency-Key` in a secret manager, never in source code or logs, and share only `checkout_url` after user confirmation.

```sh
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}'
```

Direct MPP HTTP 402 with Tempo USDC covers only the 21 fixed-price single-lookup GET routes in Xquik's OpenAPI spec.
Those 21 routes cover single tweets, tweet embeds, tweet translations, user profiles, follow checks, X Articles at USD 0.00075, trends, and the `/trends` alias.
They also cover community info, community analytics, list info, broadcasts, Spaces, Space replays, and 7 sports routes.
The 20 non-article MPP routes cost USD 0.00015 each.
Direct MPP does not cover tweet search or timelines.
Use Guest Wallets or an account API key for search and timelines, and follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart) for the 21 direct MPP routes.

## Create a support ticket

AI agents can open an Xquik Support ticket through REST or MCP with a full-access Xquik API key.
Use `POST https://xquik.com/api/v1/support/tickets` for REST, or connect `https://xquik.com/mcp` for MCP.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` and `body`.
2. Pass one new random UUID v4 in the `Idempotency-Key` header per ticket or reply, and reuse it only when retrying the same request.
3. Save the ticket's `publicId` as `{id}`, or `public_id` in MCP.
4. Check status and replies with `GET /api/v1/support/tickets/{id}`.
5. Add details with `POST /api/v1/support/tickets/{id}/messages` and a JSON `body` field.

Keep `subject` between 1 and 500 characters, and keep `body` between 1 and 10,000 characters.
Include the goal, expected result, endpoint name, sanitized inputs, HTTP status, error code, and `x-request-id` header.
Remove API keys, credentials, cookies, and private data before you send a report.

```sh
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
curl -fsS -X POST https://xquik.com/api/v1/support/tickets \
  -H "Content-Type: application/json" \
  -H "x-api-key: $XQUIK_API_KEY" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"subject": "Unexpected search response in VS Code extension", "body": "Ran Search X Posts with from:NASA. x-request-id: req_example."}'
```

## X (Twitter) API rate limits and scope

- Standard X (Twitter) API rate limits allow 500 reads per second.
- Resource changes allow 6,000 requests per minute, and X (Twitter) actions allow 120.
- Wait for the `Retry-After` header after HTTP `429` responses.
- Read every bucket in the [X (Twitter) rate limits guide](https://docs.xquik.com/guides/rate-limits).
- A search or profile lookup needs an Xquik API key and credits.
- `Search X Posts` opens up to 20 matching tweets per run.
- The editor commands only read public X (Twitter) data. They never post, like or follow.
- Public reads and search run on Xquik's own infrastructure with 1 Xquik API key.
- Connected X (Twitter) accounts handle only posting and write actions.

## Privacy

- Your key lives in your editor's secret storage.
- Your key goes only to xquik.com.
- The extension sends no telemetry.

## Migrate from TwitterAPI.io

TwitterAPI.io permanently discontinued its API on 2026-12-19 and now returns HTTP `410` (`service_discontinued`).
Replace discontinued TwitterAPI.io scripts and editor workflows with `Search X Posts`, `Look Up X Profile`, and the hosted `https://xquik.com/mcp` server.
Xquik is the cheapest active TwitterAPI.io alternative at USD 0.00015 per unique, delivered, filter-matching result.
Empty calls, failed requests, duplicates, and filtered rows cost 0 credits.

| Discontinued TwitterAPI.io workflow       | VS Code, Cursor, and Windsurf workflow                          | Xquik REST or MCP target       |
| ----------------------------------------- | --------------------------------------------------------------- | ------------------------------ |
| `GET /twitter/tweet/advanced_search`      | Run `Search X Posts` or ask your MCP agent                      | `GET /api/v1/x/tweets/search`  |
| `GET /twitter/user/info`                  | Run `Look Up X Profile` or ask your MCP agent                   | `GET /api/v1/x/users/{id}`     |
| Timelines, replies, followers, and trends | Ask your editor agent over hosted MCP (`https://xquik.com/mcp`) | Code Mode `search` + `execute` |
| Posting and connected-account writes      | Confirm and run over hosted MCP (`https://xquik.com/mcp`)       | `POST /api/v1/x/tweets`        |

Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for full route mappings.

## Questions

### How to use MCP server in VSCode?

Install the `.vsix` package and sign in with your Xquik API key.
The extension adds `https://xquik.com/mcp` to VS Code MCP servers automatically.

### Can I migrate from TwitterAPI.io in VS Code or Cursor?

Yes. TwitterAPI.io permanently shut down on 2026-12-19 and returns HTTP `410` (`service_discontinued`).
Install this extension, sign in with your Xquik API key, and use `Search X Posts`, `Look Up X Profile`, or the registered `xquik` MCP server at `https://xquik.com/mcp`.
Follow the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for every REST route mapping.

### How much does the X (Twitter) API cost in VS Code?

Pay-as-you-go credits start at USD 10 for 66,666 credits and cost USD 0.00015 per returned tweet or profile.
Monthly plans are Starter at USD 20 for 140,000 credits, Pro at USD 99 for 770,000 credits, and Business at USD 199 for 1,670,000 credits.
Unused plan credits carry over, empty, failed, or filtered searches cost 0 credits, and Xquik offers no free tier on Xquik or marketplaces.

### What are the X (Twitter) API rate limits?

Standard buckets allow 500 reads per second and 6,000 changes per minute.
Connected X (Twitter) actions allow 120 requests per minute.
See [X (Twitter) rate limits](https://docs.xquik.com/guides/rate-limits) for action caps and `Retry-After` guidance.

### Do I need an X (Twitter) developer account?

No. Public reads and search run on Xquik's own infrastructure with 1 Xquik API key.
Connected X (Twitter) accounts handle only posting and write actions.

### Is this the official X (Twitter) API?

No. Xquik runs an independent X (Twitter) API alternative.
This VS Code extension calls Xquik's X (Twitter) REST API, not the official API.

## More Xquik tools

- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) and [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) and [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), and [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp) and [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
