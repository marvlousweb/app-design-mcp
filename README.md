# Marvlous: real app screens for your AI assistant

A free MCP server. Your AI assistant can look at **real app and website screens** (onboarding, paywalls, home, settings, login) before it designs yours.

- **More than 4,000 screens** from 59 iPhone apps, plus websites such as Stripe, each with a note
- **Your assistant sees the images**, not only text
- **Free** with a Marvlous account: 300 searches a day
- **Read-only**

Guide: [marvlous.com/mcp](https://www.marvlous.com/mcp)

## 1. Get your free key

Make an account and press "Get my key" on [marvlous.com/mcp](https://www.marvlous.com/mcp).

## 2. Connect

**Claude Code**

```bash
claude mcp add --transport http marvlous https://api.marvlous.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

Or install the plugin, which also adds a skill that teaches Claude to look at real screens first. Set your key as `MARVLOUS_KEY` in your terminal, then run this in Claude Code:

```
/plugin marketplace add marvlousweb/app-design-mcp
/plugin install marvlous@marvlous
```

**Claude app:** Settings → Connectors → Add custom connector → `https://api.marvlous.com/mcp/YOUR_KEY` (this address contains your key, so do not share it)

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "marvlous": { "url": "https://api.marvlous.com/mcp", "headers": { "Authorization": "Bearer YOUR_KEY" } } } }
```

**VS Code** (command "MCP: Open User Configuration")

```json
{ "servers": { "marvlous": { "type": "http", "url": "https://api.marvlous.com/mcp", "headers": { "Authorization": "Bearer YOUR_KEY" } } } }
```

## 3. Ask

- Show me how top apps remind people before a free trial ends.
- Compare the paywalls of health and fitness apps, then design mine.
- How does Duolingo onboard a new user, step by step?

## Tools

| Tool | What it does |
|---|---|
| `search_screens` | Finds screens by 1 to 3 words, with up to 4 images |
| `get_app` | All flows of one app in order, and answered questions such as price and how to cancel |
| `screen_examples` | Compares one screen type (paywall, onboarding, home, settings, profile, search, login) across apps |
| `list_apps` | Every app in the library |
| `top_charts` | The App Store top 50 of 50 countries, updated every hour |

## Good to know

Use the screens to learn how good apps solve a problem, then make your own design. The screens belong to the companies that made the apps. Marvlous is not connected to them.

Do not put your key in a public repository. The server receives the search words that your assistant sends. [Privacy](https://www.marvlous.com/privacy) · hello@marvlous.com

The files in this repository have the MIT license.
