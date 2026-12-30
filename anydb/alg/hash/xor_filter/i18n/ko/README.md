# xor_filter

정적 Binary Fuse 필터. LSM의 SST 파티션 필터링 레이어에 사용됩니다.

쓰기 시 키를 `u64`로 해시하여 표를 구성합니다. 읽기 시에는 "확실히 존재하지 않음" 또는 "존재할 수 있음"으로만 응답하며, 위음성은 없습니다. 8비트 지문은 100만 키 기준 약 9 bits/key이며, 오류율은 약 0.4%, 쿼리당 메모리 접근 3회입니다.

`std`에 의존하지 않고 `alloc`만 사용합니다. 필터는 자기 서술적이지 않습니다. 설명자, 키 수, 지문 배열이 전부가이며, 마법 숫자, 헤더, 바이트 순서, 체크섬은 외부 SST 페이지 슬롯이 담당합니다. 읽기 측에서 캐시 블록 내의 지문을 직접 빌로우할 수 있으며, 전체 필터를 디코딩할 필요가 없습니다.

## 성능

100만 키, 10만 건 쿼리, Apple M2 Max, release 빌드. 속도 테이블은 처리량(매초 백만 건 조작)으로 표기하며, 높을수록 좋습니다. 메모리 테이블은 여전히 낮을수록 좋습니다. 프리해시 경로는 상위 계층에서 이미 계산한 `u64`를 받으며, ihash key 경로는 원시 키부터 해시를 시작합니다.

<!-- BENCH:BEGIN -->

