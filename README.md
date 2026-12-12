# Hi, I'm Borja

**CSSLP** · AI Architect · Product Engineer · Senior Fullstack · **Secure development with integrated AI** (continuity, not a pivot)

> Automate the repeatable; integrate AI where judgment matters.

Computer Engineer ([UPV](https://www.upv.es/)) with more than 20 years writing software. Since May 2026 I am AI Architect at Verymuch.AI, applying spec-driven development and coding agents to the delivery cycle, with architectural and quality review before merge. Before that: CTO, Team Lead and Senior Software Architect, combining full-stack implementation, automation and secure development practices.

I help teams ship with **secure, auditable AI** in the pipeline: hooks, CI, SBOM, local LLM gateways when sovereignty matters. Deterministic checks where traceability matters; agents and LLMs where judgment earns its place.

**Proof:** 21% ahead of deadline at HuMaIND · 60% less dev/review/maintenance at Rankia · −37% dev at Xinxeta · −27% maintenance at Microaltor · +20% test coverage · OSS published on npm

**Now:** AI Architect at Verymuch.AI · CCA-F ✓ · CSSLP (validation in progress) · OSS on npm

---

## Key focus areas

- **Secure delivery in the pipeline** — hooks, CI, SBOM, SDL; the bar lives in the system, not in someone's good day
- **Secure & sovereign AI** — CCA-F, local LLM gateways, agents where judgment matters; scripts and MCP where auditability matters
- **Automation that holds the bar** — Plop, standards, monorepo discipline, repeatable releases

---

## Active projects

Name, what it is, where I publish it, and my own pull requests on each one.

### [biome-security](https://github.com/borjalofe/biome-security)

Biome plugin of GritQL security rules for sinks Biome does not cover natively: HTML injection, dynamic import, `child_process`, weak crypto PRNG and object injection.

- Published: [![npm](https://img.shields.io/npm/v/biome-security?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/biome-security) · `npm install biome-security`
- [My pull requests](https://github.com/borjalofe/biome-security/pulls?q=is%3Apr+author%3Aborjalofe)

### [dev-mcp](https://github.com/borjalofe/dev-mcp)

Model Context Protocol server that generates NestJS REST endpoint modules from a reviewable JSON contract. Plop + Handlebars templates, Zod validation, `--print` to see the plan a run would apply.

- Published: [![npm](https://img.shields.io/npm/v/@borjalofe/dev-mcp?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@borjalofe/dev-mcp)
- [My pull requests](https://github.com/borjalofe/dev-mcp/pulls?q=is%3Apr+author%3Aborjalofe)

### [plop-actions-git](https://github.com/borjalofe/plop-actions-git)

PlopJS action pack: initialize a repository, configure its remote, give each work unit its own checkout, then stage, commit and push from your generators. Zod-validated config, 0.x.

- Published: [![npm](https://img.shields.io/npm/v/plop-actions-git?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/plop-actions-git)
- [My pull requests](https://github.com/borjalofe/plop-actions-git/pulls?q=is%3Apr+author%3Aborjalofe)

### [biome-quality](https://github.com/borjalofe/biome-quality)

Companion pack to `biome-security` for code quality: GritQL rules for the gaps Biome leaves in 2.6.10, with the backlog and milestones kept in the repository.

- Not published on npm yet (planning and rule development in progress)
- [My pull requests](https://github.com/borjalofe/biome-quality/pulls?q=is%3Apr+author%3Aborjalofe)

### [social-agent](https://github.com/borjalofe/social-agent)

Multi-user editorial agents behind Siren: draft, schedule and publish social content with per-user voice, context and channel rules.

- Not published on npm (application, not a library)
- [My pull requests](https://github.com/borjalofe/social-agent/pulls?q=is%3Apr+author%3Aborjalofe)

### [Homelab BIP](https://borjalofe.com)

Self-hosted sovereign lab: Forgejo, Traefik, Nextcloud, Vaultwarden, local LLMs, build-in-public on [borjalofe.com](https://borjalofe.com).

- Own the stack end to end when cloud defaults are not the answer
- Forgejo as primary git; CI and mirror strategy as portfolio evidence
- Local inference and logging as a sandbox for secure AI integration

Also in the public profile, as practice material for interviews: [`react-tdd-tech-challenge`](https://github.com/borjalofe/react-tdd-tech-challenge), [`java-tdd-tech-challenge`](https://github.com/borjalofe/java-tdd-tech-challenge), [`domain-driven-design-tech-challenge`](https://github.com/borjalofe/domain-driven-design-tech-challenge), [`svelte-file-uploader`](https://github.com/borjalofe/svelte-file-uploader).

---

## Community projects

Work built for a community that needs it, not for a demo.

### [astro-design-system](https://github.com/ISC2-Chapter-Spain/astro-design-system)

Shared design system for the ISC2 Spain Chapter, built with Astro: design tokens, a React/Tailwind UI package, Storybook documentation and accessibility tests across a pnpm monorepo.

- Not published on npm (the workspace is private; the chapter consumes it from source)
- [My pull requests](https://github.com/ISC2-Chapter-Spain/astro-design-system/pulls?q=is%3Apr+author%3Aborjalofe) — the largest single surface I contribute to

---

## Latest posts

<!-- BLOG-POST-LIST:START -->
- [Hello, content repo](https://github.com/borjalofe/blog/blob/main/content/posts/en/hello-content-repo.md) — 2026-09-14
<!-- BLOG-POST-LIST:END -->

---

## Community

- **[ANBAN](https://asociacionbigdata.es/)** — member (Nov 2026–present). Big data and analytics community in Spain.
- **[Stack & Flow](https://github.com/Stack-and-Flow)** — organizer (Jul 2025–present). Real-world projects, AI in dev workflows, shared learning.
- **[ISC2 Spain Chapter](https://www.isc2chapter-spain.com/)** — active member (Sep 2024–present). Security community, CPEs, events.

---

## Experience

Recent roles, security + AI angle. Titles reflect what I did, not a corporate ladder.

### Verymuch.AI — AI Architect

**May 2026 – Present** · Remote

- Spec-driven development and coding agents for base-code generation, with architectural and quality review before merge
- Failure behavior and deterministic alternatives weighed explicitly in LLM integrations

### HuMaIND — Senior Product Engineer

**Apr 2025 – Jun 2026** · Remote

- Split front and back for least privilege and need-to-know; less exposure of sensitive logic and data
- Frontend monorepo organized as libraries aligned with user stories; PlopJS + CI for repeatable codegen
- Multi-stage Docker builds cut the final image to a tenth; hardening and code signing included
- Delivered 11 weeks ahead of schedule (21% less time than expected) while absorbing the team's blocking tasks

### Rankia — Senior Software Architect

**Nov 2024 – Apr 2025** · Valencia · On-site

- Moved four Next.js apps and WordPress into a monorepo with hexagonal architecture: 60% less development, review and maintenance time
- Cloudflare and Vercel deploy automation; AI-generated changelogs and release notifications
- +20% unit test coverage in under a month
- Bitwarden Enterprise password-security protocol rollout

### BeDisruptive — Team Lead / Senior Fullstack Engineer

**Sep 2022 – Nov 2024**

- CI standard: ESLint, SonarQube, Trivy, Grype, DefectDojo; unified Git hooks, Makefile, template repos
- Vulnerabilities tied to HTTP methods; APIs and frontend redesigned when the fix required it (real SDL)
- PlopJS-driven rebuild of an affected project: three weeks against fourteen months, roughly 95% less time
- Docker rootless; React/Next.js, NestJS/FastAPI, PostgreSQL, OpenSearch across the stack

### Xinxeta — Team Lead / Senior Fullstack Engineer

**Nov 2021 – Sep 2022**

- WordPress setup and design system automated with WP-CLI: 37% less development time
- Atomic updates with rollback: 13.5% less maintenance
- Client onboarding standardized; Asana–Slack notifications automated

### Microaltor — Chief Technology Officer

**Oct 2018 – Nov 2021**

- Content optimisation system for insurance: Angular/Sass backoffice, Next.js frontend, PHP/Slim + MariaDB backend
- REST/SOAP integrations, Django bridges and third-party payment gateways
- Next.js for per-user content hyper-personalisation and per-agent visual identity
- Debian servers automated with 3-2-1 backups: 27% less maintenance; 40.5% commercial productivity gain

### Earlier

- **Code Diem** — freelance, Oct 2011 – Dec 2022 (secondary activity): digital businesses with WordPress, automation, WPO and SEO for IdeColor, Habitale and Academia CEISAL
- **Astair** (co-founder), **Teccon**, **DAESA**, **Labhuman** — 2006–2010, with C#/ASP.NET/Oracle, Java/Eclipse and ASP/MySQL

---

## Education & certifications

| Item | Notes |
|------|--------|
| **UPV** | Ingeniería Técnica en Informática de Gestión, 2001–2008 |
| **GeeksHubs Academy** | Tech Management & Leadership Bootcamp, 2023–2024 (130 h) |
| **IMBS** | Máster en Creación de Negocios Digitales, 2014–2015 |
| **CCA-F** | Certified Claude Architect – Foundations (Jul 2026, Anthropic) |
| **CSSLP** | Certified Secure Software Lifecycle Professional (Sep 2024, ISC2; experience validation in progress) |
| **PSM I** | Professional Scrum Master I (2024, Scrum.org) |
| **ISC2 training** | AI foundations, AI security, secure-by-design, regulation and Zero-Trust (2025–2026) |
| **Languages** | Spanish native; English C1 operational (Cambridge First Certificate B2, C1 certification in progress) |

---

## Stack

**Languages & frameworks**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)

**Testing & quality**

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![React Testing Library](https://img.shields.io/badge/React_Testing_Library-E33332?style=flat&logo=testinglibrary&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat&logo=sonarqube&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat&logo=biome&logoColor=white)

**Build & validation**

![Turborepo](https://img.shields.io/badge/Turborepo-FF1E56?style=flat&logo=turborepo&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white)

**Security & DevSecOps**

![CSSLP](https://img.shields.io/badge/CSSLP-ISC2-005288?style=flat)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=flat&logo=owasp&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat&logo=aquasec&logoColor=white)
![Grype](https://img.shields.io/badge/Grype-1904DA?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**AI & tooling**

![Claude](https://img.shields.io/badge/Claude-Anthropic-191919?style=flat&logo=claude&logoColor=D97757)
![GPT](https://img.shields.io/badge/GPT-OpenAI-412991?style=flat)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-000000?style=flat)
![NaN.builders](https://img.shields.io/badge/NaN.builders-000000?style=flat)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat)
![Plop](https://img.shields.io/badge/PlopJS-596870?style=flat)

**Infra**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Forgejo](https://img.shields.io/badge/Forgejo-FB923C?style=flat&logo=forgejo&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)

---

## Connect

Valencia, Spain · ES / EN

[borjalofe.com](https://borjalofe.com) · [LinkedIn](https://www.linkedin.com/in/borjalofe) · [work-with-me@borjalofe.com](mailto:work-with-me@borjalofe.com)
