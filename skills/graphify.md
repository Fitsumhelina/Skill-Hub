# 🎯 Graphify

**Turn any codebase into a queryable knowledge graph with community detection.**

## Overview

Graphify transforms any folder of code, docs, papers, images, or videos into a navigable knowledge graph with:
- **AST extraction** for 20+ languages (free, no LLM)
- **Semantic extraction** for docs, papers, images (with Gemini API)
- **Community detection** surfacing cross-file connections
- **Interactive HTML visualization** + GraphRAG-ready JSON
- **Exports**: Obsidian, Neo4j, FalkorDB, SVG, GraphML, Mermaid

## Key Features

| Feature | Description |
|---------|-------------|
| `/graphify .` | Full pipeline on current directory |
| `/graphify query "..."` | Natural language queries on graph |
| `/graphify path "A" "B"` | Shortest path between concepts |
| `/graphify explain "Node"` | Plain-language explanations |
| `--update` | Incremental updates (no rebuild) |
| `--mode deep` | Thorough extraction |
| `--obsidian` | Export Obsidian vault |
| `--neo4j-push` | Push directly to Neo4j |

## Installation

### Antigravity (Builtin)
```bash
# Already available in Antigravity
/graphify .
```

### CLI (All Platforms)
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

### Manual (Any Platform)
```bash
# Clone from original repo
git clone https://github.com/Graphify-Labs/graphify.git

# Copy skill to your platform
cp -r graphify/skills/graphify ~/.gemini/antigravity-cli/builtin/skills/  # Antigravity
cp -r graphify/skills/graphify .cursor/rules/                              # Cursor
cp -r graphify/skills/graphify .claude/skills/                             # Claude Code
```

## Natural Language Triggers
- "graphify my codebase"
- "query the graph for how authentication works"
- "find path between User and Database"
- "explain AuthModule in the graph"

## Resources
- **Original Repo:** https://github.com/Graphify-Labs/graphify
- **Documentation:** https://graphify.style
- **CLI Reference:** `graphify --help`

## License
**MIT License** — See [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) for details.

## Acknowledgments
- **Graphify Labs** — Knowledge graph innovation

## Support & Links
- **Issues:** https://github.com/Graphify-Labs/graphify/issues
- **Documentation:** https://graphify.style
- **Repository:** https://github.com/Graphify-Labs/graphify