# langchain-rag-research-agent

[English](README.md) | **한국어**

<!-- PROJECT_EVOLUTION:START -->
## 적용 개발 원칙과 프로젝트 발전 순서

**기존 10가지 AI Technical PM 운영 원칙으로 개발한 1·2·3 프로젝트를 기반으로, 진화한 designed + grilled + feedbacked Loop + Graph 방법론을 적용해 Legal AI 2차 상업화 개발을 진행할 계획입니다.** 기존 개발 결과물과 새로운 방법론·후속 개발안을 아래 순서로 연결합니다.

| 순서 | 원칙·저장소 | 핵심 개발 내용과 발전 방향 |
|---|---|---|
| **0. 적용 개발 원칙** | [**AI Technical PM Operating Principles**](https://github.com/ai-agent-orchestrator/ai-technical-pm-checklist#ai-technical-pm-operating-principles) | 기술 PM·시장 중심 포지셔닝, AI 시대 개발 방식, 초반 유연·후반 확정, 개발·운영·검증의 균형을 적용합니다. 전체·중간·세부 구조를 이해하고, 이벤트를 코드에 연결하며, 모듈별 완료 검증·오류 시 중단·최종 산출물 구축까지 이어지는 **10가지 운영 원칙**입니다. |
| **1차 개발 묶음 · 1~3** | **기존 10가지 운영 원칙 적용** | 아래 세 공개 프로젝트는 0번 운영 원칙을 적용해 개발한 결과물입니다. 서비스 기반 구축 → Python 기능 확장·검증 → 재사용 RAG·리서치 모듈로 이어집니다. |
| **1. 법률 AI 서비스 기반** | [**legal-ai-intake-system**](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/README.ko.md) | **Spring Boot 기반 법률 접수·상담 준비 프로토타입.** 선택형 접수·사건 분류·준비 자료·공개 정보 검색, 변호사 배정·상태·내부 메모를 연결했습니다. 인증·역할/문의 접근 권한, 입력·세션·출력 보안, 개인정보 마스킹·비용 통제, 운영·마케팅 집계와 위험 이력·Incident·지표 관측을 함께 정리했습니다. [최종 보고서 PDF](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/docs/presentation-pdfs/LEGAL_AI_INTAKE_TEAM_PROJECT_REPORT_FINAL_2026-10-26.pdf). |
| **2. Python 기능 확장·검증** | [**legal-intake-fastapi-lab**](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab/blob/main/README.ko.md) | **FastAPI 단독에서 접수·비동기 안내·법률 마케팅을 검증.** 보안 action 9개(문맥·세션 위험·입력 정책·마스킹·실행 용량·예산·출력 정책·마케팅 검토·위험 기록), 용량 확보→예산 예약→호출→정산→반환을 연결했습니다. 게시글·후기·M01 요약·M02 답변 초안까지 **11개 API**로 제한하며, 검사한 초안만 제공하고 자동 외부 게시하지 않습니다. 검색·RAG는 3번 저장소로 분리합니다. |
| **3. 재사용 RAG·리서치 설계** | [**langchain-rag-research-agent**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/blob/main/README.ko.md) | **구 `python-memvid-guardrail`에서 확장한 검색·브리프·리서치 모듈.** memvid는 테스트 환경에서 쓰기가 불안정해 **Chroma 기반 RAG를 개발 기본값**으로 확정했습니다. 키워드+벡터 하이브리드 검색·리랭킹, 보호 구간·토큰 예산·근거 없으면 생성 중단을 설계했습니다. **LangGraph State·엣지**가 분기·재시도·중단·비용을 통제하고, 리서치는 계획→찬성·반대·한계 검색→추출·비교→누락 재검색→작성·검증으로 분업합니다. 도메인 필터와 보안 어댑터를 분리하고, **골든룰 엣지·유사도·놀람도 세 신호**는 공개 구조만 제공합니다. 보정 가중치·게이트와 후속 엔진 개발은 비공개이며, 합성·규칙 기반 시험과 실제 모델 품질 검증은 구분합니다. |
| **방법론 진화 · 2차 개발에 적용** | [**designed + grilled + feedbacked Loop + Graph**](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) | 1~3의 개발 경험을 바탕으로 설계→질문·검증→계획→피드백→전체 구조 재검토→구현을 반복합니다. `/draft → /grillme → /plan → /feedback → /zoomout → /nightcoding` 루프와 모듈·의존 관계·검증 경로를 연결한 Graph로 모듈 검증과 전체 통합·리팩토링을 함께 수행할 계획입니다. [방법론 소개·시각 자료](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) · [Loop + Graph 가이드](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/docs/loop-graph-dark.pdf). |
| **2차 개발안 · Legal AI 상업화** | **Spring + FastAPI 통합 → [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (비공개 · 상업화)** | **Spring + FastAPI 통합·비공개 상용화 단계는 Legal AI 2차 개발안에 해당하며, 실제 개발 저장소는 [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (비공개 · 상업화)입니다.** 위의 진화한 **Loop + Graph 방법론을 적용해 개발할 계획**이며, 1~3에서 검증한 보안·검색 모듈을 재사용해 Spring 인증·인가·업무 경계와 FastAPI AI 처리를 연결합니다(`spring-fastapi-async-refactor` 후속 방향). 도메인 온톨로지·자체 DB·다층 보안을 갖춘 Legal AI로 발전시키는 후속 개발·출시 계획입니다. [Legal AI의 위치와 공통 개발 기반](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md). |

### 방법론의 진화와 Legal AI 2차 개발안

[![경험을 기반으로 Loop + Graph를 갱신하며 다음 개발·상업화에 적용하는 발전 흐름](assets/methodology/loop-graph-evolution.png)](assets/methodology/loop-graph-evolution.png)

[![designed + grilled + feedbacked Loop + Graph를 공통 기반으로 하는 Multi-Agent Core·Legal AI·Medical AI](assets/methodology/three-domains-loop-graph.png)](assets/methodology/three-domains-loop-graph.png)

**이 문서의 2차 개발안은 두 번째 그림의 Legal AI 영역입니다.** 기존 1~3의 결과물을 재사용하고, 진화한 방법론을 적용해 Spring + FastAPI 통합과 별도 비공개 Legal AI 상업화 개발로 이어갈 계획입니다. [방법론 원문](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md)

<!-- PROJECT_EVOLUTION:END -->

## Pipeline

**LangChain으로 검색·브리프 모듈을 연결하고, LangGraph로 상태·분기·재시도·중단을 제어하는 Python RAG·리서치 도구입니다.** 문서에서 근거를 검색하고, 보호할 정보와 예산을 반영한 추출 브리프를 만듭니다.

### 핵심 흐름도: LangGraph 리서치 분업

```mermaid
flowchart TD
    S(["질문 + 체크리스트"]) --> P["plan<br/>조사 계획·필요 지표"]
    P --> R["retrieve<br/>기본·찬성·반대·한계 검색"]
    R --> REF["refine<br/>검색 결과 정제"]
    REF --> EX["extract<br/>주장·수치·인과·조건 추출<br/>출처 ID + 문자 구간 보존"]
    EX --> CMP["compare<br/>근거 비교"]
    CMP --> COV{"coverage<br/>누락 근거·반대 근거 확인"}
    COV -->|"누락·예산과 횟수 여유"| GAP["retrieve_gap<br/>부족한 지표만 재검색"]
    GAP --> REF
    COV -->|"반대 근거 필수·없음"| STOP["stop_no_con<br/>추가 근거 요청"]
    COV -->|"작성 진행"| W["write<br/>구조화된 근거로 초안 작성"]
    W --> V{"verify<br/>인용·수치·인과·조건·균형"}
    V -->|"근거 누락·재검색 가능"| GAP
    V -->|"표현 문제·재작성 가능"| RW["rewrite<br/>검증 피드백 반영"]
    RW --> W
    V -->|"통과 또는 한도 도달"| F(["END<br/>초안 + 검증 코드·실행 기록"])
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

현재 규칙 기반 구현의 흐름입니다. 재검색·재작성은 횟수와 추정 토큰 예산 안에서 수행하며, 한도 도달 시에는 검증 코드와 함께 종료합니다. [크게 보기·상세 그래프](docs/diagrams/implemented-graphs.md#리서치-분업)

### 추출 브리프와 연결 계층

```text
Guard_Input → Chunk_Ingest → Retrieve / Protected_Pick → Edge_Filter
            → Token_Check ⇄ Token_Diet → Final_Synthesize → Output_Check
```

위는 기능 흐름입니다. 현재 추출 서브그래프의 실제 노드명은 `prepare → guard_input → chunk_and_label → score → select → diet → compose_and_check`입니다. `Final_Synthesize`는 현재 경로에서 **원문 추출·조립**이며 LLM 생성 호출이 아닙니다. [구현](src/rag_research_agent/rag/equalizer_graph.py) · [단계 함수](src/rag_research_agent/rag/stages.py)

| 연결 계층 | 실제 구현과 역할 |
|---|---|
| **LangChain** | `LibraryRetriever`가 출처·점수·순위를 포함한 `Document`를 반환합니다. `EqualizerRunnable`, `library_brief_tool`, `make_research_chain`으로 Retriever·Runnable·Tool·LCEL 연결을 제공합니다. [연결 흐름도 보기](docs/diagrams/implemented-graphs.md#langchain-연결) |
| **LangGraph: 추출 파이프라인** | `StateGraph`로 단계를 조립하고 완료·차단 상태에서는 조기 종료합니다. `Parts`로 점수·분류·감량·조립 부품을 교체합니다. [추출 그래프 보기](docs/diagrams/implemented-graphs.md#추출-파이프라인) |
| **LangGraph: RAG 가드레일** | 요청 분류→입력 검사→RAG→출력 검증을 연결합니다. State와 조건부 엣지가 일시 장애 재시도·횟수/비용 한도·중단을 결정합니다. [가드레일 그래프 보기](docs/diagrams/implemented-graphs.md#rag-가드레일) |
| **LangGraph: 리서치 분업** | 계획→기본·찬성·반대·한계 검색→정제·추출·비교→누락 근거 재검색→작성·검증으로 나눕니다. 출처와 문자 구간을 보존하고, 재검색·재작성·추정 토큰 예산에 한도를 둡니다. 현재 기본 노드는 규칙 기반입니다. [리서치 그래프 보기](docs/diagrams/implemented-graphs.md#리서치-분업) |

## 재사용 가능한 모듈

패키지는 `src/rag_research_agent/`입니다. 검색·저장·보안·점수·조립 부품을 인터페이스로 분리하고 `rag` 계층에서 조립합니다. 아래는 현재 `main`의 코드 기준이며, 모듈의 존재가 실제 모델 품질 검증 완료를 뜻하지는 않습니다.

| 모듈 | 재사용할 기능 | 코드·연결 문서 |
|---|---|---|
| **LangChain 어댑터** | Retriever·Runnable·Tool·LCEL 체인 | [lc_adapters.py](src/rag_research_agent/rag/lc_adapters.py) · [다른 프로젝트에 연결](docs/ATTACH.ko.md) |
| **LangGraph 조립** | 추출 서브그래프, RAG 재시도·중단, 리서치 분업 | [equalizer_graph.py](src/rag_research_agent/rag/equalizer_graph.py) · [guardrail_graph.py](src/rag_research_agent/rag/guardrail_graph.py) · [research_graph.py](src/rag_research_agent/rag/research_graph.py) |
| **입력·문서 분할** | 텍스트·Markdown·선택적 PDF/DOCX 입력, 문장·문단·토큰 구간 분할 | [ingest](src/rag_research_agent/ingest) |
| **문서 서재·저장소** | 로컬 문서 색인·증분 반영·검색, Chroma 저장 어댑터 | [library.py](src/rag_research_agent/rag/library.py) · [chroma_store.py](src/rag_research_agent/store/chroma_store.py) |
| **임베딩·검색** | 임베더 교체, 키워드·벡터 하이브리드 검색, 근거 게이트·다양성·장애 차단 | [embed](src/rag_research_agent/embed) · [retrieve](src/rag_research_agent/retrieve) |
| **온톨로지·인과 관계** | 규칙 기반 분류와 `causes / supports / contradicts / supersedes` 관계 | [ontology](src/rag_research_agent/ontology) |
| **엣지 점수·보호 구간** | 골든룰·집중 키워드·보호 문장 선택, 엣지·유사도·놀람도 세 신호 인터페이스 | [edge](src/rag_research_agent/edge) · [세 신호 공개 범위](docs/SIGNALS_STRUCTURE_2026-11-21.md) |
| **프로필·예산·감량** | 프로필 설정, 유사도/보존 가중치, 비보호 구간 감량; 보호 구간만으로 예산을 넘으면 중단 | [profile.py](src/rag_research_agent/rag/profile.py) · [knobs](src/rag_research_agent/knobs) · [diet](src/rag_research_agent/diet) |
| **추출 조립·출력 검사** | 원문 기반 브리프, 숫자·ID 검사, 수치 표 구성 | [compose](src/rag_research_agent/compose) · [brief.py](src/rag_research_agent/rag/brief.py) |
| **보안·도메인 필터** | 입력/출력 검사, 공통 보안 패키지 어댑터, 연구용 근거·인용·인과·조건 검증 | [guard](src/rag_research_agent/guard) · [도메인 필터 설계](docs/DOMAIN_FILTERS.ko.md) |
| **관측·평가** | 서비스 원격 tracing 차단, 로컬 실행 기록, 골든셋·설정 비교·리서치 평가 보드 | [observe](src/rag_research_agent/observe) · [평가 실행 방법](docs/RESEARCH_EVAL.ko.md) |

## 빠른 시작

Python 3.12 이상에서 저장소 루트 기준으로 실행합니다.

```powershell
python -m pip install -e .
rra profiles
rra brief --profile research --text "Synthetic note: the review is scheduled for Friday." --budget 600
```

LangChain·LangGraph 및 Chroma를 연결할 때는 선택 의존성을 설치합니다.

```powershell
python -m pip install -e ".[chroma,embeddings,langchain]"
```

`brief`는 LLM을 호출하지 않는 추출 처리이며 `--budget`은 **문자 예산**입니다. 결과는 기본 `.runs/` 아래의 `brief.md`, `trace.json`, `input.txt`에 저장됩니다. PDF/DOCX는 `.[pdf,docx]`가 필요합니다. 실제 임베딩 모델은 [모델 준비 문서](docs/MODELS.ko.md)를 따라 별도로 준비합니다. [CLI 사용법](docs/PROTOTYPE_CLI.ko.md)

## 현재 구현 범위와 한계

- **Chroma가 개발 기본값**입니다. memvid는 문서화된 Windows 환경의 쓰기 테스트가 불안정하여 기본 경로에서 제외했고, 기존 어댑터·시험은 보존합니다. [저장소 결정](docs/DECISION_STORE_CHROMA_2026-11-10.md)
- 추출 브리프·LangChain 어댑터·LangGraph 그래프·규칙 필터 코드가 있습니다. 일부 기본 부품은 fake 또는 규칙 기반이며, 실제 모델 연결·품질 평가는 별도로 확인해야 합니다.
- 리서치 그래프의 토큰 비용은 모델 호출을 가정한 **추정치**입니다. 합성 데이터·fake·규칙 기반 시험 결과로 실제 모델 품질이나 비용 절감을 입증하지 않습니다.
- 세 신호 결합은 호출자가 가중치를 지정하는 단순 가중합 구조입니다. 보정된 결합·가중치·게이트와 후속 엔진 개발은 비공개입니다.
- 합성 데이터로 개발하고, 서비스 실행의 원격 tracing을 차단합니다. 별도로 구성한 상위 체인도 `serving_trace_guard()` 적용이 필요합니다. [연결·tracing 지침](docs/ATTACH.ko.md)

## 브랜치 9개 정리

**확인 기준: 2026-12-02, `main`의 `e264601` 및 원격 브랜치 9개.** 각 브랜치의 커밋·변경 파일·보고서를 확인했습니다. ‘고유 커밋’은 이 기준 `main`에 없는 커밋 수이며, 아래 비교는 이후 변경에 따라 달라질 수 있습니다. [전체 브랜치](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/branches)

| 브랜치 | 핵심 내용 | 기준 `main`과의 관계 |
|---|---|---|
| [**main**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/main) | 현재 공개 통합본. Chroma 기반 문서 서재·추출 브리프·LangChain 어댑터·LangGraph 가드레일/리서치·세 신호 구조를 포함합니다. | 사용·개발 내용 확인의 기준 |
| [**claude/fix-mermaid-2**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/fix-mermaid-2) | 한글·영문 README의 Mermaid 선·엣지 라벨 대비를 밝은 테마에 맞게 수정한 초기 문서 브랜치입니다. | 고유 1개; 기능 확장 아님 |
| [**claude/git-common-rule**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/git-common-rule) | `CLAUDE.md`에 문서·코드의 Git 반영 절차와 승인 경계를 추가했습니다. | 고유 0개; 병합됨 |
| [**claude/module-design**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/module-design) | 재사용 모듈 설계 v0.2, 구성·로드맵 그림, 개발→사용→학습→재설계 일정, 골든셋·임베딩 학습 계획입니다. 프로토타입 코드는 분리한 설계 중심 브랜치입니다. | 고유 7개; 현재 구현의 정본이 아닌 초기 설계 이력 |
| [**claude/prototype-m0**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/prototype-m0) | 구 패키지의 긴 입력 브리핑 실험, 임베더 비교 스크립트, 20문항 골든셋·fake 결과를 담은 초기 프로토타입입니다. | 고유 3개; fake 결과와 실제 모델 성능은 구분 |
| [**claude/remove-internal-specs**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/remove-internal-specs) | 내부 `nightcoder_specs` 개발 큐·실행 스크립트와 학습 HTML을 공개 저장소에서 제거했습니다. | 고유 0개; 병합됨 |
| [**claude/three-signal-structure-1121**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/claude/three-signal-structure-1121) | `SurprisalScorer`, 세그먼트별 세 신호 정렬·백분위 변환·명시적 가중합과 시험 6개를 추가했습니다. 보정값은 포함하지 않습니다. | 고유 0개; 병합됨 |
| [**feat/m0-skeleton**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/feat/m0-skeleton) | Windows 이벤트 루프의 내부 연결을 네트워크 차단 fixture가 막은 기준선 실패를 기록했습니다. **구현 착수 전 중단 기록**이며 M0 완료 브랜치가 아닙니다. | 고유 1개; [중단 보고서](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/blob/feat/m0-skeleton/docs/M0_BASELINE_BLOCKER_2026-11-09.md) |
| [**feat/p1-cli-sources-2026-11-09**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/tree/feat/p1-cli-sources-2026-11-09) | CLI·입력 소스 개발 착수 시 기준선 시험 장애를 보고했습니다. **P1 구현 완료가 아닌 차단 원인 보고**입니다. | 고유 1개; [기준선 보고서](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent/blob/feat/p1-cli-sources-2026-11-09/docs/P1_REPORT_2026-11-09.md) |

## 상세 문서

[연결 방법](docs/ATTACH.ko.md) · [CLI](docs/PROTOTYPE_CLI.ko.md) · [설계 결정](docs/DESIGN.ko.md) · [리서치 그래프](docs/RESEARCH_GRAPH_DESIGN.ko.md) · [가드레일](docs/LANGGRAPH_GUARDRAIL.ko.md) · [평가](docs/RESEARCH_EVAL.ko.md)
