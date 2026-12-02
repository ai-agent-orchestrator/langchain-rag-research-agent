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

## 세 신호 구조 (2026-11-21)

> **엔진의 문장 점수는 골든룰(엣지)·유사도·놀람도(surprisal) 세 신호로 이뤄집니다.** 이 저장소에는 세 신호를 끼울 자리와 단순 가중합만 둡니다(`edge/signals.py`). 보정된 결합 방식·가중치·게이트 값은 넣지 않으며, **이후 엔진 개발은 비공개로 진행합니다.** 이 공개 저장소에는 구조 변경만 반영합니다.

- `SurprisalScorer`: 세그먼트마다 정보량(예: 평균 −log p) 하나를 돌려주는 인터페이스. 시험용 `FakeSurprisalScorer`.
- `collect()`: 세 신호를 세그먼트 순서대로 맞추고, 문서 안 백분위(0–1)로 바꿉니다.
- `combine()`: 세 신호의 단순 가중합. **가중치는 기본값이 없고 호출하는 쪽이 반드시 줍니다.**

## 설계 변경 (2026-11-10): 제어 흐름을 LangGraph 레일로

> **유사도 검색과 골든 룰이 아무리 정밀해도, 그 통로가 단방향 LCEL이나 고정된 ReAct 에이전트면 2~3회 재검색이나 예외 처리에서 흐름이 꼬이고 토큰 비용이 통제되지 않습니다. 부품이 아니라 통로의 구조 문제입니다.**

```text
START → classify ──research──→ [ RAG 노드: 검색 → 근거 판정 → 답변 ] ──route_by_cost_and_health──→ finish → END
           │                                  ├──retry (일시 장애, 최대 3회)──→ RAG 노드
           └──smalltalk──→ finish             └──kill (반복 한도 / 비용 한도 / 노드 오류)──→ END
```

