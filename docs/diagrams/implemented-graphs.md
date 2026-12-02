# 구현된 LangChain·LangGraph 흐름도

표의 링크를 누르면 이 문서의 렌더링된 그래프로 이동합니다. 현재 Python 구현의 노드와 조건부 경로를 기준으로 작성했습니다.

## LangChain 연결

```mermaid
flowchart TD
    Q["질문"] --> R["LibraryRetriever<br/>Library.search"]
    Q --> T["RunnablePassthrough<br/>질문 보존"]
    R --> D["Document 목록<br/>본문·출처 ID·점수·순위"]
    D --> J["RunnableLambda<br/>본문 결합 + task"]
    T --> J
    J --> E["EqualizerRunnable<br/>프로필·예산 기반 추출"]
    E --> O["brief · status<br/>kept_ids · excluded"]
    L["Library"] -. "별도 Tool 연결" .-> TOOL["library_brief_tool<br/>research_brief"]
    TOOL --> B["Library.brief<br/>근거 검색 + 추출 브리프"]
    classDef input fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef work fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef result fill:#dcfce7,stroke:#16a34a,color:#14532d
    class Q,L input
    class R,T,D,J,E,TOOL work
    class O,B result
```

실선은 `make_research_chain`의 경로이며, 점선은 별도로 제공하는 Tool 연결입니다. 이 추출 경로는 LLM 생성을 호출하지 않습니다. [코드 보기](../../src/rag_research_agent/rag/lc_adapters.py)

## 추출 파이프라인

```mermaid
flowchart TD
    S(["START"]) --> P["prepare<br/>프로필·설정·부품 준비"]
    P --> G["guard_input<br/>입력 정책 검사"]
    G --> A{"허용?"}
    A -->|"아니오"| BLOCK["BLOCKED<br/>빈 브리프"]
    A -->|"예"| C["chunk_and_label<br/>문장 분할·분류·인과 링크"]
    C --> SC["score<br/>관련도 + 엣지 점수"]
    SC --> SE["select<br/>일반 후보 + 보호 구간"]
    SE --> HAS{"후보 있음?"}
    HAS -->|"아니오"| MORE["REQUEST_MORE"]
    HAS -->|"예"| DIET["diet<br/>비보호 구간 감량<br/>인과 관계 구간 함께 처리"]
    DIET --> FIT{"보호 구간 유지하며<br/>예산 충족?"}
    FIT -->|"예"| CO["compose_and_check<br/>원문 추출·조립 + 숫자·ID 검사"]
    FIT -->|"아니오"| OVER["BUDGET_PROTECTED_OVERFLOW<br/>보호 내용 유지·초과 상태 표시"]
    OVER --> CO
    CO --> O["Brief + 실행 상태<br/>포함·제외 구간·감량 기록"]
    BLOCK --> ENDNODE(["END"])
    MORE --> ENDNODE
    O --> ENDNODE
    classDef work fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef result fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P,G,C,SC,SE,DIET,CO work
    class A,HAS,FIT gate
    class BLOCK,MORE,OVER stop
    class O result
```

다이아몬드는 단계 함수 내부 판정도 포함합니다. 감량 반복은 `diet` 안에서 수행하며 현재 기본 예산 단위는 문자입니다. 초과 시 기존 계약대로 보호 내용을 조립·검사하고 초과 상태를 반환합니다. [그래프 코드](../../src/rag_research_agent/rag/equalizer_graph.py) · [단계 코드](../../src/rag_research_agent/rag/stages.py)

## RAG 가드레일

```mermaid
flowchart TD
    S(["START"]) --> C{"classify<br/>요청 분류"}
    C -->|"smalltalk"| F["finish<br/>최종 처리·안전 응답"]
    C -->|"research"| SCREEN{"screen<br/>도메인 입력 검사"}
    SCREEN -->|"차단"| F
    SCREEN -->|"통과"| R["rag<br/>근거 검색·판정·응답"]
    R --> H{"route_by_cost_and_health<br/>오류·누적 비용·반복 횟수"}
    H -->|"일시 장애·한도 이내"| R
    H -->|"노드 오류·비용 초과<br/>재시도 소진"| K["kill<br/>중단 코드"]
    H -->|"OK 응답"| V{"verify<br/>출처·내용 검증"}
    H -->|"그 밖의 정상 종료"| F
    V -->|"통과"| F
    V -->|"수정 가능·한도 이내"| R
    V -->|"실패·재시도 불가"| SAFE["검증 실패 문장 제외<br/>안전한 추가 자료 요청"]
    SAFE --> F
    F --> E(["END"])
    K --> E
    classDef work fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef result fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R work
    class C,SCREEN,H,V gate
    class K,SAFE stop
    class F result
```

도메인 필터를 연결한 구성입니다. `domain=None`이면 `screen`·`verify`를 건너뛰고 기존 RAG 경로를 사용합니다. State·조건부 엣지가 반복과 비용을 통제하며, 서비스 실행은 원격 tracing 차단 경계로 감쌉니다. [코드 보기](../../src/rag_research_agent/rag/guardrail_graph.py)

## 리서치 분업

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

현재 기본 노드는 규칙 기반이며 비용은 추정 토큰입니다. 한도 도달 시 검증 실패 코드가 남을 수 있으므로 END가 품질 통과를 뜻하지 않습니다. `stop_no_con`은 해당 정책을 선택한 경우입니다. [코드 보기](../../src/rag_research_agent/rag/research_graph.py) · [설계 설명](../RESEARCH_GRAPH_DESIGN.ko.md)
