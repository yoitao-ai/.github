<div align="center">

<a href="https://yoitao.com/">
  <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/hero-banner.jpg" alt="YOITAO — AI agents that work inside your inbox, ERP and CRM" width="100%" />
</a>

<br />
<br />

<a href="https://yoitao.com/"><img src="https://img.shields.io/badge/Website-yoitao.com-0F1B2D?style=for-the-badge&logo=googlechrome&logoColor=F4F1EA" alt="Website" /></a>
<a href="https://orders.yoitao.com/"><img src="https://img.shields.io/badge/Live_Sandbox-Order_Desk-FF5A1F?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Live Sandbox" /></a>
<a href="https://app.yoitao.com/#/showcase"><img src="https://img.shields.io/badge/Showcase-AI_Workbench-0B7A64?style=for-the-badge&logo=bookstack&logoColor=white" alt="AI Workbench Showcase" /></a>
<a href="https://github.com/yoitao-ai/approval-gated-actions/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/yoitao-ai/approval-gated-actions/ci.yml?branch=main&style=for-the-badge&label=Open--Source%20CI&color=1F8A5B" alt="CI Status" /></a>
<a href="https://github.com/haisapan"><img src="https://img.shields.io/badge/Maintainer-@haisapan-33415A?style=for-the-badge&logo=github&logoColor=white" alt="Maintainer" /></a>

<br />

**Production AI agents & deterministic workflow building blocks for B2B operations.**<br />
<sub>LLMs handle unstructured input — code enforces business rules, approvals, idempotency, and audit trails.</sub>

</div>

---

### Architecture at a Glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-light.svg">
  <img alt="YOITAO Production AI Agent Architecture" src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/architecture-dark.svg" width="100%">
</picture>

---

### Core Focus Areas

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · Order &amp; ERP Automation</h4>
      <p>Turns casual WhatsApp chats and email/PDF purchase orders into structured ERP records with claim-before-process idempotency, health alerts, and exception queues.</p>
      <p><code>Node.js</code> <code>NestJS</code> <code>Dynamics 365 BC</code> <code>WhatsApp</code></p>
      <p><a href="https://orders.yoitao.com/"><b>Try Sandbox →</b></a> &nbsp;·&nbsp; <a href="https://orders.yoitao.com/replay/">Walkthrough</a> &nbsp;·&nbsp; <a href="https://yoitao.com/cases/whatsapp-order-agent/">Case Study</a></p>
    </td>
    <td width="50%" valign="top">
      <h4>02 · Cited RAG &amp; Knowledge Agents</h4>
      <p>Multi-knowledge-base Q&amp;A across 7 file formats with document versioning, immediate withdrawal, word-for-word citation checking, and unsourced-claim flags.</p>
      <p><code>React</code> <code>Node.js</code> <code>PostgreSQL</code> <code>RAG</code></p>
      <p><a href="https://app.yoitao.com/#/showcase"><b>Explore Showcase →</b></a> &nbsp;·&nbsp; <a href="https://yoitao.com/solutions/knowledge-agent/">Solution Overview</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · Approval-Gated Writes &amp; MCP</h4>
      <p>Before/after diff proposals, separation of duties (no self-approval), SHA-256 frozen payloads, idempotent execution, post-write read-back checks, and token-scoped MCP tools.</p>
      <p><code>TypeScript</code> <code>MCP</code> <code>PostgreSQL</code> <code>Audit Log</code></p>
      <p><a href="https://github.com/yoitao-ai/approval-gated-actions"><b>Browse Open-Source Repo →</b></a></p>
    </td>
    <td width="50%" valign="top">
      <h4>04 · Cross-Model Extraction &amp; Enterprise Ops</h4>
      <p>Dual-model spreadsheet extraction with source-row verification and third-model re-read on disagreement, plus multi-tenant finance, invoice AI, and approval-gated CRM workflows.</p>
      <p><code>Python</code> <code>Next.js</code> <code>NestJS</code> <code>Supabase</code></p>
      <p><a href="https://recipe-extraction.pages.dev/"><b>View Sample Run Replay →</b></a> &nbsp;·&nbsp; <a href="https://yoitao.com/solutions/ai-crm/">AI CRM</a> &nbsp;·&nbsp; <a href="https://yoitao.com/solutions/custom-agents/">Custom Agents</a></p>
    </td>
  </tr>
