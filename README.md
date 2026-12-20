<div align="center">

<h1>Hi, I'm José Ramon Severo Alves 👋</h1>

<p>Computer Science student at UFCG · Full-stack developer · Brazil 🇧🇷</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joseramonalves)
[![Email](https://img.shields.io/badge/Email-Say%20hello-EA4335?style=for-the-badge)](mailto:joseramonalves@gmail.com)
[![Mimo Secreto](https://img.shields.io/badge/Mimo%20Secreto-Visit%20the%20website-8B5CF6?style=for-the-badge)](https://www.mimosecreto.app)

</div>

## 🌱 About me

- 🎓 Computer Science student at the Federal University of Campina Grande (UFCG).
- 🔬 Software Engineering R&D scholarship holder in the UFCG and VTEX partnership since 2024, researching AI code review and developer tooling.
- 🚀 Co-founder responsible for product and technology at Plantão em Dia, an early-stage startup.
- 🤖 I build with AI agents under my direction: I make the product and architecture decisions, write the issues the agents implement, and read the code of every pull request before merging.
- 🏠 I run a home lab with Docker Compose, Caddy, and Tailscale for the services I use every day.

## 🚀 Featured projects

### 🎁 [Mimo Secreto](https://www.mimosecreto.app) · live

A public web app for private Secret Santa exchanges among friends and families, used by real users. I own both the frontend and the backend.

- React, TypeScript, and Vite frontend in English and Portuguese; NestJS and PostgreSQL API with Drizzle migrations.
- The draw shuffles members with Fisher–Yates and `crypto.randomInt` into a single gift cycle, and database constraints block self-assignment and repeated recipients.
- Transactions, row locks, ETags, and idempotency records keep concurrent changes safe; Argon2id passwords, hashed sessions, and CSRF checks protect accounts.
- Terraform provisions Cloud Run, Cloud Scheduler, Secret Manager, and Artifact Registry on Google Cloud, and GitHub Actions deploys through keyless Workload Identity Federation.

The source code is private while I prepare it for publication.

### 🎬 [GoAnime Web](https://github.com/JRamonAlves/goanime-web) · open source

A self-hosted web interface and service for GoAnime, an open-source Go tool by another author. Search titles, pick a season and episodes, and queue downloads that land in a library organized for Jellyfin. It runs in my home lab every day.

- Go bridge CLI over GoAnime's library, with a JSON and NDJSON progress contract and cancellation that removes partial files.
- Node.js, Hono, and Zod server with a persistent job queue: retries, pause and resume, and recovery after a restart. `ffprobe` validates each file before it enters the library, and Jellyfin refreshes after each download.
- React 19, TanStack Query, and Tailwind CSS interface with light and dark themes and a phone layout.
- One multi-stage Docker image. GitHub Actions runs lint and the Vitest and Go test suites on every pull request and publishes the image to Docker Hub on each merge.

### 🏠 [RHS, Ramon Home Server](https://github.com/JRamonAlves/rhs-rust)

A Rust and Axum API, with Redis storage and generated OpenAPI documentation, that lists my home-lab services and shares text between my devices over a private Tailscale network. [rhs-web](https://github.com/JRamonAlves/rhs-web) is its React and TypeScript client.

### 🩺 Plantão em Dia · in development

A mobile app and API that help on-call doctors track their shift schedule and how much each shift should pay.

- Expo and React Native app for Android and iOS, with TanStack Query over a client generated from the API contract.
- TypeScript, Bun, and Hono API designed contract-first with OpenAPI 3.1 (51 operations), PostgreSQL with Drizzle, and a staging deployment on Cloudflare Workers.
- The session-token protocol is specified and checked with TLA+.

The source code is private.

## 🔬 R&D at UFCG and VTEX

Scholarship-supported research, 20 hours a week, in a 10-person team.

- **VSentinel**: an internal platform where people evaluate which deliberately injected bugs each AI code-review tool finds. I built the GitHub OAuth authentication, the review-listing API, and the deployment pipeline. Across 12 open-source repositories with 96 injected bugs, the best of 5 tools found 74% of them (recall only).
- **PR auto-fix agent**: research on whether an AI agent can fix a comment from an automated code reviewer without human supervision. I wrote the Python experiment that runs Cursor CLI, Claude Code, and mini-swe-agent on 37 real review comments, 333 runs per round, and compares each change with the fix that was actually merged.
- **Shoreline Charts**: a React and Apache ECharts research prototype for VTEX's design system, where I owned the custom legend system.

## 💻 Technologies

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 🛠️ Also on GitHub

- [skills](https://github.com/JRamonAlves/skills): my configuration for agent-assisted development. I select and adapt skills and build shell installers and Git hooks to keep them synchronized. Bundled skills include work from Matt Pocock and Vercel.

---

<p align="center">Thanks for stopping by! Feel free to explore my projects or say hello. 👋</p>
