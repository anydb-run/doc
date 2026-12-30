# ihash

AES 라운드 함수를 기반으로 한 플랫폼 간 비암호화 해시 라이브러리로, 확장 출력 및 어드레스 지정 스트림 암호를 지원합니다.

6대의 `x86_64` 및 `aarch64` 호스트에서 실측한 결과, 전체 길이 슬라이스 처리량이 16개 대상 알고리즘 중 1위였으며, `HashMap`은 품질 검사를 통과한 알고리즘 중 1위를 차지했고, 32 / 64 / 128 / 256 비트 모두 0 실패로 [smhasher3](https://crates.io/crates/smhasher3)의 20개 통계 품질 검사를 통과하였다(비암호학적 용도로, 암호학적 충돌 저항 보장을 제공하지 않음).

범용 비암호화 해시는 두 가지 엔지니어링 트레이드오프에 직면하는 경우가 많습니다:

- 해시 테이블 속도만 추구하는 구현은 아키텍처 간 결과 일관성을 보장하지 않습니다.
- 하드웨어 명령 집합에만 대응하는 구현은 WebAssembly 또는 AES 확장 미지원 환경에서 컴파일할 수 없습니다.

`ihash`는 32 / 64 / 128 / 256비트 접두사 일관성 다이제스트, 임의 길이 스트리밍 키 스트림, 8바이트 해시 테이블 상태를 제공합니다.

`x86_64`, `x86`, `aarch64`, 내장 스칼라 T-table 폴백([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) 및 순수 CPU 소프트웨어 벡터([fearless_simd](https://docs.rs/fearless_simd)) 간에 비트 단위 동일성을 보장하며, `#![no_std]` 및 C ABI 내보내기를 지원합니다.

${ ./bench/overview.md }

## 사용

전체 예제 코드는 [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs)에서 확인할 수 있으며, 실행 명령:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### 컴파일 설정

프로젝트 또는 워크스페이스 루트 디렉터리의 `.cargo/config.toml`에서 하드웨어 AES 및 기본 SIMD 기능을 활성화하는 것을 권장합니다:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

왜 활성화해야 하는가?

- Rust는 기본적으로 최소 공통 명령어 베이스라인에 따라만 컴파일하며, `+aes`가 비활성화된 경우 하드웨어 AES는 런타임 함수 포인터 테이블을 통한 디스패치를 거치게 되어 컴파일러가 이를 `HashMap` 탐색 루프 및 `<= 128 B` 짧은 키 호출 지점에 인라인할 수 없습니다.
- 활성화하면 `0..=128 B`는 크레이트 간 직접 네이티브 AES 명령어로 인라인되며, `std` 사용 시 `x86_64`는 `> 128 B`에 대해 런타임 탐지로 자동으로 `AVX + AES`, `AVX2 + VAES` 또는 `AVX-512F + VAES`로 업그레드합니다.
- 하드웨어 보급 현황: Intel Westmere(2010), AMD Bulldozer(2011) 이후의 `x86_64`, 그리고 주류 서버 및 데스크톱/모바일 `aarch64` 프로세서는 모두 하드웨어 AES를 원생적으로 장착하고 있다.
- 하드웨어 AES가 없는 환경: `rustflags`를 생략하면 내장 스칼라 T-table 폴백을 자동 사용합니다. `RISC-V` 및 `WebAssembly`는 추가 설정이 필요하지 않으며, 순수 CPU 소프트웨어 벡터 가속이 필요한 경우 `cpu` 기능을 활성화하고 `ihash::cpu`를 호출합니다.

## 인터페이스

### 시드 없는 기본 인터페이스

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, `std` 활성화 시 `std::io::Read` 구현
- `IHasher`: `new()`, `finish_u128()`, `core::hash::Hasher` 구현
- `IBuildHasher`: `new()`, `default()`(`std`에서는 스레드당 독립 무작위 시드, `no_std`에서는 시드 `0`으로 폴백)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt`(`std` 활성화 시 `hashbrown` 기반 제공, `new()` 및 `with_capacity(cap)` 지원)

### 명시적 시드 모듈

고정 `u64` 시드를 전달할 경우 `ihash::seed` 하의 해당 함수를 호출:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)`(`hash256(&[], seed)`에서 파생)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)`(후자 둘은 `std` 필요)

### 순수 소프트웨어 폴백과 C 인터페이스

- `ihash::cpu`(`cpu` 기능 필요): 루트 모듈의 전체 함수, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet`(`std` 필요, 루트 모듈의 `HashMapExt` / `HashSetExt` 공용) 및 `cpu::seed` 서브모듈을 미러링하고, 자유 함수, `Stream`, `IHasher`, `IBuildHasher` 및 시드 포함 컬렉션 생성에 `fearless_simd::Level` 지정용 `*_with_level`, `with_level`, `from_root_with_level` 엔트리를 제공합니다.
- `ihash::c`(`c` 특성 필요): 헤더 파일 [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h)와 일치하는 C ABI 심볼(`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` 및 해당 `*_seed` 진입점)을 내보냅니다. `cargo rustc -p ihash --release --features c --crate-type staticlib` 명령으로 정적 라이브러리를 빌드할 수 있습니다.

## 기능 플래그

- `std`(기본 활성화): `HashMap` / `HashSet`, 런타임 명령어 세트 디스패치, `std::io::Read` 및 스레드당 무작위 해시 테이블 시드를 활성화합니다. 비활성화 시 `#![no_std]` 환경으로 전환됩니다.
- `cpu`: `ihash::cpu` 순수 소프트웨어 AES + SIMD 폴백 구현을 활성화합니다.
- `c`: `ihash::c` 안정 C ABI 심볼을 내보냅니다.

## 확장 출력과 주소 지정 가능한 스트림

### 접두사 일치 및 임의 위치 지정

전통적 해시는 고정 길이 정수만 반환하며, 더 많은 의사난수 바이트가 필요한 경우 소금을 추가하고 다시 계산해야 합니다. `ihash`는 출력을 길이가 임의인 바이트 스트림으로 확장합니다:

- 접두사 비트 동일: `hash32`, `hash64`, `hash128`, `hash256`은 각각 `hash_xof` 및 `Stream` 출력의 첫 4, 8, 16, 32바이트와 비트 단위 동일하며, 동일한 입력의 다중 비트폭 다이제스트를 한 번에 추출할 수 있어 재계산이 필요하지 않습니다.
- 상수 시간 위치 지정: `Stream::seek(pos)`는 블록 번호로 직접 임의 바이트 오프셋의 키스트림을 계산하거나 인플레이스 XOR 복호화를 수행하여 선행 바이트를 순차 생성할 필요가 없습니다.

### 적용 시나리오

- 단일 다이제스트에서 다수 파라미터군 파생: `hash256` 한 번 계산 또는 `hash_xof` 읽기로 블룸 필터의 다수 인덱스, 가중치 테이블 또는 초기화 벡터를 분할 추출합니다.
- 샤딩 스트림 교란 및 동시 읽기: 다중 스레드가 동일한 256비트 루트 노드를 `seek`하여 각자 오프셋으로 이동하고 병렬로 `xor_keystream`을 실행합니다.
- 결정적 부하 테스트 및 코퍼스 생성: `Stream`을 통해 GB급 재현 가능한 의사난수 페이로드를 스트리밍으로 생성하여 전체 메모리 사전 할당을 생략합니다.

`Stream`은 고속 비암호화 스트림 교란 시나리오를 대상으로 하며, 암호화 기밀성 및 공격 저항 보장이 필요한 경우 표준 암호화 수트를 사용해야 합니다.

## 선택 비교

선택 시 처리량 외에도 출력 비트 폭, 크로스 플랫폼 일관성, 구조체 크기를 평가해야 합니다.

### 출력 비트 폭과 스트리밍 확장

| 알고리즘 | 출력 비트폭         | 확장 출력 | 출력 스트림 무작위 위치 지정 |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | 지원      | 지원                         |
| gxhash   | 32 / 64 / 128       | 미지원    | 미지원                       |
| lanehash | 64 / 128            | 미지원    | 미지원                       |
| xxh3     | 64 / 128            | 미지원    | 미지원                       |
| foldhash | 64                  | 미지원    | 미지원                       |
| ahash    | 64                  | 미지원    | 미지원                       |
| fxhash   | 32 / 64             | 미지원    | 미지원                       |

32 / 64비트는 인메모리 해시 테이블 및 샤딩 나머지 연산에 적합하며, 영속 콘텐츠 어드레싱, 콘텐츠 분할 중복 제거 또는 10억 개급 객체 캐시는 128 / 256비트 사용을 권장합니다.

`ihash`는 컴파일 타임 상수 제네릭으로 상위 반 구간 라운드를 트리밍하여 짧은 다이제스트 호출 시 추가 라운드 오버헤드가 0입니다.

### 크로스 플랫폼 일관성과 실행 환경

| 알고리즘 | 크로스 플랫폼 일관성                | 하드웨어 AES 폴백 없음 | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | 하드웨어 / 소프트웨어 / 스칼라      | 지원                   | 지원         |
| gxhash   | 동일 메이저 버전 하드웨어 간 일관성 | 컴파일 실패            | 지원         |
| lanehash | 크로스 플랫폼 일관성                | 지원                   | 지원         |
| xxh3     | 크로스 플랫폼 일관성                | 지원                   | 지원         |
| foldhash | 보장되지 않음                       | 지원                   | 지원         |
| ahash    | 보장되지 않음                       | 지원                   | 지원         |
| fxhash   | 보장되지 않음                       | 지원                   | 지원         |

`foldhash`, `ahash`, `fxhash`는 단일 프로세스 인메모리 해시 테이블을 대상으로 하며 아키텍처 간 다이제스트 동일성을 보장하지 않습니다. 영속 인덱스 검증 및 크로스-엔드 캐시 샤딩에는 크로스 플랫폼 비트 단위 일치가 필요합니다.

### 상태 크기와 해시 테이블 오버헤드

다음은 각 라이브러리의 스트리밍 해시기와 테이블 시드 상태의 64비트 대상 환경에서의 구조체 크기이다(단위: 바이트; `ahash`는 소프트웨어 폴백 시 스트리밍 상태가 32바이트, `x86_64` 하드웨어 AES를 활성화할 때는 48바이트; `xxh3`는 사용자 정의 시드/키 사용 시 생성기와 스트리밍 상태가 각각 216 및 576 바이트로 증가):

| 알고리즘 | 스트리밍 상태 | 테이블 시드 상태 |
| -------- | -------: | ---------: |
| ihash    |             8 |                8 |
| gxhash   |            16 |               16 |
| lanehash |            48 |               24 |
| xxh3     |           384 |                0 |
| foldhash |            48 |                8 |
| ahash    |            32 |               32 |
| fxhash   |             8 |                0 |
| std      |            72 |               16 |

`IBuildHasher`와 `IHasher` 모두 8바이트만 차지하여 대규모 작은 테이블 유지 시 메타데이터 메모리 사용량이 낮고, 핫 패스가 단일 64비트 일반 레지스터에 직접 유지될 수 있습니다.

${ ./bench/quality.md }

## 설계 원리

`ihash`는 [gxhash](https://docs.rs/gxhash)의 단일 명령어 AES 라운드 함수 확산, [lanehash](https://crates.io/crates/lanehash)의 다중 병렬 스트라이프, [foldhash](https://docs.rs/foldhash)의 단일 레지스터 상태 폴딩을 통합하여 16바이트 입력마다 최소 1라운드의 AES 상태 변환을 보장합니다.

컴파일 타임에 고정 마스터 시드로부터 `SplitMix64`를 통해 전체 라운드 상수 및 16-로우 초기 키를 생성하고 64바이트 정렬된 읽기 전용 상수 테이블 `TBL`에 패키징합니다. 시드 없는 패스트 패스를 위해 `TBL`에 `sv0 = F(fin_li[6])` 프리익스팬드 및 프리-XOR 키 `lane_sv0_li[i] = lane_li[i] ^ sv0`를 미리 전개하여 호출 시 마다의 시드 익스팬션을 생략합니다.

아래에서 `F(x) = MixColumns(ShiftRows(SubBytes(x)))`는 키 없는 완전 AES 라운드를, `FL(x) = ShiftRows(SubBytes(x))`는 컬럼 믹싱이 생략된 마지막 라운드 AES를, `+`는 두 64비트 채널의 래핑 벡터 덧셈 `u64x2::wrapping_add`를, 4컬럼 브로드캐스트 길이 키를 `lk = [len32; 4]`로 표기합니다(`> 2048 B` 시 상위 32비트를 `(len as u32) ^ ((len >> 32) as u32)`로 폴딩).

### 단계별 흡수

| 길이 구간      | 병렬 레인 수 | 흡수 및 믹싱 구조                                                                                                                                                                                                                                                                                               |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |            1 | `16 B` 전체 블록 로드, `8..=15 B` 앞뒤 각 8B 이중, `4..=7 B` 앞뒤 각 4B 이중, `1..=3 B` `[0, len >> 1, len - 1]` 샘플링, `0 B` 제로 벡터 사용; 시드 있으면 먼저 `sv = F([seed, seed] ^ c)` 전개, `u = F(F(b ^ sv) ^ lk)` 계산, 이후 피드포워드 출력 `lo = F(u) + u`                                             |
| `17..=32 B`    |            2 | 2레인이 병렬로 앞뒤 16B를 흡수하여 `a = F(b0 ^ k0)` 및 `c = F(b1 ^ k1)` 획득, 0번째 레인이 `lk`를 먼저 혼합한 뒤 한 라운드 `F`를 통과하여 1번째 레인과 병합: `u = F(F(a ^ lk) ^ c)`, 피드포워드 출력 `lo = F(u) + u`                                                                                            |
| `33..=64 B`    |            4 | 4레인이 병렬로 앞뒤 각 32B를 흡수(`[ptr, ptr+16, end-32, end-16]`)하여 `l_i = F(b_i ^ key_i)` 획득, 4레인 비대칭 최종 처리기로 진입                                                                                                                                                                             |
| `65..=128 B`   |            4 | 1라운드에서 4레인이 앞 64B `head[0..4]`를 흡수, 2라운드에서 i번째 레인이 대칭 슬롯 `tail[i ^ 2] + head[i ^ 2]`(`tail = end - 64`)를 입력으로 한 라운드 `F`를 흡수, 추가 AES 라운드 없이 희소 키 및 중복 바이트 차분을 상쇄                                                                                      |
| `129..=512 B`  |            4 | `129..=192 B`는 3개 스트립 패스트패스; 나머지는 64B 스트립으로 순서 흡수와 반폭 슬롯 교체 `i ^ 2`를 교대로 수행, 트레일 세그먼트는 `end - 128` 및 `end - 64` 처리 후 병합                                                                                                                                       |
| `513..=2048 B` |            8 | 128B를 스텝으로 64B 교대 반그룹 흡수, 트레일 세그먼트는 `end - 128`에서 32B 슬롯 교체 `i ^ 2`, `p_i = F(A_i) ^ A_{i+4}`(`A_i`는 각 레인 흡수 후 상태)에 따라 4레인으로 병합                                                                                                                                     |
| `> 2048 B`     |           16 | 256B 스트립으로 교대 그룹 교차(`lo`/`hi` 반그룹 교체) 및 순서 흡수, 항상 주소 증가 순서로 읽기; `x86` / `x86_64`는 `> 32 KiB`에서 768..1152 B를 L1 캐시로 미리 프리페치; 트레일 세그먼트 `end - 256`에서 그룹 교체 흡수 후 2단계 폴딩(`m_i = F(A_i) ^ A_{i+8}`, 이후 `p_i = F(m_i) ^ m_{i+4}`)으로 4레인에 도달 |

### 비대칭 종결 및 상단 파생

4로우 상태 `[l0, l1, l2, l3]`가 비대칭 종결기로 진입하여 동형 컬럼 선형 소거 및 절단 디스크리민레이터를 제거합니다:

1. 채널 0은 컬럼 믹싱 없는 마지막 라운드를 실행하고 채널 2와 XOR: `q0 = FL(l0 ^ lk) ^ l2`(`aarch64`는 단일 `aese`로 `aesmc` 생략, `x86`는 단일 `aesenclast`).
2. 채널 1은 1라운드 `F` 후 채널 3과 64비트 벡터 덧셈을 수행하고 바이트 단위로 고/저 반 구간 인트레이브: `q1 = zip_u8(F(l1) + l3)`, 컬럼 정렬 및 XOR 상쇄를 산란시킵니다.
3. 듀얼 브랜치를 병합하고 아리스메틱 Davies-Meyer 피드포워드로 하단 128비트 출력: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256비트 상단 반 구간 `hi`는 컴파일 타임 상수 제네릭 `const HI: bool`으로 온디맨드 활성화(`hash32` / `hash64` / `hash128`는 컴파일 타임에 0 오버헤드 트리밍), `lo`, 믹싱 상태 `mix`(4로우 종결 시 `q1` 사용, `0..=16 B` 시 `sv` 사용, `17..=32 B` 시 1번째 로우 출력 `c` 사용), 길이 키 `lk` 및 종결 상수로부터 3연속 AES 라운드로 파생: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### 확장 출력 및 스트림 암호

`hash_xof`와 `Stream`은 `hash256` 출력의 32바이트를 루트 노드 `root`로 사용합니다:

- 오프셋 `0..32`는 `root`의 해당 슬라이스를 직접 복사 또는 XOR하여 `hash32` / `hash64` / `hash128` / `hash256`과의 비트 단위 접두사 일치를 보장합니다.
- 32바이트부터 16바이트 블록으로 3라운드 단순화 AES-CTR를 실행한다: 블록 번호 `blk = (pos - 32) / 16`로 카운터 `(blk, blk.wrapping_mul(M_CTR))`를 구성하고, `root` 및 스트림 상수로 3개 라운드 키 `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`、`rk1 = root[16..32] ^ STREAM_FIN`、`rk2 = root[0..16] ^ STREAM_KEY`를 파생한 뒤, 2라운드 `F`와 1라운드 `FL`을 경유한 후 마지막에 `rk0`과 XOR하여 출력한다.
- 하드웨어 경로는 8-way 128-bit(`aarch64` NEON / `x86_64` AES-NI), 4-way 128-bit(32-bit `x86`), 또는 4-way 와이드 벡터(`VAES256`는 8 블록씩, `VAES512`는 16 블록씩)로 병렬 계산하며, 임의의 오프셋 점프를 직접 지원한다.

### 하드웨어 어댑션 및 소프트웨어 폴백

- 듀얼 시맨틱 AES 퓨전: 컴파일 타임에 `AesMode`로 `PreXor`(`aarch64` 네이티브 `aese + aesmc` 매크로 퓨전 및 스칼라 T-table)와 `PostXor`(`x86` / `x86_64` 네이티브 `aesenc` / `aesenclast`) XOR 퓨전 순서를 구분하고, 핫 루프에 추가 XOR 명령어를 도입하지 않습니다.
- 정적 인라인 및 런타임 디스패치: `std`에서 온디맨드로 `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` 또는 스칼라 T-table로 디스패치; `x86` / `x86_64` 컴파일 타임에 `+aes,+sse2` 활성화 시 `0..=128 B`는 직접 인라인, `> 128 B`는 런타임 탐지로 자동으로 더 넓은 백엔드로 업그레드합니다.
- 순수 소프트웨어 벡터([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B`는 64바이트 정렬 4×1 KiB 스칼라 T-table([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs))을 사용. `129..=2048 B`는 4/8웨이 스트라이프 분할, `> 2048 B`는 배치당 32개 그룹의 듀얼 스트라이프로 4개 그룹의 64B 상태 슬라이스를 제자리에서 순환 회전시켜 16웨이 상태를 진행하며 레지스터 오버플로우를 방지. `>= 64 B` 스트리밍 출력은 4블록 병렬 3라운드 SIMD CTR을 사용. [fearless_simd](https://docs.rs/fearless_simd) 기반 무플랫폼 조건부 컴파일 분기, 광바이트 테이블 참조 백엔드(NEON `TBL4`, AVX-512, WASM)는 전체 테이블 S-box를, AVX2 / SSE4.2는 `GF((2^4)^2)` 복합 필드 계층식 테이블 참조를 사용. 하드웨어 바이트 셔플링이 없으면 자동으로 스칼라 T-table로 폴백하며, 결과는 비트 단위 동일.

### 해시 테이블 상태 및 시드 격리

`IHasher`는 스트림 상태를 단일 8바이트 `u64`로 압축: 고정 길이 정수 및 `0..=64 B` 슬라이스 쓰기는 64×64→128비트 폴딩 곱셈 패스트 패스, `> 64 B` 슬라이스 쓰기는 메인 AES 64비트 경로로 폴백(128비트 출력 `finish_u128`이 상태에 한 번 더 폴딩 곱셈으로 상단 64비트 생성).

`std` 활성화 시, `IBuildHasher::default()`는 스레드 로컬 `RandomState`로 초기화된 시드 슬롯에서 무결치 황금비 스텝을 수행하고 이를 접어 테이블별 독립 시드를 파생시킵니다. 8바이트 상태 크기를 유지하면서 키 간/테이블 간 해시 홍수를 방어합니다(대조 테스트는 [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) 참조).

${ ./bench/detail.md }
