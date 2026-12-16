# 🐴 Ponytail

**Lazy senior dev mode: the smallest complete change that works. YAGNI, stdlib-first, one-line-over-fifty.**

## Overview

Ponytail forces minimal, correct solutions — the lazy senior dev approach. It names what was skipped and risks, with three levels of intensity.

## What It Does

- Forces minimal, correct solutions
- Names what was skipped and risks
- Three levels: **lite**, **full** (default), **ultra**
- **Benchmark**: 53% less code, 45% fewer tokens, 26% less cost, 41% faster

## Sub-Skills (6)

| Skill | Trigger | Purpose |
|-------|---------|---------|
| `ponytail` | `/ponytail` | Lazy mode itself |
| `ponytail-review` | `/ponytail-review` | Diff/PR review |
| `ponytail-audit` | `/ponytail-audit` | Whole repo audit |
| `ponytail-debt` | `/ponytail-debt` | Shortcut debt ledger |
| `ponytail-gain` | `/ponytail-gain` | Benchmark scoreboard |
| `ponytail-help` | `/ponytail-help` | Quick reference |

## Benchmark Results

```
Lines of code   ▼ 53%   (47% of baseline)
Output tokens   ▼ 45%   (55% of baseline)
Cost            ▼ 26%   (74% of baseline)
Time            ▼ 41%   (59% of baseline)
Hidden checks   97% pass (vs 96% baseline)
```

*39 tasks × 5 runs, Opus 5.5*

## Installation

### Antigravity
```bash
cp -r skills/ponytail ~/.gemini/config/plugins/
/ponytail              # Enable full mode
/ponytail lite         # Build asked, name smaller option
/ponytail ultra        # Question request before building
/ponytail off          # Disable
```

### Cursor / Codex / OpenCode / Claude Code
```bash
cp -r skills/ponytail .cursor/rules/      # Cursor
cp -r skills/ponytail .claude/skills/     # Claude Code
# Codex/OpenCode: use slash commands or $ponytail:ponytail syntax
```

## Usage

```bash
# Review & audit
/ponytail-review       # Review diff/PR
/ponytail-audit        # Audit entire repo
/ponytail-debt         # List shortcut: comments
/ponytail-gain         # Show benchmark stats

# Natural language
"ponytail review this PR"
"audit this codebase with ponytail"
"be lazy and build a login form"
```

## Shortcut Convention

```python
# Mark deliberate shortcuts
shortcut: <ceiling>, <upgrade trigger>
# Example:
shortcut: in-memory cache, replace with Redis when >10k users
```

## Resources
- **Original Repo:** https://github.com/DietrichGebert/ponytail
- **Author:** DietrichGebert
- **Benchmark:** 39 tasks × 5 runs, Opus 5.5

## License
**MIT License** — See [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) for details.

## Acknowledgments
- **DietrichGebert** — Lazy senior dev philosophy

## Support & Links
- **Issues:** https://github.com/DietrichGebert/ponytail/issues
- **Repository:** https://github.com/DietrichGebert/ponytail