![성능 비교](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| 구현 | 빌드 M keys/s | 히트 M query/s | 미스 M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（사전 해시） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（캐시 뷰） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| 구현 | bits/key | 오류율 | 메모리 |
| --- | ---: | ---: | ---: |
| xor_filter（사전 해시） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### 크로스 플랫폼 벡터 가속 비교

`cargo +nightly bench -p xor_filter --bench simd`를 사용하여 Apple M2 Max에서 직접 측정(262144개 키, 10만 회 쿼리, 모든 벡터 및 스칼라 경로 결과 완전히 일치):

- `FastLocalBloom` 일치: 스칼라 197.35 M query/s, 벡터 368.69 M query/s, 배치 405.07 M query/s
- `FastLocalBloom` 미일치: 스칼라 72.76 M query/s, 벡터 379.43 M query/s, 배치 429.46 M query/s
- `Ribbon` 7비트 일치: 스칼라 22.09 M query/s, 벡터 93.79 M query/s, 배치 110.89 M query/s
- `Ribbon` 7비트 미일치: 스칼라 22.57 M query/s, 벡터 93.92 M query/s, 배치 112.53 M query/s
- `Ribbon` 8비트 일치: 스칼라 26.56 M query/s, 벡터 175.78 M query/s, 배치 247.82 M query/s
- `Ribbon` 8비트 미일치: 스칼라 26.70 M query/s, 벡터 175.50 M query/s, 배치 253.93 M query/s
- `Bf8` 배치 탐색: 일치 1046.87 M query/s, 미일치 982.24 M query/s

"프리해시"는 입력이 이미 `ihash::hash64`의 `u64`임을 의미하며, 필터는 seed 기준 비트 회전을 한 번만 수행하고 완전한 해시를 다시 계산하지 않습니다. `xorf`, `xorfilter-rs`와 비교할 때 이 행을 참조하세요. 세 가지 모두 필터 자체만 측정합니다. "ihash key"는 각 키의 해시 비용을 포함하며, 원시 키 바이트에서 필터에 진입하는 단방향 소요 시간을 나타냅니다.

쿼리 경로는 각 키당 지문 읽기 3회, XOR 3회, 비교 1회가 고정되어 있으며 분기가 없습니다. 4-웨이 배치 쿼리는 12회 읽기를 교차 배치하여, 작은 파티션이 L1 캐시에 있을 때 건별 쿼리보다 약 10% 빠릅니다.

빌드 시 지문 배열은 제로 초기화되며, 할당되지 않은 슬롯은 0을 유지하여 전체 배열 채움을 한 번 줄입니다. 빌드 실패 시 최대 1000회 재시도하며, 각 시도마다 카운트 배열, 슬롯 사용 플래그, 지문 배열만 초기화하고 재할당은 하지 않습니다.

파티션 빌드 시, 4K 키는 약 11 bits/key, 32K 키는 약 9.75 bits/key, 64K 키는 약 9.5 bits/key, 1M 키는 약 9.0 bits/key입니다. 4K부터 64K까지의 쿼리 처리량은 기본적으로 변하지 않습니다. 연속 저장 시 64K 키를 사용할 수 있으며, 4 KiB 슬롯 단위 저장 시 32K 키를 사용합니다. 3 KiB 탐색 윈도우는 최대 2개 슬롯에 걸리며, 64K는 항상 2개 슬롯에 걸립니다.

비교 대상은 [xorf 0.13](https://crates.io/crates/xorf)과 [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)입니다. `Xorfilter` 0.2.2와 `xorfilter-rs`는 동일한 라이브러리 이름을 사용하며, `fusefilter` 0.1.0은 현재 nightly에서 컴파일이 불가능하여, 두 항목은 자동 벤치마크에 포함되지 않았습니다.

`./bench.sh`는 Criterion을 실행하고, `target/criterion`을 읽고, SVG를 생성하여 위의 테이블과 이미지를 교체합니다. 업로드 실패 시 `i18n/zh/bench.svg` 로컬 파일을 유지합니다.

## 사용

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

동일한 키는 쓰기 및 쿼리 시에 동일한 해시 함수를 사용해야 합니다. 키 인터페이스는 `ihash::hash64`를 고정 사용합니다. 상위 계층에서 이미 이 해시를 계산한 경우, 프리해시 인터페이스를 통해 재사용하여 2차 해시를 회피합니다.

## 인터페이스

### 빌드

- `Bf8::from_keys(&keys)`: 원시 키를 받으며, 내부에서 `ihash::hash64`로 해시, 정렬, 중복 제거를 수행합니다.
- `Bf8::try_from_hashes(&hash_li)`: 임의 순서의 해시를 받으며, 내부에서 정렬 및 중복 제거를 수행합니다. 상위 계층에서 이미 해시를 계산한 시나리오에 적합합니다.
- `Bf8::from_sorted_hashes(&hashes)`: 엄밀한 증가 순서를 요구하며, 정렬과 복사를 생략합니다. SST 빌드 단계에서 이미 정렬된 해시에 적합합니다.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: 호출자가 소유한 설명자와 지문으로 owned 필터를 재구성합니다. 호출자는 먼저 외부 crc32와 길이를 검증해야 합니다.
- `Scratch::with_capacity(key_n)`은 재사용 가능한 임시 버퍼를 예약합니다. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with`는 동일한 임시 버퍼를 재사용하여 각 파티션마다 peeling 배열을 중복 배정하는 것을 방지합니다. 임시 버퍼는 직렬화되지 않으며, 순수 빌드 배열은 약 26 B/key, 해시 버퍼 포함 시 약 34 B/key입니다.
- `FastLocalBloomBuilder::with_key_count(key_cnt)`(또는 `with_key_count_and_bits`): 스트리밍 단일 패스 구축을 위한 64바이트 정렬 블록식 블룸 필터 빌더. `push_hash`를 호출하면 직접 비트를 설정하고 전체 해시 배열을 캐시하지 않으며, `finish()`는 입력이 비어 있을 때 `None`을 반환. `byte_len_for_keys`로 할당할 바이트 수를 사전에 추정할 수 있음.

### 쿼리

- `contains(hash)`: 이미 해시된 `u64`를 쿼리하며, 다시 해시하지 않습니다.
- `contains_key(key)`: 원시 키를 쿼리하며, 내부에서 `ihash::hash64`로 해시합니다.
- `contains_keys(keys, out)`: 원시 키를 배치 쿼리하며, 각 키는 한 번만 해시하고 4-웨이 교차로 처리합니다.
- `contains_batch(hashes, out)`: 프리해시 값을 배치 쿼리하며, 결과는 `out`에 기록됩니다.
- `contains_batch_vec(hashes)`: 프리해시 값을 배치 쿼리하며, 새로 할당된 `Vec<bool>`을 반환합니다.

배치 인터페이스는 `keys`와 `out`의 공통 접두만 처리하며, 초과 항목은 원값을 유지합니다.

### 빌로우 및 재구성

- `as_ref()`: 제로-카피 방식으로 필터를 빌로우합니다.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: 캐시 블록 내의 설명자와 지문 슬라이스로 뷰를 재구성하며, 레이아웃과 길이만 검증합니다.
- `Filter::from_parts`는 `Vec`을 받고, `Ref::from_parts`는 슬라이스를 받습니다. 전자는 지문을 소유하고, 후자는 빌로우합니다.
- `desc()`는 `Desc`를 반환하고, `fingerprint_li()`는 원시 지문 배열을 반환합니다.

`Bf8`, `Bf16`, `Bf32`, `Bf64`는 네 가지 지문 폭의 별칭입니다. 기본은 `Bf8`이며, 더 낮은 오류율이 필요하면 `Bf16`을 사용합니다(약 18 bits/key, 오류율 약 0.0015%).

### 슬롯 탐색

SST의 지문 배열은 불연속 4 KiB 원시 슬롯에 저장될 수 있습니다. 이 경우 `Ref`를 구성하지 않고 `Desc`로 직접 탐색합니다:

- `Desc::probe::<T>(hash)`는 `Probe { fingerprint, index_li }`를 반환하며, 세 인덱스는 세 개의 연속 세그먼트에 위치하고 윈도우는 `3 * seg_len`입니다.
- 스토리지 계층은 `index * size_of::<T>()`로 바이트 오프셋을 계산한 후, `slot_bytes`로 나누어 슬롯 번호와 슬롯 내 오프셋을 얻습니다. 윈도우를 커버하는 슬롯만 로드하며(32K는 보통 1~2개, 64K는 최대 3개), 슬롯 crc를 검증한 후 세 지문을 읽고 XOR합니다.
- `Desc::fingerprint_len()`는 지문 총수를 반환하며, 슬롯 커버리지 범위를 검증하는 데 사용됩니다.

Bf8 기준으로, 32K 키 파티션의 `seg_len`은 1024, 윈도우 3 KiB, 최대 2개 4 KiB 슬롯에 걸립니다. 64K 키 파티션은 윈도우 6 KiB, 항상 2개 슬롯에 걸립니다(Bf16 윈도우 12 KiB, 3개 슬롯에 걸림).

### 메타정보

- `len()`: 삽입된 해시 수.
- `is_empty()`: 빈 필터인지 여부.
- `bits_per_key()`: 키당 지문 비트 수.
- `bytes()`: 지문 배열의 바이트 수(외부 헤더와 체크섬 제외).

## 공개 형식

필터는 헤더나 마법 숫자를 쓰지 않습니다. 외부 SST 페이지 슬롯이 kind, 파티션 번호, 길이, crc32를 담당하므로, 동일한 지문은 SST 페이지, 캐시 또는 mmap에 넣을 수 있으며 다시 디코딩할 필요가 없습니다.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: 삽입된 해시 수
- 지문 배열: `seg_count_len + 2 * seg_len`개 요소, 폭은 8, 16, 32 또는 64비트
- 바이트 순서와 무결성: 외부가 결정하며, 쓰기와 읽기가 일치해야 합니다

`seg_len`은 4 이상인 2의 거듭제곱이며 최대 1048576입니다. `seg_count_len`은 `seg_len`의 정수 배수입니다.

빈 필터의 `n`은 0이며, 지문 배열은 비어 있지만 여전히 쿼리가 가능합니다.

## 빌드 실패 및 손상

Binary Fuse 빌드는 극단적 입력에서 실패할 수 있으며, `Error::BuildFailed`를 반환하고 panic하지 않습니다. 파티션 빌드 실패 시 파티션을 반으로 나누어 재빌드합니다. 여전히 실패하면 해당 파티션에는 필터를 생성하지 않고, 읽기 경로는 직접 데이터 페이지를 조회합니다. Bloom으로 대체하지 않습니다.

지문 내용 손상은 레이아웃 검증으로 발견할 수 없습니다. 읽기 측에서는 먼저 외부 crc32를 검증한 후 `Ref::from_parts`를 호출해야 하며, 검증을 건너뛰면 존재하는 키를 존재하지 않는다고 잘못 판단할 수 있습니다. 레이아웃 불일치는 `Error::InvalidLayout` 또는 `Error::LengthMismatch`를 반환합니다.

구현은 [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror), [ihash](https://crates.io/crates/ihash)에 의존하며, 모두 `no_std`에서 사용 가능. `std` 기능이 활성화되면 `FastLocalBloom`, `FastBloom`, `Ribbon`은 `fearless_simd`를 통해 크로스 플랫폼 벡터 가속이 자동으로 활성화되고, 비활성화 시 스칼라 구현으로 회귀함.
