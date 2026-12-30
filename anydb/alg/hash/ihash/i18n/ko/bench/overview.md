## 성능 평가

다음은 6대의 실측 호스트(Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U)의 크로스 플랫폼 기하 평균 성능을 요약한 것입니다. 전체 16개 알고리즘 순위표와 실패 목록은 [smhasher3](https://crates.io/crates/smhasher3)에서 확인하세요.

각 플랫폼별 등급 세부 정보와 차트는 문서 하단의 [성능 평가 상세 정보](#성능 평가 상세 정보)를 참조하세요.

![크로스 플랫폼 기하 평균 처리량 비교](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

대조 라이브러리는 [gxhash](https://docs.rs/gxhash)(v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash)(AES 버전 `lh_aes` 및 순수 산술 버전 `lanehash64`), [foldhash](https://docs.rs/foldhash)(`foldhash_fast` 및 `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust)(`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash)(`fxhash`), 표준 라이브러리 `std`를 포함합니다.

슬라이스 시나리오 크로스 머신 기하 평균 처리량(단위: GiB/s, 수치가 클수록 빠름):

| 알고리즘      | 짧은 슬라이스 4..=128 B | 긴 슬라이스 256 B..=256 KiB | 무작위 짧은 슬라이스 | 기하 평균 |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                    6.92 |                       39.40 |                 4.15 |     17.66 |
| gxhash4       |                    6.26 |                       37.50 |                 4.02 |     16.42 |
| foldhash_fast |                    5.31 |                       13.77 |                 3.51 |      8.87 |
| lh_aes        |                    2.30 |                       27.62 |                 1.85 |      8.76 |
| lanehash64    |                    2.94 |                       19.97 |                 2.11 |      8.25 |
| xxh3          |                    4.04 |                       13.93 |                 2.59 |      7.86 |
| ahash         |                    4.20 |                       13.00 |                 3.30 |      7.71 |

`HashMap` 멀티 키 형식 크로스 머신 기하 평균 처리량(10,000개 키, 32..=59 B URL 포함, 단위: Mop/s, 수치가 클수록 빠름):

| 해시 함수        | u64 읽기/쓰기 | 짧은 문자열 읽기/쓰기 | URL 읽기/쓰기 | 전체 기하 평균 |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |         139.0 |                  33.6 |          24.6 |           48.6 |
| ihash            |         128.6 |                  33.3 |          24.9 |           47.4 |
| foldhash_fast    |         122.4 |                  33.0 |          23.7 |           45.7 |
| ahash            |         110.7 |                  30.8 |          23.6 |           43.2 |
| foldhash_quality |         111.3 |                  31.3 |          22.4 |           42.7 |
| gxhash4          |         105.9 |                  29.8 |          23.1 |           41.8 |
| rapidhash        |         106.9 |                  29.6 |          21.3 |           40.7 |
| std              |          61.6 |                  26.3 |          16.4 |           29.9 |

품질 및 시나리오 설명:

- `gxhash4`는 `SMHasher3` 4개 검사(`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`)를 통과하지 못했습니다.
- `fxhash`와 `foldhash_fast`는 짧은 키 읽기/쓰기 성능을 높이기 위해 아발란치 마무리 단계를 생략하거나 단순화하여 `SMHasher3` 검사를 통과하지 못했습니다. 전체 실패 내역은 [smhasher3](https://crates.io/crates/smhasher3)에서 확인할 수 있습니다.
- `ihash`의 32 / 64 / 128 / 256비트 모두 0 실패 없이 20개 테스트 세트를 전부 통과했습니다. 자세한 내용은 [해시 품질](#해시품질)을 참조하세요.
