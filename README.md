<div align="center">

# Duy Luong

**Freelance Senior Software Engineer · AI-Native Systems**  
Hybrid RAG · LLM Pipelines · Distributed Backends · Production Quality Engineering

[![Available][badge-status]][email]
[![Rate][badge-rate]][email]
[![Portfolio][badge-portfolio]][portfolio]
[![Email][badge-email]][email]

Live Systems: [JobNexus AI][jobnexus] · [HireDemand Analytics][hiredemand]

</div>

---

## Freelance Services

I partner with startups and engineering teams worldwide (`20 hrs/week`, remote with EU business-hour overlap from Vietnam, UTC+7) to ship reliable AI-Native and full-stack software — with hands-on domain experience in recruitment & labor-market tech:

- **AI & Hybrid RAG MVPs (for Startups)**: End-to-end retrieval and copilot products built with dense 768-dim vector search (`Qdrant`) + `BM25` Reciprocal Rank Fusion (`RRF`), multiplexed SSE streaming, deterministic `MCP` tool calling, structured extraction, and prompt-injection guardrails.
- **LLM Cost & Pipeline Optimization (for Engineering Teams)**: Sub-ms regex pre-filtering, 64-bit `SimHash` deduplication (`Hamming <= 3`), dual-lane LLM routing (isolating interactive chat from batched extraction), and Two-Phase ACID credit ledgers (`Reserve / Settle / Refund`).
- **Full-Stack NestJS & Next.js Delivery (Recruitment & SaaS Products)**: Production web apps and differential ETL pipelines (`Next.js 15`, `React 19`, `NestJS 11`, `PostgreSQL 16`, `Redis 7`, `Python 3.11`), backed by recruitment-tech domain experience, WCAG AA accessibility, AST impact analysis, zero-mock contract tests, 3-viewport Playwright E2E gates, and Blue-Green rollouts.

---

## Production Systems

| System | Scope & Architecture | Core Stack | Live |
| :--- | :--- | :--- | :---: |
| **[JobNexus AI][jobnexus]** | Multi-industry career intelligence & AI copilot indexing **25,000+ active listings** across **23+ sources**; Hybrid RAG (`768d` + `BM25` RRF), 64-bit SimHash deduplication, Ghost Job scoring, and Two-Phase ACID ledger. | `Next.js 15`, `React 19`, `NestJS 11`, `PostgreSQL 16`, `Qdrant`, `Redis 7`, `Python 3.11` | [Live][jobnexus] |
| **[HireDemand Analytics][hiredemand]** | B2B labor market demand & compensation intelligence platform with automated 6-hour Python ETL pipelines, RBAC analytics API, and Redis-cached reporting. | `React 19`, `Vite`, `Node.js`, `Python 3.11`, `PostgreSQL 16`, `Redis 7` | [Live][hiredemand] |
| **LLM Routing & Engineering Automation** | Cost-aware multi-model gateway separating real-time SSE chat from batched extraction, paired with AST-guided impact verification and pre-merge quality gates. | `TypeScript`, `Python`, `Tree-sitter AST`, `Playwright`, `Docker` | Private |

[![JobNexus AI — Live Production Interface](./assets/jobnexus-preview.webp)][jobnexus]  
*JobNexus AI ([jobnexus.io.vn][jobnexus]) — Multi-source recruitment intelligence & AI copilot.*

---

## AI-Native Pipeline Architecture

```text
Multi-Source Ingest ─▶ Regex (<1ms) ─▶ 64-bit SimHash (Hamming <= 3)
                                                     │
                                                     ▼
PostgreSQL 16 + Qdrant ◀───── Batched LLM Extraction ┘
          │
          ▼
Hybrid RRF (768d + BM25) + MCP Tools ─▶ Multiplexed SSE Copilot
```

---

## Core Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **AI & RAG** | Hybrid RAG (`Qdrant` 768d + `BM25` RRF), `MCP` Tool Calling, Multiplexed SSE Streaming, Structured LLM Extraction, `SimHash` LSH |
| **Backend & Data** | `TypeScript`, `NestJS 11`, `Node.js`, `Python 3.11`, `PostgreSQL 16`, `Prisma ORM`, `Redis 7`, Two-Phase ACID Ledgers |
| **Frontend & Web** | `Next.js 15`, `React 19`, `Vite`, `Tailwind CSS`, Semantic HTML5, WCAG AA, Core Web Vitals |
| **Systems & Quality** | `Docker`, `Playwright` E2E (3-Viewport), `Tree-sitter` AST Impact Analysis, `Nginx`, Blue-Green Deployments |

---

## Selected Open-Source Contributions

**50+ merged external PRs** across TypeScript, Rust, and Go repositories since 2017. Highlights from [`Heliobond/frontend`][heliobond]:

| PR | Problem | Engineering Fix |
| :--- | :--- | :--- |
| [#776][pr-776] | CSP nonce regex rejected valid Base64 tokens & accessibility failures | Updated nonce validation to support full Base64 character set (`+`, `/`, `=`) with minimal lockfile diff |
| [#766][pr-766] | Hard-coded `allowHttp: false` broke local/plain-HTTP RPC flows | Added dynamic `allowHttpFor(RPC_URL)` evaluation and network passphrase resolution |
| [#769][pr-769] | Port collisions across parallel E2E production test runs | Enforced dynamic port allocation and disabled `reuseExistingServer` in Playwright config |
| [#768][pr-768] | Mobile Cumulative Layout Shift (CLS) in hero section | Rendered static SVG during SSR and reserved explicit container dimensions |
| [#779][pr-779] | Divergent Soroban contract ABI call assertions in test suite | Pinned contract-spec fixtures and validated every `Contract.call` against ABI |

---

## Hire Me / Engagement Terms

- **Availability**: `20 hrs/week` (Remote · EU business-hour overlap, UTC+7)
- **Starting Rate**: `From $15/hr` (hourly or fixed-scope milestones)
- **Domain Experience**: Recruitment & Labor Market Tech · AI-Native Systems
- **Email**: [lmduy2612@gmail.com][email]
- **Portfolio**: [lmduy2612.github.io][portfolio]
- **Live Platforms**: [jobnexus.io.vn][jobnexus] · [hiredemand.io.vn][hiredemand]

[badge-status]: https://img.shields.io/badge/Available-20%20hrs%2Fwk%20%C2%B7%20EU%20Hours-10B981?style=flat-square
[badge-rate]: https://img.shields.io/badge/Rate-From%20%2415%2Fhr-4F46E5?style=flat-square
[badge-portfolio]: https://img.shields.io/badge/Portfolio-lmduy2612.github.io-1E293B?style=flat-square
[badge-email]: https://img.shields.io/badge/Email-lmduy2612%40gmail.com-334155?style=flat-square
[portfolio]: https://lmduy2612.github.io
[jobnexus]: https://jobnexus.io.vn
[hiredemand]: https://hiredemand.io.vn
[email]: mailto:lmduy2612@gmail.com?subject=Freelance%20Project%20Inquiry
[heliobond]: https://github.com/Heliobond/frontend
[pr-776]: https://github.com/Heliobond/frontend/pull/776
[pr-766]: https://github.com/Heliobond/frontend/pull/766
[pr-769]: https://github.com/Heliobond/frontend/pull/769
[pr-768]: https://github.com/Heliobond/frontend/pull/768
[pr-779]: https://github.com/Heliobond/frontend/pull/779
