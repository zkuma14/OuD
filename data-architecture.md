##  데이터 모델링 및 설계 의도 (Data Architecture)

단순 CRUD 저장이 아니라 **실시간 동시 편집(CRDT) 충돌 방지 · AI 컨텍스트 유지 · 쓰기 부하 분산**을 목적으로 스키마를 설계했습니다.

| 테이블(엔티티) | 핵심 컬럼 및 구조 | 설계 목적 (Why?) |
| :--- | :--- | :--- |
| **`Project`** | `crdtSnapshot (bytea)`<br>`descriptionPrompt (TEXT)`<br>`diagramState` | • **초기 로딩 최적화:** 최신 Yjs CRDT 상태를 바이너리(`bytea`) 스냅샷으로 저장해 재접속 시 전체 로그를 재계산하지 않고 즉시 캔버스 복원<br>• **AI 컨텍스트 고정:** 프로젝트 기획 의도(`descriptionPrompt`)를 함께 관리해 LLM 요청마다 일관된 도메인 맥락 주입 |
| **`Block` / `Edge`** | `frontendId`, `parentFrontendId`<br>`sourceFrontendId`, `targetFrontendId`<br>`isDeleted`, `lastUpdatedBy` | • **클라이언트-서버 ID 일관성:** React Flow · Yjs에서 생성한 `frontendId` 기준으로 계층(`parentFrontendId`) 및 엣지 관계를 매핑해 동기화 오차 제거<br>• **동시 편집 안정성:** `isDeleted` Soft Delete와 `lastUpdatedBy` 추적으로 동시 삭제 충돌 완화, `ON DELETE CASCADE`로 고아 데이터 방지 |
| **`ProjectCrdtLog`** | `project_id`, `user_id`, `updateData (bytea)` | • **변경 이력 및 쓰기 분리:** 마우스 드래그 등 고빈도 CRDT 바이너리 증분 로그를 3초 배치(`CrdtService`)로 적재해 스냅샷 복구 및 이력 추적 지원 |
| **`ProjectChatMessage`** | `mode (ASK / AGENT)`<br>`sender`, `createdAt` | • **AI 멀티턴 맥락 유지:** 질의응답(`ASK`)과 다이어그램 수정(`AGENT`) 이력을 분리 저장하고, 최근 20개 대화 턴을 조회해 LLM 프롬프트 컨텍스트로 활용 |
| **`ProjectVersion`** | 버전별 다이어그램 스냅샷 | • **안전한 롤백 보장:** AI 자동 수정이나 팀원 편집으로 구조가 크게 변경되더라도 이전 시점의 아키텍처 상태로 복원 가능 |

---