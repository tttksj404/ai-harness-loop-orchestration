# 프런티어 AI 최고 성능 활용법: GitHub·논문 카탈로그 (2026-12-10)

별 수·마지막 push·라이선스는 2026-12-10 GitHub REST API로 측정했고, 논문은 arXiv ID와 제목을 확인한 것만 실었습니다. 아래 "바로 적용하는 순서"는 카탈로그 8장의 근거를 업무 하네스에 옮기는 순서입니다.

## 바로 적용하는 순서

| 순서 | 할 일 | 근거(8장) | 이 저장소에서 붙는 곳 |
|---|---|---|---|
| 1 | 업무마다 정답 30~100건과 채점 함수를 먼저 만든다. 채점기가 없으면 아래 단계의 효과를 잴 수 없다 | 평가 주도 최적화(DSPy·GEPA) | [harness-design](harness-design.md)의 출력 계약, 승격 기준 |
| 2 | 같은 과제를 독립적으로 N번 풀고 채점기(테스트·검산 코드·원문 대조)로 고른다 | 검증기 기반 best-of-N, Large Language Monkeys | [orchestration-and-loop](orchestration-and-loop.md)의 검증 노드 |
| 3 | 엑셀 숫자는 모델이 직접 쓰지 않고 모델이 만든 코드가 계산하게 한 뒤 정답 엑셀과 대조한다. 법무 답변은 원문 인용이 글자 그대로 있는지 대조한다 | ACI 설계, 검증기 | [ax-ontology-starter secure-office-ax](https://github.com/tttksj404/ax-ontology-starter/tree/main/examples/secure-office-ax) |
| 4 | 실패하면 원인 3줄을 기록해 다음 시도와 규칙 파일에 넣는다. 재시도 횟수 상한을 둔다 | Reflexion, ACE 플레이북 증분 갱신 | 실패 기록 → 테스트·SOP 반영 루프 |
| 5 | 넓고 독립적인 조사만 서브에이전트로 나누고, 요약과 파일 경로만 돌려받는다 | Anthropic 멀티에이전트 리서치 시스템 | [graph-engineering](graph-engineering.md)의 fan-out/join |
| 6 | 도구 응답을 잘라 토큰을 줄이고, 구조화 출력(스키마)으로 후처리 오류를 막는다 | SWE-agent ACI, 도구 작성 가이드 | 하네스 도구 계약 |
| 7 | 자동 채점이 되는 최적화 문제에서만 진화 탐색(OpenEvolve·ShinkaEvolve)을 쓴다 | AlphaEvolve, ShinkaEvolve, DGM | 측정형 과제 전용 |

## 보안 이슈가 있는 데이터에서도 프런티어 모델 쓰기

민감 데이터 때문에 프런티어 모델을 포기하지 않습니다. 등급이 높을수록 모델이 보는 데이터 형태를 바꿉니다. 공개·내부 데이터는 개인정보를 토큰으로 바꿔 보내고(`MASK`), 민감 데이터는 무보존 경로면 금액·날짜를 크기·상대 시점 힌트 토큰으로 바꿉니다(`GENERALIZE`). 무보존이 아니거나 기밀이면 주소·사건번호·고유명사까지 추상화하고(`ABSTRACT`), 엑셀은 열 스키마와 가짜 행만 보내 코드를 받은 뒤 사내에서 실행합니다(`SCHEMA_ONLY`). 위 1~7단계의 병렬 생성·검증 루프도 이 게이트웨이를 거쳐 그대로 씁니다. 구현과 경로별(Bedrock 서울 in-region, Azure Korea Central, global 프로파일) 설정은 [보안 이슈가 있어도 프런티어 모델을 쓰는 방법](https://github.com/tttksj404/ax-ontology-starter/blob/main/docs/FRONTIER_MODEL_SECURE_USE.md)에 있습니다.

실제 프런티어 모델로 돌린 기록은 [시연 문서](https://github.com/tttksj404/ax-ontology-starter/blob/main/docs/FRONTIER_DEMO.md)에 있습니다. 기밀 계약서와 기밀 고객원장을 claude-opus-5-5로 처리했고, 전송본에서 원문 값은 0건이었습니다.

폐쇄망이면 외부 호출 대신 승인된 망연계로 변환된 요청 파일만 왕복합니다. 방법과 실측은 [폐쇄망 문서](https://github.com/tttksj404/ax-ontology-starter/blob/main/docs/AIRGAP_FRONTIER.md)에 있습니다.

## 원자료

**측정 방법**: 별(stars)·마지막 push·라이선스는 2026-12-10에 GitHub REST API(`/repos/OWNER/NAME`)로 직접 측정했다. 논문은 WebSearch로 arXiv ID와 제목을 확인한 것만 실었다. 미확인 항목은 "미측정"으로 표기한다. 라이선스 `NA`/`NOASSERTION`은 SPDX 식별이 안 된 경우이며 사용 전 LICENSE 파일을 직접 확인한다. 각 표는 별 내림차순이다.

표기: (A) 아카이브됨, (H) 2026년 push 없음 또는 역사적 가치로 포함.

## 1. 에이전트 하네스 · 코딩 에이전트

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [anomalyco/opencode](https://github.com/anomalyco/opencode) (구 sst/opencode) | 232,108 | 2026-12-10 | MIT | 모델 비종속 오픈소스 터미널 코딩 에이전트 | 기존 URL이 리다이렉트되므로 신규 URL로 설치, 모델은 공급자별로 교체 |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 158,711 | 2026-12-10 | NA | Claude 터미널 에이전트, 서브에이전트·훅·스킬·MCP | `CLAUDE.md`에 빌드·테스트 명령 기재, 훅으로 검증 자동화 |
| [openai/codex](https://github.com/openai/codex) | 137,801 | 2026-12-10 | Apache-2.0 | OpenAI 로컬 코딩 에이전트 CLI | `codex exec --full-auto "<작업>"`, 규칙은 `AGENTS.md` |
| [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | 109,845 | 2026-12-10 | Apache-2.0 | Gemini 터미널 에이전트, 긴 컨텍스트 | `gemini -p "<프롬프트>"` 비대화 모드로 스크립트 연동 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) (구 All-Hands-AI) | 95,256 | 2026-12-10 | MIT | 샌드박스 기반 범용 SW 에이전트 플랫폼 | Docker로 실행해 이슈→PR 자동화, SDK는 `OpenHands/software-agent-sdk` |
| [cline/cline](https://github.com/cline/cline) | 72,158 | 2026-12-10 | Apache-2.0 | VS Code 안의 계획/실행 모드 에이전트 | Plan 모드로 설계 확정 후 Act 모드 실행 |
| [aaif-goose/goose](https://github.com/aaif-goose/goose) (구 block/goose) | 57,492 | 2026-12-09 | Apache-2.0 | MCP 중심 로컬 에이전트 | MCP 확장 붙여 반복 업무 자동화 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) (H: 마지막 push 2026-05-22) | 50,410 | 2026-05-22 | Apache-2.0 | git 중심 페어 프로그래밍, repo-map | `aider --model <모델>` 후 `/test`로 테스트 루프 |
| [continuedev/continue](https://github.com/continuedev/continue) | 36,645 | 2026-12-09 | Apache-2.0 | IDE 어시스턴트·PR 체크 CI | 저장소에 규칙 파일을 두고 PR 리뷰 자동화 |
| [Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode) | 28,260 | 2026-12-09 | MIT | Cline/Roo 계열 통합 에이전트 | 모드 전환 기반 멀티 모델 사용 |
| [RooCodeInc/Roo-Code](https://github.com/RooCodeInc/Roo-Code) (A) | 24,227 | 2026-05-15 | Apache-2.0 | 커스텀 모드 에이전트 (아카이브) | 역사 참고용, 신규 도입은 Kilo 권장 |
| [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) | 20,955 | 2026-12-08 | MIT | ACI 설계로 SWE-bench 성능을 끌어올린 연구 하네스 | 도구 인터페이스(편집·검색 명령) 설계 참고 |
| [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | 10,463 | 2026-12-08 | MIT | bash 한 도구만 쓰는 100줄급 최소 에이전트 | 모델별 베이스라인 측정용으로 실행 |
| [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | 10,261 | 2026-12-08 | MIT | GitHub Actions용 Claude | 워크플로에 추가해 `@claude` 멘션으로 PR 수정 |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | 8,762 | 2026-12-10 | MIT | Claude Code 하네스를 라이브러리로 사용 | `pip install claude-agent-sdk`로 자체 에이전트 구성 |

## 2. 컨텍스트·프롬프트 엔지니어링 가이드 · 스킬 모음

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 335,583 | 2026-12-09 | MIT | 계획→TDD→리뷰 스킬 워크플로 | 플러그인으로 설치해 스킬 단위 절차 강제 |
| [anthropics/skills](https://github.com/anthropics/skills) | 206,450 | 2026-12-04 | NA | Anthropic 공식 Agent Skills 예제 | `SKILL.md` 형식(이름·설명·절차)을 복사해 자기 스킬 작성 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 147,488 | 2026-12-08 | Apache-2.0 | RAG·에이전트 실전 앱 예제 | 유사 예제를 골라 구조만 이식 |
| [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) (H: 2026-10-12) | 145,119 | 2026-10-12 | GPL-3.0 | 상용 에이전트 시스템 프롬프트 수집본 | 프롬프트 구조 비교 참고만. GPL이므로 복사 금지, 출처 진위 미검증 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) (H: 2026-03-11) | 80,667 | 2026-03-11 | MIT | 기법별 프롬프트 이론·예제 | few-shot, CoT 등 기법 챕터 참고 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,746 | 2026-12-10 | NOASSERTION | Claude Code 스킬·훅·명령 큐레이션 | 목록에서 훅·슬래시 명령을 골라 `.claude/`에 배치 |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) (구 anthropic-cookbook) | 55,955 | 2026-12-09 | MIT | 도구 사용·캐싱·컨텍스트 관리 노트북 | 컨텍스트 관리·도구 사용 노트북을 실행해 패턴 이식 |
| [openai/skills](https://github.com/openai/skills) | 29,416 | 2026-10-28 | NA | Codex용 스킬 카탈로그 | Codex 스킬 폴더에 필요한 스킬만 복사 |
| [anthropics/courses](https://github.com/anthropics/courses) (A) | 23,680 | 2026-08-28 | NOASSERTION | Anthropic 프롬프트 엔지니어링 강의 (아카이브) | 교육 자료로만 사용 |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18,510 | 2026-11-27 | MIT | 컨텍스트 엔지니어링 스킬 모음 (서드파티) | 압축·격리 스킬을 읽고 자기 하네스에 적용 |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) (H: 2026-04-28) | 16,055 | 2026-04-28 | NA | Claude 스킬 큐레이션 | 스킬 후보 탐색용 |
| [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) (H: 2026-03-16) | 13,928 | 2026-03-16 | MIT | PRP 방식 컨텍스트 템플릿 | PRP 템플릿으로 기능 명세를 먼저 작성 |
| [NirDiamant/Prompt_Engineering](https://github.com/NirDiamant/Prompt_Engineering) | 7,949 | 2026-10-31 | NOASSERTION | 기법별 튜토리얼 노트북 | 노트북으로 기법 A/B |

가이드 글: Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (컨텍스트는 한정 자원, 압축·서브에이전트 설명. 세부 수치는 원문 확인 필요).

## 3. 멀티에이전트 오케스트레이션

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,597 | 2026-12-09 | MIT | 모델·도구 통합 표준 레이어 | 공급자 교체가 잦은 프로젝트의 어댑터로 사용 |
| [microsoft/autogen](https://github.com/microsoft/autogen) (A) | 61,986 | 2026-11-12 | CC-BY-4.0 | 멀티에이전트 대화 프레임워크 (아카이브) | 후속 `microsoft/agent-framework`(265 stars)나 `ag2ai/ag2`로 이전 |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 61,670 | 2026-12-10 | MIT | 역할 기반 에이전트 팀·플로우 | 역할·목표·작업 YAML로 빠르게 프로토타입 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | 53,198 | 2026-12-08 | MIT | 데이터·RAG 중심 에이전트 워크플로 | 문서 에이전트 구축 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,062 | 2026-12-10 | MIT | 상태 그래프, 체크포인트, 사람 개입 | 장시간 작업은 체크포인트+interrupt로 구성 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 31,125 | 2026-12-10 | MIT | 핸드오프·가드레일·트레이싱 최소 SDK | `Agent`+`handoffs`+`guardrails`로 구성 |
| [huggingface/smolagents](https://github.com/huggingface/smolagents) | 30,745 | 2026-12-09 | Apache-2.0 | 코드 실행형 에이전트 (도구 호출 대신 코드 작성) | `CodeAgent`로 다단계 도구 조합 |
| [mastra-ai/mastra](https://github.com/mastra-ai/mastra) | 30,117 | 2026-12-10 | NOASSERTION | TypeScript 에이전트·워크플로·평가 | TS 스택에서 워크플로+메모리 일괄 사용 |
| [google/adk-python](https://github.com/google/adk-python) | 22,608 | 2026-12-10 | Apache-2.0 | 멀티에이전트·평가 내장 Google ADK | `adk eval`로 에이전트 회귀 테스트 |
| [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | 21,623 | 2026-12-10 | MIT | 타입 검증된 구조화 출력 에이전트 | Pydantic 모델을 `output_type`으로 지정 |
| [ag2ai/ag2](https://github.com/ag2ai/ag2) | 5,117 | 2026-12-08 | Apache-2.0 | AutoGen 커뮤니티 포크 | 기존 AutoGen 코드 이전처 |

패턴 근거: Anthropic [multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (오케스트레이터-워커. Opus 리드+Sonnet 서브에이전트가 단일 Opus보다 내부 평가에서 90.2% 높았고, 토큰 사용량이 약 15배라고 보고).

## 4. 프로그램적 최적화 · 평가 · 관측

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 38,434 | 2026-12-10 | NOASSERTION | 트레이싱·프롬프트 버전·평가 | SDK 한 줄로 트레이스 수집, 데이터셋으로 회귀 |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | 39,461 | 2026-12-09 | MIT | 프롬프트를 코드로, 메트릭 기반 자동 최적화 | `dspy.GEPA`/MIPROv2로 메트릭 정의 후 컴파일 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 28,206 | 2026-12-10 | MIT | 프롬프트·모델 비교, 레드팀 | `npx promptfoo eval`을 CI에 편입 |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | 20,163 | 2026-12-04 | Apache-2.0 | pytest식 LLM 평가 메트릭 | `deepeval test run`으로 유닛테스트화 |
| [openai/evals](https://github.com/openai/evals) (H: 2026-04-14) | 19,863 | 2026-04-14 | NOASSERTION | 평가 레지스트리 | 평가 설계 참고 |
| [vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas) (구 explodinggradients/ragas) | 16,582 | 2026-11-14 | Apache-2.0 | RAG 평가 메트릭 | faithfulness·context recall로 검색 품질 측정 |
| [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | 14,636 | 2026-12-09 | MIT | 표준 벤치마크 러너 | 오픈 모델 벤치마크 재현 |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | 12,609 | 2026-12-10 | NOASSERTION | OpenTelemetry 기반 트레이스·평가 | 로컬 실행으로 에이전트 트레이스 분석 |
| [gepa-ai/gepa](https://github.com/gepa-ai/gepa) | 7,768 | 2026-12-09 | MIT | 반사적 프롬프트 진화 최적화기 | `pip install gepa`, 메트릭+피드백 텍스트 제공 |
| [zou-group/textgrad](https://github.com/zou-group/textgrad) (H: 2025-07-25) | 3,812 | 2025-07-25 | MIT | 텍스트 피드백 기반 "그래디언트" 최적화 | 역사 참고 |
| [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | 3,488 | 2026-12-10 | MIT | 에이전트 평가 프레임워크 (샌드박스·도구) | `inspect eval`로 에이전트 태스크 평가 |

## 5. RAG · 문서 파싱 · 메모리

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 95,382 | 2026-12-10 | Apache-2.0 | 문서 이해 중심 RAG 엔진 | docker compose로 올려 문서 업로드 후 인용형 QA |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 84,983 | 2026-12-10 | NOASSERTION | PDF→Markdown/JSON 고정밀 변환 | `mineru -p in.pdf -o out/` |
| [docling-project/docling](https://github.com/docling-project/docling) | 71,757 | 2026-12-09 | MIT | 레이아웃·표 인식 문서 변환 | `docling <파일>`로 Markdown 추출 후 청킹 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 70,282 | 2026-12-09 | Apache-2.0 | 에이전트 장기 메모리 계층 | `Memory().add()/search()`로 사용자별 기억 |
| [datalab-to/marker](https://github.com/datalab-to/marker) | 41,226 | 2026-12-08 | Apache-2.0 | 빠른 PDF→Markdown | `marker_single file.pdf` |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | 41,094 | 2026-12-10 | MIT | 그래프 기반 이중 레벨 검색, 증분 갱신 | 서버 모드로 띄워 문서 삽입 후 hybrid 쿼리 |
| [microsoft/graphrag](https://github.com/microsoft/graphrag) | 36,990 | 2026-12-10 | MIT | 커뮤니티 요약 기반 전역 질의 | `graphrag index`, 전역 질문은 global search |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 33,911 | 2026-12-10 | Apache-2.0 | 지식그래프형 에이전트 메모리 | `cognee.add()` → `cognify()` |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 33,436 | 2026-12-09 | Apache-2.0 | 시간축 지식그래프 메모리 | 변하는 사실 추적이 필요한 에이전트에 사용 |
| [letta-ai/letta](https://github.com/letta-ai/letta) | 25,695 | 2026-10-18 | Apache-2.0 | 상태 유지형 에이전트(MemGPT 계열) | 코어·아카이브 메모리 블록 설계 참고 |
| [neuml/txtai](https://github.com/neuml/txtai) | 13,823 | 2026-12-10 | Apache-2.0 | 임베딩 DB+RAG 올인원 | 경량 로컬 RAG |
| [BAI-LAB/MemoryOS](https://github.com/BAI-LAB/MemoryOS) | 1,638 | 2026-07-07 | Apache-2.0 | 계층형 메모리 OS 연구 구현 | 메모리 계층 설계 참고 |

논문: Mem0 [arXiv 2504.19413](https://arxiv.org/abs/2504.19413) (LOCOMO에서 LLM-as-Judge 26% 상대 개선, 토큰 90%+ 절감, 저자 보고치). LightRAG [arXiv 2410.05779](https://arxiv.org/abs/2410.05779) (EMNLP 2025 Findings).

## 6. 테스트타임 컴퓨트 · 추론 · 자기개선

### 저장소

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) | 15,105 | 2026-12-09 | NOASSERTION | 아이디어→실험→논문 자동화 | 템플릿 실험 한 개를 샌드박스에서 실행 |
| [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) | 7,991 | 2026-12-10 | Apache-2.0 | AlphaEvolve 오픈 구현 | 평가 함수를 작성하고 `openevolve-run.py`로 진화 |
| [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | 7,615 | 2026-12-09 | NOASSERTION | 에이전트 트리탐색 기반 v2 | 샌드박스 필수 |
| [princeton-nlp/tree-of-thought-llm](https://github.com/princeton-nlp/tree-of-thought-llm) (H: 2025-01-16) | 6,098 | 2025-01-16 | MIT | ToT 원 구현 | 탐색 구조 참고 |
| [noahshinn/reflexion](https://github.com/noahshinn/reflexion) (H: 2025-01-14) | 3,466 | 2025-01-14 | MIT | Reflexion 원 구현 | 실패 후 반성문→재시도 패턴 참고 |
| [jennyzzt/dgm](https://github.com/jennyzzt/dgm) (H: 2025-08-13) | 2,599 | 2025-08-13 | Apache-2.0 | Darwin Gödel Machine | 자기수정 코딩 에이전트 연구 재현 |
| [SakanaAI/ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) | 1,598 | 2026-12-09 | Apache-2.0 | 샘플 효율적 프로그램 진화 | 평가 가능한 최적화 문제에 적용 |
| [huggingface/search-and-learn](https://github.com/huggingface/search-and-learn) | 1,134 | 2026-09-23 | Apache-2.0 | best-of-N·빔서치·PRM 테스트타임 스케일링 레시피 | 레시피 스크립트로 오픈 모델에 재현 |

### 논문 (arXiv ID·제목 확인 완료)

| arXiv | 제목 | 핵심 |
|---|---|---|
| [2510.04618](https://arxiv.org/abs/2510.04618) | Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models (ICLR 2026) | 컨텍스트를 진화하는 플레이북으로 관리, 에이전트 +10.6%, 금융 +8.6% (저자 보고) |
| [2507.19457](https://arxiv.org/abs/2507.19457) | GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning (ICLR 2026 oral) | GRPO 대비 평균 +6%, 롤아웃 최대 35배 적음 |
| [2505.22954](https://arxiv.org/abs/2505.22954) | Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents | 자기 코드 수정+아카이브 탐색, 벤치마크로 검증 |
| [2506.13131](https://arxiv.org/abs/2506.13131) | AlphaEvolve: A coding agent for scientific and algorithmic discovery | 평가기 피드백으로 코드 진화 |
| [2509.19349](https://arxiv.org/abs/2509.19349) | ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution | 원 circle packing에서 150세대로 AlphaEvolve 해 상회 |
| [2504.08066](https://arxiv.org/abs/2504.08066) | The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search | 완전 자동 논문 3편 워크숍 제출 |
| [2501.19393](https://arxiv.org/abs/2501.19393) | s1: Simple test-time scaling | budget forcing("Wait" 삽입), AIME24 50%→57% |
| [2408.03314](https://arxiv.org/abs/2408.03314) | Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters | 난이도별 컴퓨트 배분, best-of-N 대비 4배 이상 효율 |
| [2407.21787](https://arxiv.org/abs/2407.21787) | Large Language Monkeys: Scaling Inference Compute with Repeated Sampling | 반복 샘플링, SWE-bench Lite 15.9%→56% (250샘플) |
| [2203.11171](https://arxiv.org/abs/2203.11171) | Self-Consistency Improves Chain of Thought Reasoning in Language Models | 다수결 샘플링, GSM8K +17.9% |
| [2303.11366](https://arxiv.org/abs/2303.11366) | Reflexion: Language Agents with Verbal Reinforcement Learning | 언어적 반성 기억, HumanEval 91% |
| [2305.10601](https://arxiv.org/abs/2305.10601) | Tree of Thoughts: Deliberate Problem Solving with Large Language Models | 사고 트리 탐색·역추적 |

(2022~2024 논문은 기반 근거로 포함했다. 2025~2026 논문은 ACE, GEPA, DGM, AlphaEvolve, ShinkaEvolve, AI Scientist-v2, s1, Mem0, Anthropic 글이다.)

## 7. MCP 서버 · 도구

| 저장소 | 별 | 마지막 push | 라이선스 | 제공 가치 | 지금 적용 |
|---|---|---|---|---|---|
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | 99,001 | 2026-12-09 | MIT | MCP 서버 최대 큐레이션 | 목록에서 필요한 서버만 최소 설치 |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 92,701 | 2026-12-08 | NOASSERTION | 공식 참조 서버 | filesystem·git·fetch 서버로 시작 |
| [upstash/context7](https://github.com/upstash/context7) | 66,190 | 2026-12-09 | MIT | 최신 라이브러리 문서 주입 | 프롬프트에 "use context7" 추가로 환각 감소 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,074 | 2026-12-09 | Apache-2.0 | 에이전트의 브라우저 디버깅·성능 측정 | UI 수정 후 콘솔·네트워크 검증 |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | 40,848 | 2026-12-09 | Apache-2.0 | 접근성 트리 기반 브라우저 제어 | 스냅샷 기반 E2E 확인 |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | 35,104 | 2026-12-09 | MIT | 이슈·PR·코드 검색 연동 | 읽기 전용 툴셋으로 시작 |
| [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) | 28,926 | 2026-12-10 | Apache-2.0 | 파이썬 MCP 서버/클라이언트 표준 | `@mcp.tool` 데코레이터로 함수 노출 |
| [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) | 25,112 | 2026-12-01 | MIT | 공식 Python SDK | 저수준 제어 필요 시 |
| [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) | 13,895 | 2026-12-08 | NOASSERTION | 공식 TS SDK | TS 서버 구현 |
| [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) | 11,459 | 2026-12-10 | NOASSERTION | MCP 서버 디버거 | `npx @modelcontextprotocol/inspector`로 도구 호출 테스트 |
| [mcp-use/mcp-use](https://github.com/mcp-use/mcp-use) | 11,065 | 2026-12-09 | MIT | 어떤 LLM이든 MCP 연결 | 모델 비종속 MCP 클라이언트 |
| [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) | 3,291 | 2026-12-09 | MIT | TypeScript FastMCP | TS 서버 빠른 구현 |

보안 주의: 서드파티 MCP 서버는 코드 실행 권한을 가지므로 출처·권한을 확인하고 필요한 도구만 허용한다.

## 8. 입증된 성능 기법 (근거 강도 순)

1. **검증기 기반 best-of-N**: N개 후보 생성 후 검증기(테스트·점수 모델)로 선택. 근거 [Training Verifiers (2110.14168)](https://arxiv.org/abs/2110.14168), [Let's Verify Step by Step (2305.20050)](https://arxiv.org/abs/2305.20050), [Large Language Monkeys (2407.21787)](https://arxiv.org/abs/2407.21787). 방법: 코드는 단위 테스트를 검증기로 삼아 N=5~20 샘플링. 검증기가 없으면 다수결·보상모델 선택은 수백 샘플 이후 정체한다는 점에 유의.
2. **Self-consistency(다수결)**: 추론 문제를 여러 번 샘플링해 최빈 답 채택. 근거 [2203.11171](https://arxiv.org/abs/2203.11171). 방법: temperature>0으로 5~10회, 답만 추출해 투표.
3. **난이도별 테스트타임 컴퓨트 배분**: 쉬운 문제는 best-of-N, 어려운 문제는 탐색/긴 사고. 근거 [2408.03314](https://arxiv.org/abs/2408.03314). 방법: 1차 시도 실패나 불확실도에 따라 사고 예산(thinking budget)을 올린다.
4. **예산 확장(budget forcing)**: 종료 직전 "Wait"를 붙여 추론 연장. 근거 [s1 2501.19393](https://arxiv.org/abs/2501.19393). 방법: 추론 모델의 thinking 예산을 올리고 검증 단계를 강제.
5. **계획→실행→검증 루프와 실패 반성**: 실패 원인을 텍스트로 기록해 다음 시도에 주입. 근거 [Reflexion 2303.11366](https://arxiv.org/abs/2303.11366). 방법: 테스트 실패 로그→반성 3줄→재시도, 시도 횟수 상한 설정.
6. **컨텍스트 진화(플레이북)와 압축**: 요약 반복으로 세부가 깎이는 context collapse 방지, 항목 단위로 증분 갱신. 근거 [ACE 2510.04618](https://arxiv.org/abs/2510.04618), [Anthropic 컨텍스트 엔지니어링](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). 방법: 교훈을 `playbook.md`에 불릿 단위로 추가·삭제, 윈도우 한계 근처에서 압축하되 재현율 먼저 맞춘다.
7. **서브에이전트 격리·병렬화**: 리드가 목표·출력형식·도구·경계를 명시해 위임, 요약만 반환. 근거 [Anthropic multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (내부 평가 +90.2%, 토큰 약 15배). 방법: 독립적이고 넓은 조사에만 사용, 단순 작업엔 쓰지 않는다.
8. **평가 주도 프롬프트 최적화**: 메트릭과 데이터셋을 먼저 만들고 최적화기가 프롬프트를 탐색. 근거 [GEPA 2507.19457](https://arxiv.org/abs/2507.19457) (MIPROv2 대비 +10% 이상 보고), [DSPy 2310.03714](https://arxiv.org/abs/2310.03714). 방법: 30~100개 라벨 예제+채점 함수를 만든 뒤 `dspy.GEPA`로 최적화, 보류 세트로 검증.
9. **에이전트-컴퓨터 인터페이스(도구 설계)**: 도구 형태가 성능을 좌우. 근거 [SWE-agent 2405.15793](https://arxiv.org/abs/2405.15793), Anthropic [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents). 방법: 도구 응답을 필터·잘라 토큰을 줄이고(기본 상한 설정), 오류 메시지에 올바른 사용 예를 포함. 구체 수치는 원문 확인 필요.
10. **평가 가능한 문제에서 진화 탐색**: 자동 평가기가 있으면 LLM 변이+선택으로 해를 개선. 근거 [AlphaEvolve 2506.13131](https://arxiv.org/abs/2506.13131), [ShinkaEvolve 2509.19349](https://arxiv.org/abs/2509.19349), [DGM 2505.22954](https://arxiv.org/abs/2505.22954). 방법: 점수 함수를 코드로 작성하고 OpenEvolve로 실행. 검증 불가한 과제엔 부적합.
11. **구조화 출력(스키마 강제)**: 타입 검증된 출력으로 후처리 오류 제거. 근거: 이 카탈로그에서 논문 근거는 미확인(프레임워크 문서 수준). 방법: Pydantic AI `output_type`, OpenAI/Claude 도구 스키마 사용. 효과 수치는 미측정.
12. **영속 메모리 계층**: 대화 전체 재주입 대신 사실 추출·검색. 근거 [Mem0 2504.19413](https://arxiv.org/abs/2504.19413) (저자 보고, 토큰 90%+ 절감). 방법: 사용자별 기억을 저장·검색하고 독립 재현 평가 후 도입.

## 9. 한계와 주의

- 별 수는 인기 지표일 뿐 품질 보증이 아니다. 일부 큐레이션·프롬프트 모음 저장소는 별 증가 경위와 내용 진위를 별도 검증하지 못했다(미측정).
- 논문 수치는 모두 저자 보고치이며 재현은 하지 않았다.
- Few-shot 다양성 예제 효과는 이번 조사에서 1차 논문 근거를 확인하지 못해 목록에서 제외했다.
- 검색 확인은 2026-12-10 기준이며, 저장소 이름 변경(sst→anomalyco, block→aaif-goose 등)이 잦으니 링크 이동에 유의한다.
