# Chesly skills

Agent skills for [Chesly](https://agents.chesly.app). With them, your agent reads, searches, watches and answers messages from accounts you connected in the Chesly app. That includes WhatsApp, iMessage, Instagram, Messenger, Telegram, Signal, LINE, WeChat, Discord, Slack, LinkedIn, X, Reddit, TikTok, Snapchat, Google Messages, Google Chat, Grok Bot, OpenAI Dots, Muse and email. Where the network supports it, the agent can edit a message you sent from Chesly or delete one you sent from Chesly or the network's own app.

| Skill | What your agent learns |
|---|---|
| [`chesly`](skills/chesly/SKILL.md) | The `chesly` CLI: catch up, read, search, reply and watch |
| [`chesly-api`](skills/chesly-api/SKILL.md) | The Chesly API for code and agent setups: REST, live events, signed webhooks and the MCP server |

## Install

Connect at least one account in the Chesly app. The free plan covers 100 requests and 10 replies a month. Read gives your agent unlimited read-only access; choose Starter, Personal or Pro if you want it to reply more. Compare plans on the [pricing page](https://agents.chesly.app/pricing) and start your 7-day trial in [API billing](https://web.chesly.app/api/billing).

### Any agent

```bash
npx skills add chesly-app/skills
```

The skills CLI asks which of your agents get them. `-g` installs them for every project, `-a claude-code` picks the agent, and `-y` skips its questions. It needs Node 22.20 or later.

The `chesly` skill then has your agent install the CLI and sign you in: it shows you a link, and you approve the code on it. In a terminal of your own, that is:

```bash
npm install -g chesly
chesly login
```

### Claude Code plugin

In Claude Code:

```text
/plugin marketplace add chesly-app/skills
/plugin install chesly@chesly
```

The plugin brings both skills and the hosted Chesly MCP server. Claude Code asks for your API key once and keeps it in your system's credential store: run `chesly key --reveal` to print the key the CLI uses, or make one at [web.chesly.app/api/keys](https://web.chesly.app/api/keys). `/mcp` then lists the Chesly server.

## Development

- `npm test` checks every skill: its name and description, its links, and every `chesly` command and option, endpoint, MCP tool, event type, field and error code it names. It checks them against a copy of the CLI's and the API's facts kept by hand in `tests/check.mjs`, so when the CLI or the API changes, change that copy first. It also checks the plugin's manifests.
- `npm run validate` runs `claude plugin validate . --strict`, Claude Code's own check of the plugin and the marketplace.
- `claude --plugin-dir .` starts Claude Code with the plugin loaded from this folder, without installing it.

---

Chesly is an independent product of Chesly, Inc. It is not affiliated with, endorsed by, or sponsored by any messaging service it works with. Product names are trademarks of their respective owners and are used only to describe compatibility. iMessage is a trademark of Apple Inc., registered in the U.S. and other countries and regions.

## License

MIT. See [LICENSE](LICENSE).
