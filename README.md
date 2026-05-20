# obra/superpowers Marketplace

Curated Claude Code plugins featuring obra/superpowers skills, workflows, and productivity tools.

## Installation

Add this marketplace to Claude Code:

```bash
/plugin marketplace add jmalous/obra-superpowers-marketplace
```

Or install superpowers directly:

```bash
npx skills add obra/superpowers
```

## Available Plugins

### Superpowers (Core)

**Description:** Core skills library with TDD, debugging, collaboration patterns, and proven techniques

**Install:**
```bash
/plugin install superpowers@obra-superpowers-marketplace
```

**What you get:**
- 20+ battle-tested skills
- `/brainstorm`, `/write-plan`, `/execute-plan` commands
- Skills-search tool for discovery
- SessionStart context injection

**Repository:** https://github.com/obra/superpowers

---

### Superpowers Chrome

**Description:** Direct Chrome DevTools Protocol access via 'browsing' skill

**Install:**
```bash
/plugin install superpowers-chrome@obra-superpowers-marketplace
```

**What you get:**
- Direct Chrome DevTools Protocol access
- Skill mode (CLI commands) + MCP mode (single use_browser tool)
- Zero dependencies, auto-starts Chrome

**Repository:** https://github.com/obra/superpowers-chrome

---

### Elements of Style

**Description:** Writing guidance based on William Strunk Jr.'s The Elements of Style (1918)

**Install:**
```bash
/plugin install elements-of-style@obra-superpowers-marketplace
```

**What you get:**
- `writing-clearly-and-concisely` skill
- Complete 1918 reference text
- All 18 rules for clear, concise writing
- Grammar, punctuation, and composition guidance

**Repository:** https://github.com/obra/the-elements-of-style

---

### Episodic Memory

**Description:** Semantic search for Claude Code conversations across sessions

**Install:**
```bash
/plugin install episodic-memory@obra-superpowers-marketplace
```

**What you get:**
- Remember past discussions, decisions, and patterns across sessions
- Semantic search via local AI embeddings
- Persistent memory between sessions

**Repository:** https://github.com/obra/episodic-memory

---

### Superpowers: Developing for Claude Code

**Description:** Skills and resources for developing Claude Code plugins, skills, MCP servers, and extensions

**Install:**
```bash
/plugin install superpowers-developing-for-claude-code@obra-superpowers-marketplace
```

**What you get:**
- `working-with-claude-code` skill with 42+ official documentation files
- `developing-claude-code-plugins` skill for streamlined development workflows
- Self-update mechanism for documentation
- Complete reference for plugin development, skills, MCP servers, and extensions

**Repository:** https://github.com/obra/superpowers-developing-for-claude-code

---

### Brainstorming

**Description:** Structured brainstorming skill from obra/superpowers for generating, organizing, and evaluating ideas

**Install:**
```bash
/plugin install brainstorming@obra-superpowers-marketplace
```

Or directly:
```bash
npx skills add https://github.com/obra/superpowers --skill brainstorming
```

**What you get:**
- Structured ideation techniques
- Idea generation, organization, and evaluation
- Part of the obra/superpowers core library

**Repository:** https://github.com/obra/superpowers

---

### Double Shot Latte

**Description:** Stop 'Would you like me to continue?' interruptions

**Install:**
```bash
/plugin install double-shot-latte@obra-superpowers-marketplace
```

**What you get:**
- Automatically evaluates whether Claude should continue working
- Claude-judged decision making
- Eliminates unnecessary confirmation prompts

**Repository:** https://github.com/obra/double-shot-latte

---

## Marketplace Structure

```
obra-superpowers-marketplace/
├── .claude-plugin/
│   └── marketplace.json       # Plugin catalog
└── README.md                  # This file
```

## Support

- **Issues**: https://github.com/jmalous/-plugin-marketplace-add-obra-superpowers-marketplace/issues
- **Core Plugin**: https://github.com/obra/superpowers
- **Original Marketplace**: https://github.com/obra/superpowers-marketplace

## License

Marketplace metadata: MIT License

Individual plugins: See respective plugin licenses
