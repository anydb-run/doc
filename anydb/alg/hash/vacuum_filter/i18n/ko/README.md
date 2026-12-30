# vacuum_filter

동적 Vacuum Filter로, 높은 부하의 쓰기·쿼리·삭제를 지원하며 `no_std` 및 포터블 벡터라이제이션 시나리오를 대상으로 합니다.

Wang & Zhou(VLDB)의 Alternate Range 어드레싱 및 대칭 대합 매핑을 기반으로, 로컬리티를 유지하면서 높은 슬롯 활용도를 지원합니다. 에비クション 체인이 한계를 초과하면 역순으로 전체 교체 작업을 롤백하고 `Error::Full`을 반환하여, 이미 쓰인 키가 유실되지 않도록 보장합니다.

`Vf8`과 `Vf16`의 서로 다른 지문 폭을 제공하며, 모두 `unsafe`를 전혀 사용하지 않는 벡터 버킷 매칭 코어를 내장하고 있습니다. `no_std` 환경에서는 대상 플랫폼의 베이스라인 백엔드를 자동으로 사용합니다.

${ ./bench.md }

## 사용

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // 키 하나를 삭제하고, 나머지 이미 쓰인 키는 여전히 접근 가능합니다.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // 배치 쿼리는 사전 해시 값을 재사용하고 교차 벡터 매칭을 사용합니다.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16은 오경보율을 낮추며, 인터페이스는 Vf8과 대칭을 유지합니다.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## 인터페이스

`Vf8`과 `Vf16`은 대칭적인 메서드 집합을 제공합니다.

- `with_capacity(item_n)`: 대상 용량에 따라 버킷 배열을 할당하며, 용량이 0이거나 극히 작은 경계 상황을 자동으로 처리합니다.
- `insert_hash(hash)` / `insert_key(key)`: 사전 해시 값 또는 원본 키를 삽입합니다. 에비クション 한계를 초과하면 전체 롤백 후 `Error::Full`을 반환합니다.
- `contains_hash(hash)` / `contains_key(key)`: 주 버킷과 보조 버킷의 지문 슬롯을 병렬로 매칭합니다.
- `contains_batch(hash_li, out)`: 입력과 출력 슬라이스의 공통 접두어 길이를 기준으로 배치 조회를 수행합니다.
- `delete_hash(hash)` / `delete_key(key)`: 일치하는 지문 사본 하나를 제거하고 삭제 성공 여부를 반환합니다.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: 현재 상태와 지문 저장 오버헤드를 조회합니다.
- `clear()`: 모든 슬롯을 비우되, 이미 할당된 메모리는 유지합니다.

## 오류 유형

- `Error::Full`: 에비クション 상한에 도달하여 추가 삽입이 불가능하며, 모든 변경 사항은 롤백 완료되었습니다.
- `Error::CapacityOverflow`: 용량 계산 결과가 주솟기 가능한 메모리 범위를 초과했습니다.

## 기능 및 의존성

기본적으로 `std` 기능이 활성화되어 런타임 벡터 명령어 디스패치를 지원합니다. 기본 기능을 비활성화하면 `alloc`에만 의존합니다.

- [ihash](https://crates.io/crates/ihash): 원본 키 해시 계산.
- [fearless_simd](https://crates.io/crates/fearless_simd): 안전하고 포터블한 벡터 매칭.
