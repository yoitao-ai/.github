# YOITAO

**Production AI Automation, Verified RAG, MCP Servers & Enterprise Workflow Building Blocks**

[Website](https://yoitao.com/) · [Contact](https://yoitao.com/contact/) · Founded and maintained by [@haisapan](https://github.com/haisapan)

---

### What We Build

We build production AI systems that connect chat, email, PDFs, spreadsheets, and internal documents into ERPs, CRMs, and finance workflows — pairing **LLMs for unstructured understanding** with **deterministic code for rules, approvals, idempotency, and audit trails**.

---

### Open-Source Building Blocks

| Repository | Stack | Summary |
|---|---|---|
| [**approval-gated-actions**](https://github.com/yoitao-ai/approval-gated-actions) | `TypeScript` `PostgreSQL` `MCP` | Zero-runtime-dependency approval gate, idempotency guard, read-back verifier, token-scoped MCP tool guard, and append-only audit trail for LLM agent write actions. |

---

### Public Sandboxes & Walkthroughs

*Commercial client repositories stay private under NDA. The public environments below run on sample data with no live client ERP, store, or email account connected.*

| Area | Public Links | Highlights |
|---|---|---|
| **WhatsApp & Email Order Automation** | [Interactive Sandbox](https://orders.yoitao.com/) · [Walkthrough](https://orders.yoitao.com/replay/) · [Case Study](https://yoitao.com/cases/whatsapp-order-agent/) | Order intake from casual WhatsApp chats and email/PDF purchase orders into ERP workflows, with claim-before-process idempotency and exception queues. |
| **Cited RAG & Approved Write Actions** | [Showcase](https://app.yoitao.com/#/showcase) · [Knowledge Agent](https://yoitao.com/solutions/knowledge-agent/) | Multi-knowledge-base document Q&A with word-for-word citation checking, plus deterministic before/after approval and read-back verification. |
| **Cross-Model Spreadsheet Extraction** | [Sample Run Replay](https://recipe-extraction.pages.dev/) | Dual-model spreadsheet extraction with source-row verification, third-model re-read on disagreement, and human review queue (fictional recipe spreadsheets). |
| **Enterprise Solutions** | [ERP Operations](https://yoitao.com/solutions/erp-operations/) · [AI CRM](https://yoitao.com/solutions/ai-crm/) · [Custom Agents](https://yoitao.com/solutions/custom-agents/) | Multi-tenant SaaS foundations, invoice AI with code-verified totals/tax, token-scoped MCP connectors, and human-approved email delivery tracking. |

---

### Engineering Principles

1. **Deterministic code for math, rules, and writes; LLMs for unstructured input** — financial totals, tax rules, permissions, and state transitions are enforced by code.
2. **Approval gates, idempotency, and read-back verification** — external write operations show before/after diffs first, are designed so resubmitting does not execute twice, and verify target state afterward.
3. **Source-grounded outputs & append-only auditability** — citations and extracted values are checked programmatically against source records, with clear separation between AI proposals and human decisions.
