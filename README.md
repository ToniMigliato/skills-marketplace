# hubmator-skills — Claude Code Plugin Marketplace

> **These plugins are a set of skills for testing.**

This repository is a [Claude Code](https://code.claude.com) plugin marketplace. It packages a collection of Agent Skills that can be installed directly into Claude Code.

---

## Install

In Claude Code, run:

```
/plugin install https://raw.githubusercontent.com/ToniMigliato/skills-marketplace/main/marketplace.json
```

Or load locally for development/testing:

```bash
claude --plugin-dir ./skills-marketplace
```

---

## Available Skills

All skills are namespaced under `hubmator-skills:`.

| Skill | Command | Description |
|-------|---------|-------------|
| greet | `/hubmator-skills:greet` | Greet the user with a friendly hello message. |
| joke | `/hubmator-skills:joke` | Tell the user a short, clean joke. |
| summarize | `/hubmator-skills:summarize` | Summarize the provided text in 3 bullet points or less. |

### Usage Examples

```
# Run a specific skill
/hubmator-skills:<skill-name>

# Pass arguments to a skill
/hubmator-skills:<skill-name> your arguments here

# See all available skills
/help
```

---

## Repository Structure

```
./
├── .claude-plugin/
│   └── plugin.json       ← Plugin manifest
├── skills/
│   ├── greet/
│   │   └── SKILL.md
│   ├── joke/
│   │   └── SKILL.md
│   └── summarize/
│       └── SKILL.md
├── marketplace.json       ← Machine-readable marketplace index
└── README.md              ← This file
```

---

## Author

**Toni**

- GitHub: [@ToniMigliato](https://github.com/ToniMigliato)
- Marketplace repo: [skills-marketplace](https://github.com/ToniMigliato/skills-marketplace)

---

## Updating

When new skills are added or existing ones are updated, pull the latest version and reload:

```bash
# If installed via marketplace URL, Claude Code handles updates automatically.
# For local development:
git pull
# Then inside Claude Code:
/reload-plugins
```

---

## License

MIT — see [LICENSE](LICENSE) for details.
