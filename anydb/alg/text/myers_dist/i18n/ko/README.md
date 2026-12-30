# myers_dist

`no_std`를 지원하는 Myers 비트 병렬 편집 거리 및 Ukkonen 밴드 기반 가중 Levenshtein 거리 라이브러리로, [fearless_simd](https://crates.io/crates/fearless_simd) 기반의 공유 접두사/접미사 제거를 내장합니다.

단일 비용 시나리오에서는 Myers 비트 병렬 경로를, 음이 아닌 사용자 정의 가중치 및 임계값 절단 시나리오에서는 Ukkonen 비대칭 밴드 동적 계획법을 사용합니다. 의미론은 PostgreSQL의 `levenshtein` 및 `levenshtein_less_equal`과 일치합니다.

## 성능 평가

평가 환경은 Apple M2 Max이며, `bench` 구성 파일(전체 링크 시 최적화)을 사용하여 실측했으며, 모든 경로 검증 지문이 일치합니다.

- ASCII 길이 16: Myers 63.12 ns, 스칼라 동적 계획법 250.68 ns（3.97배 가속）
- ASCII 길이 64: Myers 277.41 ns, 스칼라 동적 계획법 3581.13 ns（12.91배 가속）
- ASCII 길이 128: Myers 857.79 ns, 스칼라 동적 계획법 18604.90 ns（21.69배 가속）
- ASCII 길이 255: Myers 2176.60 ns, 스칼라 동적 계획법 69448.55 ns（31.91배 가속）
- Unicode 길이 16: 문자 슬라이스 80.02 ns, 문자열 122.71 ns, 스칼라 동적 계획법 337.07 ns（4.21배 가속）
- Unicode 길이 64: 문자 슬라이스 369.12 ns, 문자열 650.58 ns, 스칼라 동적 계획법 4393.22 ns（11.90배 가속）
- Unicode 길이 128: 문자 슬라이스 1620.96 ns, 문자열 1163.87 ns, 스칼라 동적 계획법 18795.30 ns（11.60배 가속）
- Unicode 길이 255: 문자 슬라이스 3309.11 ns, 문자열 4949.59 ns, 스칼라 동적 계획법 72872.69 ns（22.02배 가속）
- 공유 접두사 256바이트（240번째 위치에서 불일치）: 벡터 경로 6.69 ns, 스칼라 경로 95.93 ns（14.33배 가속）

## 기능

- 공유 접두사 및 공유 접미사는 먼저 SIMD로 제거하고, UTF-8 문자열은 문자 경계에 맞춰 수렴하여 핵심 계산 길이를 줄입니다
- 단일 비용에는 Myers 비트 병렬 알고리즘을 사용합니다. 짧은 입력은 단일 바이트 경로를, 중간 길이의 입력은 스택 기반 다중 바이트 블록을, 매우 긴 입력은 `alloc`이 활성화된 경우 힙 할당으로 회귀합니다
- 임의의 음이 아닌 삽입/삭제/치환 가중치 및 임계값 절단을 지원하며, 실제 대각선 오프셋에 따라 대역폭을 제한하고 0 비용 및 비대칭 가중치를 올바르게 처리합니다
- 순수한 안전 Rust 구현으로 `unsafe`를 전혀 사용하지 않으며, `alloc`을 비활성화해도 스택 용량 내에서 할당 없이 실행할 수 있습니다

## 사용 예시

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // 단일 비용 바이트 편집 거리（Myers 비트 병렬）.
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD 공유 접두사 및 공유 접미사 길이.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 문자열 Unicode 편집 거리.
  let d_uni = try_edit_str("중문 테스트 접두사_갑을병_접미사", "중문 테스트 접두사_갑정병무_접미사").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL 의미론과 정렬된 가중 Levenshtein 거리.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // 음수 가중치 거부.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## 인터페이스 설명

- `Cost`: 음이 아닌 연산 가중치 구조체로, `ins`, `del`, `sub` 필드 및 `UNIT`, `new`, `try_new`, `is_unit`을 포함합니다
- `Error`: 오류 열거형으로, `NegativeCost`, `InputTooLong`, `Overflow`를 포함하며 `Display` 및 `core::error::Error`를 구현합니다
- `edit_bytes`: 단일 비용 바이트 슬라이스 편집 거리（`alloc` 기능 활성화 필요）
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: 오류를 반환할 수 있는 단일 비용 편집 거리로, 할당 없는 `no_std` 호출을 지원합니다
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: 임의의 음이 아닌 가중치 하의 정확한 가중 편집 거리
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: 임계값 절단이 적용된 가중 편집 거리로, `min(distance, max_d + 1)`을 반환합니다
- `common_prefix_len`, `common_suffix_len`: 벡터 명령어를 기반으로 최장 공유 바이트 접두사 및 접미사 길이를 계산합니다
