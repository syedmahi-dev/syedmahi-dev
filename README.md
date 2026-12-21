<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.svg">
  <img src="assets/profile-banner-light.svg" alt="Syed Mahi — Independent Systems Engineer & Indie Developer" width="100%">
</picture>

<br/>
<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-syedmahi.me-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://syedmahi.me)
[![Case Studies](https://img.shields.io/badge/Case_Studies-Architecture_Deep_Dives-0284C7?style=for-the-badge&logo=bookstack&logoColor=white)](https://syedmahi.me/case-studies)
[![Resume](https://img.shields.io/badge/Resume-Interactive_%26_PDF-4F46E5?style=for-the-badge&logo=readthedocs&logoColor=white)](https://syedmahi.me/resume)
[![Email](https://img.shields.io/badge/Email-info%40syedmahi.me-059669?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@syedmahi.me)

<br/>

[Open Source](#flagship-open-source) · [Systems Portfolio](#systems--architecture-case-studies) · [Technical Stack](#technical-stack) · [Engineering Principles](#engineering-principles)

</div>

---

## About

I design and ship **high-throughput systems software, database-enforced multi-tenant backends, and privacy-first developer & productivity tools**.

My work sits at the boundary between **systems correctness and practical product utility** — from saturating local PCIe NVMe bandwidth in Rust with unbuffered Direct I/O, to enforcing PostgreSQL `FORCE ROW LEVEL SECURITY` isolation across multi-tenant SaaS architectures, to framing LLM outputs as bounded, self-healing compilation pipelines rather than raw prompt generation.

---

## Flagship Open Source

| Repository | Domain | Engineering Highlights | Links |
| :--- | :--- | :--- | :--- |
| **[`hypercopy`](https://github.com/syedmahi-dev/hypercopy)** | Rust · Storage I/O | Bare-metal 5-tier copy CLI engine (`FSCTL_DUPLICATE_EXTENTS_TO_FILE`, `CopyFile2`, overlapped Direct DMA, 64 KB Win32 directory fetch, `mimalloc`, AVX-512 BLAKE3). **3.78 GB/s peak · <18 MB RAM across 100 GB endurance**. | [Repo](https://github.com/syedmahi-dev/hypercopy) · [Case Study](https://syedmahi.me/projects/hypercopy) |
| **[`slidecrafter-ai`](https://github.com/syedmahi-dev/slidecrafter-ai)** | React 19 · AI Compiler | Browser-native presentation compiler with client-side PDF/DOCX/XLSX & multimodal Vision ingestion, dual Gemini/GitHub Models backends, and a **sandboxed AABB layout QA self-healing loop** exporting native `.pptx`. | [Live App](https://slidecrafter-ai.vercel.app) · [Repo](https://github.com/syedmahi-dev/slidecrafter-ai) |
| **[`email-automator`](https://github.com/syedmahi-dev/email-automator)** | Next.js · Gmail API | Schema-agnostic bulk email engine with multi-CSV deterministic joining, Handlebars interpolation, automatic PDF attachment matching, RFC 2045 MIME chunking, and **zero server data retention**. | [Live App](https://emailauto.syedmahi.me) · [Repo](https://github.com/syedmahi-dev/email-automator) |
| **[`Classroom-Management-System`](https://github.com/syedmahi-dev/Classroom-Management-System)** | Next.js 14 · Prisma · PWA | Self-hostable **GPL-3.0** university cohort portal with alternating Type A/B odd-even lab routines, holiday week shifting, direct-to-Google-Drive resumable uploads, TOTP 2FA, SSE live updates, and FCM push alerts. | [Repo](https://github.com/syedmahi-dev/Classroom-Management-System) · [Case Study](https://syedmahi.me/projects/ipe24-classroom) |
| **[`answer-discovery-geo`](https://github.com/syedmahi-dev/answer-discovery-geo)** | Python · Agent Skills | Open-format Agent Skill implementing an **8-phase evidence-gated GEO/AEO workflow** — unbranded question discovery, honest fit scoring (`3F+2I+2E+2G-R`), `OAI-SearchBot` readiness audits, and ChatGPT Search baselines. | [Repo](https://github.com/syedmahi-dev/answer-discovery-geo) |

> **Indie Product in Development:** **[Vendryx](https://getvendryx.com)** — a unified commerce platform for physical shops, F-commerce, and web storefronts with built-in AI customer support and automated COD order confirmation calling.

---

## Systems & Architecture Case Studies

Selected private & client production architectures documented with full threat models, invariants, and trade-offs on **[syedmahi.me/case-studies](https://syedmahi.me/case-studies)**:

| System | Stack | Core Architectural Invariant | Deep Dive |
| :--- | :--- | :--- | :--- |
| **Vendryx Commerce** | `Rust` · `PostgreSQL` · `FORCE RLS` | Database-enforced tenant isolation across all merchant queries & inventory transitions | [Read Case Study](https://syedmahi.me/projects/vendryx-commerce) |
| **LogBook** | `Go (chi, pgx)` · `Next.js` · `PowerSync` | Single-binary Go API deriving `org_id` strictly from verified JWT claims + offline-first educator sync | [Read Case Study](https://syedmahi.me/projects/logbook) |
| **Space Control Plane** | `17-Crate Rust / Axum` · `Entra ID OIDC` | Multi-product B2B org/plan/entitlement control plane with **zero cross-database reads** via versioned connectors | [Read Case Study](https://syedmahi.me/projects/space) |
| **AI Factory Hub** | `TypeScript` · `Python` · `SLM Evals` | Agentic IDE with explicit tool contracts, evaluation gates, and LoRA/QLoRA SLM fine-tuning pipelines | [Read Case Study](https://syedmahi.me/projects/ai-factory-hub) |
| **HallSight** | `Rust` · `PostgreSQL` · `mTLS` | Strict observe-only security monitoring with SHA-256 hash-chained audit logs and durable disk-backed outbox | [Read Case Study](https://syedmahi.me/projects/hall-security) |
| **Intelligent ERP** | `TypeScript` · `PostgreSQL` · `SLMs` | Bounded SLM extraction strictly separated from deterministic PostgreSQL three-way match procurement rules | [Read Case Study](https://syedmahi.me/projects/erp-systems) |

---

## Technical Stack

<table>
  <tr>
    <td valign="top" width="50%">
      <strong>Systems, Storage & Backend</strong><br/><br/>
      <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma"/>
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
    </td>
    <td valign="top" width="50%">
      <strong>Frontend, AI Tooling & Testing</strong><br/><br/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
      <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
      <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/>
      <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
      <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
    </td>
  </tr>
</table>

---

## Engineering Principles

- **Enforce invariants at the lowest possible layer** — PostgreSQL `FORCE RLS`, verified JWT tenant boundaries, and typed connector contracts beat application-layer conventions.
- **Treat AI as a bounded compiler stage, not magic** — separate stochastic model generation from deterministic validation, AABB layout verification, and human-in-the-loop approval gates.
- **Zero unnecessary data retention** — parse documents, spreadsheets, and credentials in browser memory whenever a server isn't strictly required.
- **Measure on real hardware** — publish reproducible benchmarks, explicit limits, and honest failure modes.

---

<div align="center">

Available for independent systems engineering, architecture reviews, and open-source collaboration.  
**[syedmahi.me](https://syedmahi.me)** · **[info@syedmahi.me](mailto:info@syedmahi.me)**

</div>
