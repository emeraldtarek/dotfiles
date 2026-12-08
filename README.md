# dotfiles

Personal dev environment managed with [GNU Stow](https://www.gnu.org/software/stow/). One command to bootstrap a fresh Mac or Linux machine.

## Quick Start

```bash
git clone <repo-url> ~/Documents/dotfiles
cd ~/Documents/dotfiles && ./install.sh
```

`install.sh` installs packages (Homebrew/apt), symlinks the packages into `$HOME`,
sets up Oh My Zsh, tmux and Claude Code plugins, creates the untracked
`~/.zshrc.local` and `~/.gitconfig-local`, and makes zsh the default shell. It's
safe to re-run any time.

## Common Commands

Run these from the repo, or from anywhere as `dotfiles <target>` (e.g. `dotfiles restow`),
an alias for `make -C ~/Documents/dotfiles`. Plain `dotfiles` lists the targets.

| Command | What it does |
|---------|--------------|
| `./install.sh` | Full bootstrap; safe to re-run |
| `make restow` | Re-link all packages after adding or removing files, then run `make mcp` |
| `make stow` / `make unstow` | Link / unlink all packages |
| `make env` | Add env vars from `env.example` that `~/.zshrc.local` is missing |
| `make mcp` | Merge `claude/mcp-servers.json` into `~/.claude.json` and apply `CLAUDE_TOOLING_PREFER` |
| `make skills` | Refresh vendored Claude skills from upstream (`SKILL=name` for one) |
| `./install-claude.sh .claude-ad` | Set up an extra Claude profile in `~/.claude-ad` (see [Claude Code](#claude-code)) |

## Structure

| Directory | Stowed? | Description |
|-----------|---------|-------------|
| `nvim/` | Yes | Neovim config → `~/.config/nvim` |
| `tmux/` | Yes | tmux config → `~/.tmux.conf` |
| `zsh/` | Yes | Zsh config → `~/.zshrc` |
| `git/` | Yes | Git config → `~/.gitconfig`, `~/.gitignore_global` |
| `claude/` | Yes | Claude Code config → `~/.claude/` (settings, skills, MCP servers) |
| `ssh/` | Yes | SSH drop-in → `~/.ssh/config.d/dev.conf` (remote dev VPS) |
| `caddy/` | No | Caddy reverse-proxy config (deployed to the VPS by `vps-tunnel.sh`) |
| `cloudflared/` | No | Cloudflare Tunnel ingress template (real config generated on the VPS) |
| `iterm2/` | No | iTerm2 color scheme (imported during install) |
| `scripts/` | No | OS-specific install + `vps-harden.sh` + `vps-tunnel.sh` |

## Machine-Specific Config

Untracked files, created on first install:

- **`~/.zshrc.local`**: env vars, API keys, local PATHs. After `make env`, fill in the values, then `source ~/.zshrc.local`.
- **`~/.gitconfig-local`**: `includeIf` blocks for work repos.

## Claude Code

The `claude/` package links settings, hooks and skills into `~/.claude`. MCP servers
live in `claude/mcp-servers.json` and read their keys from `~/.zshrc.local`.

**Profiles.** Extra config dirs get the same settings, skills and MCP servers:

```bash
./install-claude.sh .claude-ad                           # set up ~/.claude-ad
alias claude-ad="CLAUDE_CONFIG_DIR=~/.claude-ad claude"  # add to ~/.zshrc.local
```

**dotfiles vs. the internal-tooling plugin.** Some skills and MCP servers also ship in
the AdAdvisor `internal-tooling` plugin. `CLAUDE_TOOLING_PREFER` in `~/.zshrc.local`
picks which copy is used:

- `dotfiles` (default): this repo's copies.
- `internal-tooling`: the plugin's copies. Its secrets are filled in from the matching
  env vars; a server that still needs other options keeps the dotfiles copy.

To switch, edit the value, `source ~/.zshrc.local`, then re-run `make restow` and
`./install-claude.sh <profile>` for each profile.

**Skills.** Every skill lives in `claude/.claude/skills/` and gets linked into each
profile's `skills/`. Skills copied from other repos are listed in
`claude/scripts/skills-sources.tsv` (repo, ref, path in repo, folder name), and
`make skills` copies them back from upstream. That overwrites local edits, so a skill
you've edited stays out of the manifest. Skills not in the manifest are never touched.

- Update all: `make skills`. Update one: `make skills SKILL=tdd`. Review with `git diff`.
- Add one: add a row, run `make skills SKILL=<name>`, then `make restow` (and
  `./install-claude.sh <profile>` for each profile) to link the new folder.
- [mattpocock/skills](https://github.com/mattpocock/skills): every engineering skill,
  plus `grilling` and `writing-for-agents`, which they call. Run
  `/setup-matt-pocock-skills` once per repo. His `code-review` takes over
  `/code-review`, and the built-in one is still at `/review`.

**Elephant-Goldfish Model.** [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
is installed as the `egm@egm` plugin (marketplace and enable flag in `settings.json`),
not vendored, because its skills read the reviewer agents and templates bundled with
the plugin. Commands are `/egm:egm-brainstorm`, `/egm:egm-draft`, `/egm:egm-review`,
`/egm:egm-resolve`, `/egm:egm-review-loop`, `/egm:egm-bootstrap` and `/egm:egm-drift-report`.

**brag.** [latent-spaces/brag](https://github.com/latent-spaces/brag) is installed as the
`brag@brag` plugin. It turns the current project into a short launch video. Run `/brag`
in a project and the output lands in `brag-output/`. On Opus 5.5 it uses `/brag-slim`;
`/brag --full` runs the Hyperframes version. It needs Node 22+ and `ffmpeg` (both
installed by `install.sh`).

**DuckDB.** Three plugins. Two come from the `duckdb-dialect` marketplace
([duckdb/duckdb-claude-plugin](https://github.com/duckdb/duckdb-claude-plugin)), and
one from `claude-plugins-official`:

- `duckdb-dialect` teaches Claude the DuckDB 2.0 dialect (lambda syntax, `//` by zero,
  removed Python methods) so it stops writing 1.x SQL. Its `duckdb-sql` and
  `duckdb-python` skills load on their own; `/duckdb-dialect:duckdb-upgrade` walks a 1.x
  code base to 2.0.
- `duckdb-results` is a mod that draws the CLI's agent-mode output as aligned tables under
  the tool call. `/duckdb` opens a pane with the last 20 results, and `/duckdb <sql>` runs
  a query without a Claude turn.
- `duckdb-skills` ([duckdb/duckdb-skills](https://github.com/duckdb/duckdb-skills)) does
  the work: `/duckdb-skills:read-file` profiles CSV, Parquet, JSON, Excel and more, locally
  or on S3/GCS/HTTPS. `query`, `attach-db`, `convert-file`, `s3-explore` and `spatial`
  query data. `duckdb-docs` searches the docs, `read-memories` searches past session logs,
  and `install-duckdb` adds extensions. Session state lives in a per-project `state.sql`
  (`duckdb -init state.sql` restores it).

The `duckdb` CLI itself comes from the Brewfile.

**Update the plugin** (per profile; drop `CLAUDE_CONFIG_DIR` for `~/.claude`):

```bash
CLAUDE_CONFIG_DIR=~/.claude-ad claude plugin marketplace update adadvisor-internal
CLAUDE_CONFIG_DIR=~/.claude-ad claude plugin update internal-tooling@adadvisor-internal
```

## Neovim Plugins

| Plugin | Purpose |
|--------|---------|
| **tokyonight.nvim** | Color scheme |
| **telescope.nvim** | Fuzzy finder (files, grep, buffers) |
| **nvim-treesitter** | Syntax highlighting and code analysis |
| **nvim-lspconfig** + **mason.nvim** | LSP support with auto-installed servers |
| **lsp-zero.nvim** | Simplified LSP configuration |
| **nvim-cmp** | Autocompletion (LSP, buffer, path, snippets) |
| **LuaSnip** + **friendly-snippets** | Snippet engine and library |
| **conform.nvim** | Formatting (prettier, stylua, ruff, djlint, xmlformat) |
| **nvim-lint** | Linting (eslint_d) |
| **nvim-ufo** | Code folding |
| **nvim-autopairs** | Auto-close brackets/quotes |
| **nvim-comment** | Toggle comments |
| **vim-tmux-navigator** | Seamless nav between vim splits and tmux panes |

### LSP Servers (via Mason)

ts_ls, html, cssls, tailwindcss, svelte, lua_ls, graphql, emmet_ls, prismals, pyright

## Remote Dev (VPS)

Develop on a cloud VPS over SSH — nvim, tmux and Claude Code run on the box; your
laptop is just a terminal + a window onto the VPS's `localhost`. Designed to work
from restrictive/travel networks (no Tailscale, no UDP) by riding SSH on 443.

> **Full step-by-step runbook (with verify gates + lockout rescue):
> [docs/VPS-SETUP.md](docs/VPS-SETUP.md).** The quick version:

**On the VPS** (fresh Ubuntu 24.04, amd64):

```bash
git clone <repo-url> ~/.dotfiles && cd ~/.dotfiles && ./install.sh   # installs et
sudo ./scripts/vps-harden.sh                                         # sshd on 443 + et server
```

**On your Mac:** fill in `~/.ssh/config.local` (`HostName` + `User` for `Host dev`),
then:

| Command | What it does |
|---------|--------------|
| `dev` | Connect to the VPS over Eternal Terminal (survives drops/roaming; falls back to `ssh`). Run `tmux` / `ts <proj>` inside it. |
| `dev-forward` | Auto-forwarder — watches the VPS and forwards every new listening dev port (3000–9999) to your Mac's localhost. The nvim equivalent of VS Code's port forwarding. Leave it running in a spare tab. |
| `fwd 3000` / `unfwd 3000` | Manually forward/drop a single port into the live connection (no reconnect). |

So `npm run dev` or `docker compose up` on the VPS shows up at `http://localhost:3000`
on your Mac, exactly like local. The shared `dev` SSH options (Port 443,
ControlMaster, keepalives) live in `ssh/.ssh/config.d/dev.conf`; only your VPS's
host/user go in the untracked `~/.ssh/config.local`.

### Public URLs (webhooks · mobile · demos)

Secondary to the SSH path — for the things localhost can't do: webhook callbacks
(Stripe/Twilio/Meta), testing on your phone, OAuth redirects, sharing. A
**Cloudflare named tunnel** (outbound-only — no inbound ports on the VPS) fronts
a **Caddy** reverse proxy that routes subdomains to local ports.

```
sender / phone / client ──https──► Cloudflare ──tunnel──► cloudflared ──► Caddy :8080 ──► localhost:3000
```

**Setup** (on the VPS, needs a domain on Cloudflare):

```bash
./scripts/vps-tunnel.sh your-zone.com     # installs caddy + cloudflared, creates tunnel, wires DNS
# then add one Cloudflare Access app for *.dev.your-zone.com (the script prints exact steps)
```

**Using it:**

| URL | Routes to | Notes |
|-----|-----------|-------|
| `https://p3000.dev.zone` | `localhost:3000` | **Any port, zero config** — just open `p<port>.dev.zone`. |
| `https://name.dev.zone` | a named port | Add pretty routes in `/etc/caddy/named.caddy` → `sudo systemctl reload caddy`. |
| `https://hooks.zone` | webhook target | **Not** behind Access so Stripe/Twilio/Meta reach it — verify signatures in-app. |
| `share 3000` (on VPS) | ephemeral `*.trycloudflare.com` | No domain/config; URL changes each run. One-off shares only. |

**Access** locks `*.dev.zone` to your email (Cloudflare Zero Trust, free), so dev
apps aren't open to the world. `hooks.zone` stays public by design. From inside
Syria these Cloudflare-fronted URLs may be flaky — but they're mostly hit by
*external* senders/devices, and your own previewing uses the SSH-localhost path.
