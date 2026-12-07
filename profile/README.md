<div align="center">

<a href="https://yoitao.com/">
  <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/hero-banner.jpg" alt="YOITAO — AI agents that work inside your inbox, ERP and CRM" width="100%" />
</a>

<br />

<a href="https://yoitao.com/"><img src="https://img.shields.io/badge/Website-yoitao.com-0F1B2D?style=for-the-badge&logo=googlechrome&logoColor=F4F1EA" alt="Website" /></a>
<a href="https://orders.yoitao.com/"><img src="https://img.shields.io/badge/Live_Sandbox-Order_Desk-FF5A1F?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Live Sandbox" /></a>
<a href="https://github.com/yoitao-ai/approval-gated-actions/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/yoitao-ai/approval-gated-actions/ci.yml?branch=main&style=for-the-badge&label=Open-Source%20CI&color=1F8A5B" alt="Open-Source CI" /></a>

<br />

**Production AI agents & deterministic workflow building blocks for B2B operations.**<br />
<sub>LLMs handle unstructured input — code enforces business rules, approvals, idempotency, and audit trails.</sub>

</div>

---

### Architecture at a Glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-light.svg">
  <img alt="YOITAO Agent Architecture" src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-dark.svg" width="100%">
</picture>

---

### Try It Live

Commercial client repositories stay private under NDA. The public environments below run on sample/fictional data with no live client ERP, store, or email account connected.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://orders.yoitao.com/">
        <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/preview-order-sandbox.jpg" alt="WhatsApp Order Desk Public Sandbox" width="100%" />
      </a>
      <h4>WhatsApp &amp; Email Order Desk (Sandbox)</h4>
      <p>Chat ordering, PDF purchase-order intake, step-by-step AI progress, confirmation PDF, and human review queue on sample data.</p>
      <p><a href="https://orders.yoitao.com/"><b>Open Sandbox →</b></a> &nbsp;·&nbsp; <a href="https://orders.yoitao.com/replay/">Walkthrough</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://recipe-extraction.pages.dev/">
        <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/preview-extraction-flow.jpg" alt="Cross-Model Spreadsheet Extraction Pipeline" width="100%" />
      </a>
      <h4>Cross-Model Spreadsheet Extraction (Sample Run)</h4>
      <p>Dual independent LLM passes, code-level source-row checks, third-model re-read on disagreement, and human review queue.</p>
      <p><a href="https://recipe-extraction.pages.dev/"><b>Open Sample Run Replay →</b></a></p>
    </td>
  </tr>
</table>

---

### Core Capabilities

