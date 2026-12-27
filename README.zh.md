# Nick Luo

我开发 **DeepSeek Harness（DSH）** 插件：记忆、知识、笔记，以及让智能体长期在你身边工作的其他工具。

在**鲸润科技**，我们把 AI 用进企业真正干活的地方：智能体（鲸能体）、数智化、机器视觉。

[官网](https://www.jraitech.com/) · [English](README.md)

---

## DeepSeek Harness 插件

**DeepSeek Harness** 是桌面端的 AI 智能体工作台。这些插件把它扩展成你自己机器上的个人工作空间——本地文件优先，数据留在本机。

### 记忆与知识

| 插件 | 做什么 |
|---|---|
| [dsh-memory](https://github.com/duzuochaba/dsh-memory) | 跨项目长期记忆：用户画像、分层记忆索引、六个工具，以及一张三维关系图。 |
| [dsh-knowledge](https://github.com/duzuochaba/dsh-knowledge) | 以 Markdown 存结论的知识库，每条带依据与边界；支持保存、召回、学习、审阅与发布。 |
| [dsh-notes-kit](https://github.com/duzuochaba/dsh-notes-kit) | 右栏与浮窗随手记，本机全文搜索会话与文件，中英翻译一键发进对话。 |

### 工作台与洞察

| 插件 | 做什么 |
|---|---|
| [dsh-ai-usage](https://github.com/duzuochaba/dsh-ai-usage) | 把 token 用度拆到会话、项目、模型和时段，折算成钱，并指出该先省哪儿。 |
| [dsh-skill-board](https://github.com/duzuochaba/dsh-skill-board) | 看哪些技能真的被用起来、哪些文档从没被读过。 |
| [dsh-github-board](https://github.com/duzuochaba/dsh-github-board) | 在 DSH 主面板看 GitHub 仓库数据（star、14 天浏览与克隆），发布前先确认再发 Release。 |
| [dsh-resource](https://github.com/duzuochaba/dsh-resource) | 把人与人、人与组织、组织与组织的关系放进一张本地关系网：卡片、关系图和四个智能体工具。 |

### 研发与分发

| 插件 | 做什么 |
|---|---|
| [dsh-craft](https://github.com/duzuochaba/dsh-craft) | 插件联合研发工作台：隔离工作副本、快照、借座模拟，确认后才发布回源插件。 |
| [dsh-plugin-tools](https://github.com/duzuochaba/dsh-plugin-tools) | 在同一局域网的 DSH 节点之间分发插件与技能域——快照、批准与 SHA-256 校验。 |
| [dsh-mermaid-doc](https://github.com/duzuochaba/dsh-mermaid-doc) | 在 DSH 的 Markdown 预览里把 mermaid 代码块直接画成图，运行时全部本地提供。 |

## 安装

每个插件都通过 DeepSeek Harness 的插件管理器安装。例如：

```sh
dsh plugin --profile desktop add github:duzuochaba/dsh-memory
```

把仓库名换成上面任意一个插件即可。每个仓库的 README 里有环境要求、配置与边界；全部插件采用 MIT 协议。
