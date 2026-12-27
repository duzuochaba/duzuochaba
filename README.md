# Nick Luo

I build **DeepSeek Harness (DSH)** plugins — the memory, knowledge, notes and tooling that let an AI agent keep working beside you over time.

At **鲸润科技 (Jingrun Technology)** we apply AI in real businesses: agents, digitalization and machine vision.

[Website](https://www.jraitech.com/) · [简体中文](README.zh.md)

---

## DeepSeek Harness plugins

**DeepSeek Harness** is a desktop harness for AI agents. These plugins extend it into a personal workspace on your own machine — plain files first, data stays local.

### Memory & knowledge

| Plugin | What it does |
|---|---|
| [dsh-memory](https://github.com/duzuochaba/dsh-memory) | Cross-project long-term memory: user profile, tiered index, six tools and a 3D connection graph. |
| [dsh-knowledge](https://github.com/duzuochaba/dsh-knowledge) | A Markdown knowledge base with evidence and boundaries: save, recall, study, review and publish. |
| [dsh-notes-kit](https://github.com/duzuochaba/dsh-notes-kit) | Quick notes, local full-text search across conversations and files, and zh ↔ en translation. |

### Workbench & insight

| Plugin | What it does |
|---|---|
| [dsh-ai-usage](https://github.com/duzuochaba/dsh-ai-usage) | Breaks token usage down by session, project, model and time, turns it into cost, and points at where to spend less. |
| [dsh-skill-board](https://github.com/duzuochaba/dsh-skill-board) | Shows which skills are actually loaded, read and executed — and which documents were never used. |
| [dsh-github-board](https://github.com/duzuochaba/dsh-github-board) | A GitHub repository board in the DSH main panel: stars, 14-day views and clones, and release drafts with explicit confirmation. |
| [dsh-resource](https://github.com/duzuochaba/dsh-resource) | People, organizations and their relations as one local network: cards, a relation graph and four agent tools. |

### Building & sharing

| Plugin | What it does |
|---|---|
| [dsh-craft](https://github.com/duzuochaba/dsh-craft) | A plugin R&D workbench: isolated working copies, snapshots, in-place simulation and publish-back to the source plugin. |
| [dsh-plugin-tools](https://github.com/duzuochaba/dsh-plugin-tools) | Distributes plugins and skill domains between DSH nodes on the same LAN — snapshots, approvals and SHA-256 verification. |
| [dsh-mermaid-doc](https://github.com/duzuochaba/dsh-mermaid-doc) | Renders mermaid code blocks as diagrams inside DSH Markdown previews, with a local runtime. |

## Install

Every plugin installs through the DeepSeek Harness plugin manager. For example:

```sh
dsh plugin --profile desktop add github:duzuochaba/dsh-memory
```

Replace the repository name with any plugin above. Each repository's README covers requirements, configuration and boundaries; all plugins are MIT-licensed.