| Area | What It Covers | Links |
|---|---|---|
| **Order, Finance & CRM Automation** | Production WhatsApp order intake and email/PDF PO-to-RFQ intake into Business Central (email/PDF POs create RFQs first and convert to sales orders after wholesaler confirmation in BC), multi-tenant finance with LLM invoice extraction and OAuth 2.1 MCP, and approval-gated sales CRM with 5-state delivery tracking. | [Case Study](https://yoitao.com/cases/whatsapp-order-agent/) · [AI CRM](https://yoitao.com/solutions/ai-crm/) · [Custom Agents](https://yoitao.com/solutions/custom-agents/) |
| **Cited RAG Knowledge Agent** *(in-house workbench)* | Multi-knowledge-base Q&A across 7 file formats with document versioning, immediate withdrawal, word-for-word citation checking, and unsourced-claim flags. | [English Walkthrough](https://yoitao.com/live/knowledge-agent/) · [Overview](https://yoitao.com/solutions/knowledge-agent/) · [Source Verifier](https://github.com/yoitao-ai/cited-rag-verifier) |
| **Cross-Model Spreadsheet Extraction** *(pilot pipeline)* | Dual-model batch extraction for legacy spreadsheets with deterministic source-row verification, third-model tie-breaker, and resumable runs. | [Sample Run Replay](https://recipe-extraction.pages.dev/) · [Source Extractor](https://github.com/yoitao-ai/cross-model-extractor) |

---

### Open-Source Building Blocks & Reference Systems

Clean-room libraries and runnable reference systems with automated tests, zero real client data, and interactive local UIs:

| Repository | Stack | What It Demonstrates | CI |
|---|---|---|---|
| [**`approval-gated-actions`**](https://github.com/yoitao-ai/approval-gated-actions) | `TypeScript` *(zero deps)* | Approval gate, separation of duties, SHA-256 payload locks, idempotent claiming, read-back verification, token-scoped MCP guard & PostgreSQL schema. | [![CI](https://img.shields.io/github/actions/workflow/status/yoitao-ai/approval-gated-actions/ci.yml?branch=main&label=CI&color=1F8A5B)](https://github.com/yoitao-ai/approval-gated-actions/actions/workflows/ci.yml) |
| [**`cited-rag-verifier`**](https://github.com/yoitao-ai/cited-rag-verifier) | `TypeScript` · `React` · `Tailwind` | Zero-dep core for chunking, versioning, withdrawal, word-for-word citation checks & unsourced-claim flags, plus a React + TSX Citation Inspector UI. | [![CI](https://img.shields.io/github/actions/workflow/status/yoitao-ai/cited-rag-verifier/ci.yml?branch=main&label=CI&color=1F8A5B)](https://github.com/yoitao-ai/cited-rag-verifier/actions/workflows/ci.yml) |
| [**`cross-model-extractor`**](https://github.com/yoitao-ai/cross-model-extractor) | `Python` · `React` · `TypeScript` | Dual-model spreadsheet extraction, deterministic source-row & catalog verification, isolated third-model tie-breaker, resumable ledger & React Audit Viewer. | [![CI](https://img.shields.io/github/actions/workflow/status/yoitao-ai/cross-model-extractor/ci.yml?branch=main&label=CI&color=1F8A5B)](https://github.com/yoitao-ai/cross-model-extractor/actions/workflows/ci.yml) |
| [**`ocr-task-service`**](https://github.com/yoitao-ai/ocr-task-service) | `Python` `FastAPI` · `React` `TSX` | Clean-architecture async OCR microservice with SHA-256 API-key auth, `X-OCR-Scope` isolation, 24h idempotency, streaming validation, PG migration & React Workbench. | [![CI](https://img.shields.io/github/actions/workflow/status/yoitao-ai/ocr-task-service/ci.yml?branch=main&label=CI&color=1F8A5B)](https://github.com/yoitao-ai/ocr-task-service/actions/workflows/ci.yml) |
| [**`routeboard`**](https://github.com/yoitao-ai/routeboard) | `Node.js` *(zero deps)* · `React` `TSX` | Delivery dispatch console and interactive React + SVG route map for Google Route Optimization with hard-constraint validation, `STALE_PROPOSAL` locks & sandbox preview. | [![CI](https://img.shields.io/github/actions/workflow/status/yoitao-ai/routeboard/ci.yml?branch=main&label=CI&color=1F8A5B)](https://github.com/yoitao-ai/routeboard/actions/workflows/ci.yml) |

#### Code Peek · [`yoitao-ai/approval-gated-actions`](https://github.com/yoitao-ai/approval-gated-actions)

```ts
// 1. Agent proposes a before/after diff (does not write to the target system)
const proposal = await gate.propose({
  idempotencyKey, actionType, targetResource, summary,
  beforeState, afterState, payload, submittedBy: agent,
});

// 2. A different, authorized human approves (self-approval blocked)
await gate.approve(proposal.id, reviewer, 'Verified against warehouse cycle count');

// 3. Trusted worker claims once, writes, and reads the target back
const receipt = await gate.execute(proposal.id, applyWrite, readBack);
// receipt.verification.status: 'verified' | 'mismatch' | 'skipped'
```

```bash
git clone https://github.com/yoitao-ai/approval-gated-actions.git
cd approval-gated-actions && npm install && npm test && npm run example:mcp
```

---

<div align="center">
  <a href="https://yoitao.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/erp-operations/">ERP Operations</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/ai-crm/">AI CRM</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/knowledge-agent/">Knowledge Agent</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/contact/">Contact</a> &nbsp;·&nbsp;
  <a href="https://github.com/haisapan">Founder (@haisapan)</a>
</div>
