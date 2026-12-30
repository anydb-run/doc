## 해시 품질

순수 Rust로 구현된 [smhasher3](https://crates.io/crates/smhasher3)의 20개 전체 품질 키트를 기준으로, 출력 비트폭 4종 모두 실패 0으로 통과(`Sanity`, `Avalanche`, `BIC`, `Sparse`(512비트 22,370,049개 희소 키 포함), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*`, `BadSeeds` 커버리지):

| 알고리즘 | 비트 폭 | 통과 스위트 | 통과 하위 항목 | 실패 수 |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |      32 |     20 / 20 |      188 / 188 |       0 |
| ihash64  |      64 |     20 / 20 |      189 / 189 |       0 |
| ihash128 |     128 |     20 / 20 |      189 / 189 |       0 |
| ihash256 |     256 |     20 / 20 |      187 / 187 |       0 |
