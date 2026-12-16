<!--
  TO FINISH (these HTML comments are invisible on GitHub; delete this block when done):
  [ ] Save screenshots in assets/ as: caas.gif, ads-board.png, rean-lek-khmer.gif
      then remove the comment markers around the 3 <img> lines below
  [ ] Put your CV in this repo as assets/Neth-Tithyarita-CV.pdf, then un-comment the CV badge
  [ ] Add one real number to CAAS and to Ads Board (users, time saved, assets handled)
  [ ] Add internship dates in the Experience section
-->

<div align="center">

# Hi, I'm Rita 👋

### Neth Tithyarita · Full-Stack Developer · Final-year IT Engineering student at ITC

I build web apps that solve real problems, from UI design and database design through to deployment.<br/>
Phnom Penh, Cambodia · **Open to internships, junior developer roles and freelance projects**

<br/>

<a href="https://tithyarita-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-DB668A?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/neth-tithyarita-83988b335"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:neth.tithyarita12345@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://t.me/tithyarita"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
<!-- <a href="assets/Neth-Tithyarita-CV.pdf"><img src="https://img.shields.io/badge/Download_CV-10B981?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download CV"/></a> -->

</div>

---

## ⚡ At a Glance

| | |
|---|---|
| 💼 **Experience** | Software Engineering Intern at **Marketing Solutions Asia Ltd. (MSA)**. I built 2 production web apps there |
| 🎓 **Education** | Engineering Degree in Information Technology, **Institute of Technology of Cambodia (ITC)** · Year 5, 2022 – 2026 |
| 🏅 **Honors** | **Grade A (និទ្ទេស A)** in Cambodia's National Bac II Exam, the highest national distinction |
| 🛠️ **Core stack** | Vue 3 · React · Next.js · TypeScript · Python/FastAPI · PostgreSQL · Supabase · Tailwind CSS |
| 🧩 **Strengths** | Turning business requirements into working systems: UI/UX, database design, security (RLS, RBAC), integrations |
| 🌐 **Languages** | Khmer (native) · English (professional working proficiency) |

---

## 🚀 Featured Projects

