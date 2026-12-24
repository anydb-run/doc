# anydb_valkey_lua

AnyDB Valkey(Redis)는 Lua 5.1 스크립트 및 Valkey 9 Function 런타임과 호환되며, 협력형 스택리스/레지스터 기반 비동기 가상 머신을 통해 스토리지 명령을 구동하여 스레드 풀 및 코어 간 블로킹을 전혀 사용하지 않습니다.

## 기본값은 RESP2이며 `setresp(3)`으로 RESP3를 활성화할 수 있습니다.

- 업스트림 Valkey 사양에 맞춰 `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` 호출 시마다 RESP2로 스크립트 실행 환경을 독립적으로 초기화하며, 클라이언트 연결 수준의 프로토콜 버전을 상속받거나 오염시키지 않습니다.
- 스크립트와 Function 내부에 `redis`와 `server` 전역 인터페이스 테이블을 동시에 마운트하여 `redis.setresp(3)` 또는 `server.setresp(3)`을 통해 RESP3를 명시적으로 활성화할 수 있습니다(언제든 `setresp(2)`를 호출하여 다시 전환 가능). 이후 `call` / `pcall` 및 반환값은 최신 프로토콜 버전에 따라 양방향 타입 변환이 수행됩니다.
- RESP3 모드에서는 `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }`, `{ set = ... }` 등 모든 특수 타입 매핑을 지원합니다. 클라이언트로 반환할 때는 연결 세션에서 협상된 버전에 따라 자동으로 인코딩하거나 다운그레이드하여 출력합니다.
