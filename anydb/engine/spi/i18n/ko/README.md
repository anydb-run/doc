# anydb_engine_spi

멀티프로토콜 엔진 대상 정적 디스패치 SPI 계약 레이어(전 구간 `!Send` 및 RPITIT, `dyn` 가상 테이블과 스레드 간 로크 0)

## 계약 분류

- 신원 인증 및 연결 허가(`auth`): `EngineLoginReq`가 TLS SNI, `org` 시작 인자, `user@org`를 통합 추출하며, `EngineAuthSpi`와 선형 `ConnLease`가 조직/데이터베이스/역할 3단계 연결 할당량을 관리한다
- 세션 생명주기 및 연결 탈수(`session`): `IdleSessionSpi`와 `EngineSessionSpi`가 연결 탈수 대기, 복구, 4단계 타임아웃 중단, 단일 코어 `UsageSlice` 샘플링을 표준화한다
- 공유 변경 스트림 및 루프 방지(`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` 및 `ReplSourceSpi` / `ReplSinkSpi`가 4개 엔진의 논리 복제 수신·송신 경계를 통합한다
- SaaS 메터링 집계(`metering`): `UsageSinkSpi`가 각 워크러 코어에서 발신하는 엔진별·조직별·데이터베이스별·역할별 증분 청구 슬라이스를 수집한다
- 엔진 조립(`module`): `EngineModuleSpi`가 컴파일 타임 관련 타입을 통해 이질적 프로토콜 포트와 Keyspace 뷰를 런타임 토폴로지에 정적 조립한다
