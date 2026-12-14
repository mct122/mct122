# Hi, I'm Matt 👋

**Tech PM & full-stack developer who works directly with clients. I lead a 12-person team at a generative AI startup, and I still design, write and review code myself.**

Studying at CICCC in Vancouver from December 2026 · Open to Forward Deployed / Solutions / AI Developer roles in Canada

[LinkedIn](https://www.linkedin.com/in/makoto-ida-5a82b822a) · [linktr.ee/matt_cheegyuu](https://linktr.ee/matt_cheegyuu)

---

## Featured Projects

Each project README states what was measured, on what, and what was not. The numbers below are copied from those READMEs.

### 🌏 [Overseas Dev Jobs](https://github.com/mct122/overseas-dev-jobs) — Vancouver dev jobs, ranked against my resume
**Who it helps:** a developer job-hunting in Canada in a second language (built for my own move to Vancouver).
**What it improves:** live postings from the public job boards of 11 Vancouver tech companies (no scraping, free tiers only) get a 0–100 match score with the breakdown shown: skills 55 · location 15 · level 15 · pay 15, +5 for Japanese, minus 40 for each blocker (for example wrong location, pay under my minimum, or not a development role). Pay is checked against BC Job Bank salary data.
**Checked against my own decisions:** 20 real postings labelled apply / skip (pre-filled from my profile, confirmed by me). Before any tuning, the score agreed with my label on 15 of 20 at the apply line (AUC 0.47). After tuning on those same 20 it agreed on 17 of 20 (AUC 0.88); because it was tuned on them, that is not an independent result.
▶ [Live demo](https://overseas-dev-jobs.vercel.app) (demo mode, fictional jobs) · EN / 日本語
**CI:** lint, type check, unit and integration tests with a coverage gate, demo build, end-to-end tests in Chrome.
`TypeScript` `Next.js` `React` `Vitest` `Playwright` `Open data`

### 🤖 [AI Virtual Company](https://github.com/mct122/ai-virtual-company) — a company run by AI agents
**Who it helps:** a solo founder or small team that wants routine back-office work (planning, research, drafts, reviews) handled by AI staff, with a human signing off.
**What it improves:** one instruction typed as "CEO" goes to a board meeting: CTO / CMO / CFO agents answer in parallel, the COO merges their views into one plan, and a PM agent routes the work to 21 AI staff in 11 departments, each with its own written rules, tools and cost cap. Production changes, client messages and spending are escalated to a human.
**Measured on a free local model** (qwen2.5 7B through Ollama on a laptop CPU, not Claude):
- **Board meeting vs one answer**, same 1,500-token cap: the board scored about 2 points higher on the rule checks (8.33 vs 6.33 of 10) for about 10× the time and 15× the tokens. n = 3, so indicative only; blind human grading is still pending.
- **Board or single answer?** A rule-based router (keywords, no model call) suggests one; the README lists cases where it gets it wrong.
- **Finance staff task, "the model judges, code calculates":** the model only labels each expense and Python does all the arithmetic, so a missed expense shows up instead of vanishing from the totals. On 113 fictional expenses in 8 sets, category accuracy was 78.8% before tuning and 91.2% after adding category rules to the prompt (tuned on the same sets).

**How it's checked:** a written test plan and report, with every defect found in testing recorded; tests replace the model, so CI never calls a paid API. **CI:** Python tests with a coverage gate and a dependency audit; UI lint, type check, unit and API tests with coverage thresholds, demo build, and end-to-end, accessibility and security tests in Chrome.
▶ [Live demo](https://ai-virtual-company-kappa.vercel.app) (demo mode, fictional data, no AI calls) — start with the board-meeting replay, which includes a recorded real local-model run
`Python` `Claude API` `Multi-agent` `Ollama` `Next.js` `Claude Code`

### 🧾 [Estimate Manager](https://github.com/mct122/estimate-manager) — from client email to printed A4 quote
**Who it helps:** a small agency or freelancer who still builds quotes by hand in spreadsheets.
**What it improves:** projects, clients, line items and order status live in one flow (CAD or JPY, EN / 日本語), and an AI draft turns a client email into priced line items plus a list of what the email leaves open. Each drafted row is linked to the words in the email that produced it (hover a row to highlight its phrases); a quote that is not in the email is dropped, not guessed. Nothing is saved until a person presses Save, and SQLite transactions prevent half-saved quotes.
**Measured on a free local model** (qwen2.5 7B through Ollama on a CPU-only laptop, not Claude, 5 fictional emails): all replies were valid JSON and 18 of 22 expected items were usable as drafted, at 1.5–4.7 minutes per draft, so it is a free fallback, not a replacement. Claude's output quality has not been measured yet; the public demo never calls the paid API.
**How it's checked:** a written test plan and report. **CI:** type check, unit and integration tests with a coverage gate, production build, and system tests in Chrome and Edge.
▶ [Live demo](https://estimate-manager-demo.vercel.app) (demo mode, no API key)
`TypeScript` `Next.js (App Router)` `React` `SQLite` `Claude API` `Ollama`

---

## At a Glance

| Number | What |
|---|---|
| **12 people × ~10 projects** | Lead a 12-person team (10 developers, 2 sales) delivering about 10 generative AI projects at once, each worth about CAD 180K |
| **CAD 2.6M+ / year** | Built a 20-person sales and operations division from scratch, owning P&L and KPIs, with over CAD 2.6M in annual revenue |
| **CAD 60K / month** | My best month of individual sales as an IT consultant. Helped clients grow their monthly revenue by up to 40% |
| **−50% task time** | Cut a manual task by about half with a reusable Java tool that extracts service lists by company ID |
| **CAD 18M / CAD 4.5M** | Sizes of two large projects I built features for: a government web platform and an insurance portal renewal |

---

## About

I started my career in sales, led a 20-person team as head of sales and PM, then moved into software development.
After three years of building business systems for finance, government, and distribution, I now work at a generative AI startup as a hands-on PM and full-stack developer, leading the dev team.
I connect clients and engineers: I use what I learned in sales to find out what people really need, and I can design, build, and review the system myself.

---

## What I Do Now

- Manage quality, schedule, and profitability across about 10 generative AI projects (Claude / AWS Bedrock)
- Review Python / React / Node.js code to keep AI-generated code reliable
- Designed and rolled out an evaluation system (10 metrics × 10 levels) and regular 1-on-1s, to grow engineers into Forward Deployed Engineers who understand technology, business, and consulting
- Work as a player-manager: I join client meetings, write requirements, and build and release alongside the team
- Products I've worked on include an AI matching app, an AI chatbot added to an existing tool, a proposal-writing automation tool, and an app with AI-powered analysis

---

## Career

| Period | Role |
|---|---|
| 2026 – | **PM and full-stack developer**, generative AI startup. Leading a 12-person dev team |
| 2025 – 2026 | **Full-stack developer**, insurance portal renewal. Built the payment collection feature from design through integration testing (Java / Spring / React) |
| 2024 – 2025 | **Full-stack developer**, government web platform that moves administrative procedures online (Java / Spring / React / AWS) |
| 2023 – 2024 | **Developer**, shared EDI platform for food wholesale and retail. Worked on it from requirements to operations (Java / Shell / PostgreSQL) |
| 2020 – 2022 | **Head of sales and PM**. Built a 20-person sales and operations division with over CAD 2.6M in annual revenue |
| 2019 – 2020 | **IT consultant**. CRM rollouts with the LINE API and consultative sales; best month of CAD 60K in individual sales |

---

## Tech Stack

![Java](https://img.shields.io/badge/Java%20(Spring%20Boot)-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS%20Bedrock-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)

---

## Writing

[Zenn](https://zenn.dev/matt_cheegyuu) · [Qiita](https://qiita.com/matt_cheegyuu) · [DEV](https://dev.to/matt_cheegyuu)
