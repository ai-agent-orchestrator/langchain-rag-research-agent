# langchain-rag-research-agent

**English** | [한국어](README.ko.md)

<!-- PROJECT_EVOLUTION:START -->
## Development Principles and Project Evolution

**Projects 1, 2 and 3 were built with the original 10 AI Technical PM operating principles. Building on them, the plan is to apply the evolved designed + grilled + feedbacked Loop + Graph methodology to the second-stage commercial development of Legal AI.** The table below connects the existing work, the new methodology and the follow-up plan in order.

| Step | Principle / repository | Key work and direction |
|---|---|---|
| **0. Applied development principles** | [**AI Technical PM Operating Principles**](https://github.com/ai-agent-orchestrator/ai-technical-pm-checklist#ai-technical-pm-operating-principles) | Technical-PM and market-driven positioning, development practices for the AI era, flexibility early and commitment late, and a balance of development, operations and verification. These **10 operating principles** cover understanding the top, middle and detailed structure, connecting events to code, verifying each module's completion, stopping on errors and building the final deliverable. |
| **First development set · 1–3** | **Built with the original 10 operating principles** | The three public projects below apply the principles from step 0. They progress from a service foundation, to Python feature extension and verification, to a reusable RAG and research module. |
| **1. Legal AI service foundation** | [**legal-ai-intake-system**](https://github.com/ai-agent-orchestrator/legal-ai-intake-system#readme) | **A Spring Boot prototype for legal intake and consultation preparation.** It connects guided intake, case classification, preparation materials, public-information search, lawyer assignment, status and internal notes. It also covers authentication, role and inquiry access control, input/session/output security, personal-data masking, cost control, operations and marketing summaries, and observability for risk history, incidents and metrics. [Final report PDF (Korean)](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/docs/presentation-pdfs/LEGAL_AI_INTAKE_TEAM_PROJECT_REPORT_FINAL_2026-10-26.pdf). |
| **2. Python extension and verification** | [**legal-intake-fastapi-lab**](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab#readme) | **Verifies intake, asynchronous guidance and legal marketing on FastAPI alone.** It connects nine security actions (context, session risk, input policy, masking, execution capacity, budget, output policy, marketing review, risk record) with the flow acquire capacity → reserve budget → call → settle → release. The scope is capped at **11 APIs**, including posts, reviews, the M01 summary and the M02 reply draft. Only checked drafts are returned, with no automatic external publishing. Search and RAG live in repository 3. |
| **3. Reusable RAG and research design** | [**langchain-rag-research-agent**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent#readme) | **Search, briefing and research modules extended from the former `python-memvid-guardrail`.** Because memvid writes were unstable in the test environment, **Chroma-based RAG is the development default**. The design includes keyword + vector hybrid search and reranking, protected spans, token budgets and stopping generation when there is no evidence. **LangGraph State and edges** control branching, retries, stops and cost. Research is divided into plan → search for supporting, opposing and limiting evidence → extract and compare → search again for gaps → write and verify. Domain filters are separated from security adapters. For the **three signals (golden-rule edge, similarity, surprisal)** only the public structure is provided. Calibrated weights, gates and later engine work are private, and synthetic or rule-based tests are kept distinct from real-model quality verification. |
| **Evolved methodology · applied to stage 2** | [**designed + grilled + feedbacked Loop + Graph**](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) | Based on the experience from 1–3, it repeats design → questioning and verification → planning → feedback → whole-structure review → implementation. The plan is to combine the `/draft → /grillme → /plan → /feedback → /zoomout → /nightcoding` loop with a Graph of modules, dependencies and verification paths, so that module verification and whole-system integration and refactoring proceed together. [Methodology and visuals](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) · [Loop + Graph guide](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/docs/loop-graph-dark.pdf). |
| **Stage 2 plan · Legal AI commercialization** | **Spring + FastAPI integration → [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (private · commercial)** | **The Spring + FastAPI integration and private commercialization step is the second-stage Legal AI plan, and its development repository is [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (private · commercial).** It is **planned to be developed with the evolved Loop + Graph methodology** above, reusing the security and search modules verified in 1–3 and connecting Spring authentication, authorization and business boundaries with FastAPI AI processing (the follow-up direction of `spring-fastapi-async-refactor`). This is a follow-up development and release plan to grow it into a Legal AI with a domain ontology, its own database and layered security. [Where Legal AI fits and the shared development foundation](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md). |

### Methodology Evolution and the Stage 2 Legal AI Plan

[![Evolution flow: updating Loop + Graph from experience and applying it to the next development and commercialization](assets/methodology/loop-graph-evolution.png)](assets/methodology/loop-graph-evolution.png)

[![Multi-Agent Core, Legal AI and Medical AI on the shared designed + grilled + feedbacked Loop + Graph foundation](assets/methodology/three-domains-loop-graph.png)](assets/methodology/three-domains-loop-graph.png)

**The stage 2 plan in this document is the Legal AI area of the second diagram.** The plan is to reuse the results of 1–3, apply the evolved methodology, and continue into Spring + FastAPI integration and a separate private commercial Legal AI. [Methodology source](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md)

<!-- PROJECT_EVOLUTION:END -->

## Pipeline

**A Python RAG and research tool that connects search and briefing modules with LangChain, and controls state, branching, retries and stops with LangGraph.** It retrieves evidence from documents and builds an extractive brief that respects protected information and budget.

### Core Flow: LangGraph Research Division of Work

```mermaid
flowchart TD
    S(["Question + checklist"]) --> P["plan<br/>Research plan and required indicators"]
    P --> R["retrieve<br/>Base, pro, con and limitation search"]
    R --> REF["refine<br/>Clean search results"]
    REF --> EX["extract<br/>Extract claims, figures, causality, conditions<br/>Keep source ID + character span"]
    EX --> CMP["compare<br/>Compare evidence"]
    CMP --> COV{"coverage<br/>Check missing and opposing evidence"}
    COV -->|"Gap, budget and rounds remain"| GAP["retrieve_gap<br/>Search only missing indicators"]
    GAP --> REF
    COV -->|"Opposing evidence required but absent"| STOP["stop_no_con<br/>Request more evidence"]
    COV -->|"Proceed to writing"| W["write<br/>Draft from structured evidence"]
    W --> V{"verify<br/>Citations, figures, causality, conditions, balance"}
    V -->|"Missing evidence, can search again"| GAP
    V -->|"Wording issue, can rewrite"| RW["rewrite<br/>Apply verification feedback"]
    RW --> W
    V -->|"Passed or limit reached"| F(["END<br/>Draft + verification codes and run log"])
    STOP --> F
    classDef work fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef retry fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef result fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P,R,REF,EX,CMP,W work
    class COV,V gate
    class GAP,RW retry
    class STOP stop
    class S,F result
```

This is the flow of the current rule-based implementation. Re-search and rewrite stay within a round limit and an estimated token budget, and when a limit is reached the run ends with verification codes. [Larger view and detailed graphs (Korean)](docs/diagrams/implemented-graphs.md#리서치-분업)

### Extractive Brief and Integration Layers

```text
Guard_Input → Chunk_Ingest → Retrieve / Protected_Pick → Edge_Filter
            → Token_Check ⇄ Token_Diet → Final_Synthesize → Output_Check
```

The above is the functional flow. The actual node names of the current extraction subgraph are `prepare → guard_input → chunk_and_label → score → select → diet → compose_and_check`. In the current path, `Final_Synthesize` is **extraction and assembly of the original text**, not an LLM generation call. [Implementation](src/rag_research_agent/rag/equalizer_graph.py) · [Stage functions](src/rag_research_agent/rag/stages.py)

| Integration layer | Actual implementation and role |
|---|---|
| **LangChain** | `LibraryRetriever` returns `Document` objects with source, score and rank. `EqualizerRunnable`, `library_brief_tool` and `make_research_chain` provide Retriever, Runnable, Tool and LCEL integration. [Integration diagram](docs/diagrams/implemented-graphs.md#langchain-연결) |
| **LangGraph: extraction pipeline** | Stages are assembled with `StateGraph`, ending early on completed or blocked states. `Parts` swaps the scoring, classification, reduction and assembly components. [Extraction graph](docs/diagrams/implemented-graphs.md#추출-파이프라인) |
| **LangGraph: RAG guardrail** | Connects request classification → input check → RAG → output verification. State and conditional edges decide transient-failure retries, round and cost limits, and stops. [Guardrail graph](docs/diagrams/implemented-graphs.md#rag-가드레일) |
| **LangGraph: research division of work** | Split into plan → base, pro, con and limitation search → refine, extract, compare → search again for missing evidence → write and verify. Sources and character spans are preserved, and re-search, rewrite and the estimated token budget are limited. The current default nodes are rule-based. [Research graph](docs/diagrams/implemented-graphs.md#리서치-분업) |

## Reusable Modules

The package is `src/rag_research_agent/`. Search, storage, security, scoring and assembly components are separated behind interfaces and assembled in the `rag` layer. The list below reflects the code on the current `main`; the existence of a module does not mean its real-model quality has been verified.

| Module | Reusable features | Code and related docs |
|---|---|---|
| **LangChain adapters** | Retriever, Runnable, Tool and LCEL chain | [lc_adapters.py](src/rag_research_agent/rag/lc_adapters.py) · [Attach to another project (Korean)](docs/ATTACH.ko.md) |
| **LangGraph assembly** | Extraction subgraph, RAG retry and stop, research division of work | [equalizer_graph.py](src/rag_research_agent/rag/equalizer_graph.py) · [guardrail_graph.py](src/rag_research_agent/rag/guardrail_graph.py) · [research_graph.py](src/rag_research_agent/rag/research_graph.py) |
| **Input and chunking** | Text, Markdown and optional PDF/DOCX input; sentence, paragraph and token chunking | [ingest](src/rag_research_agent/ingest) |
| **Document library and storage** | Local document indexing, incremental updates and search; Chroma storage adapter | [library.py](src/rag_research_agent/rag/library.py) · [chroma_store.py](src/rag_research_agent/store/chroma_store.py) |
| **Embedding and search** | Swappable embedder, keyword + vector hybrid search, evidence gate, diversity, failure cut-off | [embed](src/rag_research_agent/embed) · [retrieve](src/rag_research_agent/retrieve) |
| **Ontology and causal relations** | Rule-based classification and `causes / supports / contradicts / supersedes` relations | [ontology](src/rag_research_agent/ontology) |
| **Edge scoring and protected spans** | Golden rules, focus keywords, protected-sentence selection; interface for the three signals (edge, similarity, surprisal) | [edge](src/rag_research_agent/edge) · [Public scope of the three signals (Korean)](docs/SIGNALS_STRUCTURE_2026-11-21.md) |
| **Profile, budget and reduction** | Profile settings, similarity/retention weights, reduction of unprotected spans; stops if protected spans alone exceed the budget | [profile.py](src/rag_research_agent/rag/profile.py) · [knobs](src/rag_research_agent/knobs) · [diet](src/rag_research_agent/diet) |
| **Extractive assembly and output check** | Brief based on the original text, number and ID checks, numeric table construction | [compose](src/rag_research_agent/compose) · [brief.py](src/rag_research_agent/rag/brief.py) |
| **Security and domain filters** | Input/output checks, shared security package adapter, research checks for evidence, citations, causality and conditions | [guard](src/rag_research_agent/guard) · [Domain filter design (Korean)](docs/DOMAIN_FILTERS.ko.md) |
| **Observability and evaluation** | Blocks remote tracing in serving, local run logs, golden sets, configuration comparison, research evaluation board | [observe](src/rag_research_agent/observe) · [How to run evaluations (Korean)](docs/RESEARCH_EVAL.ko.md) |

## Quick Start

Run from the repository root with Python 3.12 or later.

```powershell
python -m pip install -e .
rra profiles
rra brief --profile research --text "Synthetic note: the review is scheduled for Friday." --budget 600
```

To connect LangChain, LangGraph and Chroma, install the optional dependencies.

```powershell
python -m pip install -e ".[chroma,embeddings,langchain]"
```

`brief` is extractive processing that does not call an LLM, and `--budget` is a **character budget**. Results are saved by default under `.runs/` as `brief.md`, `trace.json` and `input.txt`. PDF/DOCX requires `.[pdf,docx]`. Prepare real embedding models separately by following the [model preparation document (Korean)](docs/MODELS.ko.md). [CLI usage (Korean)](docs/PROTOTYPE_CLI.ko.md)

## Current Scope and Limitations

- **Chroma is the development default.** memvid was removed from the default path because write tests were unstable in the documented Windows environment; the existing adapter and tests are preserved. [Storage decision (Korean)](docs/DECISION_STORE_CHROMA_2026-11-10.md)
- Code exists for the extractive brief, LangChain adapters, LangGraph graphs and rule filters. Some default components are fake or rule-based, and real-model integration and quality evaluation must be verified separately.
- Token cost in the research graph is an **estimate** that assumes model calls. Results from synthetic data, fake and rule-based tests do not prove real-model quality or cost savings.
- The three-signal combination is a simple weighted sum with caller-specified weights. Calibrated combination, weights, gates and later engine work are private.
- Development uses synthetic data, and remote tracing is blocked when serving. A separately built parent chain must also apply `serving_trace_guard()`. [Integration and tracing guide (Korean)](docs/ATTACH.ko.md)

## The Nine Branches

**As checked on 2026-12-02: `main` at `e264601` and nine remote branches.** The commits, changed files and reports of each branch were reviewed. "Unique commits" is the number of commits not in `main` at that point; the comparison below may change with later updates. [All branches](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/branches)

| Branch | Summary | Relation to the reference `main` |
|---|---|---|
| [**main**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/main) | The current public integrated version: Chroma-based document library, extractive brief, LangChain adapters, LangGraph guardrail/research and the three-signal structure. | Reference for use and development |
| [**claude/fix-mermaid-2**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/fix-mermaid-2) | Early documentation branch that fixed Mermaid line and edge-label contrast for light themes in the Korean and English READMEs. | 1 unique; no feature expansion |
| [**claude/git-common-rule**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/git-common-rule) | Added Git procedures for documents and code, and approval boundaries, to `CLAUDE.md`. | 0 unique; merged |
| [**claude/module-design**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/module-design) | Reusable module design v0.2, structure and roadmap diagrams, a develop → use → learn → redesign schedule, and a golden-set and embedding learning plan. A design-focused branch separate from prototype code. | 7 unique; early design history, not the source of truth for the current implementation |
| [**claude/prototype-m0**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/prototype-m0) | Early prototype with the former package's long-input briefing experiment, an embedder comparison script, and a 20-question golden set with fake results. | 3 unique; fake results are distinct from real-model performance |
| [**claude/remove-internal-specs**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/remove-internal-specs) | Removed the internal `nightcoder_specs` development queue, run scripts and study HTML from the public repository. | 0 unique; merged |
| [**claude/three-signal-structure-1121**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/three-signal-structure-1121) | Added `SurprisalScorer`, per-segment alignment of the three signals, percentile transform, explicit weighted sum and six tests. No calibration values included. | 0 unique; merged |
| [**feat/m0-skeleton**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/feat/m0-skeleton) | Records a baseline failure where the network-blocking fixture blocked the internal connection of the Windows event loop. A **record of stopping before implementation**, not a completed M0 branch. | 1 unique; [stop report](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/blob/feat/m0-skeleton/docs/M0_BASELINE_BLOCKER_2026-11-09.md) |
| [**feat/p1-cli-sources-2026-11-09**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/feat/p1-cli-sources-2026-11-09) | Reported a baseline test failure at the start of CLI and input-source development. A **blocker report, not a completed P1 implementation**. | 1 unique; [baseline report](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/blob/feat/p1-cli-sources-2026-11-09/docs/P1_REPORT_2026-11-09.md) |

## Detailed Documents (Korean)

[Integration](docs/ATTACH.ko.md) · [CLI](docs/PROTOTYPE_CLI.ko.md) · [Design decisions](docs/DESIGN.ko.md) · [Research graph](docs/RESEARCH_GRAPH_DESIGN.ko.md) · [Guardrail](docs/LANGGRAPH_GUARDRAIL.ko.md) · [Evaluation](docs/RESEARCH_EVAL.ko.md)
