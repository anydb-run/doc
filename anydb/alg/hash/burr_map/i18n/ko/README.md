# burr_map

정적 읽기 전용 키-값 매핑용 Bumped Ribbon Retrieval(BuRR) 구현으로, 임의 비트 폭 값 저장(1~64비트), 정보 이론 하한에 근접한 공간 오버헤드, 정렬 요구 없이 제로-복사 뷰 제공, `fearless_simd` 기반 띠형 GF(2) 벡터화 내적 쿼리 지원.

${ ./bench.md }

## 기능

- 순수 `no_std` + `alloc` 구현으로 `unsafe` 코드 없음
- 다중 계층 띠형 선형 시스템과 버킷 오버플로우 임계값(bump threshold)을 사용하며, 마지막 항목은 정렬된 정밀 폴백 영역으로 유입되어 고유 키 집합의 성공적 구축을 보장
- 기록 값은 비트 폭 마스크에 따라 자동으로 절단되며, 미등록 키 조회 시 동일 비트 폭의 임의 값을 반환
- 엄격한 버전 번호 기반 직렬화 형식으로, 디코딩 시 마법 숫자·버전·비트 폭·레이아웃·패딩 비트·트레일링 중복을 전체 검증하며, 임의 정렬 바이트 슬라이스에 대한 제로-복사 빌리기 지원
- 일반 바이트 정렬 비트 폭(8, 16, 32, 64비트)에 대해 분기 없는 SIMD 내적 및 4-way 인터리브 배치 쿼리 제공, `no_std` 환경에서는 컴파일 타임 기준 벡터 수준으로 폴백

## 사용 예시

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8비트 값 폭으로 정적 읽기 전용 매핑 구축
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // 직렬화 후 제로-복사 뷰를 빌려 직접 조회
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## 인터페이스 설명

### BurrMap

- `from_pairs`: 사전 해싱된 `(hash, val)` 쌍으로 매핑 구축, 중복 해시 및 범위 이탈 비트 폭 거부
- `from_key_vals`: `ihash::hash64`로 바이트 키 해싱 후 매핑 구축
- `get_hash` / `get_key`: 단일 키 조회
- `get_batch`: 배치 해시 조회, 입력·출력 슬라이스의 공통 접두사 기록
- `len` / `is_empty` / `bits`: 키 수, 비어 있는지 여부, 값 비트 폭 반환
- `bytes` / `overhead_ratio`: 전체 직렬화 바이트 수와 이상적 하한 대비 추가 공간 비율 반환
- `to_bytes` / `from_bytes`: 엄격 검증 바이너리 형식의 인코딩 및 디코딩
- `as_ref`: 제로-복사 뷰 `BurrMapRef`로 빌리

### BurrMapRef

- `from_bytes`: 힙 할당 없이 바이트 슬라이스 검증 후 빌리기, 정렬 요구 없음
- `get_hash` / `get_key` / `get_batch`: `BurrMap`과 동일한 조회 인터페이스
- `len` / `is_empty` / `bits`: 키 수, 비어 있는지 여부, 값 비트 폭 반환

### Error

- `DuplicateKey`: 입력에 중복 키 해시 존재
- `InvalidBits`: 값 비트 폭이 `1..=64` 범위 아님
- `InvalidFormat`: 마법 숫자, 버전, 예약 플래그, 패딩 비트 또는 트레일링 바이트 불법
- `Truncated`: 입력 버퍼 조기 종료
- `InvalidLayout`: 헤더, 계층 매개변수 또는 폴백 영역 제약 위반

## 관련 의존성

- [ihash](https://crates.io/crates/ihash): 결정론적 고속 64비트 비암호화 해시
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe` 없는 크로스 플랫폼 SIMD 추상화
