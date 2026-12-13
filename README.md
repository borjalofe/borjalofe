# Borja López

**AI Architect** · auditable delivery

Deterministic generation · static review · sovereign inference

Valencia, ES / EN

---

An agent writes nine files for an endpoint in seconds. It cannot tell you whether that
input should be served at all, and review finds out after the files exist.

So the question moves earlier: the contract is the input and the authority, static rules
hold what lint does not, and the commit is part of the plan instead of the step after it.

What I can publish is below. The composition stays private, by design.

---

## What I publish

### Deterministic generation

**[dev-mcp](https://github.com/borjalofe/dev-mcp)** — A NestJS endpoint is nine files and three edits, and a generator that copies a template moves that cost instead of removing it. Here the published endpoint format is the input and the authority: JSON Schema first, then the semantic rules the schema cannot express, each violation reported as one JSON Pointer and one sentence before a byte of the target project changes. The CLI and the MCP server share one emitter, and a test compares their reports byte for byte.

[npm package](https://www.npmjs.com/package/@borjalofe/dev-mcp) · `npm install @borjalofe/dev-mcp`

**[plop-actions-git](https://github.com/borjalofe/plop-actions-git)** — Generators wrote the files and left me to create the repository, stage, commit and push by hand. That break in the flow is where Plop should finish the job, so each work unit gets its own checkout and the generator closes the round: `init`, `remote`, `worktree`, `commit`, `push`.

[npm package](https://www.npmjs.com/package/plop-actions-git) · `npm install plop-actions-git`

### Static review for AI-written code

**[biome-security](https://github.com/borjalofe/biome-security)** — Injection sinks Biome does not report natively, as six GritQL rules, one pull request each, with fixtures that pin where a rule fires and where it stays silent. Every rule ships as `warn` and the gate comes from the runner, so local and CI read the same set.

[npm package](https://www.npmjs.com/package/biome-security) · `npm install --save-dev biome-security`

**[biome-quality](https://github.com/borjalofe/biome-quality)** — The lint concepts Biome does not ship, under stable rule names, with parity to the SonarJS, ESLint and unicorn rules teams already gate on. No build step: the artifact is the manifest plus the rules.

[npm package](https://www.npmjs.com/package/biome-quality) · `npm install --save-dev biome-quality`

### Where it runs

**Homelab BIP** — Forgejo, Traefik, Nextcloud, Vaultwarden and local inference on my own hardware. The sandbox where a sovereign setup gets tested before I argue for it in someone else's pipeline.

write-up on [borjalofe.com](https://borjalofe.com)

These pieces are the extractable parts of a delivery system I run day to day. The composition and the internal gates stay private, by design.

**Next:** a Semgrep-based pass for the same static gate.

---

21% ahead of deadline at HuMaIND · 60% less dev, review and maintenance at Rankia · −37% dev at Xinxeta · −27% maintenance at Microaltor · +20% test coverage

---

## Credentials

**Certifications**

- [CCA-F — Certified Claude Architect, Foundations](https://www.credly.com/badges/7a3459b3-c9ba-44bc-8349-f3c03336fd23) · Anthropic, 2026
- [PSM I — Professional Scrum Master](https://www.scrum.org/certificates/1132307) · Scrum.org, 2024
- [Associate of ISC2](https://www.credly.com/badges/cc74669c-d443-4a92-ba9b-6c262d03eacb) · ISC2, Sep 2024 · CSSLP exam passed, experience validation in progress

**Certificates** (professional development, no exam credential)

- [Building AI Strategy Certificate](https://www.credly.com/badges/67703cb7-94cb-4c9d-88af-1b448d980453) · ISC2
- [Zero Trust Strategy Certificate](https://www.credly.com/badges/450f3478-874d-423c-ba9f-5d3c870b3137) · ISC2

**Training:** ISC2 AI foundations, secure-by-design and AI regulation (2025–2026)

---

## Stack

**Hands-on** — what I use in the pieces above

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat&logo=biome&logoColor=white)
![GritQL](https://img.shields.io/badge/GritQL-000000?style=flat)
![PlopJS](https://img.shields.io/badge/PlopJS-596870?style=flat)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-000000?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-FF1E56?style=flat&logo=turborepo&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Forgejo](https://img.shields.io/badge/Forgejo-FB923C?style=flat&logo=forgejo&logoColor=white)

**Architecture and leadership** — what I decide and defend

Hexagonal boundaries · monorepos · secure development lifecycle and threat modeling · SBOM and supply chain · local inference and LLM gateways · spec-driven delivery with coding agents

**Foundations** — the earlier career I still lean on

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat&logo=wordpress&logoColor=white)

---

## Community

- [ANBAN](https://asociacionbigdata.es/) · [LinkedIn](https://www.linkedin.com/company/big-data-asociacion) — member, Nov 2026–present
- [Stack & Flow](https://github.com/Stack-and-Flow) — organizer, Jul 2025–present
- [ISC2 Spain Chapter](https://www.isc2chapter-spain.com/) · [LinkedIn](https://www.linkedin.com/company/isc2chapter-spain) · [GitHub](https://github.com/ISC2-Chapter-Spain) — active member, Sep 2024–present
  - [astro-design-system](https://github.com/ISC2-Chapter-Spain/astro-design-system) — the largest single surface I contribute to

---

## Contact

Valencia, Spain · ES / EN

[borjalofe.com](https://borjalofe.com) · [LinkedIn](https://www.linkedin.com/in/borjalofe) · [work-with-me@borjalofe.com](mailto:work-with-me@borjalofe.com)

<!-- BLOG-POST-LIST:START -->
<!-- BLOG-POST-LIST:END -->
