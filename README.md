<div align="center">

<a href="https://github.com/oviron/zerro-mcp"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-zerro-mcp.jpg" alt="zerro-mcp: MCP server for Zerro envelope budgets on top of ZenMoney" width="100%"></a>

**English** · [Русский](README.ru.md)

<p>
  <a href="https://github.com/oviron/zerro-mcp/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/zerro-mcp?style=flat-square&color=4ADE80&logo=github" alt="Latest release"></a>
  <a href="https://github.com/oviron/zerro-mcp/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/zerro-mcp/ci.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=CI" alt="CI status"></a>
  <img src="https://img.shields.io/badge/Node.js-20%2B-162B3D?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 20 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/oviron/zerro-mcp?style=flat-square&color=2B6CB0" alt="GPL-2.0 license"></a>
</p>

</div>

# zerro-mcp

An [MCP](https://modelcontextprotocol.io) server for the envelope budget of
[Zerro](https://zerro.app), the open-source web client for
[ZenMoney](https://zenmoney.app). An AI agent can read the budget the way Zerro shows it
(envelopes, "To be assigned", overspend, goals) and, if you allow it, change it, without a
browser. It is for people who already keep a budget in Zerro.

The numbers match Zerro because the server runs Zerro's own calculation core instead of
reimplementing it.

**Status:** beta. Needs Node.js 20 or newer; CI runs on Linux with Node.js 20, 22 and 24.

## Example

> **You:** Did I overspend on food in November? If so, cover it.

The agent calls `get_envelopes`:

```text
Categories
  Food [tag#food] leftover 0 RUB · assigned 1,000 RUB · activity -1,200 RUB · available -200 RUB
  Home [tag#home] leftover 0 RUB · assigned 500 RUB · activity 0 RUB · available 500 RUB
```

then `cover_overspend`, which first only shows what would change:

```text
Budget changes (own assignment per envelope):
- 2026-11 Food [tag#food]: 1,000 RUB → 1,200 RUB
Envelopes in 2026-11 (with children):
- Food: assigned 1,000 RUB → 1,200 RUB, available -200 RUB → 0 RUB
To be assigned in 2026-11: 48,500 RUB → 48,300 RUB

To write, call again with the same arguments and confirm="7dd1f7dac5957734".
```

The second call with that token writes the change and answers
`Written and confirmed on the server.` This is the server's own output on the made-up budget
from its tests, shortened.

## What it reads and what it changes

| | By default | With `ZERRO_MCP_WRITE=1` |
|---|---|---|
| Transactions, categories | reads | reads |
| Accounts | reads | reads; **may create** Zerro's own data account |
| Envelopes, goals, month totals | reads | reads |
| Envelope assignments ("Assigned") | reads | **changes** |
| Goals, envelope settings, transactions | never changes | never changes |

- Writing is on when `ZERRO_MCP_WRITE` is `1`, `true` or `yes`. Unset or with any other value,
  the write tools do not exist for the client.
- Zerro stores its budget in a service account inside ZenMoney (see
  [How it works](#how-it-works)). If yours does not have one yet, the first write creates it, as
  Zerro does. The server never changes your other accounts.
- The ZenMoney token itself is not limited to the budget: it is the one Zerro uses, and it
  opens the whole ZenMoney account. Treat it like a password.
- Reading keeps ZenMoney data in memory only. Each write also saves a journal to disk with the
  replaced and the sent rows, including budget amounts, in `ZERRO_MCP_STATE_DIR/journal`.
- The server talks only to the ZenMoney API; what the tools return goes to your MCP client and
  its model.

## Install

1. Sign in at [zerro.app](https://zerro.app) and copy your token from
   <https://zerro.app/token>.
2. Add the server to your client. The client keeps the token as plain text in its config, so do
   not put it into a project file that may be committed.

**Claude Code** (bash or zsh; paste the token after the first command, it is not shown and does
not get into the shell history)

```bash
read -rs ZENMONEY_TOKEN
```

```bash
claude mcp add --scope user --env ZENMONEY_TOKEN="$ZENMONEY_TOKEN" --transport stdio zerro -- \
  npx -y --allow-remote=root --package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz zerro-mcp
```

**Claude Desktop** (Settings → Developer → Edit Config, `claude_desktop_config.json`) and
**Cursor** (`~/.cursor/mcp.json`); replace `your-token` with the token

```json
{
  "mcpServers": {
    "zerro": {
      "command": "npx",
      "args": [
        "-y",
        "--allow-remote=root",
        "--package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz",
        "zerro-mcp"
      ],
      "env": { "ZENMONEY_TOKEN": "your-token" }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`); replace `your-token` with the token

```toml
[mcp_servers.zerro]
command = "npx"
args = [
  "-y",
  "--allow-remote=root",
  "--package=https://github.com/oviron/zerro-mcp/releases/download/v0.1.2/zerro-mcp-0.1.2.tgz",
  "zerro-mcp",
]
env = { ZENMONEY_TOKEN = "your-token" }
```

3. Restart the client and ask: "Show my Zerro budget for this month".

The package is not on the npm registry: `npx` takes it from the GitHub release. npm 12
refuses packages from a URL unless the command allows it, hence `--allow-remote=root`. The
package is one file with no dependencies to download.

To allow changes, add `ZERRO_MCP_WRITE` with the value `1` next to the token, on one
machine only, and read [How writing works](#how-writing-works) first.

<details>
<summary>Run from a clone</summary>

```bash
git clone https://github.com/oviron/zerro-mcp
cd zerro-mcp
npm ci
npm run build
```

Then use `node` as the command and `/path/to/zerro-mcp/build/index.js` as its only argument.

</details>

## Tools

Reading:

| Tool | What it gives |
|---|---|
| `get_envelopes` | Envelopes of a month in Zerro's groups: leftover, assigned, activity and available, own and with children, plus the goal |
| `get_month_summary` | Month totals: money in the budget, "To be assigned" and its state, overspend, assigned in future months |
| `get_envelope_activity` | Transactions behind an envelope's activity, routed as Zerro routes them |
| `get_goals` | Goals in effect for a month, what each envelope still needs, progress |
| `sync_data` | Pull from ZenMoney now |

Writing, only when `ZERRO_MCP_WRITE` turns it on:

| Tool | What it does |
|---|---|
| `set_envelope_budget` | Set an envelope's total "Assigned" for a month, as typing it in Zerro |
| `move_envelope_funds` | Move an amount between envelopes or to and from "To be assigned" |
| `cover_overspend` | Cover the overspend of one envelope or of all of them |

Envelopes are named by id (`tag#...`, `payee#...`, `merchant#...`, `account#...`) or by exact
name; an ambiguous name returns the candidates. Months are `YYYY-MM` within the range Zerro
has.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `ZENMONEY_TOKEN` | none, required | ZenMoney API token |
| `ZERRO_MCP_WRITE` | off | `1`, `true` or `yes` adds the write tools |
| `ZERRO_DISPLAY_CURRENCY` | your ZenMoney currency | Currency for month totals (Zerro keeps its own choice in the browser) |
| `ZERRO_SYNC_TTL` | `30` | Tools pull first when data is older than this many seconds |
| `ZENMONEY_API_URL` | `https://api.zenmoney.ru` | or `https://api.zenmoney.app` |
| `ZENMONEY_TIMEOUT` | `60` | Seconds to wait for ZenMoney |
| `ZERRO_MCP_STATE_DIR` | `~/.local/state/zerro-mcp` | Write lock and journals |

## How it works

Zerro keeps its budget inside ZenMoney: assignments, goals and envelope settings are JSON
documents in reminders of a hidden account named `🤖 [Zerro Data]`. Everything else
(leftovers, available, "To be assigned") is computed from transactions. The server pulls the
same data and runs Zerro's calculation core, vendored unchanged from the Zerro repository;
[NOTICE.md](NOTICE.md) names the exact commit.

### How writing works

ZenMoney has no compare-and-swap: a document is replaced by whichever copy arrives with the
newer timestamp, and Zerro writes a month's budget as one document. So each write tool works
in two calls:

1. Without `confirm` it pulls, compiles the change with Zerro's own action (the same code the
   buttons in Zerro run), applies it in memory and returns the result: what changes, the
   envelopes after, "To be assigned" after, and a token.
2. With `confirm: <token>` it pulls again and recomputes. If anything moved (new
   transactions, rates, someone else's edit), the token no longer matches and you get a new
   preview instead of a write. Otherwise it sends the change, pulls, and checks that every
   row sent is on the server as sent and that every month's assignments are exactly as
   previewed.

The `status` in the answer says how it ended:

| `status` | Meaning |
|---|---|
| `confirmed` | Written, and the server shows exactly the preview |
| `written_figures_changed` | Written as planned, but other data moved the figures meanwhile; the answer shows the current ones |
| `unconfirmed` | The server does not show the planned state; see the journal |
| `unverified` | The state could not be checked; see the journal |

Each write leaves a private journal in `ZERRO_MCP_STATE_DIR/journal` with the rows as they
were before, what was sent and how it ended. A journal still named `*.open.json` is a write
whose outcome was not confirmed. A lost answer is never retried automatically: the server
pulls and reports what it sees.

## Limits

- While a write runs, nobody should edit the budget in Zerro, and an open Zerro tab must not
  hold unsent changes. The server cannot see edits that a tab has not sent yet.
- Enable writing on one machine only, and give every process there the same
  `ZERRO_MCP_STATE_DIR` (the default is fine; otherwise use an absolute path). The write lock is a
  file in that folder: while one process writes, a write from another fails with an error.
  Nothing coordinates two machines or two different folders.
- This is not ZenMoney's native category budget, the one ZenMoney's own apps show. The
  exception is an account where Zerro is set to use ZenMoney budgets: there the write tools
  change those, as Zerro does.
- For ZenMoney data itself (accounts, transactions, categories) use a ZenMoney MCP server.
- There is no undo tool. The journal keeps the previous rows.

## Update and uninstall

**Update:** the version is part of the URL, so nothing updates by itself. Take the new version
from [Releases](https://github.com/oviron/zerro-mcp/releases), replace it in both places in
the URL and restart the client. [CHANGELOG.md](CHANGELOG.md) lists what changed.

**Uninstall:** `claude mcp remove zerro`, `codex mcp remove zerro`, or delete the `zerro`
entry from the client's JSON. If you used writing, `~/.local/state/zerro-mcp` stays with the
journals, which contain budget data; delete it when you no longer need them. Your budget
stays in ZenMoney.

**Token:** removing the server does not revoke the token, and the server has no command for
it. ZenMoney's [API description](https://github.com/zenmoney/ZenPlugins/wiki/ZenMoney-API)
does not name a way to revoke one either, so delete it from every config where you put it.

## Troubleshooting

| Message | What to do |
|---|---|
| `EALLOWREMOTE`, `Fetching packages of type "remote" have been disabled` | npm 12 without `--allow-remote=root` in the arguments; add it as shown above |
| `ZENMONEY_TOKEN is required` | The client did not pass the token; check the `env` part of its config |
| `ZenMoney API refused the request (HTTP 401)` | ZenMoney did not accept the token; copy a current one from <https://zerro.app/token> |
| `"..." matches several envelopes; pass the id` | Use one of the ids from the list in the message |
| `Another zerro-mcp process (pid ...) is writing` | Wait a moment and try again |
| `A previous write (pid ...) ended without releasing the lock` | A process died mid-write. Check the budget and any `*.open.json` journal, then delete the lock file named in the message |
| `Refusing to write: Zerro's stored data looks damaged` | The same month is stored twice or a document is malformed; fix it in Zerro first |

## Development

```bash
npm ci
npm run typecheck
npm test        # fixtures and a fake ZenMoney server; no network
npm run build   # one self-contained build/index.js
```

The core lives in `vendor/zerro-core`, unchanged from upstream; `src/core.ts` is the only
module that imports it. To update it, copy `src/zerro-core` from a newer Zerro commit
(without tests), update `NOTICE.md`, run the checks, and compare a few envelopes and the month
summary with zerro.app on the same data.

[Contributing](https://github.com/oviron/.github/blob/main/CONTRIBUTING.md) ·
[Security](https://github.com/oviron/.github/blob/main/SECURITY.md)

## Related projects

- [slack-personal-mcp](https://github.com/oviron/slack-personal-mcp): Slack with your own user token
- [yandex-station-mcp](https://github.com/oviron/yandex-station-mcp): speech and commands for Yandex Stations
- [xiaomi-cloud-mcp](https://github.com/oviron/xiaomi-cloud-mcp): Xiaomi Mi Home devices through the cloud
- [tuya-sharing-mcp](https://github.com/oviron/tuya-sharing-mcp): Tuya devices from Smart Life and Tuya Smart

## License and credits

GPL-2.0-only, the license of [Zerro](https://github.com/ardov/zerro) by Alexey Ardov, whose
core this server includes. Details are in [NOTICE.md](NOTICE.md). This is an independent
project, not made by Zerro or ZenMoney.
