# langchain-rag-research-agent

<!-- PROJECT_EVOLUTION:START -->
## 적용 개발 원칙과 프로젝트 발전 순서

**AI Technical PM 운영 원칙을 적용해 시장 문제 → 사용자 흐름 → 기술·보안·비용 설계 → 검증·리팩토링 → 설명 가능한 산출물로 발전시킨 프로젝트입니다.** 아래 순서는 공개 프로젝트의 발전 흐름이며, 구현 내용과 확정 설계·후속 계획을 구분했습니다.

| 순서 | 원칙·저장소 | 핵심 개발 내용과 발전 방향 |
|---|---|---|
| **0. 적용 개발 원칙** | [**AI Technical PM Operating Principles**](https://github.com/ai-agent-orchestrator/ai-technical-pm-checklist#ai-technical-pm-operating-principles) | 기술 PM·시장 중심 포지셔닝, AI 시대 개발 방식, 초반 유연·후반 확정, 개발·운영·검증의 균형을 적용합니다. 전체·중간·세부 구조를 이해하고, 이벤트를 코드에 연결하며, 모듈별 완료 검증·오류 시 중단·최종 산출물 구축까지 이어지는 **10가지 운영 원칙**입니다. |
| **1. 법률 AI 서비스 기반** | [**legal-ai-intake-system**](https://github.com/ai-agent-orchestrator/legal-ai-intake-system#readme) | **Spring Boot 기반 법률 접수·상담 준비 프로토타입.** 선택형 접수·사건 분류·준비 자료·공개 정보 검색, 변호사 배정·상태·내부 메모를 연결했습니다. 인증·역할/문의 접근 권한, 입력·세션·출력 보안, 개인정보 마스킹·비용 통제, 운영·마케팅 집계와 위험 이력·Incident·지표 관측을 함께 정리했습니다. [최종 보고서 PDF](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/docs/presentation-pdfs/LEGAL_AI_INTAKE_TEAM_PROJECT_REPORT_FINAL_2026-10-26.pdf). |
| **2. Python 기능 확장·검증** | [**legal-intake-fastapi-lab**](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab#readme) | **FastAPI 단독에서 접수·비동기 안내·법률 마케팅을 검증.** 보안 action 9개(문맥·세션 위험·입력 정책·마스킹·실행 용량·예산·출력 정책·마케팅 검토·위험 기록), 용량 확보→예산 예약→호출→정산→반환을 연결했습니다. 게시글·후기·M01 요약·M02 답변 초안까지 **11개 API**로 제한하며, 검사한 초안만 제공하고 자동 외부 게시하지 않습니다. 검색·RAG는 3번 저장소로 분리합니다. |
| **3. 재사용 RAG·리서치 설계** | [**langchain-rag-research-agent**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent#readme) | **구 `python-memvid-guardrail`에서 확장한 검색·브리프·리서치 모듈.** memvid는 테스트 환경에서 쓰기가 불안정해 **Chroma 기반 RAG를 개발 기본값**으로 확정했습니다. 키워드+벡터 하이브리드 검색·리랭킹, 보호 구간·토큰 예산·근거 없으면 생성 중단을 설계했습니다. **LangGraph State·엣지**가 분기·재시도·중단·비용을 통제하고, 리서치는 계획→찬성·반대·한계 검색→추출·비교→누락 재검색→작성·검증으로 분업합니다. 도메인 필터와 보안 어댑터를 분리하고, **골든룰 엣지·유사도·놀람도 세 신호**는 공개 구조만 제공합니다. 보정 가중치·게이트와 후속 엔진 개발은 비공개이며, 합성·규칙 기반 시험과 실제 모델 품질 검증은 구분합니다. |
| **이후. 통합·상용화 계획** | **Spring + FastAPI 통합 → 별도 비공개 개발** | 검증한 보안·검색 모듈을 재사용해 Spring의 인증·인가·업무 경계와 FastAPI의 AI 처리를 연결합니다(`spring-fastapi-async-refactor` 후속 방향). 이후 별도 비공개 상용화 개발로 이어가며, 공개 저장소의 구현 완료와 통합·상용화 계획을 구분합니다. |

<!-- PROJECT_EVOLUTION:END -->

## Three-signal structure (2026-11-21)

> **Sentence scores are built from three signals: golden-rule edge, similarity, and surprisal.** This repository only provides the slots and a plain weighted sum (`edge/signals.py`). Calibrated combinations, weights and gate values are not included; **further engine development continues privately.** Only structural changes will be reflected here.

- `SurprisalScorer`: interface returning one information value per segment (e.g. mean -log p). `FakeSurprisalScorer` for tests.
- `collect()`: aligns the three signals by segment and turns each into a within-document percentile (0-1).
- `combine()`: plain weighted sum. **Weights have no defaults; callers must pass them.**

## Design change, 2026-11-10: control flow moves onto LangGraph rails

> **However precise the similarity search and golden rules are, a one-way LCEL chain or a fixed ReAct agent tangles the moment a research run needs 2–3 re-searches or error handling, and its token cost runs away. That is a problem of the path, not of the parts.**

```text
START → classify ──research──→ [ RAG node: search → evidence gate → answer ] ──route_by_cost_and_health──→ finish → END
           │                                    ├──retry (transient failure, ≤ 3 loops)──→ RAG node
           └──smalltalk──→ finish               └──kill (loop limit / cost limit / node error)──→ END
```

- **The RAG components are unchanged** and run as one isolated LangGraph node.
- **Retries, branches, stops and cost limits are decided by edges and state**: pure-Python route functions, with counters accumulated in state.
- New design decision **D13** and principle **P1** in [the design doc](docs/DESIGN.ko.md). Code: `rag/guardrail_graph.py`. Details: [below](#langgraph-guardrail-added-2026-11-10) and [docs/LANGGRAPH_GUARDRAIL.ko.md](docs/LANGGRAPH_GUARDRAIL.ko.md).
- Not yet inside the rail: the E2 re-search loop still has its own retry budget (next step).

## LangGraph research graph and swappable domain filters (added 2026-11-11)

The guardrail now runs **route → local RAG → rule filter** with the filter as a plug-in, and research questions go through a
**division-of-labour graph** instead of one "summarise everything" call.

```text
plan ─→ retrieve: base | pro | con | limits ─→ refine ─→ extract ─→ compare ─→ coverage ⇄ retrieve_gap (missing metric only)
                                                                                   └─→ write ─→ verify ⇄ rewrite
                                                                                                   └─→ finish (or partial report + "not verified" list)
```

| Piece | What it does | Code |
| --- | --- | --- |
| Domain filter contract | `check_input` / `verify` / `finalize`, registered by name; the graph shape never changes per domain | `guard/domain_filter.py` |
| Research filter | blocks unsupported numbers, uncited or ungrounded sentences, lost causality, dropped conditions, one-sided reports, generic low-density text | `guard/research_filter.py` |
| Guardrail gates | `screen` before RAG, `verify` after it; fixable issues regenerate within the loop/cost budget; text that keeps failing is never returned | `rag/guardrail_graph.py` |
| Research graph | State with reducers (claims, metrics, relations, sources); every claim carries source id + character span, invented quotes are dropped; pro/con/limits retrieval; targeted re-search for missing metrics | `rag/research_graph.py`, `core/research.py` |
| Cost model | each node records the tokens a model call would use; a token cap stops loops; the writer sees a compact State table, not raw documents | `rag/research_graph.py` |
| Experiment board | configs × synthetic cases, Wilson intervals, cost–quality map, corpus-size break-even, run history | `scripts/research_eval.py`, `scripts/research_board.py` |

Everything above is **rule-based (no model calls)**; model nodes (structured output, local Llama) plug into the same slots next.

First measurement (synthetic, rule-based, *estimated* tokens ≈ chars/2; the baseline is "first sentence of each document", not an LLM):

| | single-pass baseline | research graph (full) |
| --- | --- | --- |
| quality, compare set (6 cases) | 41% | 97% |
| quality, confirm set (3 cases, run once) | 32% | 96% |
| tokens with +0 / +10 / +60 background docs per case | 452 / 1,788 / 8,438 | 759 / 1,324 / 1,405 |

Loops cost more on small inputs; retrieval wins once the corpus grows (break-even near +10 documents here). More noise also lowers the
graph's quality (97% → 84%), which is the next thing to fix. Small synthetic samples: tendencies, not proof.

Design: [RESEARCH_GRAPH_DESIGN.ko.md](docs/RESEARCH_GRAPH_DESIGN.ko.md) (decisions in 9, cost optimisation in 10) ·
filters: [DOMAIN_FILTERS.ko.md](docs/DOMAIN_FILTERS.ko.md) (research now; legal, medical, local administration next) ·
how to run and read the board: [RESEARCH_EVAL.ko.md](docs/RESEARCH_EVAL.ko.md).

**A reusable search and brief-building module: hybrid retrieval, an edge-preserving "equalizer", and a LangGraph pipeline that keeps an author's original ideas intact when a long draft is shrunk for a small local model.**

[한국어 README](README.ko.md) · [Design (ko)](docs/DESIGN.ko.md) · [Design review](docs/DESIGN_REVIEW.ko.md) · [Study guide (dark PDF)](docs/EQUALIZER_STUDY_DARK.pdf)

![Architecture overview](docs/diagrams/01-architecture-overview.en.png)

## Why

A 30–40 page brainstorming draft mixes **edge sentences** (an original hypothesis, a concrete number, a cause-and-effect, a constraint) with **cliché sentences** (textbook generalities). Feeding the draft whole into a small model hits the context window, the model tends to under-use the middle of long inputs, and summaries drift toward the most common phrasing, so the edge is the first thing lost.

This module sits in front of the model. It splits the draft by structure, retrieves with keywords and meaning, scores each segment for originality, protects what must never be dropped, and trims to the model's budget, **without silently truncating**.

## The Edge Equalizer (working name): two knobs

![Two knobs](docs/diagrams/03-two-knobs.en.png)

| Knob | Meaning | High | Low |
| --- | --- | --- | --- |
| 1. Spear: similarity threshold | how wide the candidate net is | precise, fact-focused | broad exploration |
| 2. Shield: golden-rule edge weight `w` | how strongly original edges are kept | extract-only, clichés cut, golden phrases first | readable ontology-ordered summary |

`final_score = (1 − w) · rerank_relevance + w · edge_score`

| Preset | Spear | Shield | Use |
| --- | --- | --- | --- |
| Litigation / evidence strike | High | High | find exact facts, preserve subtle detail |
| Knowledge work / AI research | Low | High | explore widely, keep the author's own ideas |
| Legal lookup (proposed) | High | Mid | precise sources, key citations protected |
| General summary (proposed) | Low | Low | light reading |

Everything that is not a knob (token budget, protection rules, score weights, diet order) is a **versioned fixed configuration**, so a result can always be explained.

Design decisions made in review (details in [DESIGN_REVIEW](docs/DESIGN_REVIEW.ko.md)):
- The similarity threshold is **calibrated per embedding model on a golden set**, not fixed at 0.85. Measured E5 scores sit in a narrow band (lowest correct top-1 = 0.787).
- A **protected-candidate path** lets golden-keyword and constraint segments bypass knob 1, so the two knobs are genuinely independent.
- A reranker only measures relevance; **cliché removal is done by a separate edge score** (rarity, golden phrase, concreteness, causal markers, ontology priority, cliché penalty).
- Claims are *measured*: "protected-item drop = 0" and golden-edge recall (n / total), not "zero loss".

## Pipeline

LangGraph nodes: `Guard_Input → Chunk_Ingest → Retrieve / Protected_Pick → Edge_Filter → Token_Check ⇄ Token_Diet → Final_Synthesize → Output_Check`.

![Search half](docs/diagrams/02a-graph-search.en.png)
![Token diet half](docs/diagrams/02b-graph-diet.en.png)

- Hybrid retrieval: BM25/TF-IDF + local multilingual E5 vectors fused by RRF, top 30, local reranker (BGE by default).
- Ontology (5 classes): `Core_Hypothesis`, `Tech_Architecture`, `Market_Positioning`, `Constraint_Guardrail`, `Action_Item` (+ internal `Unclassified`, never deleted). The parser labels with offsets and never rewrites text.
- Causal links (`causes`, `supports`, `contradicts`, `supersedes`) so a superseded decision never ranks above the current one.
- Token Diet removes unprotected segments in a fixed order. If only protected items exceed the budget it **stops with `BUDGET_PROTECTED_OVERFLOW`** instead of cutting.
- No evidence means **zero generation calls**.

## LangGraph guardrail (added 2026-11-10)

However precise the similarity search and golden rules are, if they move through a one-way LCEL chain or a fixed ReAct agent, a research run with 2-3 re-searches and error handling gets tangled and its token cost is uncontrolled. **Control flow now lives on LangGraph rails as a design principle** (design doc D13, P1).

The RAG pipeline is unchanged and runs as one isolated node inside an outer `StateGraph`. Retries, branches, stops and cost limits are decided by edges and state, not inside the pipeline.

```text
START → classify ──research──→ rag ──route_by_cost_and_health──→ finish → END
           │                    ├──retry (transient failure)──→ rag
           └──smalltalk──→ finish └──kill (loops / cost / node error)──→ kill → END
```

- **Gate 1, `classify`**: only "research" requests reach the RAG node. The default router is rule-based and sends nothing anywhere. `structured_router()` uses `with_structured_output(RouteDecision)` and only ever sees masked text.
- **Main node, `rag`**: `GuidancePipeline.ainvoke` (search → evidence gate → DTO → answer), with its own input policy, masking and "no evidence = zero generation" rule.
- **Gate 2, `route_by_cost_and_health`**: pure Python. It retries only transient failures (retrieval outage, worker capacity, inference timeout) up to `max_loops` (default 3), and kills the session on a node error or when estimated cost units exceed `max_cost` (default 15).
- No tracing upload: every run is wrapped in `serving_trace_guard()`. The graph state holds counters and codes, never request text or exception messages.
- HTTP mapping without a web framework (`rag/http_mapping.py`): retrieval outage → 503 `RETRIEVAL_UNAVAILABLE`, a guardrail stop on limits → 503 `GUARDRAIL_STOPPED`, a policy block stays a 200 answer.

Code: `rag/guardrail_graph.py`. Design and usage: [docs/LANGGRAPH_GUARDRAIL.ko.md](docs/LANGGRAPH_GUARDRAIL.ko.md).

## Security and privacy

- **Local by default**: embeddings, reranker and generator run on the device; external providers sit behind interfaces and are opt-in per run, and forbidden in the litigation preset.
- **Masking and input policy are shared** with the security actions of [legal-intake-fastapi-lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab) (canonical there). This repository defines the protocol and a fake implementation for tests.
- Instruction block and data block are separated; indirect-injection checks run per segment; output is rejected if it adds numbers, dates or IDs not in the source, or cites a source ID that was not supplied.
- LangSmith tracing is **off in serving code** and only used for evaluation on synthetic or masked data with an allow-listed field set.
- This public repository holds **synthetic data only**.

## Open-source models (Llama and others)

The generator, embedder and reranker are interfaces, so a local model can be swapped without touching the engine. The expected quality gain comes from better *input* (budget-fit, edge-first, extract-only, source-tagged), not from a bigger model; it is a hypothesis to be measured against five baselines (head cut, char-chunk RAG, model-direct, optional Claude-direct, this pipeline) using golden-edge recall. Qwen-family models are excluded from the default scope pending an owner decision.

## What is measured, what is not

| Item | Status | Basis |
| --- | --- | --- |
| E5 + memvid retrieval | **measured** | synthetic 10 docs / 30 chunks: Hit@1 keyword 12/14, vector 14/14 on the compare set; 5/6 vs 6/6 on the confirm set; query embedding ≈ 0.18–0.20 s on CPU, search < 2 ms |
| Brief prototype (Draft PR) | **prototype** | fake embedder, 41.6 synthetic pages: recall head-cut 0.0, BM25 0.467, vector 0.445, hybrid 0.943 |
| Ontology parser, two knobs, edge score, protected path, Token Diet | design | review complete, not implemented |
| Research graph vs single-pass baseline | **measured (synthetic, rule-based)** | 9 synthetic cases: quality 41% → 97% (compare), 32% → 96% (confirm); estimated tokens, baseline is not an LLM |
| Real Llama/Qwen summary quality | not run | planned in M5 |

Synthetic, small samples: tendencies, not proof.

## Where it can be reused

![Use cases](docs/diagrams/08-use-cases.en.png)

Research tool (Draft to Done), public case-law and statute lookup for Legal Intake, clinician-side lookup over consultation notes, paper and spec search. The last two are the most sensitive and need legal and clinical review, local-only operation, no diagnosis or legal-judgment generation, and synthetic-only development. See the study guide.

## Related repositories

| Repository | Role |
| --- | --- |
| [legal-intake-fastapi-lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab) | original intake design, 9 security actions, marketing hardening (≤ 11 APIs); owns masking |
| [spring-fastapi-async-refactor](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor) | Spring Boot control plane + FastAPI + memvid hybrid (moving from this repo) |
| [ai-multi-agent-orchestration](https://github.com/ai-agent-orchestrator/ai-multi-agent-orchestration) | hub: the two multi-agent systems and the research harness |

## Roadmap

M0–M1 package skeleton and retrieval, reproduce the B02b result here · M2 embedding-model comparison on a golden set · M3–M4 shared security, graph and tracing, zero-egress tests · **M5 Equalizer core (ontology parser, two knobs, edge score, protected path, Token Diet) evaluated with a real local model** · M6 research-tool shadow run · M7 legal-lookup pilot on public, synthetic data.

## Documents

[RESEARCH_GRAPH_DESIGN.ko.md](docs/RESEARCH_GRAPH_DESIGN.ko.md) · [DOMAIN_FILTERS.ko.md](docs/DOMAIN_FILTERS.ko.md) · [RESEARCH_EVAL.ko.md](docs/RESEARCH_EVAL.ko.md) · [LANGGRAPH_GUARDRAIL.ko.md](docs/LANGGRAPH_GUARDRAIL.ko.md) · [DESIGN_REVIEW.ko.md](docs/DESIGN_REVIEW.ko.md) · [MODULE_DESIGN.ko.md](docs/MODULE_DESIGN.ko.md) · [Study guide PDF](docs/EQUALIZER_STUDY_DARK.pdf) · [diagram sources](docs/diagrams) · [legacy hybrid README](docs/legacy)
