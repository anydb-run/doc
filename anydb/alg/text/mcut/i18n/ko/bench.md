![mcut과 주류 Rust 분사 라이브러리의 메모리 사용량 및 다국어 처리량 비교](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

실제 측정 플랫폼: **Apple M2 Max**（`darwin · arm64 · 로컬 실제 측정 · bench profile (LTO=fat)`）, 각 엔진은 독립 하위 프로세스에서 격리하여 수집（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）:

| 엔진 | 콜드 스타트 (ms) | 상주 Live 힙 (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | 정상 시 매 할당 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0회 / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0회 / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1회 / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525회 / 662424 B |

- **제로 힙 상주 및 극저 RSS**: `mcut-stream` / `mcut-sm`는 `&'static [u8]` 읽기 전용 페이지 폴트 매핑만으로 동작하며 `Init Heap = 0.0 KB`입니다. `jieba-rs`（32.5 MB 힙）와 `charabia`（44.7 MB 힙）에 비해 물리 메모리를 약 한 자릿수 절감합니다。
- **핫 패스 제로 힙 할당**: `cut_each` 스트리밍 API는 각 문서 분할 시 `0`회의 힙 할당을 수행합니다. `jieba-rs`와 `charabia`는 각각 `1`회와 수천 회의 힙 할당을 발생시킵니다。
- **간체·번체 및 다국어 완전 커버리지**: `mcut-stream`과 `mcut-sm`은 간체 중국어, 번체 중국어, 일본어, 태국어 및 7개 언어 혼합 텍스트를 기본적으로 지원하며, `charabia`는 오프라인 기본 기능에서는 일본어를 포함하지 않음. 자세한 내용은[전체 평가 상세 정보](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) 참조.
