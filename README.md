# Yurii Volf — AI System Architect & Senior Full-Stack / Web3 Engineer

> **100% Remote · Odesa, Ukraine (EET / UTC+2 — EU & US East overlap)**
> Architecting production AI control planes, Model Context Protocol (MCP) infrastructure, zero-dependency TypeScript/Node.js v24 backends, hybrid RAG retrieval pipelines, and security-hardened Web3 systems.

[![Website](https://img.shields.io/badge/Portfolio-yuriivolf.dev-3b82f6?style=flat-square)](https://yuriivolf.dev)
[![Live Demo](https://img.shields.io/badge/Live%20Control%20Plane-demo.yuriivolf.dev-0f766e?style=flat-square)](https://demo.yuriivolf.dev)
[![Workspace Video](https://img.shields.io/badge/Workspace%20Demo-28s%204K-dc2626?style=flat-square)](https://youtu.be/J42XLxXDHkM)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yurii--volf--dev-0a66c2?style=flat-square)](https://www.linkedin.com/in/yurii-volf-dev/)
[![Email](https://img.shields.io/badge/Email-yurii.volf.dev%40gmail.com-334155?style=flat-square)](mailto:yurii.volf.dev@gmail.com)

---

## Flagship Open-Source Repositories (MIT · 8 Green-CI Suites · 79/79 Tests)

| Repository | Architecture & Security Focus | Stack | Tests & CI |
|---|---|---|---|
| [**mcp-enterprise-gateway**](https://github.com/yurii-volf-dev/mcp-enterprise-gateway) | Production-style MCP gateway with `stdio` + Streamable HTTP transports, RBAC profiles, sliding-window rate limiting, `execFile` isolation, redacted audit logs & SHA-256 payload-bound approval gates | TypeScript 5.8 · Node.js v24 · JSON-RPC 2.0 | **17/17 passing**<br/>[![CI](https://github.com/yurii-volf-dev/mcp-enterprise-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/mcp-enterprise-gateway/actions/workflows/ci.yml) |
| [**ai-human-approval-engine**](https://github.com/yurii-volf-dev/ai-human-approval-engine) | Human-in-the-Loop (HITL) control plane with deterministic risk policy classification, regex injection pre-filter, SHA-256 payload locks, Global Kill Switch & hash-chained audit ledger | TypeScript 5.8 · Node.js v24 · REST + UI | **7/7 passing**<br/>[![CI](https://github.com/yurii-volf-dev/ai-human-approval-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/ai-human-approval-engine/actions/workflows/ci.yml) |
| [**hybrid-rag-ingestion-kit**](https://github.com/yurii-volf-dev/hybrid-rag-ingestion-kit) | Secure RAG ingestion & retrieval engine with SSRF URL guard, automated secret redaction, heading-aware Markdown chunker, Okapi BM25 + 256-dim vector RRF fusion & SHA-256 snapshots | TypeScript 5.8 · Node.js v24 · REST + UI | **6/6 passing**<br/>[![CI](https://github.com/yurii-volf-dev/hybrid-rag-ingestion-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/hybrid-rag-ingestion-kit/actions/workflows/ci.yml) |
| [**idempotent-payment-ledger**](https://github.com/yurii-volf-dev/idempotent-payment-ledger) | Financial payment reservation & settlement engine with HMAC quotes, HTTP Idempotency-Key locks, Ed25519 ownership proofs, Stripe-style HMAC webhooks, fsync SHA-256 WAL & 7-day reconciler | TypeScript 5.8 · Node.js v24 · REST + UI | **6/6 passing**<br/>[![CI](https://github.com/yurii-volf-dev/idempotent-payment-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/idempotent-payment-ledger/actions/workflows/ci.yml) |
| [**saas-rbac-starter**](https://github.com/yurii-volf-dev/saas-rbac-starter) | Multi-tenant SaaS RBAC backend with scrypt auth, RFC 7519 HS256 JWTs, refresh token family theft revocation, non-escalating scoped API keys, tenant-isolated SSE & SHA-256 audit chains | TypeScript 5.8 · Node.js v24 · REST + UI | **5/5 passing**<br/>[![CI](https://github.com/yurii-volf-dev/saas-rbac-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/saas-rbac-starter/actions/workflows/ci.yml) |
| [**solidity-vesting-sale-suite**](https://github.com/yurii-volf-dev/solidity-vesting-sale-suite) | Security-hardened Solidity 0.8.24 + OpenZeppelin 5 suite: 28M capped ERC-20 with `_update` linear vesting lock, 12-round progressive price controller, reentrancy-guarded sale & 9-tier ERC-1155 staking pass | Solidity 0.8.24 · OpenZeppelin 5 · Hardhat | **16/16 passing** (independent audit pending)<br/>[![CI](https://github.com/yurii-volf-dev/solidity-vesting-sale-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/solidity-vesting-sale-suite/actions/workflows/ci.yml) |
| [**support-agent-desk**](https://github.com/yurii-volf-dev/support-agent-desk) | 5-stage AI support desk with grounded RAG citations, deterministic QA judge, atomic PostgreSQL human escalation queue, RAG Failure Diagnostics Clinic & 64-ticket CI eval gate (`98.44%` replay accuracy, `19/20` human-audit agreement) | Python 3.12 · FastAPI · PostgreSQL 16 · Docker | **13/13 passing** (+ 64-ticket eval gate)<br/>[![CI](https://github.com/yurii-volf-dev/support-agent-desk/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/support-agent-desk/actions/workflows/ci.yml) |
| [**mcp-gateway-k8s**](https://github.com/yurii-volf-dev/mcp-gateway-k8s) | Distributed 3-replica MCP gateway on Kubernetes (Helm v3, HPA, PDB, NetworkPolicy) with Redis 7 Lua sliding-window rate limits, PostgreSQL 16 atomic single-use approvals, SHA-256 audit chain & live `kind`/`k6` pod-chaos CI | TypeScript 5.8 · Kubernetes/Helm · Redis 7 · PG 16 · k6 | **9/9 passing** (+ kind/k6 chaos CI)<br/>[![CI](https://github.com/yurii-volf-dev/mcp-gateway-k8s/actions/workflows/ci.yml/badge.svg)](https://github.com/yurii-volf-dev/mcp-gateway-k8s/actions/workflows/ci.yml) |

> Open-source reference implementations built in December 2026 to demonstrate architecture, security, and testing patterns used in client work.

---

## Core Engineering Highlights

- **AI Systems & Multi-Agent Infrastructure:** Custom Model Context Protocol (MCP) servers (`@modelcontextprotocol/sdk` & raw JSON-RPC 2.0), Claude Code (31 domain skills) + Antigravity CLI workflows, SQL/vector retrieval, content-addressed ingestion, and cryptographic human sign-off gates.
- **Backend & Cloud Operations:** Express 5, TypeScript 5.8, Node.js v24 ESM, Python 3.12 (FastAPI), OAuth 2.1 / JWT / RBAC, Redis rate limiting, MongoDB/PostgreSQL, Docker, Kubernetes/Helm (`mcp-gateway-k8s`), PM2, NGINX, systemd timers, and Cloudflare Workers/Tunnels across **13+ operated web properties**.
- **Web3 & Smart Contract Security:** **5 Ethereum mainnet contracts** deployed (ERC-20, RBAC, bundles vendor, reentrancy-guarded NFT claims) + 4-contract Hardhat reference suite (**16/16 Solidity tests**, independent audit pending) and a live **Solana / Metaplex Core** Ed25519 payment verification server (**69/69 storefront & order tests**).
