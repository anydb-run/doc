[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)의 네 가지 데이터 세트(`log`, `mesh`, `minecraft_savedata`, `mk48`, 평가 코드는 [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) 참조)를 기반으로 Apple M2 Max 및 AMD EPYC 두 플랫폼에서 `bitcode 0.6.9`와 비교한 기하 평균 결과: 원본 인코딩 크기가 33.2% 감소(`zlib` 13.4% 감소, `zstd` 9.2% 감소), 역직렬화 속도가 1.25배 향상, `zstd` 2차 압축 속도가 2.15배 향상됨. 전체 시나리오별 상세 내용은 본문 말미의 '성능 평가 상세 정보'를 참조하십시오.

![크로스 플랫폼 직렬화, 역직렬화 및 zstd 압축 속도 비교](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![인코딩 크기 및 2차 압축 크기 비교](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

듀얼 플랫폼 기하 평균 가속비(`bitcode / icode`, `1.00x` 초과 시 `icode`가 더 빠름):

| 플랫폼 | 직렬화 | 역직렬화 | 차용 디코딩 | zstd 압축 |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
