<!-- 🌸 Sakura header (animated SVG: falling petals, twinkling stars, glowing sun) -->
<p align="center">
  <img src="./assets/sakura-banner.svg" width="100%" alt="Aaryan Yadav — AI Engineer &amp; Software Developer"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+JP&weight=600&size=24&duration=3000&pause=800&color=FF8FAB&center=true&vCenter=true&width=620&lines=%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF!+I'm+Aaryan+%F0%9F%8C%B8;AI+Engineer+%E2%9C%A6+Software+Developer;RAG+%2B+AI+Agents+%E2%9C%A6+Full-Stack+Apps;Next.js+%E2%9C%A6+TypeScript+%E2%9C%A6+FastAPI;165%2B+LeetCode+%E2%9C%A6+3x+Hackathon+Winner;Building+one+commit+at+a+time+%E2%9B%A9%EF%B8%8F" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=69Igris&label=Profile%20views&color=ff8fab&style=flat-square" alt="profile views"/>
  <img src="https://img.shields.io/github/followers/69Igris?label=Followers&style=flat-square&color=c8324a" alt="followers"/>
  <img src="https://img.shields.io/badge/LeetCode-165%2B%20solved-ffb7c5?style=flat-square&logo=leetcode&logoColor=white" alt="leetcode"/>
  <img src="https://img.shields.io/badge/Codeforces-peak%201009-5b2a63?style=flat-square&logo=codeforces&logoColor=white" alt="codeforces"/>
  <img src="https://img.shields.io/badge/Hacktoberfest-2025-c8324a?style=flat-square&logo=hacktoberfest&logoColor=white" alt="hacktoberfest"/>
</p>

---

## ⛩️ 自己紹介 · About me

```js
const aaryan = {
  role:       ["AI Engineer", "Software Developer (SDE)"],
  studying:   "B.Tech CS & AI @ Newton School of Technology, Rishihood University ('28)",
  building:   ["RAG pipelines", "tool-calling AI agents", "full-stack web apps"],
  ai:         ["RAG", "LangChain", "LangGraph", "Gemini", "Claude", "Groq Llama", "FAISS", "ChromaDB"],
  stack:      ["TypeScript", "Python", "Next.js", "React", "Node.js", "FastAPI", "Prisma"],
  solving:    { leetcode: "165+", codeforces: "1009 peak", hackathons: "3 wins" },
  community:  "Secretary @ GDG on Campus · Clan Leader (800+ members)",
  motto:      "七転び八起き — fall seven times, stand up eight",
};
```

## 🎴 経験 · Experience

**Software Design Engineer Intern** · Usemoney.ai · *Jul 2026 – Sep 2026 · Remote*
- Built **Ask FIRE**, a retirement-planning chat agent on Next.js + Gemini function calling. Every tool call is checked against real financial-model constraints.
- Shipped **Ask Screener**, which turns plain-English stock queries into live filters, with input sanitization, rate limiting and credit-based usage metering.
- Stabilized **StockSage**, a multi-step Gemini + Claude research agent: fixed production planner deadlocks, added mutual-fund coverage, and kept chat context across pages.
- Fixed billing bugs that blocked paid AI requests in a shared AI engine (Next.js + Hono, Prisma, MongoDB) and refined post-tax retirement math.

**AI Engineer Intern** · Jindal Stainless Steel Ltd. · *Jun 2026 – Jul 2026 · Gurugram*
- Built a **RAG fault-to-fix assistant** (ChromaDB + Groq Llama 3.3 70B) that streams the fault code and ready-to-review PLC logic, with page-level citations to the source manual.
- Grounded it in a **PostgreSQL knowledge graph** of plant machines, PLC tags and alarms, so it uses real tag names and asks for clarification instead of guessing.

