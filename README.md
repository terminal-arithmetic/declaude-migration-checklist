# DeClaude Migration Checklist

**Leave Claude without losing your work. Move to open-weight, model-agnostic AI you can run, inspect, and keep.**

This is a practical checklist for individuals and teams moving off Claude and other closed frontier APIs onto open-weight and local models. It covers what to inventory, what to back up before it disappears, what to replace it with, how to port your setup, how to verify the new setup, and how to cut over cleanly.

Run the numbers first: list what you use, measure what the replacement does, then decide.

## Why back up first

Claude Code deletes local session transcripts after 30 days by default (`cleanupPeriodDays` in `~/.claude/settings.json`). If you plan to leave, save your sessions, settings, and project instructions **before** you uninstall anything.

## The six phases

| Phase | Goal | Done when |
| --- | --- | --- |
| 1. Inventory | Know every Claude and Anthropic touchpoint | You have a written list of apps, seats, API keys, integrations, and stored data |
| 2. Back up and verify | Keep your Claude Code history and config | A checksum-verified archive exists on a second device |
| 3. Choose replacements | Pick open-weight or model-agnostic tools for coding, writing, and research | Each workflow has a named replacement and a fallback |
| 4. Port your setup | Move prompts, rules, skills, and tool configs to open formats | Your instructions and tools load in the new stack |
| 5. Verify side by side | Compare outputs and check citations | The replacement matches or beats the old output on your own test tasks |
| 6. Cut over | Switch, revoke old keys, and set crawler rules | Old keys are revoked, billing is cancelled, and `robots.txt` is updated if you choose |

Full steps: [CHECKLIST.md](CHECKLIST.md)

## Files

| File | What it is |
| --- | --- |
| [CHECKLIST.md](CHECKLIST.md) | The six-phase migration checklist |
| [MODEL_REPLACEMENT_MATRIX.md](MODEL_REPLACEMENT_MATRIX.md) | Open-weight and local alternatives by hardware tier and task |
| [ROBOTS_TXT_SNIPPET.txt](ROBOTS_TXT_SNIPPET.txt) | Ready-to-paste `robots.txt` block that asks Anthropic crawlers not to crawl your site |
| [LICENSE](LICENSE) | MIT + NO CLAUDE License (`MITNC-1.0`) |

## Quick start

```bash
git clone https://github.com/terminal-arithmetic/declaude-migration-checklist.git
cd declaude-migration-checklist
```

Then open [CHECKLIST.md](CHECKLIST.md) and start at Phase 1.

## Credit

The backup-then-remove pattern in Phase 2 follows the approach of [`claude-exit`](https://github.com/0xSero/claude-exit) by [@0xSero](https://github.com/0xSero) (MIT): save and verify everything first, then remove Claude.

## About Terminal Arithmetic

Terminal Arithmetic publishes macro and Bitcoin research and advocates for open-source, open-weight, and local AI.

- Hub: [terminal-arithmetic.pages.dev](https://terminal-arithmetic.pages.dev)
- Sovereign Compute (local AI hardware): [ta-local-ai.pages.dev](https://ta-local-ai.pages.dev)
- AI Consultation and Corporate Training: [ta-ai-services.pages.dev](https://ta-ai-services.pages.dev)
- X: [@TerminalArith](https://x.com/TerminalArith)

## License

MIT + NO CLAUDE License (`MITNC-1.0`, SPDX `LicenseRef-MITNC-1.0`). It is source-available: it grants MIT-style rights to everyone except Anthropic, PBC. See [LICENSE](LICENSE).

*Run the numbers. Follow the logic to the terminus. Then decide.*
