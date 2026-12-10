# OuD
비개발자·개발자가 회의 음성, 텍스트 요구사항, 기존 GitHub 레포지토리를 바탕으로 실시간 동시 편집(CRDT) 시스템 아키텍처 다이어그램을 함께 설계하고, 이를 소스 코드·DB DDL로 자동 변환·검증해 주는 AI 협업 워크스페이스 (Our Diagram)

해결하려는 문제:
초기 기획/설계 단계에서 비개발자(기획)와 개발자 간 아키텍처·데이터 모델 이해 차이로 발생하는 커뮤니케이션 비용 감소
단일 LLM 호출 시 발생하는 JSON 구조 깨짐, ID 유실, 참조 무결성 오류(환각)를 검증 파이프라인으로 제어
다수 사용자의 동시 캔버스 편집 충돌 및 DB 쓰기 부하 방지

② 기술 스택 (Tech Stack)
영역	기술 및 버전
Frontend	React 18.3.1, Vite 5.4.1, React Router 6.22.3, React Flow 11.11.4, Yjs 13.6.30 (y-webrtc, y-zustand), Zustand 5.0.13, Zundo 2.3.0
Backend	Java 21, Spring Boot 4.0.1, Spring Data JPA, Spring Security (jjwt 0.12.6), Spring WebSocket, Spring Validation, Spring Mail, JavaParser 3.26.3, SpringDoc OpenAPI 2.3.0
AI Server	Python 3.12.8, FastAPI 0.135.2, Uvicorn 0.42.0, LangGraph 0.2.74, Google GenAI 1.69.0 (gemini-2.5-flash), Pydantic 2.12.5, Naver Clova Speech API (STT)
Database	PostgreSQL (JPA PostgreSQLDialect, bytea CRDT 스냅샷 저장)
Infra / CI·CD	Docker (Multi-stage build), Nginx (stable-alpine), AWS EC2, GitHub Actions (main 푸시 시 SSH 자동 빌드·배포)
③ 디렉토리 구조 (Tree)
text
llm-collaboration-helper/
├── frontend/                   # React + React Flow + Yjs 기반 실시간 협업 캔버스 UI
│   ├── src/api/                # Axios/HTTP 클라이언트 설정
│   ├── src/components/canvas/  # 캔버스 헤더, 사이드바, 커스텀 노드/엣지, FlowArea
│   ├── src/hooks/              # 회의 음성 녹음 커스텀 훅 (useAudioRecorder.js)
│   ├── src/pages/              # 랜딩, 로그인/회원가입, 프로젝트 목록/생성, 캔버스 페이지
│   └── src/store/              # Zustand + Yjs 상태 동기화 스토어 (useCanvasStore.js)
├── backend/                    # Spring Boot 메인 API · 인증 · WebSocket CRDT 서버
│   └── src/main/java/com/capstone/collaborationhelper/
│       ├── client/             # FastAPI AI 서버 연동 HTTP 클라이언트 (LlmClient.java)
│       ├── code2diagram/       # 공개 GitHub 레포 clone 및 JavaParser AST → 다이어그램 변환
│       ├── config/             # RestTemplate 타임아웃, TransactionTemplate, 보안/웹소켓 설정
│       ├── controller/         # Auth, Project, Canvas, Chat, Meeting, Translation, CodeToDiagram 등 REST API
│       ├── dto/                # 요청/응답 DTO 및 Canvas ↔ Diagram 트리 변환 DTO
│       ├── entity/             # PostgreSQL JPA 엔티티 10종
│       ├── repository/         # Spring Data JPA 레포지토리
│       ├── security/           # JWT 토큰 발급/검증 및 인증 필터
│       ├── service/            # 도메인 비즈니스 로직 및 CRDT 배치 버퍼링 (CrdtService)
│       └── websocket/          # 실시간 동시 편집·세션 이벤트 브로드캐스트 (CrdtWebSocketHandler)
├── ai/                         # FastAPI + LangGraph 기반 AI 에이전트 서버
│   ├── agents/
│   │   ├── graphs/             # LangGraph StateGraph 정의 (diagram, modify, code, database)
│   │   ├── nodes/              # plan / act / generate_* / validate_* 노드
│   │   └── tool/               # 결정론적 다이어그램 부분 수정 툴 (apply_tool)
│   ├── core/                   # 환경변수/LLM 클라이언트(config.py), 예외처리, 로거
│   ├── routers/                # FastAPI 엔드포인트 (chat, meetings, project, database)
│   ├── schemas/                # Pydantic 입출력 스키마
│   ├── services/               # Gemini 호출, Clova STT 연동, 벤치마킹 분석 로직
│   └── utils/                  # 다이어그램 JSON 직렬화/헬퍼
└── .github/workflows/          # EC2 Docker Compose 자동 배포 파이프라인 (deploy.yml)
④ 시스템 아키텍처 & 데이터 흐름

전체 요청/응답 및 데이터 흐름

text
[React Client (React Flow + Yjs)]
  ├── (1) WebSocket (CRDT Binary/Text + JWT) ──▶ [Spring Boot: CrdtWebSocketHandler]
  │                                                  ├── 접속 세션 브로드캐스트 (실시간 동기화)
  │                                                  └── CrdtService 인메모리 큐 → 3초 배치 DB 저장
  └── (2) REST API (JWT) ──────────────────────▶ [Spring Boot Backend] ──▶ [PostgreSQL]
                                                     │ (HTTP Proxy: Connect 10s / Read 120s)
                                                     ▼
                                                [FastAPI AI Server]
                                                     ├── Clova Speech API (화자 분리 STT)
                                                     └── LangGraph (Plan → Act → Validate 루프)
                                                          └── Google Gemini 2.5 Flash
