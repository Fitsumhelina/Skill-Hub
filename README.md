# 🎯 Skill Hub

> **A curated collection of reusable AI skills for any platform — Antigravity, Cursor, Claude Code, Codex, OpenCode, Gemini, VS Code, and more.**

[![Skills](https://img.shields.io/badge/Skills-19-brightgreen)]()
[![Platforms](https://img.shields.io/badge/Platforms-8+-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()
[![Maintained](https://img.shields.io/badge/Maintained-Yes-success)]()

---

## 📦 Skill Catalog

| # | Skill | Category | Description | Platforms | Detail |
|---|-------|----------|-------------|-----------|--------|
| 1 | **[Graphify](skills/graphify.md)** | Code Analysis | Knowledge graphs, AST extraction, community detection, cross-project queries | All (CLI + skill) | [Details](skills/graphify.md) |
| 2 | **[UI/UX Pro Max](skills/ui-ux-pro-max.md)** | Design | 50+ styles, 161 palettes, 57 font pairings, 99 UX guidelines, design systems | Antigravity, Cursor, Claude Code | [Details](skills/ui-ux-pro-max.md) |
| 3 | **[Ponytail](skills/ponytail.md)** | Productivity | Lazy senior dev mode — minimal code, YAGNI, 53% less code | Antigravity, Cursor, Codex, OpenCode | [Details](skills/ponytail.md) |
| 4 | **[Impeccable](skills/impeccable.md)** | Design | 27 commands, 4 modes, live browser preview, design system capture | Antigravity, Cursor, Claude Code | [Details](skills/impeccable.md) |
| 5 | **[Brainstorming](skills/brainstorming.md)** | Planning | Turns vague ideas into validated designs, explores requirements and approaches | All | [Details](skills/brainstorming.md) |
| 6 | **[Writing Plans](skills/writing-plans.md)** | Planning | Converts specs into ordered, actionable implementation plans with dependencies | All | [Details](skills/writing-plans.md) |
| 7 | **[Architecture](skills/architecture.md)** | Architecture | Supports architectural decisions, trade-off analysis, ADR documentation | All | [Details](skills/architecture.md) |
| 8 | **[Backend Architect](skills/backend-architect.md)** | Architecture | Designs scalable backend systems, APIs, service boundaries, distributed systems | All | [Details](skills/backend-architect.md) |
| 9 | **[API Design Principles](skills/api-design-principles.md)** | API | Guides consistent, scalable REST/GraphQL API design with conventions | All | [Details](skills/api-design-principles.md) |
| 10 | **[Database Design](skills/database-design.md)** | Data | Schema structure, relationships, indexing, ORM selection, tech trade-offs | All | [Details](skills/database-design.md) |
| 11 | **[Laravel Expert](skills/laravel-expert.md)** | Backend | Idiomatic Laravel guidance for architecture, security, performance, maintainability | All | [Details](skills/laravel-expert.md) |
| 12 | **[Design It](skills/design-it.md)** | Frontend | Coherent visual direction for websites, app screens, UI components | Antigravity, Cursor, Claude Code | [Details](skills/design-it.md) |
| 13 | **[Test-Driven Development](skills/test-driven-development.md)** | Quality | Test-first workflow: failing test → implementation → refactor → regressions | All | [Details](skills/test-driven-development.md) |
| 14 | **[Systematic Debugging](skills/systematic-debugging.md)** | Quality | Root cause analysis, reduces guesswork, avoids superficial patches | All | [Details](skills/systematic-debugging.md) |
| 15 | **[Code Review](skills/code-review.md)** | Quality | Evidence-backed defect detection, correctness over style, AI code validation | All | [Details](skills/code-review.md) |
| 16 | **[Security and Hardening](skills/security-and-hardening.md)** | Security | Identifies vulnerabilities, secure input/auth/data, builds security in | All | [Details](skills/security-and-hardening.md) |
| 17 | **[Docker Expert](skills/docker-expert.md)** | DevOps | Container optimization, hardening, deployment config, image practices | All | [Details](skills/docker-expert.md) |
| 18 | **[Git Workflow](skills/git-workflow.md)** | Collaboration | Branching strategies, PR workflows, release management, team processes | All | [Details](skills/git-workflow.md) |
| 18 | **[Documentation Generation](skills/documentation-generation-doc-generate.md)** | Documentation | Generates API, architecture, user docs from code/tests, validates examples | All | [Details](skills/documentation-generation-doc-generate.md) |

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
git clone https://github.com/Fitsumhelina/Skill-Hub.git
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

### Adding a New Skill

1. **Fork this repository**
2. **Create skill folder** at `skills/your-skill-name/`
3. **Add skill detail file** at `skills/your-skill-name.md` (use template below)
4. **Update catalog table** in this README
5. **Submit PR** with:
   - Skill name & category
   - Original repo link (if external)
   - Platforms tested
   - Example triggers

### Skill Detail Template

Create `skills/your-skill-name.md`:

```markdown
# 🎯 Your Skill Name

**One-line tagline describing what it does.**

## Overview
What it does, key value proposition.

## What It Does
- Feature 1
- Feature 2

## Key Features / Sub-Skills
| Feature | Description |
|---------|-------------|

## Installation
Platform-specific instructions...

## Natural Language Triggers
- "trigger phrase 1"
- "trigger phrase 2"

## Resources
- **Original Repo:** https://github.com/...
- **Author:** ...
- **License:** ...
```

---

## 📄 License

Individual skills retain their original licenses:

| Skill | License | Source |
|-------|---------|--------|
| Graphify | MIT | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |
| UI/UX Pro Max | MIT | [ganavisk/...](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public) |
| Ponytail | MIT | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| Impeccable | Apache-2.0 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| Brainstorming | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Writing Plans | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Architecture | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Backend Architect | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| API Design Principles | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Database Design | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Laravel Expert | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Design It | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Test-Driven Development | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Systematic Debugging | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Code Review | Check reference | [phuryn/product-engineering](https://github.com/phuryn/product-engineering) |
| Security and Hardening | Check reference | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) |
| Docker Expert | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| Git Workflow | Check reference | [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) |
| Documentation Generation | Check reference | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |

This collection's curation & documentation: **MIT License**

---

## 🙏 Acknowledgments

| Author | Skill | Contribution |
|--------|-------|--------------|
| **Graphify Labs** | Graphify | Knowledge graph innovation |
| **nextlevelbuilder** | UI/UX Pro Max | Comprehensive design intelligence |
| **DietrichGebert** | Ponytail | Lazy senior dev philosophy |
| **pbakaus** | Impeccable | Frontend design craftsmanship |
| **sickn33** | 11 skills | Agentic Awesome Skills catalog |
| **phuryn** | Code Review | Product engineering practices |
| **addyosmani** | Security & Hardening | Agent skills collection |
| **BagelHole** | Git Workflow | DevOps security agent skills |

---

## 📞 Support & Links

| Skill | Issues | Documentation |
|-------|--------|---------------|
| Graphify | [Issues](https://github.com/Graphify-Labs/graphify/issues) | [graphify.style](https://graphify.style) |
| UI/UX Pro Max | [Issues](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public/issues) | [Repo](https://github.com/ganavisk/nextlevelbuilder-ui-ux-pro-max-skill-Public) |
| Ponytail | [Issues](https://github.com/DietrichGebert/ponytail/issues) | [Repo](https://github.com/DietrichGebert/ponytail) |
| Impeccable | [Issues](https://github.com/pbakaus/impeccable/issues) | [impeccable.style](https://impeccable.style) |
| Agentic Awesome Skills | [Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) | [Repo](https://github.com/sickn33/agentic-awesome-skills) |

---

<div align="center">

**Made with ❤️ for the AI-assisted development community**

*Star ⭐ this repo if you find it useful!*

[![GitHub Stars](https://img.shields.io/github/stars/Fitsumhelina/Skill-Hub.svg?style=social)](https://github.com/Fitsumhelina/Skill-Hub)
[![GitHub Forks](https://img.shields.io/github/forks/Fitsumhelina/Skill-Hub.svg?style=social)](https://github.com/Fitsumhelina/Skill-Hub/fork)

</div>