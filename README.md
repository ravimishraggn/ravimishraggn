# Ravi Chandra Mishra — Principal AI Architect, BFSI and Regulated Industries

I design governed agentic AI for regulated industries: agent identity, MCP tool governance, evaluation and audit evidence. I publish papers, runnable code and acceptance tests.

> Personal research. Views are my own. Public sources and synthetic data only.

15+ years across banking, capital markets, FinTech and healthcare · [LinkedIn](https://linkedin.com/in/ravi-chandra-mishra)

## Governed Agent Identity + Governed Agent Acceptance Tests (GAAT)

- [**governed-agent-identity**](https://github.com/ravimishraggn/governed-agent-identity) — runnable proof on synthetic data: agent identity, signed bounded mandates, consume-on-dispatch, UNKNOWN on timeout, reconcile instead of retry, and measured revocation. **25 tests.**
  - **Correction, stated openly:** the first version had a late-commit double-payment flaw — a payment that timed out before commit could be treated as failed, paid again under a new mandate, and then commit late. The fix keeps a mandate **UNKNOWN until the gateway confirms a final outcome** (pending, or no receipt yet, is not failed) and allows only **one live mandate per required business reference** (for example, an invoice) while it is issued, dispatched, UNKNOWN or settled; a new mandate is allowed only after a confirmed final failure.
- [**Governed Agent Acceptance Tests (GAAT) v0.2**](https://ravimishraggn.github.io/acceptance-tests/) — **38 tests** across identity and delegation, mandate and payment safety, revocation, MCP tool admission, and audit and evidence. **18 proved in code, 20 specified**, including GAAT-38 (late-commit double payment).
- Papers: [Agent Identity Is the New IAM](https://ravimishraggn.github.io/papers/agent-identity-is-the-new-iam.html) · [MCP in the Regulated Enterprise: Tool Governance at Scale](https://ravimishraggn.github.io/papers/mcp-tool-governance.html) (companion gateway proof build planned, not yet published)

My signature thesis is **Governed Autonomy**: how enterprises let AI agents act, safely, at scale.
*Autonomy with accountability.*

| Pillar | What it means |
|---|---|
| **Identity** | Every agent a first-class, revocable identity; authority only narrows by delegation |
| **Policy** | Deterministic controls outside the model; approvals by risk tier |
| **Platform** | Reusable gateways, tools and knowledge so teams ship safely by default |
| **Proof** | Evals, audit trails and evidence — autonomy earns trust with evidence |

---

## What I work on

- **Agent identity and mandates** — first-class, revocable agent identity; signed bounded mandates; delegation that only narrows; tested time-to-revoke
- **MCP tool governance** — tool admission contracts binding exact definition hash, scopes, data classes, egress, cost ceiling and owner; approval that expires on definition change
- **Evaluation and audit evidence** — acceptance tests stated up front, edge cases named, evidence a reviewer can re-run
- **Knowledge and retrieval architecture** — advanced RAG, GraphRAG and hybrid search patterns for regulated settings
- **LLM gateway and platform patterns** — routing, cost governance, observability and reusable platform thinking

**Domain focus:** BFSI — banking, capital markets and FinTech — with healthcare as a second regulated domain. The design questions I work on must survive risk, compliance, audit and cost scrutiny: *who authorised this, what limits applied, how is it revoked, and what evidence remains?*

> The public repositories here are demonstration artefacts on synthetic problems — they show my thinking process, architecture decision records, coding patterns and enablement approach.

## Architecture blueprints and prototypes

| Artefact | Stack | What it shows |
|---|---|---|
| [**Enterprise AI Operating Platform**](https://github.com/ravimishraggn/AI-OPERATING-PLATFORM-BLUEPRINT) | Model Gateway · Control Plane · LLMOps · MLflow · AI Observability | Operating-platform blueprint: gateway, control-plane and observability design |
| [**Knowledge Intelligence Platform**](https://github.com/ravimishraggn/AI-KNOWLEDGE-PLATFORM) | Advanced RAG · GraphRAG · Hybrid Search · Knowledge Graph · LlamaIndex | Knowledge-platform prototype: retrieval and graph design |
| [**AI Governance Platform**](https://github.com/ravimishraggn/AI-GOVERNANCE-PLATFORM) | EU AI Act · NIST AI RMF · Guardrails · Kill Switch · Drift Detection · Audit Trails | Governance blueprint: controls, kill switch and audit-trail design |
| **Enterprise MCP Agentic Platform** | MCP · A2A · LangGraph · AWS Bedrock · Azure OpenAI · Human-in-the-Loop | Agentic-platform prototype design: MCP/A2A orchestration with human-in-the-loop |
| [**LLM Fine-Tuning Platform**](https://github.com/ravimishraggn/LLM-FINETUNING) | LoRA · QLoRA · PEFT · Hugging Face · PyTorch | Fine-tuning prototype: training and model-versioning design |

## Core Stack

```
Agentic AI    │ MCP · A2A · LangGraph · LangChain · LlamaIndex
RAG & Search  │ Advanced RAG · GraphRAG · Hybrid Search · Knowledge Graphs
LLM Ops       │ MLflow · Evaluation Frameworks · Token Attribution · Drift Detection
Cloud AI      │ AWS Bedrock · Azure OpenAI · Azure AI Foundry
Governance    │ Agent Identity · EU AI Act · NIST AI RMF · Guardrails · Kill Switch
Platform      │ C# · Python · FastAPI · Kafka · Kubernetes · Event-Driven Architecture
```

## Operating Principles

- **Evidence or it doesn't ship** — every control pairs with the failure case and acceptance test that would break it
- **Platforms over projects** — reusable patterns and gateways over one-off builds
- **Governance by design** — identity, authorization and audit built in, not bolted on
- **Early, not hype** — adopt emerging AI when evidence says it changes outcomes

## Direction

Continuing to publish papers, runnable proof and acceptance tests on governed agentic AI for BFSI and regulated industries — agent identity, MCP tool governance, evaluation and audit evidence.

---

*Personal research. Views are my own. Public sources and synthetic data only.*
