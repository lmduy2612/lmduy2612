<div align="center">

# Duy Luong

**Senior Software Engineer · AI-Native Systems**  
Hybrid RAG · LLM Pipelines · Distributed Backends · Production Quality Engineering

[![Portfolio](https://img.shields.io/badge/Portfolio-lmduy2612.github.io-4F46E5?style=flat-square)](https://lmduy2612.github.io)
[![JobNexus AI](https://img.shields.io/badge/Production-jobnexus.io.vn-1E293B?style=flat-square)](https://jobnexus.io.vn)
[![HireDemand](https://img.shields.io/badge/Analytics-hiredemand.io.vn-1E293B?style=flat-square)](https://hiredemand.io.vn)
[![Email](https://img.shields.io/badge/Email-lmduy2612%40gmail.com-334155?style=flat-square)](mailto:lmduy2612@gmail.com)

</div>

---

## Engineering Focus

Building production AI-Native software systems end-to-end—combining deterministic backend engineering, retrieval-augmented generation, and automated quality gates (active on GitHub since 2017).

- **AI-Native Systems & Hybrid RAG**: Dense 768-dim vector search (`Qdrant`) + `BM25` Reciprocal Rank Fusion (`RRF`), multiplexed SSE LLM streaming, deterministic MCP tool calling, structured extraction, and prompt-injection guardrails.
- **Backend & Distributed Architecture**: `NestJS 11`, `Node.js`, `Python 3.11`, `PostgreSQL 16`, `Redis 7` — two-phase ACID ledgers (`Reserve / Settle / Refund`), differential ETL pipelines, 64-bit SimHash deduplication, and cost-aware multi-model LLM routing.
- **Full-Stack Product Engineering**: `Next.js 15`, `React 19`, `TypeScript`, `Tailwind CSS` — WCAG AA accessibility, Core Web Vitals optimization, and disciplined design systems.
- **Verification & Delivery**: Test-driven development, AST impact analysis, zero-mock contract tests, 3-viewport Playwright E2E gates, and zero-downtime Blue-Green rollouts.

---

## Production Systems

| System | Scope & Architecture | Core Stack | Live |
| :--- | :--- | :--- | :---: |
| **[JobNexus AI](https://jobnexus.io.vn)** | Multi-industry career intelligence & AI copilot indexing **25,000+ active listings** across **23+ sources**; Hybrid RAG (`768d` + `BM25` RRF), 64-bit SimHash deduplication, Ghost Job scoring, and Two-Phase ACID ledger. | `Next.js 15`, `React 19`, `NestJS 11`, `PostgreSQL 16`, `Qdrant`, `Redis 7`, `Python 3.11` | [jobnexus.io.vn](https://jobnexus.io.vn) |
| **[HireDemand Analytics](https://hiredemand.io.vn)** | B2B labor market demand & compensation intelligence platform with automated 6-hour Python ETL pipelines, RBAC analytics API, and Redis-cached reporting. | `React 19`, `Vite`, `Node.js`, `Python 3.11`, `PostgreSQL 16`, `Redis 7` | [hiredemand.io.vn](https://hiredemand.io.vn) |
| **LLM Routing & Engineering Automation** | Cost-aware multi-model gateway separating real-time SSE chat from batched extraction, paired with AST-guided impact verification and pre-merge quality gates. | `TypeScript`, `Python`, `Tree-sitter AST`, `Playwright`, `Docker` | Private |

---

## AI-Native Pipeline Architecture

```text
Multi-Source Ingest ─▶ Regex Pre-Filter (<1ms) ─▶ 64-bit SimHash Dedup (Hamming <= 3)
                                                               │
                                                               ▼
Multiplexed SSE Copilot ◀─ Hybrid RRF (768d Vector + BM25) + MCP Tools ◀─ Batched LLM Extraction
                                                               │
                                                               ▼
                                                   PostgreSQL 16 + Qdrant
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

**50+ merged external PRs** across TypeScript, Rust, and Go repositories since 2017. Highlights from [`Heliobond/frontend`](https://github.com/Heliobond/frontend):

| PR | Problem | Engineering Fix |
| :--- | :--- | :--- |
| [#776](https://github.com/Heliobond/frontend/pull/776) | CSP nonce regex rejected valid Base64 tokens & accessibility failures | Updated nonce validation to support full Base64 character set (`+`, `/`, `=`) with minimal lockfile diff |
| [#766](https://github.com/Heliobond/frontend/pull/766) | Hard-coded `allowHttp: false` broke local/plain-HTTP RPC flows | Added dynamic `allowHttpFor(RPC_URL)` evaluation and network passphrase resolution |
| [#769](https://github.com/Heliobond/frontend/pull/769) | Port collisions across parallel E2E production test runs | Enforced dynamic port allocation and disabled `reuseExistingServer` in Playwright config |
| [#768](https://github.com/Heliobond/frontend/pull/768) | Mobile Cumulative Layout Shift (CLS) in hero section | Rendered static SVG during SSR and reserved explicit container dimensions |
| [#779](https://github.com/Heliobond/frontend/pull/779) | Divergent Soroban contract ABI call assertions in test suite | Pinned contract-spec fixtures and validated every `Contract.call` against ABI |

---

## Connect

- **Portfolio**: [lmduy2612.github.io](https://lmduy2612.github.io)
- **Production Platforms**: [jobnexus.io.vn](https://jobnexus.io.vn) · [hiredemand.io.vn](https://hiredemand.io.vn)
- **Email**: `lmduy2612@gmail.com` · Vietnam (Remote-ready)
