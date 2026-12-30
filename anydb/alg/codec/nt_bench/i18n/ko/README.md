# nt_bench

파서와 직렬화 라이브러리를 평가할 때, 소요 시간만 측정해서는 힙 할당에 의한 메모리 부하를 반영할 수 없습니다.

`nt_bench`는 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) 및 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)의 대조 벤치마크를 제공합니다.

[`nested-text`](https://docs.rs/nested-text)를 기준으로 평균 소요 시간과 연산별 힙 할당 횟수를 동시에 측정합니다.

벤치마크 종료 전 역직렬화와 직렬화 왕복 결과를 교차 검증하여 비교 대상 간 의미 일관성을 보장합니다.

## 사용

```bash
cargo run --profile bench -p nt_bench
```

샘플은 메모리에서 생성됩니다: 200개의 중첩 딕셔너리이며, 각 항목은 두 개의 문자열, 세 요소 리스트, 두 키 서브딕셔너리(`desc`는 세 줄의 다중 라인 값)를 포함합니다.

각 연산은 먼저 10회 예열 후 200회 계측하며, 평균 소요 시간과 연산당 할당 횟수를 출력합니다.

## 성능 비교

`aarch64` 실측, `--profile bench`(`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| 작업             | 이번 구현                      | [`nested-text`](https://docs.rs/nested-text) | 할당 횟수       |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| 구문 검증        | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| 값 트리로 파싱   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| 역직렬화（소유） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| 역직렬화（차용） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| 직렬화           | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

절대 소요 시간은 하드웨어와 컴파일 파라미터에 따라 달라지며, 배율 비교가 더 유용한 기준입니다.

## 설명

- 기준선은 `nested-text`의 `loads`, `from_str`, `to_string`을 사용하며, 이 레포지토리와 동일한 최적화 빌드 구성을 따릅니다.
- 할당 횟수는 `GlobalAlloc` 래퍼로 측정하며, `alloc`과 `realloc` 모두 한 번씩 계수합니다.
- 샘플은 메모리에서 생성되며, 디스크 입출력을 하지 않아 파일 I/O 간섭을 배제합니다.
- 종료 전 두 구현의 역직렬화 결과가 일치하고, 빌로 버전과 소유 버전이 필드 단위로 동일하며, 직렬화 출력이 왕복 파싱 가능함을 검증합니다.
