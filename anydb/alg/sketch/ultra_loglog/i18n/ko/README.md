# ultra_loglog

`no_std`와 `alloc`를 지원하는 UltraLogLog 카디널리티 추정 라이브러리로서, Otmar Ertl이 VLDB 2024에서 제안한 8비트 레지스터 인코딩과 닫힌 형식 FGRA 추정기를 구현합니다.

[fearless_simd](https://crates.io/crates/fearless_simd)로 레지스터 병합을 벡터화하여 가속하고, [libm](https://crates.io/crates/libm)으로 표준 라이브러리 없는 수학 연산을 제공하며, [ihash](https://crates.io/crates/ihash)로 기본 바이트 해시를 제공합니다.

## 성능 벤치마크

Apple Silicon 릴리스 빌드에서 벤치마크를 실행한 실측 결과는 다음과 같습니다.

병합 처리량(벡터화 및 스칼라 참조 구현 비교):

- `p=10`(1024바이트 레지스터): 벡터화 `91.5 ns`(`11.19 GB/s`), 스칼라 `941.9 ns`, 가속 `10.30x`
- `p=12`(4096바이트 레지스터): 벡터화 `370.9 ns`(`11.04 GB/s`), 스칼라 `4150.9 ns`, 가속 `11.19x`
- `p=14`(16384바이트 레지스터): 벡터화 `1488.4 ns`(`11.01 GB/s`), 스칼라 `26190.1 ns`, 가속 `17.60x`

단일 및 4-웨이 언롤 배치 삽입 처리량(100만 회 랜덤 64비트 해시):

- `p=10`: 단일 `1.75 ns/op`(`570.5 M/s`), 배치 `1.59 ns/op`(`630.5 M/s`)
- `p=12`: 단일 `2.32 ns/op`(`431.2 M/s`), 배치 `2.16 ns/op`(`463.4 M/s`)
- `p=14`: 단일 `3.79 ns/op`(`263.6 M/s`), 배치 `3.44 ns/op`(`290.7 M/s`)

정밀도 벤치마크(카디널리티 `100000`, 256개 독립 실험):

- `p=10`(메모리 1024바이트): 평균 편차 `-0.034%`, 실측 상대 표준 오차 `2.304%`, 이론값 `2.444%`, 동일 메모리 HyperLogLog 이론값 `3.250%`
- `p=12`(메모리 4096바이트): 평균 편차 `-0.162%`, 실측 상대 표준 오차 `1.200%`, 이론값 `1.222%`, 동일 메모리 HyperLogLog 이론값 `1.625%`

## 특성

- 정밀도 파라미터 범위는 `4..=20`으로 제한되며, 범위 초과 또는 정밀도 불일치 시 명시적으로 에러를 반환
- 1바이트 레지스터는 `(k << 2) | h`로 인코딩되며, `0`은 빈 슬롯을 나타내고, 상위 6비트는 주 순위를, 하위 2비트는 보조 히스토리 비트를 기록
- 삽입과 병합은 동일한 레지스터 전이 규칙을 사용하며, 교환법칙, 결합법칙, 멱등성을 만족
- 병합 코어는 분기 없는 벡터 명령으로 구현되어 스칼라 참조 구현과 바이트 단위로 동등
- 매직 넘버, 버전, 예약 필드 및 레지스터 유효성 검증을 내장한 직렬화 포맷으로, 제로카피 빌로우 뷰를 통한 직접 추정을 지원
- 순수 안전 Rust 구현, `unsafe` 없음

## 사용 예시

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // 두 개의 독립 스케치에 겹치는 키 집합을 삽입합니다.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // 벡터화된 레지스터 병합을 사용합니다.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // 직렬화한 후 제로카피 빌로우 뷰로 검증 및 읽기를 수행합니다.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## 인터페이스 설명

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: 정밀도 한계 및 직렬화 헤더 길이 상수
- `UltraLogLog`: 가변 카디널리티 추정 스케치로, `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`를 제공
- `UltraLogLogRef`: 직렬화 바이트 기반 제로카피 읽기 전용 뷰로, `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`를 제공
- `merge_bytes`: 벡터 명령 기반 인플레이스 레지스터 바이트 병합 함수
- `merge_bytes_scalar`, `merge_reg_scalar`: 스칼라 참조 병합 함수로, 동등성 검증 및 비교 벤치마크에 사용
- `Error`: 파라미터 검증, 병합 및 역직렬화 실패 시 반환되는 에러 열거형으로, `Display`와 `core::error::Error`를 구현