## 🗡️ 武器 · Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nextjs,tailwind,nodejs,express,fastapi,prisma,mongodb,postgres,mysql,docker,aws,gcp,githubactions,git&perline=9&theme=dark" alt="tech stack"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/RAG-1b1035?style=flat-square" alt="RAG"/>
  <img src="https://img.shields.io/badge/LangChain-1b1035?style=flat-square&logo=langchain&logoColor=ffb7c5" alt="LangChain"/>
  <img src="https://img.shields.io/badge/LangGraph-1b1035?style=flat-square&logo=langgraph&logoColor=ffb7c5" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/Gemini_API-1b1035?style=flat-square&logo=googlegemini&logoColor=ffb7c5" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Claude_API-1b1035?style=flat-square&logo=anthropic&logoColor=ffb7c5" alt="Claude"/>
  <img src="https://img.shields.io/badge/OpenAI_API-1b1035?style=flat-square&logo=openai&logoColor=ffb7c5" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Hugging_Face_Transformers-1b1035?style=flat-square&logo=huggingface&logoColor=ffb7c5" alt="Transformers"/>
  <img src="https://img.shields.io/badge/FAISS-1b1035?style=flat-square" alt="FAISS"/>
  <img src="https://img.shields.io/badge/ChromaDB-1b1035?style=flat-square" alt="ChromaDB"/>
  <img src="https://img.shields.io/badge/NLTK-1b1035?style=flat-square" alt="NLTK"/>
</p>

## 🏯 作品 · Featured projects

| Project | What it does | Links |
| --- | --- | --- |
| 🗂️ **TaskForge** · Agentic project management | Next.js + Prisma + MongoDB app with 16 REST endpoints and an AI agent that creates and prioritizes tasks from plain-English requests (with user confirmation). JWT rotating refresh tokens, PWA push reminders. | [Code](https://github.com/69Igris/task-manager-app) · [Demo](https://task-manager-jira-lite.vercel.app/) |
| ✈️ **Smart Travel Optimizer** · RAG loyalty engine | FastAPI + FAISS + Sentence-Transformers RAG grounding Groq Llama 3.1 in loyalty data. Tool-calling agent compares redemptions; LRU + TTL cache cuts repeat LLM calls. | [Code](https://github.com/69Igris/Loyality-Program) · [Demo](https://ledger-travel.vercel.app/) |
| 🔥 **UseMoney FIRE Calculator** | Redesigned FIRE calculator with an AI chat assistant. | [Code](https://github.com/69Igris/usemoney-ai) · [Demo](https://usemoney-ai.vercel.app/fire) |

<p align="center">
  <a href="https://github.com/69Igris/task-manager-app"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=task-manager-app&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
  <a href="https://github.com/69Igris/Loyality-Program"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=Loyality-Program&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
  <a href="https://github.com/69Igris/usemoney-ai"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=usemoney-ai&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
  <a href="https://github.com/69Igris/vshield"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=vshield&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
  <a href="https://github.com/69Igris/heart-disease-risk-modelling"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=heart-disease-risk-modelling&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
  <a href="https://github.com/69Igris/harvard-memory-hierarchy"><img src="https://github-readme-stats.vercel.app/api/pin/?username=69Igris&repo=harvard-memory-hierarchy&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&border_color=5b2a63" /></a>
</p>

## 🏆 実績 · Achievements

- 🧩 **165+** problems solved on LeetCode · peak Codeforces rating **1009**
- 🥇 Won **3 hackathons** across product-management and technical tracks
- 🎃 **Hacktoberfest 2025**: 6 PRs merged across 3 open-source repos
- 📜 **HackerRank Certified**: Software Engineer Intern (DSA, SQL) and Python (Basic)
- 🌐 **Secretary, Google Developer Group on Campus**: run React and Python workshops for 120+ students
- ⚔️ **Clan Leader** for 1 of 4 university clans (800+ members)

## 📜 統計 · Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=69Igris&show_icons=true&hide_border=true&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&icon_color=ffb7c5&rank_icon=github" alt="stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=69Igris&layout=compact&hide_border=true&bg_color=1b1035&title_color=ff8fab&text_color=f8e1e7&langs_count=6" alt="top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=69Igris&hide_border=true&background=1B1035&ring=FF8FAB&fire=C8324A&currStreakLabel=FF8FAB&sideLabels=FFB7C5&currStreakNum=F8E1E7&sideNums=F8E1E7&dates=B98BA8&stroke=5B2A63" alt="streak"/>
</p>
<p align="center">
  <img width="95%" src="./profile-3d-contrib/profile-night-rainbow.svg" alt="3D contribution graph"/>
</p>

## 🐍 桜の蛇 · Contribution snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/69Igris/69Igris/output/sakura-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/69Igris/69Igris/output/sakura-snake.svg" />
    <img alt="snake eating contributions" src="https://raw.githubusercontent.com/69Igris/69Igris/output/sakura-snake-dark.svg" />
  </picture>
</p>

<!-- 🌸 Sakura footer -->
<p align="center">
  <img src="./assets/sakura-footer.svg" width="100%" alt="ありがとう"/>
</p>
