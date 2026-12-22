```text
╔══════════════════════════════════════════════════════════════════════════════╗
║ ARMAND PISTOL // SYSTEMS THAT CAN BE AUDITED                                 ║
╠══════════════════════════════════════════════════════════════════════════════╣
║ > BACKGROUND  : Former Law Enforcement Officer -> AI Systems Engineer        ║
║ > THESIS      : Agent systems whose claims trace to a hashed source          ║
║ > CORE DOMAIN : Tri-Modal AI, Hybrid RAG, Agentic Graphs & Geospatial SQL    ║
║ > STACK IRON  : Python · PostgreSQL (pgvector/PostGIS) · dbt · Airflow       ║
║ > AI / RAG    : LangGraph · Qwen-VL · Whisper · LiteLLM · Pydantic v2        ║
║ > PROTOCOLS   : MCP (built · Wire Room) · R.E.A.P.E.R. next                  ║
║ > TERMINAL    : https://armandpistol.dev                                     ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

### 🎯 Thesis

I build multi-agent systems that can be audited. Most agent stacks generate confident prose;
mine are built so a skeptic can check the work — every retrieval hit carries a
`source_sha256` and a page window, so a claim resolves to a specific document instead of a
plausible sentence.

I'm a former law enforcement officer. Chain-of-custody isn't a metaphor I borrowed for a
README; it's the job I used to do.

### 📡 Architectural Focus

Applying an investigator's rigor to systems architecture, I design and deploy end-to-end data
and AI pipelines that turn chaotic, unstructured archives — declassified microfilm, FOIA PDFs,
audio reels, and motion video — into strict, queryable forensic intelligence matrices.

- **Multimodal Extraction & Contracts:** In-memory vision, audio, and video pipelines
  (Qwen 2.5-VL, Whisper, OpenCV) behind LiteLLM, enforced by strict Pydantic v2 data
  contracts so malformed output fails at the boundary instead of poisoning the archive.
- **Hybrid Vector & Spatial Storage:** Unified PostgreSQL (Supabase) architectures combining
  pgvector HNSW semantic search (nomic-embed-text, asymmetric query/document prefixes) with
  native PostGIS (SRID-4326) indexing and a hemisphere sign guardrail.
- **Analytical Engineering & Orchestration:** Idempotent incremental pipelines via Apache
  Airflow (Docker Compose) paired with dbt Core (dbt-postgres) for JSONB unpacking, SQL
  window coordinate healing, and automated provenance and RLS assertions.
- **Agentic Workflows & Advanced RAG:** Multi-agent state machines (LangGraph) over a custom
  sentence-window splitter and a deliberately legible hybrid reranker — vector similarity
  fused with query-keyword density and telemetry richness. No black box in the ranking.

---

### 🔌 Protocol Surface — MCP

One protocol, the one I actually build on. **MCP** is the agent ↔ tools layer: it's how a model gets
hands on your archive, your database, your filesystem. Anything else I read, I read quietly.

Wire Room exposes its archive through an MCP server (`wire-room-mcp`, stdio), so any client can
query the custody chain without knowing anything about the schema underneath.

But the surface isn't the interesting part. MCP gives models hands, and nothing in the specification
decides whether what came out of those hands is right. **The MCP surface is the tip index; the gate
is not on it.** Every tool call resolves through the same custody and audit path as everything else,
or it doesn't resolve.

R.E.A.P.E.R. gets the same treatment next — see below.

---

### 📂 Flagship Operation: [The Black-Budget Cemetery // R.E.A.P.E.R. [MOD-0]](https://huggingface.co/spaces/armandpistol/the-black-budget-cemetery)
> **R**etrieval **E**ngine for **A**utonomous **P**rocessing & **E**ntity **R**esolution
> *Source:* [github.com/armandpistol/the-black-budget-cemetery](https://github.com/armandpistol/the-black-budget-cemetery)

An automated Tri-Modal AI and Geospatial Intelligence platform continuously sweeping
declassified U.S. government archives (NARA Catalog API / RG-615, RG-341, RG-373, FBI Vault,
CIA CREST, NSA, DoW / WHS, AARO) and routing them into three specialized intelligence domains:

1. **Agent Alpha (`DRACO`):** Aerospace kinematics, radar-visual corroboration & spatial telemetry.
2. **Agent Beta (`DR. SAPELLI`):** Psychoenergetic operations, pharmacology, & witness psychometric stress load.
3. **Agent Gamma (`CALLISTA`):** Counterintelligence routing lineage & FOIA censorship/redaction forensics.

### 🧾 Shipped vs. In Development

**Shipped and running**
- Tri-modal in-memory extraction with Pydantic v2 contracts
- Content-addressed provenance (`source_sha256` + page windows) on every retrieval chunk
- Dual-vault PostgreSQL: pgvector 768-d HNSW + PostGIS `GEOGRAPHY(POINT, 4326)`
- dbt staging, coordinate healing, marts, plus provenance and RLS assertions
- Airflow 2.9 orchestration with per-document failure isolation
- LangGraph three-sector agent graph on Groq with an explicit model fallback chain

**In development**
- **Refusal logic.** An Auditor that abstains when the retrieved evidence doesn't support the
  claim. This is the hard part, and the reason the project exists.
- **Evaluation harness.** Citation precision, abstain rate, cost per query, over a golden set.
  Until those numbers are published, every quality claim here is design intent, not a result.
- **MCP surface for R.E.A.P.E.R.** So the archive can be queried by any client, not only its own
  terminal — with every call routed through the same custody path as the UI.

### 🔧 Current Stack — December 2026

`Python 3.11` · `PostgreSQL / Supabase` · `pgvector HNSW` · `PostGIS` · `dbt Core` ·
`Apache Airflow 2.9` · `LangGraph` · `Groq` · `LiteLLM` · `Qwen 2.5-VL 7B` ·
`Whisper large-v3-turbo` · `OpenCV` · `Pydantic v2` · `nomic-embed-text` · `Gradio`

---

**Terminal:** [armandpistol.dev](https://armandpistol.dev) ·
**Contact:** operator@armandpistol.dev · **Miami, FL**
