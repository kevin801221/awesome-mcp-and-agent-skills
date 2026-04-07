<div align="center">

# 🌟 Awesome MCP & Agent Skills
### 🚀 2026 最ㄍㄧㄥ の AI Agent 神兵利器大全 🚀

![Stars](https://img.shields.io/github/stars/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=yellow)
![Forks](https://img.shields.io/github/forks/your-username/awesome-mcp-skills?style=for-the-badge&logo=github&color=blue)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)
![Awesome](https://img.shields.io/badge/Awesome-%F0%9F%94%A5-ff69b4?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-April_2026-brightgreen?style=for-the-badge)

**[English](README.md)** · **[简体中文](README.zh-CN.md)**

> 🪄 *「把 AI 從聊天機器人,變成你的全能副駕駛」*

*這份清單會隨著生態演進持續更新;我也在邊學邊整理,希望方便大家一起認識 MCP 與 Agent Skills。*

</div>

---

## 🎬 為什麼是這份清單?

2024 年 11 月 MCP 誕生,2025 年全世界 AI 工具瘋狂接入,到了 **2026 年**,MCP 已經從 Linux Foundation 的開放標準、變成 AI Agent 的「USB-C 接頭」🔌。同時,Anthropic 在 2025 年 10 月丟出 **Agent Skills** 這個核彈,Simon Willison 直接說:

> 💣 *「Skills 可能比 MCP 還重要。」*

這份清單幫你一次搞懂:

- 🆕 **最新**:涵蓋 2026 年 1 月 MCP Apps 發佈的所有合作夥伴
- 🎯 **精選**:只收我們自己在 production 用過、不踩雷的
- 🧭 **好找**:照情境分類,三秒鐘找到你要的
- 🔥 **實戰**:附上安裝指令,複製貼上就能用

---

## 📖 目錄

- [🧠 什麼是 MCP?](#-什麼是-mcp)
- [🛠️ 什麼是 Agent Skills?](#%EF%B8%8F-什麼是-agent-skills)
- [🥊 MCP vs Skills 懶人包](#-mcp-vs-skills-懶人包)
- [🔌 MCP Servers 完整分類](#-mcp-servers-完整分類)
- [🧩 Agent Skills 完整分類](#-agent-skills-完整分類)
- [📚 學習資源](#-學習資源)
- [🚀 快速上手](#-快速上手)
- [🤝 貢獻指南](#-貢獻指南)

---

## 🧠 什麼是 MCP?

**Model Context Protocol (MCP)** 是 Anthropic 在 2024 年 11 月開源的標準協議,2025 年 12 月捐給 Linux Foundation。一句話:

> 🔌 **MCP = AI 界的 USB-C**

| 特色 | 說明 |
|:---:|---|
| 🎯 | 一次寫好,到處能用 |
| 🔐 | 內建權限控管 |
| 🌐 | 1,600+ 個現成 server |
| 🤝 | Claude、ChatGPT、Cursor 通吃 |

📍 官網: [modelcontextprotocol.io](https://modelcontextprotocol.io)

---

## 🛠️ 什麼是 Agent Skills?

**Agent Skills** 是 Anthropic 2025 年 10 月推出的新模式。一個 Skill 就是一個資料夾,裡面放 `SKILL.md`(教 AI 怎麼做這件事)加上腳本、範本。

**殺手鐧是 Progressive Disclosure(漸進式揭露)**:

- ⚡ 每個 skill 只佔幾十個 token 做 metadata
- 🎯 只有真的要用時才載入完整內容
- 💰 省 context、省錢、省時間

```markdown
---
name: contract-reviewer
description: Reviews legal contracts and flags risks. Use when user uploads a contract.
---
# Contract Review Playbook
步驟 1:提取合約關鍵條款...
```

就這麼簡單,但**跨所有 AI 工具通用** — Claude Code、Cursor、Gemini CLI、Codex、GitHub Copilot 全都吃 `SKILL.md`。

---

## 🥊 MCP vs Skills 懶人包

| | 🔌 **MCP** | 🧩 **Skills** |
|---|---|---|
| **本質** | 協議(Protocol) | 指令資料夾 |
| **負責** | 連接工具和資料 | 教 AI 怎麼做事 |
| **比喻** | USB-C 線 | 食譜卡 |
| **需要寫程式?** | 要 | 不用(只要 Markdown) |
| **什麼時候用** | 要呼叫外部 API | 要 AI 遵循特定流程 |

💡 **最佳組合**: MCP 做連接,Skills 做流程 = 🚀

---

## 🔌 MCP Servers 完整分類

### 🏢 官方 & 企業級

> 🆕 *2026 年 1 月 Anthropic 宣布 **MCP Apps**,6 家企業同時加入官方陣營!*

| Server | 說明 | 連結 |
|---|---|:---:|
| 🟣 **Asana** | 任務管理、專案追蹤 | [🔗](https://mcp.asana.com/sse) |
| 🔵 **Salesforce** | CRM 客戶資料整合 | [🔗](https://github.com/salesforce/mcp) |
| 📦 **Box** | 企業檔案儲存 | [🔗](https://github.com/box/mcp) |
| 📊 **Amplitude** | 產品數據分析 | [🔗](https://github.com/amplitude/mcp) |
| 🔬 **Hex** | 資料科學 notebook | [🔗](https://hex.tech) |
| 🧱 **Clay** | 銷售資料富化 | [🔗](https://clay.com) |

### 👨‍💻 開發者工具

| Server | 說明 |
|---|---|
| 🐙 **GitHub MCP** | 管理 repo、PR、Issue,Claude 的好基友 |
| 🦊 **GitLab MCP** | GitLab CI/CD 全套整合 |
| 🎯 **Linear MCP** | 現代化專案管理 |
| 📝 **Jira MCP** | 老派但強大的 issue 追蹤 |
| 🌲 **Sentry MCP** | 錯誤追蹤、AI 自動分析 bug |
| 📦 **npm / PyPI MCP** | 套件查詢與版本管理 |
| 🐳 **Docker MCP** | 容器操作,AI 幫你 debug 容器 |
| ⚙️ **Zapier MCP** | 7,000+ 應用程式串接 |

### 💾 資料庫 & 儲存

| Server | 說明 |
|---|---|
| 🐘 **PostgreSQL** | 安全查詢 Postgres,schema 內省 |
| 🍃 **MongoDB** | 文件資料庫互動 |
| 🚀 **Supabase** | Postgres + Auth + Storage 一站式 |
| 🗃️ **SQLite** | 本地小型資料庫 (官方 reference) |
| 🔥 **Redis MCP** | 快取查詢 & 操作 |
| 🌐 **Neo4j MCP** | 知識圖譜查詢 (法律、推薦系統神器) |
| ☁️ **AWS S3** | 雲端檔案操作 |
| 💿 **DBHub** | 一個 server 打通所有 SQL 資料庫 |

### 📬 生產力 & 溝通

| Server | 說明 |
|---|---|
| 💬 **Slack** | 讀訊息、發通知、管理頻道 |
| 📧 **Gmail** | 收發信、搜信、自動分類 |
| 📅 **Google Calendar** | 會議安排、衝突偵測 |
| 📄 **Google Drive** | 文件、表單、簡報全吃 |
| 📝 **Notion** | 知識庫整合的王者 |
| 🎯 **ClickUp** | 任務 + 文件 + 白板 |

### 🌐 搜尋 & 瀏覽

| Server | 說明 |
|---|---|
| 🔍 **Brave Search** | 隱私保護的網路搜尋 |
| 🕷️ **Puppeteer** | 瀏覽器自動化 |
| 🎭 **Playwright** | 跨瀏覽器測試神器 |
| 🤖 **AgentQL** | 從網頁抽取結構化資料 |

### 🎨 設計 & 創作

| Server | 說明 |
|---|---|
| 🎨 **Figma MCP** | 直接讀 Figma 設計稿 |
| ✨ **21st.dev Magic** | AI 生成精美 UI 元件 |
| 🎵 **Ableton Live** | 用 prompt 做音樂 (認真的) |
| 🖼️ **Cloudinary** | 圖片/影片上傳與 CDN |

### 💰 商業 & 金融

| Server | 說明 |
|---|---|
| 💳 **Stripe MCP** | 金流、訂閱管理 |
| 📈 **AlphaVantage** | 股票市場資料 |
| 🧾 **Adfin** | 發票與對帳 |

---

## 🧩 Agent Skills 完整分類

> 📦 所有 Skills 格式都是 `SKILL.md`,跨 Claude Code / Cursor / Gemini CLI / Codex 通用!

### 🏆 官方 Anthropic Skills

| Skill | 說明 |
|---|---|
| 🎨 **frontend-design** | 打破 AI「紫色漸層+Inter 字型」的詛咒 (277K+ 安裝) |
| 📄 **docx / pdf / pptx / xlsx** | 文件建立神器,Claude 的文件生產線 |
| 🔧 **mcp-builder** | 教 AI 怎麼寫 MCP server (套娃) |
| 🎭 **webapp-testing** | Playwright 自動測試 |
| 📣 **brand-guidelines** | 品牌風格自動套用 |
| 🧘 **simplify** | 程式碼自動簡化與重構 |
| 🎨 **web-artifacts-builder** | 做複雜 React + Tailwind artifact |
| 📝 **skill-creator** | 教你怎麼做 skill 的 meta skill |

### 🏢 企業官方

| 來源 | Skill | 說明 |
|---|---|---|
| 🤖 **OpenAI** | cloudflare-deploy, develop-web-game, doc | Codex 官方 skills |
| ▲ **Vercel Labs** | react-best-practices, web-design-guidelines | React 最佳實踐 |
| 🚀 **Supabase** | postgres-best-practices | Postgres 最佳實踐 |
| 🪟 **Microsoft** | Azure, Bot Framework, Cognitive Services | Azure 全家桶 |
| 🎬 **Remotion** | 28 個影片製作規則 | React 做影片 |

### 👨‍💻 開發工作流

| Skill | 說明 |
|---|---|
| ✅ **lint-and-validate** | 自動 lint + 驗證 |
| 🔀 **create-pr** | 一鍵產生 PR (含描述) |
| 📐 **api-design-principles** | API 設計最佳實踐 |
| 🧪 **test-generator** | 自動生測試 |
| 🔒 **security-audit** | CodeQL/Semgrep 安全掃描 |
| 📊 **concise-planning** | OpenAI 官方任務規劃 skill |

### 📚 知識工作

| Skill | 說明 |
|---|---|
| 📝 **internal-comms** | 寫狀態報告、通訊、FAQ |
| 🔎 **valyu** | 連接 36+ 專業資料源 (SEC、PubMed、FRED) |
| 📖 **skill-seekers** | 把任何文件網站變成 Skill |
| 🧠 **agent-memory** | 幫 agent 加記憶 |

### 🎯 角色導向套裝

來自 **Antigravity Awesome Skills** (1,370+ skills, 22K+ stars):

| 套裝 | 包含 |
|---|---|
| 🧙 **Web Wizard** | frontend-design + api-design + lint-and-validate + create-pr |
| 🔬 **Data Scientist** | jupyter + pandas + viz + ml-pipeline |
| 🛡️ **Security Engineer** | codeql + semgrep + audit + secret-scan |
| 📱 **Mobile Dev** | react-native + flutter + ios + android |

---

## 📚 學習資源

### 📖 必讀文章

| 標題 | 作者 |
|---|---|
| 🔥 [Claude Skills are awesome, maybe a bigger deal than MCP](https://simonwillison.net/2025/Oct/16/claude-skills/) | Simon Willison |
| 📘 [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering) | Anthropic Engineering |
| ⚡ [Code Execution with MCP: Building More Efficient Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic Engineering |
| 🥊 [Claude Skills vs MCP: Complete Guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Anthropic Docs |

### 🎓 官方課程

- 🏫 [Introduction to MCP (Anthropic Academy)](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
- 📘 [Claude Code Docs - Skills](https://code.claude.com/docs/en/skills)
- 🧑‍🏫 [Agent Skills Cookbook](https://github.com/anthropics/skills)

### 🌟 相關 Awesome Lists

- ⭐ [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 官方 skills
- ⭐ [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — 官方 MCP servers
- ⭐ [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Claude Code 生態
- ⭐ [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — Claude Skills 專門
- ⭐ [skillmatic-ai/awesome-agent-skills](https://github.com/skillmatic-ai/awesome-agent-skills) — Agent Skills 大本營
- ⭐ [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) — 1,370+ skills 一鍵安裝

---

## 🚀 快速上手

### ① 安裝 MCP Server (以 GitHub 為例)

```bash
# Claude Code 使用者
claude mcp add github -- npx -y @modelcontextprotocol/server-github

# 加入環境變數
claude mcp add github -e GITHUB_TOKEN=ghp_xxx -- npx -y @modelcontextprotocol/server-github

# 確認安裝成功
claude mcp list
```

### ② 安裝 Agent Skill

```bash
# 安裝單個官方 skill
npx skills add anthropics/skills --skill frontend-design

# 一次安裝 1,370+ skills (核彈級)
npx antigravity-awesome-skills --claude

# 列出已安裝
npx skills list
```

### ③ 手寫一個 Skill (30 秒教學)

```bash
mkdir -p ~/.claude/skills/my-reviewer
cat > ~/.claude/skills/my-reviewer/SKILL.md << 'EOF'
---
name: my-reviewer
description: Reviews code with Taiwan developer perspective. Use when user asks for code review.
---
# My Code Reviewer
1. 先用繁體中文摘要這段程式碼在幹嘛
2. 指出 3 個可以改進的點
3. 給出具體的修改建議
EOF
```

搞定!下次在 Claude Code 裡輸入 `/my-reviewer` 就能用了 🎉

---

## 🤝 貢獻指南

歡迎 PR!但請遵守以下規則,讓這份清單保持高品質 💎

### ✅ 可以收錄的

- 🏆 在 production 真的用過的 MCP server / Skill
- 📝 有完整文件、可重現的安裝步驟
- 🔒 沒有已知安全問題
- 🆕 2025 年後還有在維護(最後 commit 在 6 個月內)

### ❌ 不收錄的

- 🤖 AI 亂生的、沒實測的 server
- 💀 超過半年沒更新
- 🪲 有明顯安全疑慮
- 📛 只是把別人的 repo 改名

### 📝 PR 模板

```markdown
## 新增項目
- **名稱**:
- **分類**:
- **一句話說明**:
- **你在哪個專案用過**:
- **連結**:
```

---

## ⚠️ 安全提醒

> 🚨 Skills 可以執行任意程式碼,MCP servers 可以存取資料。**絕對只用可信來源的!**

安裝前請:

- ✅ 讀過原始碼
- ✅ 檢查 network call
- ✅ 確認權限範圍
- ✅ 來自官方或知名作者

---

## 📜 License

MIT © 2026 — 歡迎自由使用、改寫與貢獻。

---

<div align="center">

## 💖 一起學、一起蓋未來

**我會跟著工具與文件變化持續修訂這份清單;若有勘誤、補充或想推薦的項目,歡迎開 PR 或討論。**

### 🍴 Fork · 📣 轉發 · 🤝 貢獻

**由社群打造,為社群而生**

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/awesome-mcp-skills&type=Date)](https://star-history.com/#your-username/awesome-mcp-skills&Date)

---

*最後更新: **2026 年 4 月** · 下一次大更新: MCP Apps v2 發佈時*

**🚀 May the context be with you. 🚀**

</div>
