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