- **RAG 부품은 그대로** 두고, LangGraph의 독립 노드 하나로 넣었습니다.
- **재시도·분기·중단·비용 한도는 엣지와 State가 결정합니다.** 경로 판단은 순수 Python이고, 횟수와 비용은 State에 쌓입니다.
- 설계 정본에 결정 **D13**, 원칙 **P1**로 반영했습니다([설계 정본](docs/DESIGN.ko.md)). 코드: `rag/guardrail_graph.py`. 자세한 내용: [아래](#langgraph-가드레일-2026-11-10-추가), [docs/LANGGRAPH_GUARDRAIL.ko.md](docs/LANGGRAPH_GUARDRAIL.ko.md).
- 아직 레일 밖: E2 재검색 루프는 자체 재시도 예산으로 돕니다(다음 단계).

**재사용 가능한 검색·브리프 모듈: 하이브리드 검색, 엣지 보존 "이퀄라이저", 그리고 긴 드래프트를 작은 로컬 모델용으로 줄일 때 작성자의 독창적 아이디어를 지키는 LangGraph 파이프라인.**

[English README](README.md) · [설계 정본](docs/DESIGN.ko.md) · [설계 검수 보고서](docs/DESIGN_REVIEW.ko.md) · [공부 가이드 (다크 PDF)](docs/EQUALIZER_STUDY_DARK.pdf)

![전체 구조](docs/diagrams/01-architecture-overview.png)

## 왜 필요한가

30~40쪽 브레인스토밍 드래프트에는 **엣지 문장**(독창적 가설, 구체 수치, 인과, 제약)과 **클리셰 문장**(교과서식 일반론)이 섞여 있습니다. 통째로 모델에 넣으면 컨텍스트 창에 걸리고, 긴 입력의 중간을 덜 활용하는 경향이 있으며, 요약은 가장 흔한 표현으로 수렴해 **엣지부터 사라집니다.**

이 모듈은 모델 앞에 놓입니다. 구조대로 나누고, 키워드와 의미로 찾고, 독창성 점수를 매기고, 버리면 안 되는 것을 보호하고, 모델 예산에 맞춰 줄입니다. **조용히 자르지 않습니다.**

## Edge Equalizer(가칭): 노브 2개

![노브 2개](docs/diagrams/03-two-knobs.png)

| 노브 | 뜻 | High | Low |
| --- | --- | --- | --- |
| ① 창: 유사도 임계값 | 후보를 얼마나 넓게 모으나 | 정밀, 팩트 중심 | 넓은 탐색 |
| ② 방패: 골든룰 엣지 가중치 `w` | 독창적 엣지를 얼마나 지키나 | 추출 전용, 클리셰 삭감, 골든 프레이즈 우선 | 온톨로지 순서의 읽기 쉬운 요약 |

`최종 점수 = (1 − w) · 리랭크 관련도 + w · 엣지 점수`

| 프리셋 | 창 | 방패 | 용도 |
| --- | --- | --- | --- |
| 소송·증거 타격 | High | High | 정확한 팩트만 고르고 미묘한 정황 보존 |
| 지식 사업·AI 리서치 | Low | High | 넓게 탐색하되 고유한 설계 사상 보존 |
| 법률 검색 (제안) | High | Mid | 정확한 근거, 핵심 인용 보호 |
| 일반 요약 (제안) | Low | Low | 가벼운 읽기용 |

노브가 아닌 값(토큰 예산, 보호 규칙, 점수 가중치, 감량 순서)은 **버전으로 고정된 설정**이라 결과를 항상 설명할 수 있습니다.

검수에서 정한 것 (자세한 내용은 [DESIGN_REVIEW](docs/DESIGN_REVIEW.ko.md)):
- 유사도 임계값은 0.85 고정이 아니라 **임베딩 모델별로 골든셋에서 보정**합니다. 실측 E5 점수는 좁은 구간에 모입니다(정답 1위 중 최저 0.787).
- **보호 후보 경로**: 골든 키워드·제약 구간이 노브①을 건너뛰어 두 노브가 실제로 독립입니다.
- 리랭커는 관련도만 재고, **클리셰 제거는 별도의 엣지 점수**가 합니다(희소성, 골든 프레이즈, 구체성, 인과 표지, 온톨로지 우선순위, 클리셰 감점).
- "유실 0"이 아니라 **"보호 항목 탈락 0"과 골든 엣지 회수율(n/총수)을 측정**합니다.

## 파이프라인

LangGraph 노드: `Guard_Input → Chunk_Ingest → Retrieve / Protected_Pick → Edge_Filter → Token_Check ⇄ Token_Diet → Final_Synthesize → Output_Check`

![검색 부분](docs/diagrams/02a-graph-search.png)
![토큰 다이어트 부분](docs/diagrams/02b-graph-diet.png)

- 하이브리드 검색: BM25/TF-IDF + 로컬 다국어 E5 벡터를 RRF로 합쳐 상위 30개, 로컬 리랭커(기본 BGE).
- 온톨로지 5분류: `Core_Hypothesis`, `Tech_Architecture`, `Market_Positioning`, `Constraint_Guardrail`, `Action_Item` (+ 내부용 `Unclassified`, 삭제하지 않음). 파서는 위치만 표시하고 글을 고치지 않습니다.
- 인과 링크(`causes`, `supports`, `contradicts`, `supersedes`)로 대체된 결정이 현재 결정보다 앞서지 않게 합니다.
- Token Diet는 보호되지 않은 구간을 정해진 순서로 제외합니다. 보호 항목만으로 예산을 넘으면 자르지 않고 **`BUDGET_PROTECTED_OVERFLOW`로 멈춥니다.**
- 근거가 없으면 **생성 호출 0회**.

## LangGraph 가드레일 (2026-11-10 추가)

유사도 검색과 골든 룰이 아무리 정밀해도, 그 통로가 단방향 LCEL이나 고정된 ReAct 에이전트면 2~3회 재검색이나 예외 처리에서 흐름이 꼬이고 토큰 비용이 통제되지 않습니다. 그래서 **제어 흐름을 LangGraph 레일로 옮기는 것을 설계 원칙으로 정했습니다**(설계 정본 D13, P1).

RAG 파이프라인은 고치지 않고 바깥 LangGraph `StateGraph` 안의 독립 노드로 넣었습니다. 재시도·분기·중단·비용 한도는 엣지와 State가 통제합니다.

```text
START → classify ──research──→ rag ──route_by_cost_and_health──→ finish → END
           │                    ├──retry (일시 장애)──→ rag
           └──smalltalk──→ finish └──kill (반복 한도 / 비용 / 노드 오류)──→ kill → END
```

- **제1관문 `classify`**: "research"로 분류된 요청만 RAG 노드로 보냅니다. 기본 라우터는 규칙 기반이라 어디로도 데이터를 보내지 않습니다. `structured_router()`는 `with_structured_output(RouteDecision)`을 쓰며, 마스킹된 텍스트만 봅니다.
- **메인 노드 `rag`**: 기존 `GuidancePipeline.ainvoke`(검색 → 근거 판정 → DTO → answer). 입력 정책, 마스킹, "근거 없으면 생성 0회" 규칙이 그대로 적용됩니다.
- **제2관문 `route_by_cost_and_health`**: 순수 Python입니다. 일시 장애(검색 장애, 작업 슬롯 부족, 추론 시간 초과)만 `max_loops`(기본 3)까지 다시 시도하고, 노드 오류나 추정 비용 단위가 `max_cost`(기본 15)를 넘으면 세션을 강제 종료합니다.
- 원격 tracing 업로드 없음: 모든 실행을 `serving_trace_guard()`로 감쌉니다. 그래프 상태에는 횟수와 코드만 두고, 요청 원문이나 예외 메시지는 두지 않습니다.
- 웹 프레임워크 없는 HTTP 매핑(`rag/http_mapping.py`): 검색 장애 → 503 `RETRIEVAL_UNAVAILABLE`, 한도로 인한 중단 → 503 `GUARDRAIL_STOPPED`, 정책 차단은 200 답변으로 유지합니다.

코드: `rag/guardrail_graph.py`. 설계와 사용법: [docs/LANGGRAPH_GUARDRAIL.ko.md](docs/LANGGRAPH_GUARDRAIL.ko.md).

## 보안·개인정보

- **기본은 로컬**: 임베딩·리랭커·생성 모델이 기기 안에서 돌고, 외부 공급자는 인터페이스 뒤에서 실행 단위로만 켜며 소송 프리셋에서는 금지합니다.
- **마스킹·입력 정책은 공유**: [legal-intake-fastapi-lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab)의 보안 action이 기준(canonical)입니다. 이 저장소는 규약과 시험용 가짜 구현만 둡니다.
- 지시 블록과 자료 블록 분리, 구간별 간접 주입 검사, 자료에 없는 숫자·날짜·ID를 만들거나 주지 않은 출처 ID를 인용하면 출력 거절.
- LangSmith 추적은 **서비스 코드에서 꺼 두고**, 합성·마스킹 자료 평가에서만 허용 목록 필드로 씁니다.
- 이 공개 저장소에는 **합성 자료만** 둡니다.

## 오픈소스 모델 (Llama 등)

생성·임베딩·리랭커는 인터페이스라서 엔진을 건드리지 않고 로컬 모델을 바꿔 끼울 수 있습니다. 기대하는 품질 향상은 더 큰 모델이 아니라 **더 좋은 입력**(예산에 맞춤, 엣지 우선, 추출 전용, 출처 표기)에서 나오며, 이는 **가설**입니다. 다섯 기준선(앞부분 자르기, 글자 수 청킹 RAG, 모델 직접, 선택적 Claude 직접, 이 파이프라인)과 골든 엣지 회수율로 측정합니다. Qwen 계열은 소유자 결정 전까지 기본 범위에서 제외합니다.

## 측정한 것과 아닌 것

| 항목 | 상태 | 근거 |
| --- | --- | --- |
| E5 + memvid 검색 | **실측** | 합성 10문서/30청크: 비교 세트 1위 적중 키워드 12/14 대 벡터 14/14, 확인 세트 5/6 대 6/6, 질의 임베딩 CPU 약 0.18~0.20초, 검색 2ms 미만 |
| 브리프 시제품 (Draft PR) | **시제품** | 가짜 임베더, 합성 41.6쪽: 회수율 앞부분 0.0, BM25 0.467, 벡터 0.445, 혼합 0.943 |
| 온톨로지 파서, 노브 2개, 엣지 점수, 보호 경로, Token Diet | 설계 | 검수 완료, 구현 전 |
| 실제 Llama·Qwen 요약 품질 | 미실행 | M5 예정 |

합성 자료이고 표본이 작아서 증거가 아니라 경향입니다.

## 재사용 방향

![활용 지도](docs/diagrams/08-use-cases.png)

리서치 툴(Draft to Done), Legal Intake의 공개 판례·법령 검색, 임상가용 상담 기록 검색, 논문·명세 검색. 뒤의 둘은 가장 민감해서 법률·임상 검토, 로컬 전용, 진단·법률 판단 생성 금지, 합성 자료로만 개발이 필요합니다. 자세한 내용은 공부 가이드를 보세요.

## 관련 저장소

| 저장소 | 역할 |
| --- | --- |
| [legal-intake-fastapi-lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab) | 원래 intake 설계, 보안 9개, 마케팅 강화(API 11개 이하), 마스킹의 기준 |
| [spring-fastapi-async-refactor](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor) | Spring Boot 제어 + FastAPI + memvid 하이브리드 (이 저장소에서 이전 예정) |
| [ai-multi-agent-orchestration](https://github.com/ai-agent-orchestrator/ai-multi-agent-orchestration) | 허브: 멀티 에이전트 2개와 리서치 하네스 |

## 로드맵

M0–M1 패키지 뼈대·검색, 여기서 B02b 재현 · M2 골든셋 임베딩 모델 비교 · M3–M4 공유 보안, 그래프·추적, 외부 전송 0 시험 · **M5 Equalizer 핵심(온톨로지 파서, 노브 2개, 엣지 점수, 보호 경로, Token Diet)을 실제 로컬 모델로 평가** · M6 리서치 툴 그림자 비교 · M7 공개·합성 자료로 법률 검색 시범.

## 문서

[DESIGN_REVIEW.ko.md](docs/DESIGN_REVIEW.ko.md) · [MODULE_DESIGN.ko.md](docs/MODULE_DESIGN.ko.md) · [공부 가이드 PDF](docs/EQUALIZER_STUDY_DARK.pdf) · [다이어그램 원본](docs/diagrams) · [이전 하이브리드 README](docs/legacy)
