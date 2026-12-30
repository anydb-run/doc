# mcut_bench

독립적인 벤치마크 툴로, 동일한 코퍼스와 컴파일 최적화 조건 하에서 [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut)과 주요 Rust 분사 라이브러리([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation))의 처리량, 콜드 스타트 시 힙 메모리 및 프로세스 RSS 점유량을 비교합니다.

이 도구는 로컬 평가 및 데이터 수집에 전용으로 사용되며, 외부에 공개하지 않습니다.

## 실행 방법

```bash
# 모든 엔진의 독립 하위 프로세스 메모리 및 처리량 평가 실행
cargo run --profile bench -p mcut_bench

# JSON 수집 결과를 SVG 차트 및 문서 생성기에 공급
cargo run --profile bench -p mcut_bench -- --json data/local.json

# 비교 SVG 차트 생성 및 중·영문 평가 문서에 기록
./bench/bench.js --local

# 일반 간체·번체 중국어 및 혼용 테스트 문장에 대한 Precise / Search 분할 결과 출력
cargo run --profile bench -p mcut_bench -- --sample
```

## 평가 설계

- 프로세스 격리: 기본 마스터 컨트롤 모드에서 각 엔진에 독립적인 `--worker <engine>` 하위 프로세스를 생성하여, 각 라이브러리 내부의 정적 캐시 또는 로딩된 사전이 힙 메모리와 `Max RSS`를 서로 오염시키는 것을 방지합니다.
- 메모리 통계: 사용자 정의 `#[global_allocator]` 원자적 카운터를 통해 힙 생존 바이트, 힙 피크 및 할당 횟수를 실시간으로 기록하고, `libc::getrusage`를 통해 시스템 실제 고수위 잔류 집합(`Max RSS`)을 수집합니다.
- 시나리오 커버리지: `mcut-stream`(기본 대형 사전), `mcut-sm`(소형 사전), `mcut-zh`와 주요 베이스라인을 동시에 비교하며, 간체 중국어 짧은 문장(`zh_short`), 간체 중국어 긴 문서(`zh_doc`), 번체 중국어 긴 문서(`zht_doc`), 중국어 검색 모드(`zh_search`), 일본어 긴 문서(`ja_doc`), 태국어 긴 문서(`th_doc`), 7개 언어 혼합 긴 문서(`mixed_doc`)를 커버합니다.
- 비교 범위: `charabia`는 오프라인 사용 가능 범위 내에서 `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition`을 활성화하며, 빌드 시 네트워크 연결로 대형 사전 다운로드가 요구되는 `japanese` 및 `korean` 기능은 포함하지 않습니다.