역할 분리: 인증·권한·트랜잭션·WebSocket 세션 관리는 Spring Boot가 담당하고, LLM 추론·음성 STT·에이전트 오케스트레이션은 FastAPI + LangGraph가 전담합니다.

주요 DB 엔티티 구조 (backend/.../entity/)

User / EmailVerification / Party: 회원 정보, 이메일 인증, 프로젝트별 멤버 및 역할(권한) 관리
Project: 프로젝트 메타데이터, descriptionPrompt(AI 컨텍스트), crdtSnapshot (bytea 바이너리 스냅샷)
Block / Edge / BlockComment: 캔버스 노드(frontendId, parentFrontendId, 좌표/크기, isDeleted Soft Delete), 연결 엣지(sourceFrontendId, targetFrontendId), 블록 단위 댓글
ProjectCrdtLog / ProjectVersion / ProjectChatMessage: 실시간 CRDT 변경 로그 배치 이력, 프로젝트 버전 스냅샷, 사용자-AI 간 대화 이력(ASK/AGENT 모드)
⑤ 핵심 구현 기능 및 기술적 포인트 (포트폴리오 어필용)

LangGraph Plan → Act → Validate 기반 다이어그램 수정 환각 제어

해당 파일 경로: ai/agents/graphs/modify.py, plan.py, act.py, validate_diagram.py
구현 방식: LLM이 전체 다이어그램 JSON을 재작성하지 않고, Plan 노드에서 Pydantic(ModifyPlan)으로 제한된 8종 툴(add_folder, add_class, add_method, remove, update, move, add_edge, remove_edge)의 실행 계획만 생성한 뒤 Act 노드에서 순수 Python 코드(apply_tool)로 결정론적 반영을 수행합니다.
최적화/예외 처리: Validate 노드에서 누락 ID 자동 보완, Dangling Edge 복구, 중복 ID 검사 및 DiagramRes 스키마 검증을 수행하며, 실패 시 에러 사유를 validation_error 상태에 담아 Plan으로 자동 재시도(MAX_DIAGRAM_RETRIES = 2)합니다.

WebSocket CRDT 실시간 동기화 및 인메모리 배치 DB 쓰기 최적화

해당 파일 경로: CrdtWebSocketHandler.java, CrdtService.java
구현 방식: ConcurrentHashMap + CopyOnWriteArrayList로 프로젝트별 WebSocket 세션을 관리하며, CRDT 바이너리 업데이트 및 Spring ApplicationEvent(역할 변경, 강제 퇴장, 멘션, 다이어그램 업데이트)를 실시간 브로드캐스트합니다.
최적화/예외 처리: 마우스 드래그 등 빈번한 편집 이벤트마다 DB에 즉시 INSERT하지 않고 ConcurrentLinkedQueue에 적재한 뒤, @Scheduled(fixedRate = 3000) 스케줄러가 3초마다 최대 500건씩 getReferenceById 프록시로 일괄 저장합니다(Null ID 필터링으로 스케줄러 중단 방지).

장시간 LLM 추론 대비 DB 트랜잭션 분리 및 타임아웃 전략

해당 파일 경로: ChatService.java, AppConfig.java
구현 방식: chat(), agent() 메서드에 @Transactional을 걸지 않고, LLM HTTP 호출을 트랜잭션 외부에서 수행한 뒤 DB 이력 저장 시점에만 TransactionTemplate으로 짧은 트랜잭션을 엽니다.
최적화/예외 처리: AI 응답 대기(최대 수십 초) 중 DB 커넥션 풀 고갈을 원천 차단하며, RestTemplate의 connect-timeout(10s)과 read-timeout(120s)을 분리해 연결 장애는 빠르게 실패 처리하고 추론 대기는 안정적으로 수용합니다.

다이어그램 → RDB DDL 자동 생성 및 구문 무결성 검증 루프

해당 파일 경로: ai/services/database.py, ai/agents/graphs/database.py, generate_db.py, validate_db.py
구현 방식: 다이어그램의 클래스·메서드·관계 엣지를 분석해 MySQL 8.0+ / PostgreSQL 15+ 규격(PK/FK, AUTO_INCREMENT vs SERIAL, ENGINE=InnoDB 등)에 맞는 DDL SQL과 요약을 생성합니다.
최적화/예외 처리: temperature=0.1 및 DatabaseDDLResponse Structured Output을 강제하고, validate_db에서 빈 SQL이나 CREATE 구문 누락을 검출하면 오류 메시지를 프롬프트에 주입해 재 생성(MAX_CODE_RETRIES = 1)합니다.

공개 GitHub 레포지토리 AST 역공학 (Code → Diagram)

해당 파일 경로: CodeToDiagramController.java, backend/.../code2diagram/
구현 방식: 공개 GitHub 레포지토리 URL을 받아 shallow clone 후 JavaParser(3.26.3)로 Java 소스를 파싱해 초기 다이어그램 JSON(DiagramRes)으로 변환합니다.
최적화/예외 처리: CLONE_TIMEOUT_SECONDS(60초), HTTP API CONNECT_TIMEOUT(10초) / REQUEST_TIMEOUT(30초), 레포 크기 및 디스크 용량 제한을 적용해 외부 입력으로 인한 서버 리소스 고갈을 방지합니다.
