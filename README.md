# Haisa Pan

**Senior AI Automation & Full-Stack Engineer** · Founder / Principal Engineer at [YOITAO (`@yoitao-ai`)](https://github.com/yoitao-ai)
Production LLM Workflows, RAG with Verified Citations, MCP Servers & ERP Integrations

`UTC+8 (Remote Worldwide)` · [Website](https://yoitao.com/) · [Contact](https://yoitao.com/contact/) · [Open-Source Org (`@yoitao-ai`)](https://github.com/yoitao-ai)

---

### What I Build

I design and ship production business systems where **LLMs handle unstructured understanding** and **deterministic code enforces business rules, permissions, approvals, and audit trails** — connecting chat, email, PDFs, spreadsheets, and internal knowledge bases directly into ERPs, CRMs, and finance workflows.

- **AI / LLM Systems**: Tool-calling workflows, RAG with word-for-word citation verification, Model Context Protocol (MCP) servers, LangChain / LangGraph, OpenAI & Claude APIs, multi-model cross-checking
- **Backend & Data**: TypeScript, Node.js (NestJS), Python (FastAPI), PostgreSQL, Prisma, Supabase, Vector Databases, idempotent async job queues
- **Frontend & Mobile**: React, Next.js, React Native (Expo)
- **Business Integrations**: Microsoft Dynamics 365 Business Central, WhatsApp, Email / PDF extraction, E-commerce Marketplaces & ERP APIs

> **Note on private repositories**: Most of my recent commercial work lives in private client repositories under NDA. Selected production case studies, public sandboxes, and walkthroughs are linked below; public open-source building blocks are maintained under [@yoitao-ai](https://github.com/yoitao-ai).

---

### Open-Source Building Blocks

| Repository | Stack | Summary |
|---|---|---|
| [**yoitao-ai/approval-gated-actions**](https://github.com/yoitao-ai/approval-gated-actions) | `TypeScript` `PostgreSQL` `MCP` | Zero-runtime-dependency approval gate, idempotency guard, read-back verifier, token-scoped MCP tool guard, and append-only audit trail for LLM agent write actions. |

---

### Selected Production Work

| Project | Role & Stack | Summary | Public Links |
|---|---|---|---|
| **WhatsApp & Email Order Automation for Dynamics 365 Business Central** | Sole developer · `Node.js` `NestJS` `React` `Dynamics 365 BC` | Production order intake for a Singapore food wholesaler from WhatsApp group chats and email/PDF purchase orders into Business Central, with claim-before-process idempotency, health alerts, and chat confirmation. Typically handles **~10,000 WhatsApp orders/month** (production operational estimate) with a **95%+ automation rate**. | [Sandbox](https://orders.yoitao.com/) · [Walkthrough](https://orders.yoitao.com/replay/) · [Case Study](https://yoitao.com/cases/whatsapp-order-agent/) |
| **AI Finance Platform: Multi-Tenant SaaS, Invoice AI & MCP Connector** | Architect & lead developer · `NestJS` `PostgreSQL` `Next.js` `Supabase` `MCP` | Multi-tenant finance platform running in production since Oct 2026. Built the platform foundation (row-level tenant isolation with tenant-scoped DB client and RLS on selected sensitive tables, RBAC & data scopes, short-lived storage links, retries & dead-letter jobs, append-only audit log), LLM invoice extraction covering German VAT cases with code-verified totals/tax and advisor review, plus a live **OAuth 2.1 MCP connector**. | [Overview](https://yoitao.com/solutions/custom-agents/) |
| **Sales CRM with MCP for AI Agents, Send Approval & Delivery Tracking** | Lead developer · `Next.js` `NestJS` `PostgreSQL` `MCP` | Production sales CRM and email workflow where external AI clients connect via a token-scoped MCP server to read replies/contacts, save drafts, and submit for human review. Submitting sends nothing until an authorized reviewer confirms (with a separate allow-listed AI send path guarded by frozen snapshots, content hash, quotas, and explicit user go-ahead), plus 5-state delivery tracking. | [Overview](https://yoitao.com/solutions/ai-crm/) |
| **Marketplace Order, Inventory & Fulfillment Integrations** | Contributor · `Python` `Next.js` `Marketplace & ERP APIs` | Production cross-border e-commerce operations platform unifying marketplace APIs, ERP sync, inventory push rules, multi-parcel tracking write-back, carrier mapping, three-way order reconciliation, and exception recovery. | *(Client system private under NDA)* |

*Sandbox links above run on sample data with no live client ERP, email, or store connected.*

---

### In-House AI Workbench & Technical Pilots

| Project | Scope & Stack | Summary | Public Links |
|---|---|---|---|
| **RAG Document Q&A with Verified Source Citations** | Built & deployed in my own AI workbench · `React` `Node.js` `PostgreSQL` | Multi-knowledge-base Q&A supporting 7 file formats (`txt`, `md`, `html`, `docx`, `pdf`, `xlsx`, `csv`), document versioning and immediate withdrawal, scoped fast/deep Q&A, word-for-word citation checking linked to exact source passages, unsourced-claim detection, conversation traces, RBAC, usage budgets, and append-only audit logs. | [Overview](https://yoitao.com/solutions/knowledge-agent/) · [Showcase](https://app.yoitao.com/#/showcase) |
| **Human-Approved Write Actions with Read-Back Verification** | Built & deployed in my own AI workbench · `React` `Node.js` `PostgreSQL` | Deterministic approval-gated workflow for high-risk business writes: before/after diff preview, human approval inbox, post-write read-back verification, and idempotency designed so resubmitting the same data does not write twice. | [Showcase](https://app.yoitao.com/#/showcase) |
| **Recipe Data Extraction from Excel with Cross-Model Checks** | Python CLI pipeline · Pilot batch of 11 files · `Python` `LLM` | Extracts legacy spreadsheets independently with two models, verifies values against source rows by code, routes disagreements to a third model for re-read, and holds unresolved items for human review. Pilot batch completed in 57.1s (~$0.59 at API list prices), backed by 15 offline decision-logic tests and injected-error tests. | [Sample Run Replay](https://recipe-extraction.pages.dev/) |

---

### Engineering Principles

1. **Deterministic code for math, rules, and writes; LLMs for unstructured input** — financial totals, tax rules, permissions, and state transitions are enforced by code.
2. **Approval gates, idempotency, and read-back checks** — external write operations show diffs first, avoid duplicate execution on retries, and verify the resulting state.
3. **Source-grounded AI outputs** — citations and extracted figures are programmatically checked against source documents rather than trusted blindly.
4. **End-to-end auditability** — tool-call traces, append-only audit logs, and clear separation between AI proposals and human decisions.

---

### Working Together

Available for remote engineering contracts and AI automation consulting (working smoothly with APAC, EU, and AU time zones).

- Website: [yoitao.com](https://yoitao.com/)
- Inquiries: [yoitao.com/contact](https://yoitao.com/contact/)
