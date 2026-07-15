# nori-integrations

A toolshed of agent-friendly CLI integrations that connect coding agents to third-party services (Google Admin, AWS SES, and more).

Each package in this monorepo is a setup/verification layer around an existing agent-friendly CLI. All of them output JSON to stdout, send human messages to stderr, authenticate via environment variables, and avoid interactive prompts — so agents can call them reliably.

## Integrations

| CLI           | Description                                                          |
|---------------|----------------------------------------------------------------------|
| `gam`         | Google Workspace administration through GAM (opt-in via `GAMCFGDIR`) |
| `sprite`      | Inter-sprite communication on Fly.io                                 |
| `nori-newsletter` | Newsletter management via AWS SES — contacts, sends, CSV import  |

Each subdirectory has a `CAPABILITIES.md` listing what the tool can do and a `docs.md` with architecture and setup details.

## Setup

```bash
./setup.sh
export PATH="$PWD/bin:$PATH"
```

`setup.sh` verifies each integration's prerequisites before installation. GAM is opt-in: when `GAMCFGDIR` is unset or empty, setup records `nori-gam` as skipped, omits it from `~/AGENTS.md`, and still succeeds. Once `GAMCFGDIR` is configured, GAM setup is strict; missing credential files fail that integration. Other integration failures are tolerated long enough for the remaining packages to run, but any failure makes the overall setup command exit unsuccessfully. `~/AGENTS.md` reflects only integrations that completed successfully.

## Usage modes

**Standalone** — run `setup.sh` on your machine and call the CLIs directly. `~/AGENTS.md` is the discovery file that agents (Claude Code, etc.) read to learn what's available.

**Toolshed** — a broker clones this repo onto a sprite, runs `setup.sh`, adds `bin/` to `$PATH`, and symlinks `skills/` into `~/.claude/skills/toolshed/`. The `nori-integrations-toolshed` skill in that directory describes each CLI in detail.

## License

Apache 2.0 — see [LICENSE](LICENSE) and [LICENSE-ADDENDUM.txt](LICENSE-ADDENDUM.txt) (Ship of Theseus addendum covering AI-assisted derivatives).
