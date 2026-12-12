# Dawit Bayou Kassie

Senior full-stack engineer and solutions architect in Addis Ababa, Ethiopia. Three-plus years building production systems: multi-tenant SaaS, enterprise internal platforms and central identity. Strongest in Node.js, NestJS, TypeScript and PostgreSQL. I build teams as well as systems, and I teach agentic, AI-assisted development.

I like systems where correctness is checkable: rules enforced in the database, a test that proves each guarantee, and runbooks an operations team can follow.

**Portfolio and resume:** [dawitbkportfolio.vercel.app](https://dawitbkportfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/dawit-b-kassie) · dawitbk01@gmail.com

## What I work on

- **At work:** I lead architecture and delivery of a group's internal platform: a custom OpenID Connect single sign-on service with back-channel logout, a document and records system, a guest management system, a social media governance platform, offline-signed licensing and signed releases. The three production systems carry more than 4,000 automated tests (1,032, 2,118 and 862). I also designed KUP, the group integration programme, and I am the technical lead on the point-of-sale and e-invoice integration with Dynamics 365, which is in progress. The source is private, so each system has a public showcase with the write-up, screenshots and a live demo, and a company-neutral edition of the code that is public (below).
- **Teaching and AI:** the department's six developers were copying code out of a public chatbot, so I trained them in Node, Express, NestJS, React, Next.js and PostgreSQL, and then in agentic development, context and prompt engineering, token management, loop engineering, RAG system design and local models (Ollama, LM Studio). I moved the company to Claude, from the finance director and the CTO to the CEO, wrote the rules our AI coding tools work under (never claim success without running the code), and wrote 79 training files and eight recorded guides.
- **In the open:** the repositories below.

## Company-neutral editions (public source)

The same code as the internal platform with the company's names and data removed. Each edition is brought level with the source by one script, and runs its own tests in CI.

| Edition | What it is |
| --- | --- |
| [sso-saas](https://github.com/DawitBK/sso-saas) | OpenID Connect identity provider with an admin console, app launcher, licensing and a token bridge for systems that own their sessions. |
| [dms-saas](https://github.com/DawitBK/dms-saas) | Document and records management: approvals, e-signing, retention, encrypted storage, a disaster-recovery runbook. |
| [gms-saas](https://github.com/DawitBK/gms-saas) | Guest and visitor management: approvals, escalation, door-access credentials, notifications. |
| [saas-platform](https://github.com/DawitBK/saas-platform) | Runs the three systems and four product apps together on one machine with Docker Compose: one door on loopback, restart policies and tests that keep the pieces in step. [Architecture](https://github.com/DawitBK/saas-platform/blob/main/docs/ARCHITECTURE.md). |

Three technical notes read from that code, each ending with what the design does not give you: [single sign-on for a system that owns its sessions](https://github.com/DawitBK/saas-platform/blob/main/docs/articles/sso-for-a-system-that-owns-its-sessions.md), [a licence check that cannot lock you out](https://github.com/DawitBK/saas-platform/blob/main/docs/articles/licensing-that-never-deletes-data.md) and [restoring a system whose files are encrypted](https://github.com/DawitBK/saas-platform/blob/main/docs/articles/restoring-a-system-with-encrypted-files.md).

## Platform showcases (source private, access on request)

| Showcase | What it is |
| --- | --- |
| [sso-showcase](https://github.com/DawitBK/sso-showcase) | Custom OpenID Connect identity provider with an admin console and app launcher. |
| [dms-showcase](https://github.com/DawitBK/dms-showcase) | Multi-tenant document and records platform: approvals, e-signing, retention, correspondence. |
| [gms-showcase](https://github.com/DawitBK/gms-showcase) | Visitor and access-management platform: approvals, escalation, door-access credentials. |

Try them with the sandbox administrator login on the [portfolio](https://dawitbkportfolio.vercel.app/#demos).

## Open-source projects

| Project | What it is |
| --- | --- |
| [retail-os](https://github.com/DawitBK/retail-os) | Point of sale, weighted-average inventory and double-entry accounting where the stock and the books cannot disagree. |
| [jobpilot](https://github.com/DawitBK/jobpilot) | Multi-tenant job-search platform with row-level security, a transparent matching engine and a hash-chained audit trail. |
| [martronics](https://github.com/DawitBK/martronics) | E-commerce platform: catalog, cart, orders and payments ([live](https://martronics.vercel.app)). |
| [library-management-system](https://github.com/DawitBK/library-management-system) | Library back office and public catalogue: lending, holds, fines, reports ([live](https://library-management-system-lyart-pi.vercel.app)). |
| [workspace](https://github.com/DawitBK/workspace) | Control repo for a developer machine: manifest, read-only doctor and clean-up with undo. |

The first four share a stack: NestJS 12, Drizzle, PostgreSQL 18, Zod contracts that generate the OpenAPI document, Next.js 16 and Vitest.