### 🖼️ Creative Asset Approval System (CAAS)
[**Live demo**](https://creative-asset-approval-system.vercel.app/) · [**Code**](https://github.com/tithyarita/creative-asset-approval-system-) · *Production app built during my MSA internship*

<!-- <img src="assets/caas.gif" width="100%" alt="CAAS: submit, review and approve an asset, with a Telegram alert"/> -->

A creative agency was approving designs over chat apps, email and shared folders. I built a single platform where designers submit assets, leads review them, and clients approve, all with a full version history.

- **Role-based access** for 4 roles (Admin, Creative Lead, Designer, Client), enforced in the database with PostgreSQL **Row Level Security**
- **Review pipeline** (Draft → Under Review → Needs Revision → Approved) with inline annotations and feedback threads
- **Telegram bot** sends instant alerts on every status change, and an **audit log** records every asset action
- I owned it end to end: UI/UX, schema, auth, storage, workflow logic, testing and deployment
<!-- - **Impact:** used by __ staff · approval time cut from __ to __ (add a real number) -->

`Vue 3` `Pinia` `Supabase` `PostgreSQL` `Telegram Bot API` `Tailwind CSS` `Vercel`

### 📊 MSA Ads Board
[**Live demo**](https://ads-board-roan.vercel.app/) · [**Code**](https://github.com/tithyarita/ads-board) · *Production app built during my MSA internship*

<!-- <img src="assets/ads-board.png" width="100%" alt="Ads Board campaign dashboard"/> -->

The advertising team tracked billboard bookings in spreadsheets. I replaced them with a visual dashboard of billboard locations, client campaign bookings and media availability across Cambodia.

- Campaign timeline with upcoming, active and completed statuses
- Board catalog grouped by location and format, with a check that uploaded artwork matches each board's dimensions
- Responsive, so the team can use it on-site from a phone

`Vue.js` `JavaScript` `REST API` `HTML5` `CSS3`

### 🔢 Rean Lek Khmer
[**Live demo**](https://rean-lek-khmer.ai.studio/) · *Year 5 capstone at ITC. I'm the lead full-stack developer and the creator*

<!-- <img src="assets/rean-lek-khmer.gif" width="100%" alt="Tracing a Khmer numeral in Rean Lek Khmer"/> -->

There are very few modern tools for learning Khmer numerals. This is a bilingual (Khmer/English) learning platform for children and foreign learners.

- **Stroke-by-stroke tracing** on an HTML5 Canvas with real-time accuracy scoring
- **Python FastAPI** service for numeral conversion (123 ↔ ១២៣) and progress scoring
- Audio pronunciation, flashcards and mini-games

`Next.js` `TypeScript` `Python` `FastAPI` `HTML5 Canvas` `Tailwind CSS`

<details>
<summary><b>More projects</b> (click to expand)</summary>
<br/>

| Project | What it is | Stack | Links |
|---|---|---|---|
| **Women's Clothing Shop** | Mobile e-commerce app: catalog, size and color pickers, cart | Flutter · Dart | [Code](https://github.com/tithyarita/Project-Flutter_Woman-Cloth-Shop) |
| **Library Borrowing System** | Loans, returns and automatic overdue fines on a normalized schema | Java · JDBC · MySQL | [Code](https://github.com/tithyarita/Project4-Library-Borrowing-and-Book-Tracking-System) |
| **Khmer Organic Food** | Farm-to-consumer marketplace with organic certification badges (team project) | PHP · MySQL · Bootstrap | [Code](https://github.com/tithyarita/Khmer-organic-food-project) |
| **Khmer Vegetable** | Vegetable catalog with search and filtering by type and province | JavaScript · HTML · CSS | [Demo](https://khmer-vegetable1222.netlify.app/) · [Code](https://github.com/tithyarita/khmer-vegetable) |
| **Daily Expense Tracker** | Budget tracking with category charts and CSV/JSON export | JavaScript · Local Storage | [Code](https://github.com/tithyarita/Personal-daily-expense) |
| **DayBloom** | Productivity dashboard: Pomodoro timer, deadline countdowns, habit tracking; works offline | React · TypeScript · Vite | — |
| **Portfolio** | My personal site, with dark mode and a printable CV | React · TypeScript · Tailwind | [Live](https://tithyarita-portfolio.vercel.app/) |

</details>

---

## 💼 Experience

**Software Engineering Intern · Marketing Solutions Asia Ltd. (MSA)** · Phnom Penh <!-- · *Mon YYYY – Mon YYYY* -->

- Built **CAAS** and **Ads Board**, two internal web apps the agency uses in production
- Designed PostgreSQL schemas, Row Level Security policies and role-based access for multiple user types
- Integrated the Telegram Bot API through webhooks to automate team notifications
- Tested, debugged and tuned performance for production deployment on Vercel
- Started in UX/UI design, moved into frontend, and then worked full-stack

---

## 🛠️ Tech Stack

**Frontend**<br/>
<img src="https://skillicons.dev/icons?i=html,css,js,ts,vue,react,nextjs,tailwind,vite" alt="Frontend"/>

**Backend & Data**<br/>
<img src="https://skillicons.dev/icons?i=python,fastapi,nodejs,java,postgres,mysql,supabase,firebase" alt="Backend"/>

**Mobile · Tools · Cloud**<br/>
<img src="https://skillicons.dev/icons?i=flutter,dart,git,github,vscode,figma,postman,vercel,aws" alt="Tools"/>

---

## 🌱 Currently Learning

- **Backend:** async FastAPI microservices and advanced PostgreSQL (security, query optimization)
- **Frontend:** Next.js 15 architecture with Server Components and streaming
- **AI/ML:** classification, pattern recognition, and a stroke-detection engine for Rean Lek Khmer

---

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=tithyarita&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tithyarita&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</div>

---

<div align="center">

### 🤝 Let's build something together

Open to **internships, junior developer roles, freelance projects and collaborations**.<br/>
Email me at **[neth.tithyarita12345@gmail.com](mailto:neth.tithyarita12345@gmail.com)** or message me on **[Telegram](https://t.me/tithyarita)**.

</div>
