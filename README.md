# Haisa Pan

**Senior AI Automation & Full-Stack Engineer** · Founder / Principal Engineer at [YOITAO (`@yoitao-ai`)](https://github.com/yoitao-ai)  
Production LLM Workflows, Cited RAG, MCP Servers & ERP Integrations · `UTC+8 (Remote Worldwide)`

<p>
  <a href="https://github.com/yoitao-ai"><img src="https://img.shields.io/badge/Org-@yoitao--ai-0F1B2D?style=for-the-badge&logo=github&logoColor=F4F1EA" alt="YOITAO Organization" /></a>
  <a href="https://github.com/yoitao-ai/approval-gated-actions"><img src="https://img.shields.io/badge/Open_Source-approval--gated--actions-FF5A1F?style=for-the-badge&logo=typescript&logoColor=white" alt="approval-gated-actions" /></a>
  <a href="https://yoitao.com/"><img src="https://img.shields.io/badge/Website-yoitao.com-0B7A64?style=for-the-badge&logo=googlechrome&logoColor=white" alt="yoitao.com" /></a>
</p>

---

### What I Build

I design and ship production business systems where **LLMs handle unstructured understanding** and **deterministic code enforces business rules, permissions, approvals, and audit trails** — connecting chat, email, PDFs, spreadsheets, and internal knowledge bases into ERPs, CRMs, and finance workflows.

- **AI / LLM Systems**: Tool-calling workflows, Cited RAG (word-for-word citation checking), Model Context Protocol (MCP) servers, LangChain / LangGraph, OpenAI & Claude APIs, multi-model cross-checking
- **Backend & Data**: TypeScript, Node.js (NestJS), Python (FastAPI), PostgreSQL, Prisma, Supabase, Vector Databases, idempotent async job queues
- **Frontend & Mobile**: React, Next.js, React Native (Expo)
- **Business Integrations**: Microsoft Dynamics 365 Business Central, WhatsApp, Email / PDF extraction, E-commerce Marketplaces & ERP APIs

> **Note on private repositories**: Most of my recent commercial work lives in private client repositories under NDA. Clean-room open-source building blocks and reference systems are maintained under [@yoitao-ai](https://github.com/yoitao-ai): [`approval-gated-actions`](https://github.com/yoitao-ai/approval-gated-actions), [`cited-rag-verifier`](https://github.com/yoitao-ai/cited-rag-verifier), [`cross-model-extractor`](https://github.com/yoitao-ai/cross-model-extractor), [`ocr-task-service`](https://github.com/yoitao-ai/ocr-task-service), and [`routeboard`](https://github.com/yoitao-ai/routeboard).

---

### Selected Production Deliveries

#### WhatsApp & Email Order Automation for Dynamics 365 Business Central
- **Role & Stack**: Sole developer · `Node.js` `NestJS` `React` `Dynamics 365 Business Central`
- **Delivery**: Production order intake for a Singapore food wholesaler into Business Central — handling WhatsApp group-chat orders alongside email/PDF purchase orders (which create RFQs in Business Central first and convert to sales orders after the wholesaler confirms them in BC), with claim-before-process idempotency, health alerts, and chat confirmation. Typically handles **~10,000 WhatsApp orders/month** (production operational estimate) with a **95%+ automation rate**.
- **Public Links**: [Interactive Sandbox](https://orders.yoitao.com/) *(sample data, no real ERP connected)* · [Walkthrough](https://orders.yoitao.com/replay/) · [Case Study](https://yoitao.com/cases/whatsapp-order-agent/)

#### AI Finance Platform: Multi-Tenant SaaS, Invoice AI & MCP Connector
- **Role & Stack**: Architect & lead developer · `NestJS` `PostgreSQL` `Next.js` `Supabase` `MCP`
- **Delivery**: Multi-tenant finance platform running in production since Oct 2026. Designed the platform foundation (row-level tenant isolation via tenant-scoped DB client and RLS on selected sensitive tables, RBAC & data scopes, short-lived storage links, retries & dead-letter jobs, append-only audit log), LLM invoice extraction covering German VAT cases with code-verified totals/tax and advisor review, plus a live **OAuth 2.1 MCP connector**.
- **Public Links**: [Solution Overview](https://yoitao.com/solutions/custom-agents/)

#### Sales CRM with MCP for AI Agents, Send Approval & Delivery Tracking
- **Role & Stack**: Lead developer · `Next.js` `NestJS` `PostgreSQL` `MCP`
- **Delivery**: Production sales CRM and email workflow where external AI clients connect via a token-scoped MCP server to read replies/contacts, save drafts, and submit for human review. Submitting sends nothing until an authorized reviewer confirms (with a separate allow-listed AI send path guarded by frozen snapshots, content hash, quotas, and explicit user go-ahead), plus 5-state delivery tracking.
- **Public Links**: [Solution Overview](https://yoitao.com/solutions/ai-crm/)

#### Marketplace Order, Inventory & Fulfillment Integrations
- **Role & Stack**: Contributor · `Python` `Next.js` `Marketplace & ERP APIs`
- **Delivery**: Production cross-border e-commerce operations platform unifying marketplace APIs, ERP sync, inventory push rules, multi-parcel tracking write-back, carrier mapping, three-way order reconciliation, and exception recovery. *(Client system private under NDA)*

---

### In-House AI Workbench & Technical Pilots

#### Cited RAG Document Q&A *(in-house workbench)*
- **Scope & Stack**: Built & deployed in my own AI workbench · `React` `Node.js` `PostgreSQL`
- **Highlights**: Multi-knowledge-base Q&A supporting 7 file formats (`txt`, `md`, `html`, `docx`, `pdf`, `xlsx`, `csv`), document versioning and immediate withdrawal, scoped fast/deep Q&A, word-for-word citation checking linked to exact source passages, unsourced-claim detection, conversation traces, RBAC, usage budgets, and append-only audit logs.
- **Public Links**: [English Walkthrough](https://yoitao.com/live/knowledge-agent/) · [Overview](https://yoitao.com/solutions/knowledge-agent/) · [Open-Source Verifier (`yoitao-ai/cited-rag-verifier`)](https://github.com/yoitao-ai/cited-rag-verifier)

#### Human-Approved Write Actions with Read-Back Verification *(in-house workbench)*
- **Scope & Stack**: Built & deployed in my own AI workbench · `React` `Node.js` `PostgreSQL`
- **Highlights**: Deterministic approval-gated workflow for high-risk business writes: before/after diff preview, human approval inbox, post-write read-back verification, and idempotency designed so resubmitting the same data does not write twice.
- **Public Links**: [Open-Source Reference Library (`yoitao-ai/approval-gated-actions`)](https://github.com/yoitao-ai/approval-gated-actions) · [Showcase](https://app.yoitao.com/#/showcase)

#### Recipe Data Extraction from Excel with Cross-Model Checks *(pilot pipeline)*
- **Scope & Stack**: Python CLI pipeline · Pilot batch of 11 files · `Python` `LLM`
- **Highlights**: Extracts legacy spreadsheets independently with two models, verifies values against source rows by code, routes disagreements to a third model for re-read, and holds unresolved items for human review. Pilot batch completed in 57.1s (~$0.59 at API list prices), backed by 15 offline decision-logic tests and injected-error tests.
- **Public Links**: [Sample Run Replay](https://recipe-extraction.pages.dev/) · [Open-Source Extractor (`yoitao-ai/cross-model-extractor`)](https://github.com/yoitao-ai/cross-model-extractor)

---

### Engineering Principles

1. **Deterministic code for math, rules, and writes; LLMs for unstructured input** — financial totals, tax rules, permissions, and state transitions are enforced by code.
2. **Approval gates, idempotency, and read-back checks** — external write operations show diffs first, avoid duplicate execution on retries, and verify the resulting state.
3. **Source-grounded AI outputs** — citations and extracted figures are programmatically checked against source documents rather than trusted blindly.
4. **End-to-end auditability** — tool-call traces, append-only audit logs, and clear separation between AI proposals and human decisions.

---

### Working Together

Available for remote engineering contracts and AI automation consulting (working smoothly with APAC, EU, and AU time zones).

- Organization: [@yoitao-ai](https://github.com/yoitao-ai) · Website: [yoitao.com](https://yoitao.com/) · Inquiries: [yoitao.com/contact](https://yoitao.com/contact/)
