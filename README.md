# MCP X (Twitter) Extension for VSCode, Cursor & Windsurf by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This MCP VSCode extension connects your editor to Xquik's X (Twitter) MCP server.

Use this MCP X (Twitter) VSCode extension for X (Twitter) search and tweet lookup.
Search tweets, run X (Twitter) user lookup & add the hosted X (Twitter) MCP server.
Connect VS Code, GitHub Copilot, Cursor & Windsurf to an X (Twitter) REST API.

Xquik is the world's fastest and cheapest X (Twitter) data API with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.15 per 1,000. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.173 per 1,000. [Compare each run](https://xquik.com/en/benchmarks). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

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

VSCodium, Cursor & Windsurf use their own command in place of `code`.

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
- 1,600+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1693 -->

Checked on 2026-12-21. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Open an X (Twitter) profile viewer in VS Code

Run `Look Up X Profile` with a username or profile link.
The extension runs an X (Twitter) user lookup through the X (Twitter) search API.
The X (Twitter) profile opens in a Markdown tab with bio & follower counts.

![An X (Twitter) profile in a Markdown tab](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/look-up-profile.png)

## Use the X (Twitter) MCP server

The hosted X (Twitter) MCP server URL is `https://xquik.com/mcp`.
It works with VS Code MCP servers, GitHub Copilot, Cursor & Windsurf.
Code Mode loads 4 tools, `docs`, `search`, `execute` & `whoami`, in about 2,000 tokens.
Connect `https://xquik.com/mcp?codemode=false` when your client needs native MCP tools.
Your AI assistant reads X (Twitter) timelines, trends, replies & X (Twitter) data.

![The Xquik MCP server in the editor](https://raw.githubusercontent.com/Xquik-dev/xquik-vscode/main/media/screenshots/mcp-server.png)

### Add MCP server to VSCode

The extension registers MCP servers in VS Code & VSCodium automatically.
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

`Search X Posts` & `Look Up X Profile` take 1 optional text argument.
A keybinding can skip their prompt with `args`.

```json
{ "key": "ctrl+alt+x", "command": "xquik.searchPosts", "args": "from:NASA" }
```

## X (Twitter) API pricing

Pay-as-you-go X (Twitter) API pricing costs $0.00015 per returned tweet or profile.
Top-ups start at $10, never expire, and Xquik has no free plan.
Compare [X (Twitter) API cost](https://docs.xquik.com/guides/billing) on monthly plans starting at $20.
Monthly plans cost up to 20% less, and unused credits carry over.
Empty filtered searches cost nothing.
Top up or pick a plan on the [billing page](https://dashboard.xquik.com/en/billing).

## Accountless REST access

Need accountless REST access outside the editor?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at $10 with no signup, at $0.00015 per result.
For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).

## X (Twitter) API rate limits & scope

- Standard X (Twitter) API rate limits allow 500 reads per second.
- Resource changes allow 6,000 requests per minute, and X (Twitter) actions allow 120.
- Wait for the `Retry-After` header after HTTP `429` responses.
- Read every bucket in the [X (Twitter) rate limits guide](https://docs.xquik.com/guides/rate-limits).
- A search or profile lookup needs an Xquik API key and credits.
- `Search X Posts` opens up to 20 matching tweets per run.
- The editor commands only read public X (Twitter) data. They never post, like or follow.
- Connected X (Twitter) accounts serve only MCP writes & private endpoints, never public reads.

## Privacy

- Your key lives in your editor's secret storage.
- Your key goes only to xquik.com.
- The extension sends no telemetry.

## Questions

### How to use MCP server in VSCode?

Install the `.vsix` package and sign in with your Xquik API key.
The extension adds `https://xquik.com/mcp` to VS Code MCP servers automatically.

### How much does the X (Twitter) API cost in VS Code?

Pay-as-you-go credits start at $10 and cost $0.00015 per returned tweet.
Profile lookups also cost $0.00015 each.
Monthly plans start at $20, unused credits carry over & empty searches cost nothing.

### What are the X (Twitter) API rate limits?

Standard buckets allow 500 reads per second and 6,000 changes per minute.
Connected X (Twitter) actions allow 120 requests per minute.
See [X (Twitter) rate limits](https://docs.xquik.com/guides/rate-limits) for action caps and `Retry-After` guidance.

### Do I need an X (Twitter) developer account?

No. Public reads run on Xquik's infrastructure with only an Xquik API key.
Connected X (Twitter) accounts serve only writes & private endpoints, never public reads.

### Is this the official X (Twitter) API?

No. Xquik runs an independent X (Twitter) API alternative.
This VS Code extension calls Xquik's X (Twitter) REST API, not the official API.

## More Xquik tools

- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) & [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) & [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase) & [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp) & [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