</table>

---

### Interactive Sandboxes & Pipeline Walkthroughs

<sub>Commercial client repositories stay private under NDA. The public environments below run on sample/fictional data with no live client ERP, store, or email account connected.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://orders.yoitao.com/">
        <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/preview-order-sandbox.jpg" alt="WhatsApp Order Desk Public Sandbox" width="100%" />
      </a>
      <br /><br />
      <b>WhatsApp &amp; Email Order Desk (Public Sandbox)</b><br />
      <sub>Chat ordering, PDF purchase order intake, AI step trace, order confirmation PDF, and human review queue on sample data.</sub><br />
      <a href="https://orders.yoitao.com/">Open Sandbox →</a> · <a href="https://orders.yoitao.com/replay/">Walkthrough</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://recipe-extraction.pages.dev/">
        <img src="https://raw.githubusercontent.com/yoitao-ai/.github/main/assets/preview-extraction-flow.jpg" alt="Cross-Model Spreadsheet Extraction Pipeline" width="100%" />
      </a>
      <br /><br />
      <b>Cross-Model Spreadsheet Extraction (Sample Run)</b><br />
      <sub>Two independent LLM passes, code-level source-row verification, third-model tie-breaker on disagreement, and human review list.</sub><br />
      <a href="https://recipe-extraction.pages.dev/">Open Sample Run Replay →</a>
    </td>
  </tr>
</table>

---

### Featured Open Source · [`yoitao-ai/approval-gated-actions`](https://github.com/yoitao-ai/approval-gated-actions)

Zero-runtime-dependency TypeScript library implementing an approval gate, idempotency guard, post-write read-back verifier, token-scoped MCP tool guard, PostgreSQL reference store (`sql/schema.sql`), and append-only audit trail.

```ts
// 1. Agent proposes a structured before/after diff (never mutates target directly)
const proposal = await gate.propose({ idempotencyKey, actionType, targetResource, beforeState, afterState, payload, submittedBy: agent });

// 2. Authorized human reviewer approves (self-approval blocked; rejections require a reason)
await gate.approve(proposal.id, reviewer, 'Verified against warehouse cycle count');

// 3. Trusted worker claims once, executes idempotently, and verifies state via read-back
const receipt = await gate.execute(proposal.id, applyWrite, readBackAndCompare);
// -> receipt.verification.status === 'verified' | 'mismatch'
```

> Quick start in 30 seconds: `git clone https://github.com/yoitao-ai/approval-gated-actions.git && cd approval-gated-actions && npm install && npm test && npm run example:mcp`

---

### Technology Stack

| Layer | Technologies |
|---|---|
| **AI / LLM & Protocols** | `Tool Calling` · `Verified RAG` · `Model Context Protocol (MCP)` · `LangChain / LangGraph` · `OpenAI & Claude APIs` · `Multi-Model Checks` |
| **Backend & Storage** | `TypeScript` · `Node.js (NestJS)` · `Python (FastAPI)` · `PostgreSQL` · `Prisma` · `Supabase` · `Vector Databases` · `Idempotent Job Queues` |
| **Frontend & Mobile** | `React` · `Next.js` · `React Native (Expo)` |
| **Enterprise Systems** | `Microsoft Dynamics 365 Business Central` · `WhatsApp` · `Email / PDF Extraction` · `E-Commerce Marketplaces & ERPs` |

---

<div align="center">
  <a href="https://yoitao.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/erp-operations/">ERP Operations</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/ai-crm/">AI CRM</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/solutions/knowledge-agent/">Knowledge Agent</a> &nbsp;·&nbsp;
  <a href="https://yoitao.com/contact/">Contact</a> &nbsp;·&nbsp;
  <a href="https://github.com/haisapan">Founder (@haisapan)</a>
</div>
