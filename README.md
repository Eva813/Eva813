<h1 align="center">Hi, I'm <a href="https://eva813.github.io/">Eva</a> 👋</h1>
<p align="center"><b>Frontend Engineer · Building AI-powered products</b></p>

<p align="center">
  <a href="https://eva813.github.io/"><img src="https://img.shields.io/badge/Blog-eva813.github.io-222?style=flat-square&logo=hexo" alt="Blog" /></a>
  <a href="https://www.linkedin.com/in/eva-chan-671b82156/"><img src="https://img.shields.io/badge/LinkedIn-Eva%20Chan-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
</p>

## About Me

- 🎨 Frontend engineer working with **Vue.js and React**, focused on intuitive interfaces, performance, and maintainable code
- 🤖 Building web products **end to end**: UI, serverless APIs, LLM integration, and deployment
- 🛠️ Working with **AI coding agents** (Claude Code) through spec-first, test-driven workflows, and writing about it on my blog
- 🤝 Mentor at **CodeShibaGo**, helping career changers move into tech

## Core Strengths

- **Frontend Engineering** — Building intuitive, performant, and maintainable web interfaces
- **AI / LLM Integration** — Integrating LLM capabilities into practical web products
- **Serverless Architecture** — Building and deploying APIs with Cloudflare Workers and Vercel
- **Testing & Quality** — Writing unit and E2E tests with Vitest and Playwright

## Featured Projects

### JidoHop: Google Maps → Naver Map for Korea travelers
> **Live Demo:** [jidohop.evalab.workers.dev](https://jidohop.evalab.workers.dev)

Paste a Google Maps place or saved-list link and get each place's Korean name plus a one-tap Naver Map search link. No sign-up, and results stay in your browser.

**Technical Highlights**
- **AI translation with a fallback**: Gemini translates place names into Korean. Every call goes through a Cloudflare Durable Object that handles the daily quota and caches translations. When the AI is unavailable, the app still returns usable links.
- **Split runtime**: The app and API run on Cloudflare Workers. Reading Google Maps lists happens in a separate Vercel Function because requests from Cloudflare IP ranges are blocked by Google.
- **Policy-aware matching**: Instead of calling Kakao or Naver APIs, the app builds Naver search links from the Korean name, and it warns users about chains and landmarks that are worth a second check.
- **Privacy by default**: Saved-list member data is never accessed, and IP addresses and place names are never logged. The app also uses Turnstile, rate limiting, and a strict CSP.
- **Tested across browsers**: Worker tests run in workerd, and Playwright E2E tests cover Chrome, Firefox, and Safari (WebKit).
- Installable PWA with a Traditional Chinese / English UI

**Tech:** Vue 3 • TypeScript • Vite • Cloudflare Workers & Durable Objects • Vercel Functions • Gemini API • Vitest • Playwright

### 🐻 PromptBear: Prompt management for everyday AI users
> **Live Demo:** [promptbear.ai](https://promptbear.ai/) | **Chrome Store:** [Extension](https://chromewebstore.google.com/detail/promptbear/afabpaicinkkgbajcjdgmocmdbajmjfm?hl=zh-TW)

Keep your AI prompts in one place and insert them on any website.

- Folders, shortcuts, and parameterized templates with dynamic variables
- Drag-and-drop builder for multi-step prompt workflows
- Shared prompt collections for teams
- Chrome extension for inserting prompts on any website

**Tech:** Next.js 14 (App Router) • TypeScript • Firebase / Firestore • Chrome Extension

## 🧰 Tech Stack

**Frontend**  
<img src="https://skillicons.dev/icons?i=vue,nuxtjs,react,nextjs,ts,vite,html,css,sass,tailwind" alt="Frontend technologies" />

**Backend & Cloud**  
<img src="https://skillicons.dev/icons?i=cloudflare,vercel,firebase,py" alt="Backend and cloud technologies" />

**Testing & Quality**  
<img src="https://skillicons.dev/icons?i=vitest" alt="Vitest" /> · Playwright

**AI-assisted Development**  
Claude Code · GitHub Copilot · ChatGPT

**Version Control**  
<img src="https://skillicons.dev/icons?i=git" alt="Git" />

## ✍️ Latest Blog Posts
<!-- BLOG-POST-LIST:START -->
- [Next.js 16.3 給 AI Agent 的開發工具：AGENTS.md、Skills 與驗證流程](https://eva813.github.io/2026/12/26/Next-js-16-3-AI-Dev-Tools/)
- [用 Colab 免費 GPU 與 Breeze ASR 25，把錄音轉成正體中文逐字稿](https://eva813.github.io/2026/10/10/Colab-Breeze-ASR-25/)
- [用 Markdown 把組織知識標準化：Google 的 OKF（Open Knowledge Format）](https://eva813.github.io/2026/09/21/OKF-Open-Knowledge-Format/)
- [刪掉你的 CLAUDE.md！別再堆了，定期重建才是正解](https://eva813.github.io/2026/08/28/Claude-Code-Delete-ClaudeMd/)
- [JWT 做登入這件事：一篇 Gist 引發的整理](https://eva813.github.io/2026/08/15/Stop-Using-JWT-For-Sessions/)
<!-- BLOG-POST-LIST:END -->

<details>
<summary>📊 GitHub Stats</summary>
<br/>
<img src="https://streak-stats.demolab.com/?user=eva813" alt="GitHub streak" />
</details>
