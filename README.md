# EVR-Department-Skills

Shared Agent Skills for the EVR department. This repository is a Claude Code plugin marketplace that ships all of its skills in one plugin: `evr-department-skills`.

## Install and Update

With Claude Code and Git installed, run these commands once. The plugin is installed for the current user by default; no manual clone or per-skill installation is needed.

```bash
claude plugin marketplace add yufengbosch/EVR-Department-Skills
claude plugin install evr-department-skills@evr-department
```

Without GitHub SSH, use `https://github.com/yufengbosch/EVR-Department-Skills.git` as the marketplace source in the first command. For a private repository, installation and updates require read access and Git credentials that work without an interactive prompt.

To update all skills together:

```bash
claude plugin marketplace update evr-department
claude plugin update evr-department-skills@evr-department
```

Start a new Claude Code session or run `/reload-plugins` in the current one. To opt into automatic updates, open `/plugin`, go to **Marketplaces**, and enable auto-update for `evr-department`. It is off by default for custom marketplaces.

## Included Skills

| Skill | Use it to | Claude Code command |
| --- | --- | --- |
| [docx](skills/docx/SKILL.md) | Create, edit, and review Microsoft Word documents. | `/evr-department-skills:docx` |
| [pptx](skills/pptx/SKILL.md) | Read, create, and edit PowerPoint presentations. | `/evr-department-skills:pptx` |
| [xlsx](skills/xlsx/SKILL.md) | Create and edit Excel workbooks, clean tabular data, and build formulas and charts. | `/evr-department-skills:xlsx` |
| [data-analysis](skills/data-analysis/SKILL.md) | Check data quality, compare groups or periods, and summarize findings. | `/evr-department-skills:data-analysis` |
| [meeting-notes](skills/meeting-notes/SKILL.md) | Turn meeting records into minutes, decisions, and action items. | `/evr-department-skills:meeting-notes` |

Installing the plugin provides the skill instructions and bundled helpers, not their runtime dependencies. Some Office workflows require Python packages, Node.js packages, LibreOffice, or other command-line tools. Follow the relevant skill's instructions and check which tools are available on your machine.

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

## Sources and Licenses

The Office skills are unmodified copies from [anthropics/skills at `e4bb5d9`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills). They retain their Apache 2.0 license files: [docx](skills/docx/LICENSE.txt), [pptx](skills/pptx/LICENSE.txt), and [xlsx](skills/xlsx/LICENSE.txt). When updating these skills from upstream, import each complete directory, retain its license and notices, and update this source reference.

The `data-analysis` and `meeting-notes` skills are maintained in this repository. For packaging details, see the [Claude Code marketplace documentation](https://code.claude.com/docs/en/plugin-marketplaces).