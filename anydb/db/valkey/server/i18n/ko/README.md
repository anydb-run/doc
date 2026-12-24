# anydb_valkey_server

AnyDB Valkey(Redis)는 무상태 멀티코어 서버로, 요청 스케줄링, 분산 `WATCH`/`MULTI`/`EXEC` 트랜잭션, 희소 무한 논리 데이터베이스(`u64`), 멀티테넌트 ACL 및 Pub/Sub 클러스터 이벤트 버스를 담당합니다.

## 연결 수준 및 스크립트 수준 프로토콜 정책

- 클라이언트 포트는 기본적으로 RESP2로 대외 서비스를 제공하며, `HELLO 2` / `HELLO 3` 동적 전환을 지원하고 구독 모드 명령 화이트리스트, 블로킹 응답 및 푸시 프레임 형식을 동기화하여 적응합니다.
- 서버 측 Lua 및 Function 스케줄링 경로(`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`)는 기본적으로 매 호출 시 RESP2로 호스트 브릿지를 시작하며, 스크립트가 `redis.setresp(3)` / `server.setresp(3)`를 호출하면 호스트 프로토콜 버전을 전환하고, 최종적으로 연결 자체의 협상 버전에 따라 와이어 프로토콜 응답을 작성하여 RESP2 연결이 RESP3 함수를 실행하고 RESP3 연결이 RESP2 함수를 실행하는 경우를 완전히 지원합니다.
