<div align="center">

# 🌟 Awesome MCP & Agent Skills
### 🚀 The Ultimate Collection of MCP Servers & Agent Skills (2026) 🚀

![Stars](https://img.shields.io/github/stars/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=yellow)
![Forks](https://img.shields.io/github/forks/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=blue)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)
![Awesome](https://img.shields.io/badge/Awesome-%F0%9F%94%A5-ff69b4?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-April_2026-brightgreen?style=for-the-badge)

**[繁體中文](README.zh-TW.md)** · **[简体中文](README.zh-CN.md)**

> 🪄 *"Turn your AI from a chatbot into a full-stack copilot."*

*This list is revised as the ecosystem moves — I learn, curate, and update it over time. Hope it helps you explore MCP and Agent Skills alongside the community.*

</div>

---

## 🎬 Why This List?

MCP was born in November 2024. By 2025, every major AI tool adopted it. In **2026**, MCP is officially the "USB-C for AI" 🔌 — donated to the Linux Foundation, adopted by OpenAI, Google, and pretty much everyone else. Meanwhile, Anthropic dropped the **Agent Skills** bomb in October 2025, and Simon Willison famously said:

> 💣 *"Skills might be a bigger deal than MCP."*

This list helps you cut through the noise:

- 🆕 **Fresh**: Covers all MCP Apps launch partners from Jan 2026
- 🎯 **Curated**: Only the ones we actually use in production
- 🧭 **Searchable**: Organized by use case
- 🔥 **Battle-tested**: Copy-paste install commands included

---

## 📖 Table of Contents

- [🧠 What is MCP?](#-what-is-mcp)
- [🛠️ What are Agent Skills?](#%EF%B8%8F-what-are-agent-skills)
- [🥊 MCP vs Skills — TL;DR](#-mcp-vs-skills--tldr)
- [🔌 MCP Servers by Category](#-mcp-servers-by-category)
- [🧩 Agent Skills by Category](#-agent-skills-by-category)
- [📚 Learning Resources](#-learning-resources)
- [🚀 Quick Start](#-quick-start)
- [🤝 Contributing](#-contributing)

---

## 🧠 What is MCP?

**Model Context Protocol (MCP)** is the open standard Anthropic released in November 2024; it was donated to the Linux Foundation in December 2025. In one line:

> 🔌 **MCP = USB-C for AI**

| Feature | Description |
|:---:|---|
| 🎯 | Write once, run everywhere |
| 🔐 | Built-in permission control |
| 🌐 | 1,600+ ready-to-use servers |
| 🤝 | Works with Claude, ChatGPT, Cursor |

📍 Official: [modelcontextprotocol.io](https://modelcontextprotocol.io)

---

## 🛠️ What are Agent Skills?

**Agent Skills** is a pattern Anthropic introduced in October 2025. A skill is a folder with `SKILL.md` (teaching the AI how to do the task) plus scripts and templates.

**The killer feature is Progressive Disclosure:**

- ⚡ Each skill uses only a few dozen tokens for metadata
- 🎯 Full content loads only when actually needed
- 💰 Saves context, money, and time

```markdown
---
name: contract-reviewer
description: Reviews legal contracts and flags risks. Use when user uploads a contract.
---
# Contract Review Playbook
Step 1: Extract key clauses...
```

It is that simple — and **works across AI tools**: Claude Code, Cursor, Gemini CLI, Codex, GitHub Copilot all consume `SKILL.md`.

---

## 🥊 MCP vs Skills — TL;DR

| | 🔌 **MCP** | 🧩 **Skills** |
|---|---|---|
| **Nature** | Protocol | Instruction folder |
| **For** | Connect tools & data | Teach AI how to do things |
| **Analogy** | USB-C cable | Recipe card |
| **Code?** | Yes | No (just Markdown) |
| **When** | Call external APIs | Follow a specific workflow |

💡 **Best combo**: MCP for connections, Skills for workflows = 🚀

---

## 🔌 MCP Servers by Category

### 🏢 Official & Enterprise

> 🆕 *In January 2026 Anthropic announced **MCP Apps** — six enterprises joined the official lineup at once!*

| Server | Description | Link |
|---|---|:---:|
| 🟣 **Asana** | Task & project management | [🔗](https://mcp.asana.com/sse) |
| 🔵 **Salesforce** | CRM data integration | [🔗](https://github.com/salesforce/mcp) |
| 📦 **Box** | Enterprise file storage | [🔗](https://github.com/box/mcp) |
| 📊 **Amplitude** | Product analytics | [🔗](https://github.com/amplitude/mcp) |
| 🔬 **Hex** | Data science notebooks | [🔗](https://hex.tech) |
| 🧱 **Clay** | Sales enrichment | [🔗](https://clay.com) |

### 👨‍💻 Developer Tools

| Server | Description |
|---|---|
| 🐙 **GitHub MCP** | Repos, PRs, issues — Claude's best friend |
| 🦊 **GitLab MCP** | Full GitLab CI/CD integration |
| 🎯 **Linear MCP** | Modern project tracker |
| 📝 **Jira MCP** | Old-school but powerful |
| 🌲 **Sentry MCP** | Error tracking with AI triage |
| 📦 **npm / PyPI MCP** | Package search & version mgmt |
| 🐳 **Docker MCP** | Container ops & debugging |
| ⚙️ **Zapier MCP** | 7,000+ app integrations |

### 💾 Database & Storage

| Server | Description |
|---|---|
| 🐘 **PostgreSQL** | Secure Postgres queries with schema inspection |
| 🍃 **MongoDB** | NoSQL document database |
| 🚀 **Supabase** | Postgres + Auth + Storage, all-in-one |
| 🗃️ **SQLite** | Local DB (official reference) |
| 🔥 **Redis MCP** | Cache queries & operations |
| 🌐 **Neo4j MCP** | Knowledge graph queries |
| ☁️ **AWS S3** | Cloud file operations |
| 💿 **DBHub** | One server for all SQL databases |

### 📬 Productivity & Communication

| Server | Description |
|---|---|
| 💬 **Slack** | Read, post, manage channels |
| 📧 **Gmail** | Read, send, triage emails |
| 📅 **Google Calendar** | Schedule & conflict detection |
| 📄 **Google Drive** | Docs, Sheets, Slides — all of it |
| 📝 **Notion** | The king of knowledge base integration |
| 🎯 **ClickUp** | Tasks + docs + whiteboards |

### 🌐 Search & Browse

| Server | Description |
|---|---|
| 🔍 **Brave Search** | Privacy-first web search |
| 🕷️ **Puppeteer** | Browser automation |
| 🎭 **Playwright** | Cross-browser testing champion |
| 🤖 **AgentQL** | Structured data from web pages |

### 🎨 Design & Creative

| Server | Description |
|---|---|
| 🎨 **Figma MCP** | Read Figma designs directly |
| ✨ **21st.dev Magic** | AI-generated UI components |
| 🎵 **Ableton Live** | Make music with prompts (seriously) |
| 🖼️ **Cloudinary** | Image/video upload & CDN |

### 💰 Business & Finance

| Server | Description |
|---|---|
| 💳 **Stripe MCP** | Payments & subscriptions |
| 📈 **AlphaVantage** | Stock market data |
| 🧾 **Adfin** | Invoicing & reconciliation |

---

## 🧩 Agent Skills by Category

> 📦 All skills use the universal `SKILL.md` format — works across Claude Code, Cursor, Gemini CLI, Codex.

### 🏆 Official Anthropic Skills

| Skill | Description |
|---|---|
| 🎨 **frontend-design** | Breaks AI's "purple gradient + Inter" curse (277K+ installs) |
| 📄 **docx / pdf / pptx / xlsx** | Document creation — Claude's document factory |
| 🔧 **mcp-builder** | Teaches AI to build MCP servers (meta!) |
| 🎭 **webapp-testing** | Automated Playwright testing |
| 📣 **brand-guidelines** | Auto-apply brand styles |
| 🧘 **simplify** | Code simplification & refactor |
| 🎨 **web-artifacts-builder** | Build complex React + Tailwind artifacts |
| 📝 **skill-creator** | The meta-skill for making skills |

### 🏢 Enterprise Official

| Source | Skill | Notes |
|---|---|---|
| 🤖 **OpenAI** | cloudflare-deploy, develop-web-game, doc | Official Codex skills |
| ▲ **Vercel Labs** | react-best-practices, web-design-guidelines | React best practices |
| 🚀 **Supabase** | postgres-best-practices | Postgres best practices |
| 🪟 **Microsoft** | Azure, Bot Framework, Cognitive Services | Azure suite |
| 🎬 **Remotion** | 28 video creation rules | Video in React |

### 👨‍💻 Development Workflow

| Skill | Description |
|---|---|
| ✅ **lint-and-validate** | Auto lint & validate |
| 🔀 **create-pr** | One-click PR with description |
| 📐 **api-design-principles** | API design best practices |
| 🧪 **test-generator** | Auto test generation |
| 🔒 **security-audit** | Security scan with CodeQL/Semgrep |
| 📊 **concise-planning** | OpenAI's official planning skill |

### 📚 Knowledge Work

| Skill | Description |
|---|---|
| 📝 **internal-comms** | Status reports, comms, FAQs |
| 🔎 **valyu** | 36+ data sources (SEC, PubMed, FRED) |
| 📖 **skill-seekers** | Turn docs websites into skills |
| 🧠 **agent-memory** | Give agents memory |

### 🎯 Role-based Bundles

From **Antigravity Awesome Skills** (1,370+ skills, 22K+ stars):

| Bundle | Includes |
|---|---|
| 🧙 **Web Wizard** | frontend-design + api-design + lint-and-validate + create-pr |
| 🔬 **Data Scientist** | jupyter + pandas + viz + ml-pipeline |
| 🛡️ **Security Engineer** | codeql + semgrep + audit + secret-scan |
| 📱 **Mobile Dev** | react-native + flutter + ios + android |

---

## 📚 Learning Resources

### 📖 Must-Read Articles

| Title | Author |
|---|---|
| 🔥 [Claude Skills are awesome, maybe a bigger deal than MCP](https://simonwillison.net/2025/Oct/16/claude-skills/) | Simon Willison |
| 📘 [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering) | Anthropic Engineering |
| ⚡ [Code Execution with MCP: Building More Efficient Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic Engineering |
| 🥊 [Claude Skills vs MCP: Complete Guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Anthropic Docs |

### 🎓 Official Courses

- 🏫 [Introduction to MCP (Anthropic Academy)](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
- 📘 [Claude Code Docs - Skills](https://code.claude.com/docs/en/skills)
- 🧑‍🏫 [Agent Skills Cookbook](https://github.com/anthropics/skills)

### 🌟 Related Awesome Lists

- ⭐ [anthropics/skills](https://github.com/anthropics/skills) — Official Anthropic skills
- ⭐ [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Official MCP servers
- ⭐ [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Claude Code ecosystem
- ⭐ [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — Claude Skills focused
- ⭐ [skillmatic-ai/awesome-agent-skills](https://github.com/skillmatic-ai/awesome-agent-skills) — Agent Skills hub
- ⭐ [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) — 1,370+ skills, one-shot install

---

## 🚀 Quick Start

### ① Install an MCP Server (GitHub example)

```bash
# Claude Code
claude mcp add github -- npx -y @modelcontextprotocol/server-github

# With env vars
claude mcp add github -e GITHUB_TOKEN=ghp_xxx -- npx -y @modelcontextprotocol/server-github

# Verify
claude mcp list
```

### ② Install an Agent Skill

```bash
# Single official skill
npx skills add anthropics/skills --skill frontend-design

# Install 1,370+ skills (nuclear option)
npx antigravity-awesome-skills --claude

# List installed
npx skills list
```

### ③ Hand-write a Skill (30-second tutorial)

```bash
mkdir -p ~/.claude/skills/my-reviewer
cat > ~/.claude/skills/my-reviewer/SKILL.md << 'EOF'
---
name: my-reviewer
description: Reviews code with a clear structure. Use when user asks for code review.
---
# My Code Reviewer
1. Summarize what the code does
2. List 3 improvement opportunities
3. Give concrete change suggestions
EOF
```

Done! In Claude Code, use `/my-reviewer` 🎉

---

## 🤝 Contributing

We welcome PRs! Follow these rules to keep quality high 💎

### ✅ What we accept

- 🏆 MCP servers / Skills you actually used in production
- 📝 Solid docs and reproducible install steps
- 🔒 No known security issues
- 🆕 Maintained after 2025 (last commit within 6 months)

### ❌ What we reject

- 🤖 AI slop, untested servers
- 💀 No updates for 6+ months
- 🪲 Obvious security concerns
- 📛 Renamed forks of someone else's repo

### 📝 PR template

```markdown
## New entry
- **Name**:
- **Category**:
- **One-liner**:
- **Where you used it**:
- **Link**:
```

---

## ⚠️ Security Warning

> 🚨 Skills can execute arbitrary code. MCP servers can access data. **ONLY use from trusted sources!**

Before installing:

- ✅ Read the source
- ✅ Check network calls
- ✅ Review permissions
- ✅ Prefer official or known authors

---

## 📜 License

MIT © 2026 — Free to use and fork; contributions welcome.

---

<div align="center">

## 💖 Learn and build together

**I keep this curated as tools and docs change — corrections, additions, and discussion are welcome.**

### 🍴 Fork · 📣 Share · 🤝 Contribute

**Made with ❤️ by the community, for the community**

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/awesome-mcp-skills&type=Date)](https://star-history.com/#your-username/awesome-mcp-skills&Date)

---

*Last updated: **April 2026** · Next big update: when MCP Apps v2 ships*

**🚀 May the context be with you. 🚀**

</div>
