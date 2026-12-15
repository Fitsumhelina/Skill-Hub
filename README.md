# 🎯 Skill Hub

> **A curated collection of reusable AI skills for any platform — Antigravity, Cursor, Claude Code, Codex, OpenCode, Gemini, VS Code, and more.**

[![Skills](https://img.shields.io/badge/Skills-4-brightgreen)]()
[![Platforms](https://img.shields.io/badge/Platforms-8+-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()
[![Maintained](https://img.shields.io/badge/Maintained-Yes-success)]()

---

## 📖 What is a Skill?

A **skill** is a self-contained, reusable module that teaches an AI assistant how to perform a specific task or domain expertise. Think of it as a "plugin" for AI — it provides:

- **Structured knowledge** — Domain-specific rules, best practices, and patterns
- **Trigger phrases** — Natural language cues that activate the skill automatically
- **Tools & scripts** — CLI commands, search utilities, or code generators
- **Cross-platform compatibility** — Works across different AI assistants with minimal adaptation

```
┌─────────────────────────────────────────────────────────────┐
│                    SKILL ANATOMY                            │
├─────────────────────────────────────────────────────────────┤
│  SKILL.md          # Core definition, triggers, rules      │
│  plugin.json       # Metadata (name, version, author)      │
│  scripts/          # CLI tools, search, generators         │
│  references/       # Playbooks, cheatsheets, examples      │
│  data/             # Datasets (colors, fonts, patterns)   │
└─────────────────────────────────────────────────────────────┘
```

### Why Skills Matter

| Benefit | Description |
|---------|-------------|
| **Consistency** | Same expertise across all your AI tools |
| **Portability** | Move between Cursor ↔ Claude Code ↔ Codex seamlessly |
| **Specialization** | Deep domain knowledge without retraining |
| **Composability** | Combine skills for complex workflows |
| **Version Control** | Track, update, and share expertise like code |

---

## 🚀 Quick Start

### 1. Choose Your Platform

| Platform | Skill Location | Install Method |
|----------|----------------|----------------|
| **Antigravity** | `~/.gemini/antigravity-cli/builtin/skills/` or `~/.gemini/config/plugins/` | Copy folder or use plugin system |
| **Cursor** | `.cursor/rules/` | Copy as `.mdc` files |
| **Claude Code** | `.claude/skills/` | Copy folder + reference in `CLAUDE.md` |
| **Codex** | `AGENTS.md` | Append skill definitions |
| **OpenCode** | `.opencode/plugin/` | Copy as plugin |
| **Gemini CLI** | `GEMINI.md` | Append to config |
| **VS Code / Copilot** | `~/.copilot/skills/` or `.vscode/` | Copy or use marketplace |
| **Aider** | `AGENTS.md` | Append skill definitions |

### 2. Universal Install Steps

```bash
# 1. Clone this repository
git clone https://github.com/Fitsumhelina/Skill-Hub-.git
cd Skill-Hub-

# 2. Copy desired skill to your platform's skill directory
# Example for Antigravity:
cp -r skills/graphify ~/.gemini/antigravity-cli/builtin/skills/
cp -r skills/ui-ux-pro-max ~/.gemini/config/plugins/

# 3. Restart your AI assistant — skill auto-activates on trigger phrases
```

### 3. Verify Installation

```bash
# Test with a trigger phrase
# "graphify my codebase"        → activates Graphify
# "design a landing page"       → activates UI/UX Pro Max
# "ponytail review this PR"     → activates Ponytail
# "impeccable critique this"    → activates Impeccable
```

---

## 📦 Available Skills

| # | Skill | Category | Description | Platforms | Original Repo |
|---|-------|----------|-------------|-----------|---------------|
| 1 | **[Graphify](#-1-graphify)** | Code Analysis | Knowledge graphs, AST extraction, community detection, cross-project queries | All (CLI + skill) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |
| 2 | **[UI/UX Pro Max](#-2-uiux-pro-max)** | Design | 50+ styles, 161 palettes, 57 font pairings, 99 UX guidelines, design systems | Antigravity, Cursor, Claude Code | [ganavisk/nextlevelbuilder-ui-ux-pro-max](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public) |
| 3 | **[Ponytail](#-3-ponytail)** | Productivity | Lazy senior dev mode — minimal code, YAGNI, 53% less code | Antigravity, Cursor, Codex, OpenCode | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| 4 | **[Impeccable](#-4-impeccable)** | Design | 27 commands, 4 modes, live browser preview, design system capture | Antigravity, Cursor, Claude Code | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |

---

## 🔍 Skill Details

---

### 1. Graphify

**Turn any codebase into a queryable knowledge graph with community detection.**

#### What It Does
- **AST extraction** for 20+ languages (free, no LLM required)
- **Semantic extraction** for docs, papers, images (with Gemini API)
- **Community detection** surfaces cross-file connections you wouldn't think to ask about
- **Interactive HTML visualization** + GraphRAG-ready JSON export
- **Exports**: Obsidian vault, Neo4j, FalkorDB, SVG, GraphML, Mermaid

#### Key Features
| Feature | Description |
|---------|-------------|
| `/graphify .` | Full pipeline on current directory |
| `/graphify query "..."` | Natural language queries on graph |
| `/graphify path "A" "B"` | Shortest path between concepts |
| `/graphify explain "Node"` | Plain-language explanations |
| `--update` | Incremental updates (no rebuild) |
| `--mode deep` | Thorough extraction |

#### Installation

**Antigravity (Builtin):**
```bash
# Already available if using Antigravity
/graphify .
```

**CLI (All Platforms):**
```bash
# Install CLI
uv tool install graphifyy

# Install skill for your platform
graphify claude install      # → CLAUDE.md + hooks
graphify codex install       # → AGENTS.md
graphify opencode install    # → AGENTS.md + plugin
graphify gemini install      # → GEMINI.md + hooks
graphify cursor install      # → .cursor/rules/graphify.mdc
graphify kilo install        # → .kilo/skills/ + AGENTS.md
graphify aider install       # → AGENTS.md
graphify copilot install     # → ~/.copilot/skills/
graphify vscode install      # → VS Code Copilot Chat
```

**Manual (Any Platform):**
```bash
# Copy skill folder to your platform's skill directory
cp -r skills/graphify ~/.gemini/antigravity-cli/builtin/skills/  # Antigravity
cp -r skills/graphify .cursor/rules/                              # Cursor
cp -r skills/graphify .claude/skills/                             # Claude Code
```

#### Resources
- **Original Repo:** https://github.com/Graphify-Labs/graphify
- **Documentation:** https://graphify.style
- **CLI Reference:** `graphify --help`

---

### 2. UI/UX Pro Max

**Comprehensive design intelligence: 50+ styles, 161 color palettes, 57 font pairings, 99 UX guidelines, 25 chart types across 10 stacks.**

#### What It Does
- **Design system generation** with reasoning rules
- **Style/color/typography recommendations** by product type
- **Component design** (buttons, modals, forms, tables, charts)
- **UX review**: accessibility, animation, layout, performance
- **Stack-specific guidance** (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui)

#### Sub-Skills (9)
| Skill | Purpose |
|-------|---------|
| `ui-ux-pro-max` | Main design intelligence hub |
| `banner-design` | Social media, ads, heroes, print |
| `brand` | Voice, visual identity, assets |
| `design` | Logo, CIP, mockups, slides |
| `design-system` | Token architecture, components |
| `slides` | HTML presentations with Chart.js |
| `ui-styling` | shadcn/ui, Tailwind, Radix components |

#### Installation

**Antigravity:**
```bash
cp -r skills/ui-ux-pro-max ~/.gemini/config/plugins/
# Auto-triggers on design tasks
```

**Cursor:**
```bash
cp -r skills/ui-ux-pro-max .cursor/rules/
```

**Claude Code:**
```bash
cp -r skills/ui-ux-pro-max .claude/skills/
```

**Manual CLI Usage (Antigravity):**
```bash
python3 ~/.gemini/config/plugins/ui-ux-pro-max/scripts/search.py "saas dashboard" --design-system -p "MyApp"
python3 .../search.py "minimalism dark" --domain style
python3 .../search.py "fintech colors" --domain color
```

#### Natural Language Triggers
- "design a landing page for a fintech app"
- "what style fits a wellness app?"
- "recommend colors for dark mode developer tool"
- "review this page for accessibility"
- "design a pricing card with glassmorphism"

#### Resources
- **Original Repo:** https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public
- **Author:** nextlevelbuilder

---

### 3. Ponytail

**Lazy senior dev mode: the smallest complete change that works. YAGNI, stdlib-first, one-line-over-fifty.**

#### What It Does
- Forces minimal, correct solutions
- Names what was skipped and risks
- Three levels: **lite**, **full** (default), **ultra**
- **Benchmark**: 53% less code, 45% fewer tokens, 26% less cost, 41% faster

#### Sub-Skills (6)
| Skill | Trigger | Purpose |
|-------|---------|---------|
| `ponytail` | `/ponytail` | Lazy mode itself |
| `ponytail-review` | `/ponytail-review` | Diff/PR review |
| `ponytail-audit` | `/ponytail-audit` | Whole repo audit |
| `ponytail-debt` | `/ponytail-debt` | Shortcut debt ledger |
| `ponytail-gain` | `/ponytail-gain` | Benchmark scoreboard |
| `ponytail-help` | `/ponytail-help` | Quick reference |

#### Installation

**Antigravity:**
```bash
cp -r skills/ponytail ~/.gemini/config/plugins/
/ponytail              # Enable full mode
/ponytail lite         # Build asked, name smaller option
/ponytail ultra        # Question request before building
/ponytail off          # Disable
```

**Cursor / Codex / OpenCode / Claude Code:**
```bash
cp -r skills/ponytail .cursor/rules/      # Cursor
cp -r skills/ponytail .claude/skills/     # Claude Code
# Codex/OpenCode: use slash commands or $ponytail:ponytail syntax
```

#### Usage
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

#### Shortcut Convention
```python
# Mark deliberate shortcuts
shortcut: <ceiling>, <upgrade trigger>
# Example:
shortcut: in-memory cache, replace with Redis when >10k users
```

#### Resources
- **Original Repo:** https://github.com/DietrichGebert/ponytail
- **Author:** DietrichGebert
- **Benchmark:** 39 tasks × 5 runs, Opus 5.5

---

### 4. Impeccable

**Frontend design, redesign, critique, audit, polish, animation. 27 commands, 4 modes, live browser preview, design system capture.**

#### What It Does
- **Complete design workflows**: shape → new-work → polish
- **Four modes**: Persuade, Operate, Read, Experience
- **27 commands** for every design phase
- **Live browser preview**, screenshot, visual picking
- **Design system capture** (DESIGN.md) and token extraction

#### Commands by Phase
| Phase | Commands |
|-------|----------|
| **Plan** | `shape`, `init` |
| **Create** | `new-work`, `new-work-comp`, `new-work-world` |
| **Review** | `critique`, `audit`, `polish` |
| **Amplitude** | `bolder`, `quieter`, `distill`, `overdrive` |
| **Craft** | `animate`, `typeset`, `layout`, `colorize`, `clarify` |
| **Production** | `harden`, `onboard`, `adapt`, `optimize` |
| **Live** | `live`, `generate`, `document`, `extract` |

#### Modes
| Mode | For | Focus |
|------|-----|-------|
| **Persuade** | Landing, marketing, pricing | Conversion, bold POV |
| **Operate** | Apps, dashboards, tools | Scanability, consistency |
| **Read** | Docs, articles | Comprehension, structure |
| **Experience** | Portfolios, showcases | Artifact-led, chrome recedes |

#### Installation

**Antigravity:**
```bash
cp -r skills/impeccable ~/.gemini/config/plugins/
# Auto-triggers on frontend design tasks
```

**Cursor / Claude Code:**
```bash
cp -r skills/impeccable .cursor/rules/      # Cursor
cp -r skills/impeccable .claude/skills/     # Claude Code
```

**CLI Usage:**
```bash
~/.gemini/config/plugins/impeccable/scripts/impeccable context
~/.gemini/config/plugins/impeccable/scripts/impeccable critique
~/.gemini/config/plugins/impeccable/scripts/impeccable shape
```

#### Natural Language Triggers
- "impeccable critique this dashboard"
- "impeccable shape a landing page"
- "impeccable animate this button"
- "impeccable bolder/quieter/distill this design"
- "impeccable harden this form"
- "impeccable onboard this flow"

#### Resources
- **Original Repo:** https://github.com/pbakaus/impeccable
- **Author:** pbakaus
- **Documentation:** https://impeccable.style

---

## 🛠 Platform-Specific Installation Guides

<details>
<summary><b>🔧 Antigravity (Recommended)</b></summary>

```bash
# Builtin skills (graphify)
# Already available at ~/.gemini/antigravity-cli/builtin/skills/

# Plugin skills
cp -r skills/ui-ux-pro-max ~/.gemini/config/plugins/
cp -r skills/ponytail ~/.gemini/config/plugins/
cp -r skills/impeccable ~/.gemini/config/plugins/

# Verify
ls ~/.gemini/config/plugins/
```
</details>

<details>
<summary><b>🎯 Cursor</b></summary>

```bash
mkdir -p .cursor/rules
cp -r skills/graphify .cursor/rules/
cp -r skills/ui-ux-pro-max .cursor/rules/
cp -r skills/ponytail .cursor/rules/
cp -r skills/impeccable .cursor/rules/

# Or use graphify installer
graphify cursor install
```
</details>

<details>
<summary><b>🤖 Claude Code</b></summary>

```bash
mkdir -p .claude/skills
cp -r skills/graphify .claude/skills/
cp -r skills/ui-ux-pro-max .claude/skills/
cp -r skills/ponytail .claude/skills/
cp -r skills/impeccable .claude/skills/

# Or use graphify installer
graphify claude install
```
</details>

<details>
<summary><b>📝 Codex / OpenCode</b></summary>

```bash
# Codex: skills auto-load from AGENTS.md
graphify codex install

# OpenCode: plugin system
mkdir -p .opencode/plugin
cp -r skills/ui-ux-pro-max .opencode/plugin/
cp -r skills/ponytail .opencode/plugin/
cp -r skills/impeccable .opencode/plugin/

graphify opencode install
```
</details>

<details>
<summary><b>✨ Gemini CLI / VS Code / Copilot / Aider</b></summary>

```bash
# Gemini CLI
graphify gemini install

# VS Code Copilot Chat
graphify vscode install

# GitHub Copilot CLI
graphify copilot install

# Aider
graphify aider install
```
</details>

---

## 🤝 Contributing

We welcome new skills! Here's how to add yours:

### Skill Requirements

Each skill must include:

```
skills/your-skill/
├── SKILL.md           # Core definition (required)
├── plugin.json        # Metadata (for plugins)
├── scripts/           # CLI tools, generators (optional)
├── references/        # Playbooks, cheatsheets (optional)
├── data/              # Datasets (optional)
└── README.md          # Skill-specific docs (optional)
```

### SKILL.md Template

```markdown
---
name: your-skill
description: "One-line description. Triggers: 'keyword1', 'keyword2'"
license: MIT
---

# Your Skill Name

## When to Use
- Trigger phrases that activate this skill
- Domain-specific use cases

## Commands / Features
- Feature 1
- Feature 2

## Installation
Platform-specific instructions...
```

### Submission Process

1. Fork this repository
2. Add skill to `skills/your-skill/`
3. Update this README with your skill's entry
4. Submit PR with:
   - Skill name & category
   - Original repo link (if external)
   - Platforms tested
   - Example triggers

---

## 📄 License

Individual skills retain their original licenses:

| Skill | License | Source |
|-------|---------|--------|
| Graphify | MIT | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |
| UI/UX Pro Max | MIT | [ganavisk/...](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public) |
| Ponytail | MIT | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| Impeccable | Apache-2.0 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |

This collection's curation & documentation: **MIT License**

---

## 🙏 Acknowledgments

| Author | Skill | Contribution |
|--------|-------|--------------|
| **Graphify Labs** | Graphify | Knowledge graph innovation |
| **nextlevelbuilder** | UI/UX Pro Max | Comprehensive design intelligence |
| **DietrichGebert** | Ponytail | Lazy senior dev philosophy |
| **pbakaus** | Impeccable | Frontend design craftsmanship |

---

## 📞 Support & Links

| Skill | Issues | Documentation |
|-------|--------|---------------|
| Graphify | [Issues](https://github.com/Graphify-Labs/graphify/issues) | [graphify.style](https://graphify.style) |
| UI/UX Pro Max | [Issues](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public/issues) | [Repo](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public) |
| Ponytail | [Issues](https://github.com/DietrichGebert/ponytail/issues) | [Repo](https://github.com/DietrichGebert/ponytail) |
| Impeccable | [Issues](https://github.com/pbakaus/impeccable/issues) | [impeccable.style](https://impeccable.style) |

---

<div align="center">

**Made with ❤️ for the AI-assisted development community**

*Star ⭐ this repo if you find it useful!*

[![GitHub Stars](https://img.shields.io/github/stars/Fitsumhelina/Skill-Hub-.svg?style=social)](https://github.com/Fitsumhelina/Skill-Hub-)
[![GitHub Forks](https://img.shields.io/github/forks/Fitsumhelina/Skill-Hub-.svg?style=social)](https://github.com/Fitsumhelina/Skill-Hub-/fork)

</div>