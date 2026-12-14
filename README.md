<h1 align="center">Hey, I'm Sujay 👋</h1>
<p align="center">
  I build things that sit between <b>physics, AI agents and real products</b>:<br>
  vehicle-dynamics digital twins, RL agents, and MCP-powered assistants for real schools.
</p>

<p align="center">
  <!-- TODO: replace with your real links -->
  <a href="https://www.linkedin.com/in/sujay-s197/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sujaysenthil01097@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### 🔭 What I'm working on

- **[Hivy](#-featured-hivy)**: the campus app for Amrita students: approved events, hackathons, club posts and a Team Finder (253 commits, 133 merged PRs)
- **[Dein School](#-featured-capstone-dein-school)**: school management platform for Tamil Nadu schools.(187 commits, 47 merged PRs)
- **[rc-physics-twin](https://github.com/Sujay-197/rc-physics-twin)**: physics digital twin for 1/10-scale RC cars (C++ SlipX dynamics core + Unity twin)
- **[GridSense](https://github.com/Sujay-197/GridSense)**: indoor Wi-Fi/cellular coverage surveys on Android, positioned by step-counting dead reckoning instead of GPS

---

### 🐝 Featured: Hivy

> *Campus product, lead developer. Public beta: [landing page and Android download](https://sujay-197.github.io/hivy_tensor/) ([repo](https://github.com/Sujay-197/hivy_tensor)).* React + Expo + Supabase monorepo, TypeScript + PostgreSQL, on Cloudflare Pages.

Campus news at Amrita is scattered across WhatsApp groups and Instagram pages. Hivy puts it in one place you can search, and a Super Admin approves every club event and post before students see it.

What I built:
- **Three apps, one codebase**: student web app, a backoffice for Club Admins and Super Admins, and an Expo mobile app for iOS and Android with push notifications
- **Trust built into the database**: an approval workflow for events, posts and their edits, all through Postgres RPC functions. RLS keeps each club's drafts private, and access-matrix integration tests check every table as each role
- **Student features**: Home feed, search, club follows, a campus map, teacher directory, and a **Team Finder** for hackathons that shows contact details only to teammates who were accepted
- **Platform**: Microsoft sign-in limited to `amrita.edu` accounts, text moderation, in-app and push notifications, an admin analytics dashboard, a design system with tokens and shared Radix components, plus Lighthouse budgets and Playwright end-to-end tests run before every push

---

### 🏫 Featured capstone: Dein School

> *Commercial product (private repo), built with a small team.* React + Expo + Supabase monorepo, TypeScript + PostgreSQL.

What I built:
- **AI agent layer (MCP)**: the full Model Context Protocol tool surface over the app, covering read tools for every section (classroom, students, staff, fees, communication, facilities, settings, backoffice), consequential write actions with persona scoping and audit logging, and insight tools that answer a principal's twelve key questions
- **Hosted MCP connector**: deployed on Cloudflare Workers so Claude can securely query a school's admissions, reports and next-year intake
- **In-app assistant**: chat UI inside the web app with search-as-you-type
- **Core modules**: Transport, Library Management, Hostel, Exams & Marks, Class Log, Teacher Dashboard
- **Platform work**: Expo SDK 54 → 57 upgrade (RN 0.86, React 19.2), permission scoping fixes, Postgres RLS policies, web design overhaul

---

### 🚀 Projects

| Project | What it is | Stack |
|---|---|---|
| [Hivy](https://sujay-197.github.io/hivy_tensor/) | Approved campus events, hackathons and Team Finder for Amrita students | React · Expo · Supabase |
| [rc-physics-twin](https://github.com/Sujay-197/rc-physics-twin) | Physics digital twin for RC cars | C++ · Unity |
| [GridSense](https://github.com/Sujay-197/GridSense) | Dead-reckoning indoor coverage survey app | Kotlin · Android |
| [campus_fleet_man_unity](https://github.com/Sujay-197/campus_fleet_man_unity) | Agent-based, demand-responsive campus bus sim, benchmarked against fixed routes | C# · Unity |
| [spider-rlv01](https://github.com/Sujay-197/spider-rlv01) | Hexapod robot learns terrain-adaptive walking with PPO + domain randomization | Python · PyBullet · SB3 |
| [mfc_s3_rl](https://github.com/Sujay-197/mfc_s3_rl) | PPO agent that clears Super Mario Bros. World 1-1 | Python · Gymnasium · SB3 |
| [WARM_s3_Bio](https://github.com/Sujay-197/WARM_s3_Bio) | HCV-human protein interaction prediction via network mining + GO evidence | Python |
| [gd_optimizer_vis_tool_v1](https://sujay-197.github.io/gd_optimizer_vis_tool_v1/) | **Loss Scape**: interactive gradient-descent optimizer visualizer ([live](https://sujay-197.github.io/gd_optimizer_vis_tool_v1/)) | TypeScript |
| [work_track_v0](https://github.com/Sujay-197/work_track_v0) | Offline-first workout tracker with muscle heatmap & PR tracking | React Native · Expo · SQLite |
| [aiversehack01](https://aiversehack01.vercel.app) | **The Career Lab**: agentic AI career assistant (ANOKHA AI Verse Hackathon 2026) | Python |

---

### 🛠️ Tech I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat&logo=unity&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)

---

### 📊 Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Sujay-197&show_icons=true&count_private=true&hide_border=true&theme=transparent" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sujay-197&layout=compact&hide_border=true&theme=transparent" alt="Top languages">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=Sujay-197&hide_border=true&theme=transparent" alt="GitHub streak">
</p>
