# EVR Skills Hub

Shared Agent Skills for the EVR department. This repository is a Claude Code plugin marketplace that ships all of its skills in one plugin: `evr-skills-hub`.

## Install and Update

With Claude Code and Git installed, run these commands once. The plugin is installed for the current user by default; no manual clone or per-skill installation is needed.

```bash
claude plugin marketplace add yufengbosch/EVR-Skills-Hub
claude plugin install evr-skills-hub@evr-skills-hub
```

Without GitHub SSH, use `https://github.com/yufengbosch/EVR-Skills-Hub.git` as the marketplace source in the first command. For a private repository, installation and updates require read access and Git credentials that work without an interactive prompt.

If you installed a version before `0.5.0`, remove the previous EVR marketplace under `/plugin` > **Marketplaces**, then run the installation commands above. Both the marketplace and plugin IDs changed, so updating the old installation will not migrate it. Update any saved skill commands to use the `/evr-skills-hub:` prefix.

To update all skills together:

```bash
claude plugin marketplace update evr-skills-hub
claude plugin update evr-skills-hub@evr-skills-hub
```

Start a new Claude Code session or run `/reload-plugins` in the current one. To opt into automatic updates, open `/plugin`, go to **Marketplaces**, and enable auto-update for `evr-skills-hub`. It is off by default for custom marketplaces.

## Included Skills

| Skill | Use it to | Claude Code command |
| --- | --- | --- |
| [docx](skills/docx/SKILL.md) | Create, edit, and review Microsoft Word documents. | `/evr-skills-hub:docx` |
| [pptx](skills/pptx/SKILL.md) | Read, create, and edit PowerPoint presentations. | `/evr-skills-hub:pptx` |
| [xlsx](skills/xlsx/SKILL.md) | Create and edit Excel workbooks, clean tabular data, and build formulas and charts. | `/evr-skills-hub:xlsx` |
| [pdf](skills/pdf/SKILL.md) | Extract text and tables, merge or split PDFs, fill forms, and run OCR. | `/evr-skills-hub:pdf` |
| [meeting-notes](skills/meeting-notes/SKILL.md) | Turn meeting records into minutes, decisions, and action items. | `/evr-skills-hub:meeting-notes` |
| [skill-creator](skills/skill-creator/SKILL.md) | Create and revise skills, evaluate their outputs, and optimize when they trigger. | `/evr-skills-hub:skill-creator` |
| [claude-automation-recommender](skills/claude-automation-recommender/SKILL.md) | Recommend existing skills and custom skill ideas based on a project. | `/evr-skills-hub:claude-automation-recommender` |

For project-specific suggestions, ask the automation recommender: "Recommend skills for this project. Focus on skills only and do not install anything." The recommender can also suggest plugins, hooks, subagents, and MCP servers. It does not install its recommendations or modify project files.

Installing the plugin provides the skill instructions and bundled helpers, not their runtime dependencies. Some Office workflows require Python packages, Node.js packages, LibreOffice, or other command-line tools. Some PDF workflows require additional Python packages or tools such as Poppler and Tesseract. Skill Creator's evaluation helpers use Python, and trigger optimization also requires a working `claude` CLI. Follow the relevant skill's instructions and check which tools are available on your machine.

## Add Skills and Release

1. Put each skill in `skills/<skill-name>/SKILL.md` and keep its scripts, templates, and other resources in the same skill directory. The YAML frontmatter must include a `name` matching the directory (lowercase letters, digits, and hyphens) and a `description` that explains what the skill does and when to use it. Do not commit credentials, confidential documents, or real business data as examples.
2. The plugin discovers skills under `skills/` automatically. There is no need to change the [marketplace manifest](.claude-plugin/marketplace.json) or register individual paths. Update the skills table and bump `version` in the [plugin manifest](.claude-plugin/plugin.json) for each release so existing installs do not keep using the cached copy.
3. Run these checks from the repository root and try the plugin locally. Then commit and push the reviewed changes to the default branch. Teammates can update the plugin without adding the marketplace again.

```bash
claude plugin validate . --strict
claude plugin validate ./.claude-plugin/plugin.json --strict
claude plugin validate ./skills --strict
claude --plugin-dir .
```