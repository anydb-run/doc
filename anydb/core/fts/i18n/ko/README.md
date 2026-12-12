# anydb_fts_core

특정 SQL 방언과 스토리지 엔진에 종속되지 않는 다국어 전체 텍스트 분절 및 쿼리 코어로, 저층에서는 [mcut](https://crates.io/crates/mcut)을 기반으로 중국어 및 혼합 텍스트를 분절하고, [lexf](https://crates.io/crates/lexf)와 결합하여 단어 형태를 정규화하며, `core/expr`, `engine/fts` 및 Valkey 전체 텍스트 검색 모듈에서 재사용할 수 있도록 제공합니다

## 주요 기능

- `TsConfig` 통합(자동 언어 감지, 간체/번체 중국어, 영어·프랑스어·독일어·스페인어·러시아어·아랍어·히브리어·일본어·한국어 등 지원)
- `TsVector` 생성 및 직렬화(1-based 단어 위치 정보를 보존하여 `<->` 및 `<N>` 구문 거리 검색 지원)
- `TsQuery` 파싱 및 평가(접두사 일치, 가중치 필터링, 불리언 및 구문 연산자, `ts_rank` 관련성 점수)
