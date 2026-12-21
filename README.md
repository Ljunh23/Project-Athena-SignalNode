# Project Athena

Team Athena의 시각장애인 횡단보도 보행 보조 기구 프로젝트.

| 폴더 | 내용 |
|---|---|
| [`signal-node/`](signal-node) | 신호등 인식 노드: Raspberry Pi 5(캡처, 7-segment 판독, NATS 발행) + TOPST AI-G(NPU 신호 검출) |
| [`topst-rebuild/`](topst-rebuild) | 경로 안내(Pathfinder): Pi160(경로 판단) + TOPST AI-G(사람 감지) + TOPST D3-G(바닥 장애물 감지) + Mac mini(기록, 뷰어) |

빌드와 실행 방법은 각 폴더의 README를 참고한다.
