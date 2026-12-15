# 🎯 Antigravity Skills Collection

A curated collection of powerful skills for AI-assisted development, design, and productivity. This repository serves as a centralized resource for discovering, installing, and using skills across multiple AI platforms.

## 📦 Quick Access

| Skill | Category | Platforms | Install |
|-------|----------|-----------|---------|
| [Graphify](#-graphify) | Code Analysis | Antigravity, CLI, Cursor, Codex, Claude Code, Gemini, OpenCode, Aider, VS Code, Copilot | `graphify <platform> install` |
| [UI/UX Pro Max](#-uiux-pro-max) | Design | Antigravity, Cursor, Claude Code | Copy skill folder |
| [Ponytail](#-ponytail) | Productivity | Antigravity, Cursor, Codex, OpenCode, Claude Code | Copy skill folder |
| [Impeccable](#-impeccable) | Design | Antigravity, Cursor, Claude Code | Copy skill folder |

---

## 🔍 Graphify

**Turn any codebase into a queryable knowledge graph with community detection.**

### What It Does
- AST extraction for 20+ languages (free, no LLM)
- Semantic extraction for docs, papers, images (with Gemini)
- Community detection surfaces cross-file connections
- Interactive HTML visualization + GraphRAG-ready JSON
- Exports: Obsidian, Neo4j, FalkorDB, SVG, GraphML

### Installation

#### Antigravity (Builtin - Already Available)
```bash
# Already installed at ~/.gemini/antigravity-cli/builtin/skills/graphify/
/graphify .
```

#### Other Platforms
```bash
# Install graphify CLI first
uv tool install graphifyy

# Then install skill for your platform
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

### Usage
```bash
# Full pipeline
/graphify .

# Query existing graph
/graphify query "How does authentication work?"

# Find path between concepts
/graphify path "User" "Database"

# Explain a node
/graphify explain "AuthModule"

# Incremental update
/graphify --update

# Deep extraction
/graphify --mode deep
```

### Resources
- **Repo:** https://github.com/Graphify-Labs/graphify
- **Docs:** https://graphify.style
- **CLI:** `uv tool install graphifyy`

---

## 🎨 UI/UX Pro Max

**Comprehensive design intelligence: 50+ styles, 161 color palettes, 57 font pairings, 99 UX guidelines, 25 chart types across 10 stacks.**

### What It Does
- Design system generation with reasoning
- Style/color/typography recommendations by product type
- Component design (buttons, modals, forms, tables, charts)
- UX review: accessibility, animation, layout, performance
- Stack-specific guidance (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui)

### Sub-Skills (9)
| Skill | Purpose |
|-------|---------|
| `ui-ux-pro-max` | Main design intelligence hub |
| `banner-design` | Social media, ads, heroes, print |
| `brand` | Voice, visual identity, assets |
| `design` | Logo, CIP, mockups, slides |
| `design-system` | Token architecture, components |
| `slides` | HTML presentations with Chart.js |
| `ui-styling` | shadcn/ui, Tailwind, Radix components |

### Installation

#### Antigravity
```bash
# Already installed at ~/.gemini/config/plugins/ui-ux-pro-max/
# Auto-triggers on design tasks
```

#### Manual Install (Any Platform)
```bash
# Clone the skill
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git

# Copy to your platform's skill directory
# Antigravity: ~/.gemini/config/plugins/ui-ux-pro-max/skills/
# Cursor: .cursor/rules/ui-ux-pro-max/
# Claude Code: .claude/skills/ui-ux-pro-max/
```

### Usage
```bash
# CLI (Antigravity)
python3 ~/.gemini/config/plugins/ui-ux-pro-max/scripts/search.py "saas dashboard" --design-system -p "MyApp"

# Search specific domains
python3 .../search.py "minimalism dark" --domain style
python3 .../search.py "fintech colors" --domain color
python3 .../search.py "dashboard charts" --domain chart
python3 .../search.py "accessibility animation" --domain ux
```

### Natural Language Triggers
- "design a landing page for a fintech app"
- "what style fits a wellness app?"
- "recommend colors for dark mode developer tool"
- "review this page for accessibility"
- "design a pricing card with glassmorphism"

### Resources
- **Repo:** https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public
- **Author:** nextlevelbuilder

---

## 🐴 Ponytail

**Lazy senior dev mode: the smallest complete change that works. YAGNI, stdlib-first, one-line-over-fifty.**

### What It Does
- Forces minimal, correct solutions
- Names what was skipped and risks
- Three levels: lite, full (default), ultra
- Benchmark: 53% less code, 45% fewer tokens, 26% less cost

### Sub-Skills (6)
| Skill | Trigger | Purpose |
|-------|---------|---------|
| `ponytail` | `/ponytail` | Lazy mode itself |
| `ponytail-review` | `/ponytail-review` | Diff/PR review |
| `ponytail-audit` | `/ponytail-audit` | Whole repo audit |
| `ponytail-debt` | `/ponytail-debt` | Shortcut debt ledger |
| `ponytail-gain` | `/ponytail-gain` | Benchmark scoreboard |
| `ponytail-help` | `/ponytail-help` | Quick reference |

### Installation

#### Antigravity
```bash
# Already installed at ~/.gemini/config/plugins/ponytail/
/ponytail          # Enable full mode
/ponytail lite     # Build asked, name smaller option
/ponytail ultra    # Question request before building
/ponytail off      # Disable
```

#### Manual Install (Cursor, Codex, OpenCode, Claude Code)
```bash
git clone https://github.com/DietrichGebert/ponytail.git

# Copy skills to your platform
# Cursor: .cursor/rules/ponytail/
# Codex: AGENTS.md (slash commands)
# OpenCode: .opencode/plugin/ponytail/
# Claude Code: .claude/skills/ponytail/
```

### Usage
```bash
# Enable modes
/ponytail              # Full (default)
/ponytail lite         # Minimal
/ponytail ultra        # Push back on request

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

### Shortcut Convention
```python
# Mark deliberate shortcuts
shortcut: <ceiling>, <upgrade trigger>
# Example:
shortcut: in-memory cache, replace with Redis when >10k users
```

### Resources
- **Repo:** https://github.com/DietrichGebert/ponytail
- **Author:** DietrichGebert
- **Benchmark:** 39 tasks × 5 runs, Opus 5.5

---

## ✨ Impeccable

**Frontend design, redesign, critique, audit, polish, animation. 27 commands, 4 modes, 44 reference playbooks.**

### What It Does
- Complete design workflows: shape → new-work → polish
- Four modes: Persuade, Operate, Read, Experience
- 27 commands for every design phase
- Live browser preview, screenshot, visual picking
- Design system capture (DESIGN.md) and token extraction

### Commands (27)
| Phase | Commands |
|-------|----------|
| **Plan** | `shape`, `init` |
| **Create** | `new-work`, `new-work-comp`, `new-work-world` |
| **Review** | `critique`, `audit`, `polish` |
| **Amplitude** | `bolder`, `quieter`, `distill`, `overdrive` |
| **Craft** | `animate`, `typeset`, `layout`, `colorize`, `clarify` |
| **Production** | `harden`, `onboard`, `adapt`, `optimize` |
| **Live** | `live`, `generate`, `document`, `extract` |

### Modes
| Mode | For | Focus |
|------|-----|-------|
| **Persuade** | Landing, marketing, pricing | Conversion, bold POV |
| **Operate** | Apps, dashboards, tools | Scanability, consistency |
| **Read** | Docs, articles | Comprehension, structure |
| **Experience** | Portfolios, showcases | Artifact-led, chrome recedes |

### Installation

#### Antigravity
```bash
# Already installed at ~/.gemini/config/plugins/impeccable/
# Auto-triggers on frontend design tasks
```

#### Manual Install
```bash
git clone https://github.com/pbakaus/impeccable.git

# Copy to platform skill directory
# Antigravity: ~/.gemini/config/plugins/impeccable/skills/
# Cursor: .cursor/rules/impeccable/
# Claude Code: .claude/skills/impeccable/
```

### Usage
```bash
# CLI
~/.gemini/config/plugins/impeccable/scripts/impeccable context
~/.gemini/config/plugins/impeccable/scripts/impeccable critique
~/.gemini/config/plugins/impeccable/scripts/impeccable shape

# Natural language triggers
"impeccable critique this dashboard"
"impeccable shape a landing page"
"impeccable animate this button"
"impeccable bolder/quieter/distill this design"
"impeccable harden this form"
"impeccable onboard this flow"
"impeccable typeset/layout/colorize this page"
```

### Resources
- **Repo:** https://github.com/pbakaus/impeccable
- **Author:** pbakaus
- **Docs:** https://impeccable.style

---

## 🛠 Cross-Platform Installation Guide

### For Antigravity Users (Easiest)
All skills are **already installed globally** at:
- Builtin: `~/.gemini/antigravity-cli/builtin/skills/`
- Plugins: `~/.gemini/config/plugins/`

Just use them - they auto-trigger on relevant tasks.

### For Cursor Users
```bash
# Graphify
graphify cursor install

# Other skills - copy to .cursor/rules/
mkdir -p .cursor/rules
cp -r ~/.gemini/config/plugins/ui-ux-pro-max/skills/ui-ux-pro-max .cursor/rules/
cp -r ~/.gemini/config/plugins/ponytail/skills/ponytail .cursor/rules/
cp -r ~/.gemini/config/plugins/impeccable/skills/impeccable .cursor/rules/
```

### For Claude Code Users
```bash
# Graphify
graphify claude install

# Other skills - copy to .claude/skills/
mkdir -p .claude/skills
cp -r ~/.gemini/config/plugins/ui-ux-pro-max/skills/ui-ux-pro-max .claude/skills/
cp -r ~/.gemini/config/plugins/ponytail/skills/ponytail .claude/skills/
cp -r ~/.gemini/config/plugins/impeccable/skills/impeccable .claude/skills/
```

### For Codex Users
```bash
# Graphify
graphify codex install

# Other skills - add to AGENTS.md
# Or use $ponytail:ponytail syntax for Codex CLI
```

### For OpenCode Users
```bash
# Graphify
graphify opencode install

# Other skills - copy to .opencode/plugin/
mkdir -p .opencode/plugin
cp -r ~/.gemini/config/plugins/ui-ux-pro-max .opencode/plugin/
cp -r ~/.gemini/config/plugins/ponytail .opencode/plugin/
cp -r ~/.gemini/config/plugins/impeccable .opencode/plugin/
```

### For Gemini CLI Users
```bash
# Graphify
graphify gemini install

# Other skills - add to GEMINI.md
```

### For VS Code / Copilot Users
```bash
# Graphify
graphify vscode install
graphify copilot install

# Other skills - manual setup needed
```

---

## 📁 Repository Structure

```
skills/
├── README.md                    # This file
├── graphify/                    # Graphify skill (builtin)
│   ├── SKILL.md
│   └── references/
├── ui-ux-pro-max/              # UI/UX Pro Max plugin
│   ├── plugin.json
│   ├── skills/
│   │   ├── ui-ux-pro-max/
│   │   ├── banner-design/
│   │   ├── brand/
│   │   ├── design/
│   │   ├── design-system/
│   │   ├── slides/
│   │   └── ui-styling/
│   ├── scripts/
│   │   └── search.py
│   └── data/
├── ponytail/                    # Ponytail plugin
│   ├── plugin.json
│   └── skills/
│       ├── ponytail/
│       ├── ponytail-audit/
│       ├── ponytail-debt/
│       ├── ponytail-gain/
│       ├── ponytail-help/
│       └── ponytail-review/
└── impeccable/                  # Impeccable plugin
    ├── plugin.json
    └── skills/
        ├── impeccable/
        │   └── SKILL.src.md
        └── reference/
            ├── animate.md
            ├── audit.md
            ├── bolder.md
            ├── critique.md
            ├── ... (44 playbooks)
```

---

## 🔄 Keeping Skills Updated

### Graphify (CLI + Skill)
```bash
# Update CLI
uv tool upgrade graphifyy

# Skill updates automatically with CLI
```

### Plugin Skills
```bash
# Navigate to each plugin and pull updates
cd ~/.gemini/config/plugins/ui-ux-pro-max && git pull
cd ~/.gemini/config/plugins/ponytail && git pull
cd ~/.gemini/config/plugins/impeccable && git pull
```

### Antigravity Builtin
```bash
# Antigravity handles builtin updates automatically
# Or run: antigravity update
```

---

## 🤝 Contributing

1. Fork this repository
2. Add new skills to appropriate folders
3. Update this README with installation/usage info
4. Submit PR

### Skill Requirements
Each skill should include:
- `SKILL.md` - Skill definition with triggers
- `plugin.json` - For plugins (name, version, description)
- `scripts/` - CLI tools if applicable
- `references/` - Documentation/playbooks
- Clear installation instructions per platform

---

## 📄 License

Individual skills retain their original licenses:
- **Graphify:** MIT (https://github.com/Graphify-Labs/graphify)
- **UI/UX Pro Max:** MIT (https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public)
- **Ponytail:** MIT (https://github.com/DietrichGebert/ponytail)
- **Impeccable:** Apache-2.0 (https://github.com/pbakaus/impeccable)

This collection repository is MIT licensed for the curation and documentation.

---

## 🙏 Acknowledgments

- **Graphify Labs** - Knowledge graph innovation
- **nextlevelbuilder** - Comprehensive design intelligence
- **DietrichGebert** - Lazy senior dev philosophy
- **pbakaus** - Frontend design craftsmanship

---

## 📞 Support

| Skill | Issues | Discussions |
|-------|--------|-------------|
| Graphify | https://github.com/Graphify-Labs/graphify/issues | https://github.com/Graphify-Labs/graphify/discussions |
| UI/UX Pro Max | https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public/issues | - |
| Ponytail | https://github.com/DietrichGebert/ponytail/issues | - |
| Impeccable | https://github.com/pbakaus/impeccable/issues | - |

---

**Made with ❤️ for the AI-assisted development community**

*Last updated: 2026-12-16*