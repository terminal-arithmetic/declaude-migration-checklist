# DeClaude Checklist: Six Phases

Work top to bottom. Do not uninstall anything until Phase 2 is verified.

## Phase 1: Inventory Claude and Anthropic touchpoints

- [ ] List every Claude product in use: Claude.ai (Free, Pro, Max, Team, Enterprise), Claude Desktop, Claude Code, the API, and browser extensions.
- [ ] List seats, plans, renewal dates, and monthly cost per seat.
- [ ] Find API keys: environment variables, `.env` files, CI secrets, IDE plugins, and third-party apps that call the Anthropic API.
- [ ] List integrations and automations that depend on Claude: agents, MCP servers, editor extensions, CI jobs, and internal tools.
- [ ] List stored work: Projects, uploaded files, chat history exports, custom instructions, and Claude Code sessions.
- [ ] Note which workflows are business-critical and who owns each one.
- [ ] Record the baseline: current monthly spend, and 5 to 10 real tasks you will use later to compare replacements.

## Phase 2: Back up and verify Claude Code sessions before the 30-day wipe

Claude Code deletes local session transcripts after 30 days by default (`cleanupPeriodDays` in `~/.claude/settings.json`). Back up before uninstalling.

- [ ] Stop running `claude` processes before copying files.
- [ ] If you still have Claude Code installed, set `cleanupPeriodDays` to a large value so nothing ages out during the backup.
- [ ] Archive everything worth keeping from `~/.claude/`: `projects/` (session transcripts), `history.jsonl`, `settings.json`, `CLAUDE.md`, `skills/`, `plugins/`, `todos/`, and file history.
- [ ] Also archive `~/.claude.json` and its backups. They sit outside `~/.claude/` and are easy to miss.
- [ ] Export Claude.ai data from account settings (data export), and save Project files and custom instructions.
- [ ] Create a SHA-256 checksum for the archive and verify it.
- [ ] Copy the archive to a second device. A backup on the same disk is not a backup.
- [ ] Treat the archive as sensitive: it can contain conversation history and credentials. Encrypt it before moving it anywhere you do not control.
- [ ] Optional: use [`claude-exit`](https://github.com/0xSero/claude-exit) by @0xSero, which automates this salvage, verify, and remove sequence.

## Phase 3: Choose open-weight and model-agnostic replacements

- [ ] For each workflow (coding, writing, research, document Q&A, agents), name a replacement and a fallback.
- [ ] Prefer open-weight models you can download and run, so a vendor cannot change or remove them.
- [ ] Pick a runtime that fits your hardware: see [MODEL_REPLACEMENT_MATRIX.md](MODEL_REPLACEMENT_MATRIX.md).
- [ ] Prefer tools that speak the OpenAI-compatible API, so you can swap models without rewriting integrations.
- [ ] Stay model-agnostic: keep at least two viable models per critical workflow to avoid new lock-in.
- [ ] Check each model's license for your intended use.

## Phase 4: Port prompts, rules, skills, and tool configs to open formats

- [ ] Copy project instructions from `CLAUDE.md` into `AGENTS.md`, the cross-tool instructions file many coding agents read. Keep `CLAUDE.md` only if a tool still needs it.
- [ ] Move reusable prompts into plain Markdown files in your repo.
- [ ] Port Claude skills (`~/.claude/skills/`) to plain folders with a `SKILL.md` and supporting files.
- [ ] Re-point MCP servers: MCP is an open protocol, so most servers work with other clients. Update each client's config file and test each server.
- [ ] Replace Anthropic SDK calls with an OpenAI-compatible client pointed at your local or hosted open-weight endpoint.
- [ ] Update CI jobs and scripts that call the Anthropic API.
- [ ] Keep the old config files in the Phase 2 archive until the new setup is verified.

## Phase 5: Run side-by-side output and citation verification

- [ ] Run the 5 to 10 baseline tasks from Phase 1 on the old and new setups.
- [ ] Compare results on correctness, completeness, format, and time.
- [ ] For research and document work, check every citation against its source. Flag any claim without a source.
- [ ] For coding, run the test suite and linters on changes from each setup.
- [ ] Record results in a simple table: task, old result, new result, pass or fail.
- [ ] Fix gaps with better prompts, retrieval over your own documents, or a larger model before judging the replacement.

## Phase 6: Cut over, revoke keys, and update robots.txt

- [ ] Switch daily work to the new stack once Phase 5 passes.
- [ ] Revoke Anthropic API keys and remove them from CI secrets and `.env` files.
- [ ] Cancel Claude subscriptions and remove unused seats.
- [ ] Uninstall Claude apps only after the Phase 2 backup is verified.
- [ ] If you run a website and do not want Anthropic crawlers to collect it, add [ROBOTS_TXT_SNIPPET.txt](ROBOTS_TXT_SNIPPET.txt) to your `robots.txt`. `robots.txt` is voluntary, so add a firewall or CDN rule if you need enforcement.
- [ ] Remove Anthropic references from internal docs and onboarding where they no longer apply.
- [ ] Schedule a review in 30 days: cost, quality, and any workflow that slipped back.
