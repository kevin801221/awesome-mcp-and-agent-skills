<div align="center">

# 🌟 Awesome MCP & Agent Skills
### 🚀 2026 年 AI Agent 利器大全 🚀

![Stars](https://img.shields.io/github/stars/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=yellow)
![Forks](https://img.shields.io/github/forks/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=blue)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)
![Awesome](https://img.shields.io/badge/Awesome-%F0%9F%94%A5-ff69b4?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-April_2026-brightgreen?style=for-the-badge)

**[English](README.md)** · **[繁體中文](README.zh-TW.md)**

> 🪄 *「把 AI 从聊天机器人,变成你的全能副驾驶」*

*这份清单会随着生态演进持续更新;我也在边学边整理,希望方便大家一起认识 MCP 与 Agent Skills。*

</div>

---

## 🎬 为什么是这份清单?

2024 年 11 月 MCP 诞生,2025 年全球 AI 工具疯狂接入,到了 **2026 年**,MCP 已经从 Linux Foundation 的开放标准、变成 AI Agent 的「USB-C 接口」🔌。同时,Anthropic 在 2025 年 10 月推出 **Agent Skills**,Simon Willison 直言:

> 💣 *「Skills 可能比 MCP 还重要。」*

这份清单帮你一次理清:

- 🆕 **最新**:涵盖 2026 年 1 月 MCP Apps 发布的所有合作伙伴
- 🎯 **精选**:只收录我们自己在 production 用过、靠谱的
- 🧭 **好找**:按场景分类,快速定位
- 🔥 **实战**:附带安装命令,复制粘贴就能用

---

## 📖 目录

- [🧠 什么是 MCP?](#-什么是-mcp)
- [🛠️ 什么是 Agent Skills?](#%EF%B8%8F-什么是-agent-skills)
- [🥊 MCP vs Skills 速览](#-mcp-vs-skills-速览)
- [🔌 MCP Servers 完整分类](#-mcp-servers-完整分类)
- [🧩 Agent Skills 完整分类](#-agent-skills-完整分类)
- [📚 学习资源](#-学习资源)
- [🚀 快速上手](#-快速上手)
- [🤝 贡献指南](#-贡献指南)

---

## 🧠 什么是 MCP?

**Model Context Protocol (MCP)** 是 Anthropic 在 2024 年 11 月开源的标准协议,2025 年 12 月捐赠给 Linux Foundation。一句话:

> 🔌 **MCP = AI 界的 USB-C**

| 特点 | 说明 |
|:---:|---|
| 🎯 | 一次写好,到处能用 |
| 🔐 | 内置权限管控 |
| 🌐 | 1,600+ 个现成 server |
| 🤝 | Claude、ChatGPT、Cursor 通用 |

📍 官网: [modelcontextprotocol.io](https://modelcontextprotocol.io)

---

## 🛠️ 什么是 Agent Skills?

**Agent Skills** 是 Anthropic 2025 年 10 月推出的新模式。一个 Skill 就是一个文件夹,里面有 `SKILL.md`(教 AI 怎么做这件事)以及脚本、模板。

**杀手锏是 Progressive Disclosure(渐进式披露)**:

- ⚡ 每个 skill 只占几十个 token 做 metadata
- 🎯 只有真正要用时才加载完整内容
- 💰 省 context、省钱、省时间

```markdown
---
name: contract-reviewer
description: Reviews legal contracts and flags risks. Use when user uploads a contract.
---
# Contract Review Playbook
步骤 1:提取合约关键条款...
```

就这么简单,但**跨所有 AI 工具通用** — Claude Code、Cursor、Gemini CLI、Codex、GitHub Copilot 都支持 `SKILL.md`。

---

## 🥊 MCP vs Skills 速览

| | 🔌 **MCP** | 🧩 **Skills** |
|---|---|---|
| **本质** | 协议(Protocol) | 指令文件夹 |
| **负责** | 连接工具和数据 | 教 AI 怎么做事 |
| **比喻** | USB-C 线 | 食谱卡 |
| **需要写代码?** | 要 | 不用(只要 Markdown) |
| **什么时候用** | 要调用外部 API | 要 AI 遵循特定流程 |

💡 **最佳组合**: MCP 做连接,Skills 做流程 = 🚀

---

## 🔌 MCP Servers 完整分类

### 🏢 官方 & 企业级

> 🆕 *2026 年 1 月 Anthropic 宣布 **MCP Apps**,6 家企业同时加入官方阵营!*

| Server | 说明 | 链接 |
|---|---|:---:|
| 🟣 **Asana** | 任务管理、项目追踪 | [🔗](https://mcp.asana.com/sse) |
| 🔵 **Salesforce** | CRM 客户数据整合 | [🔗](https://github.com/salesforce/mcp) |
| 📦 **Box** | 企业文件存储 | [🔗](https://github.com/box/mcp) |
| 📊 **Amplitude** | 产品数据分析 | [🔗](https://github.com/amplitude/mcp) |
| 🔬 **Hex** | 数据科学 notebook | [🔗](https://hex.tech) |
| 🧱 **Clay** | 销售数据丰富化 | [🔗](https://clay.com) |

### 👨‍💻 开发者工具

| Server | 说明 |
|---|---|
| 🐙 **GitHub MCP** | 管理 repo、PR、Issue,Claude 的好搭档 |
| 🦊 **GitLab MCP** | GitLab CI/CD 全套整合 |
| 🎯 **Linear MCP** | 现代化项目管理 |
| 📝 **Jira MCP** | 老牌但强大的 issue 追踪 |
| 🌲 **Sentry MCP** | 错误追踪、AI 自动分析 bug |
| 📦 **npm / PyPI MCP** | 包查询与版本管理 |
| 🐳 **Docker MCP** | 容器操作,AI 帮你 debug 容器 |
| ⚙️ **Zapier MCP** | 7,000+ 应用串联 |

### 💾 数据库 & 存储

| Server | 说明 |
|---|---|
| 🐘 **PostgreSQL** | 安全查询 Postgres,schema 内省 |
| 🍃 **MongoDB** | 文档数据库交互 |
| 🚀 **Supabase** | Postgres + Auth + Storage 一站式 |
| 🗃️ **SQLite** | 本地小型数据库 (官方 reference) |
| 🔥 **Redis MCP** | 缓存查询 & 操作 |
| 🌐 **Neo4j MCP** | 知识图谱查询 (法务、推荐系统等场景) |
| ☁️ **AWS S3** | 云端文件操作 |
| 💿 **DBHub** | 一个 server 打通所有 SQL 数据库 |

### 📬 生产力 & 沟通

| Server | 说明 |
|---|---|
| 💬 **Slack** | 读消息、发通知、管理频道 |
| 📧 **Gmail** | 收发邮件、搜索、自动分类 |
| 📅 **Google Calendar** | 会议安排、冲突检测 |
| 📄 **Google Drive** | 文档、表格、幻灯片全覆盖 |
| 📝 **Notion** | 知识库整合利器 |
| 🎯 **ClickUp** | 任务 + 文档 + 白板 |

### 🌐 搜索 & 浏览

| Server | 说明 |
|---|---|
| 🔍 **Brave Search** | 隐私优先的网络搜索 |
| 🕷️ **Puppeteer** | 浏览器自动化 |
| 🎭 **Playwright** | 跨浏览器测试利器 |
| 🤖 **AgentQL** | 从网页抽取结构化数据 |

### 🎨 设计 & 创作

| Server | 说明 |
|---|---|
| 🎨 **Figma MCP** | 直接读取 Figma 设计稿 |
| ✨ **21st.dev Magic** | AI 生成精美 UI 组件 |
| 🎵 **Ableton Live** | 用 prompt 做音乐 (认真的) |
| 🖼️ **Cloudinary** | 图片/视频上传与 CDN |

### 💰 商业 & 金融

| Server | 说明 |
|---|---|
| 💳 **Stripe MCP** | 支付、订阅管理 |
| 📈 **AlphaVantage** | 股票市场数据 |
| 🧾 **Adfin** | 发票与对账 |

---

## 🧩 Agent Skills 完整分类

> 📦 所有 Skills 格式都是 `SKILL.md`,跨 Claude Code / Cursor / Gemini CLI / Codex 通用!

### 🏆 官方 Anthropic Skills

| Skill | 说明 |
|---|---|
| 🎨 **frontend-design** | 打破 AI「紫色渐变+Inter 字体」的魔咒 (277K+ 安装) |
| 📄 **docx / pdf / pptx / xlsx** | 文档创建利器,Claude 的文档流水线 |
| 🔧 **mcp-builder** | 教 AI 怎么写 MCP server (套娃) |
| 🎭 **webapp-testing** | Playwright 自动测试 |
| 📣 **brand-guidelines** | 品牌风格自动套用 |
| 🧘 **simplify** | 代码自动简化与重构 |
| 🎨 **web-artifacts-builder** | 构建复杂 React + Tailwind artifact |
| 📝 **skill-creator** | 教你怎样做 skill 的 meta skill |

### 🏢 企业官方

| 来源 | Skill | 说明 |
|---|---|---|
| 🤖 **OpenAI** | cloudflare-deploy, develop-web-game, doc | Codex 官方 skills |
| ▲ **Vercel Labs** | react-best-practices, web-design-guidelines | React 最佳实践 |
| 🚀 **Supabase** | postgres-best-practices | Postgres 最佳实践 |
| 🪟 **Microsoft** | Azure, Bot Framework, Cognitive Services | Azure 全家桶 |
| 🎬 **Remotion** | 28 条视频制作规则 | 用 React 做视频 |

### 👨‍💻 开发工作流

| Skill | 说明 |
|---|---|
| ✅ **lint-and-validate** | 自动 lint + 验证 |
| 🔀 **create-pr** | 一键生成 PR (含描述) |
| 📐 **api-design-principles** | API 设计最佳实践 |
| 🧪 **test-generator** | 自动生成测试 |
| 🔒 **security-audit** | CodeQL/Semgrep 安全扫描 |
| 📊 **concise-planning** | OpenAI 官方任务规划 skill |

### 📚 知识工作

| Skill | 说明 |
|---|---|
| 📝 **internal-comms** | 写状态报告、通讯、FAQ |
| 🔎 **valyu** | 连接 36+ 专业数据源 (SEC、PubMed、FRED) |
| 📖 **skill-seekers** | 把任意文档网站变成 Skill |
| 🧠 **agent-memory** | 给 agent 加记忆 |

### 🎯 角色导向套装

来自 **Antigravity Awesome Skills** (1,370+ skills, 22K+ stars):

| 套装 | 包含 |
|---|---|
| 🧙 **Web Wizard** | frontend-design + api-design + lint-and-validate + create-pr |
| 🔬 **Data Scientist** | jupyter + pandas + viz + ml-pipeline |
| 🛡️ **Security Engineer** | codeql + semgrep + audit + secret-scan |
| 📱 **Mobile Dev** | react-native + flutter + ios + android |

---

## 📚 学习资源

### 📖 必读文章

| 标题 | 作者 |
|---|---|
| 🔥 [Claude Skills are awesome, maybe a bigger deal than MCP](https://simonwillison.net/2025/Oct/16/claude-skills/) | Simon Willison |
| 📘 [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering) | Anthropic Engineering |
| ⚡ [Code Execution with MCP: Building More Efficient Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic Engineering |
| 🥊 [Claude Skills vs MCP: Complete Guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Anthropic Docs |

### 🎓 官方课程

- 🏫 [Introduction to MCP (Anthropic Academy)](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
- 📘 [Claude Code Docs - Skills](https://code.claude.com/docs/en/skills)
- 🧑‍🏫 [Agent Skills Cookbook](https://github.com/anthropics/skills)

### 🌟 相关 Awesome Lists

- ⭐ [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 官方 skills
- ⭐ [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — 官方 MCP servers
- ⭐ [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Claude Code 生态
- ⭐ [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — Claude Skills 专题
- ⭐ [skillmatic-ai/awesome-agent-skills](https://github.com/skillmatic-ai/awesome-agent-skills) — Agent Skills 大本营
- ⭐ [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) — 1,370+ skills 一键安装

---

## 🚀 快速上手

### ① 安装 MCP Server (以 GitHub 为例)

```bash
# Claude Code 用户
claude mcp add github -- npx -y @modelcontextprotocol/server-github

# 加入环境变量
claude mcp add github -e GITHUB_TOKEN=ghp_xxx -- npx -y @modelcontextprotocol/server-github

# 确认安装成功
claude mcp list
```

### ② 安装 Agent Skill

```bash
# 安装单个官方 skill
npx skills add anthropics/skills --skill frontend-design

# 一次安装 1,370+ skills (核弹级)
npx antigravity-awesome-skills --claude

# 列出已安装
npx skills list
```

### ③ 手写一个 Skill (30 秒教程)

```bash
mkdir -p ~/.claude/skills/my-reviewer
cat > ~/.claude/skills/my-reviewer/SKILL.md << 'EOF'
---
name: my-reviewer
description: Reviews code clearly. Use when user asks for code review.
---
# My Code Reviewer
1. 先用中文摘要这段代码在做什么
2. 指出 3 个可以改进的点
3. 给出具体的修改建议
EOF
```

搞定!下次在 Claude Code 里输入 `/my-reviewer` 就能用了 🎉

---

## 🤝 贡献指南

欢迎 PR!但请遵守以下规则,让这份清单保持高质量 💎

### ✅ 可以收录的

- 🏆 在 production 真实用过的 MCP server / Skill
- 📝 有完整文档、可复现的安装步骤
- 🔒 没有已知安全问题
- 🆕 2025 年后仍在维护(最后 commit 在 6 个月内)

### ❌ 不收录的

- 🤖 AI 乱生成、未实测的 server
- 💀 超过半年没更新
- 🪲 有明显安全疑虑
- 📛 只是把别人的 repo 改名

### 📝 PR 模板

```markdown
## 新增项目
- **名称**:
- **分类**:
- **一句话说明**:
- **你在哪个项目用过**:
- **链接**:
```

---

## ⚠️ 安全提醒

> 🚨 Skills 可以执行任意代码,MCP servers 可以访问数据。**务必只使用可信来源!**

安装前请:

- ✅ 阅读源代码
- ✅ 检查 network 调用
- ✅ 确认权限范围
- ✅ 来自官方或知名作者

---

## 📜 License

MIT © 2026 — 欢迎自由使用、改写与贡献。

---

<div align="center">

## 💖 一起学、一起建设

**我会跟着工具与文档变化持续修订这份清单;若有勘误、补充或想推荐的项目,欢迎开 PR 或讨论。**

### 🍴 Fork · 📣 转发 · 🤝 贡献

**由社区打造,为社区而生**

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/awesome-mcp-skills&type=Date)](https://star-history.com/#your-username/awesome-mcp-skills&Date)

---

*最后更新: **2026 年 4 月** · 下一次大更新: MCP Apps v2 发布时*

**🚀 May the context be with you. 🚀**

</div>
