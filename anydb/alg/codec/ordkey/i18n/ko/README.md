# ordkey

스토리지 엔진·인덱스 계층·객체 메타데이터를 위한 순서 보존 전단사 튜플 키 인코딩 라이브러리로, `no_std` 및 순수 안전 Rust를 지원합니다. [fearless_simd](https://crates.io/crates/fearless_simd)를 활용하여 제로바이트 스캔 및 비트 반전을 가속합니다.

단사성, 무접두성, 엄격한 순서 보존 동형성을 만족하며, 임의의 튜플 연결은 유일하게 가역 디코딩 가능합니다. 휴리스틱 구분자나 절단 추측을 포함하지 않습니다.

## 기능

- 고정폭 수치 전체순서 매핑: 부호없는 정수, 부호 비트 반전 부호 정수, IEEE-754 전체순서 부동소수, 불리언 값을 지원하며, 비트 반전 엄격한 내림차순 변형도 제공합니다
- 가변 길이 바이트 제로 이스케이프 인코딩: 오름차순에서 `0x00`을 `0x00 0xFF`로 이스케이프하고 `0x00 0x00`으로 종결합니다. 제로바이트가 없는 일반 입력은 2바이트 오버헤드만 추가되며, 내림차순은 이에 대한 정확한 비트 보수입니다
- 정확한 접두사 상한: `prefix_end`와 `bytes_prefix_bounds`가 최소 상호배제 상한을 계산하며, 모든 바이트가 `0xFF`인 입력은 명시적으로 `None`을 반환하여 침묵 래핑을 방지합니다.
- 엄격한 규격 디코딩: `KeyCursor`와 바이트 디코더는 절단, 불법 이스케이프, 불법 불리언 값, 말단 잔여 바이트를 거부합니다
- `unsafe` 제로 구현으로, `no_std`에 `alloc`을 추가한 환경에서 실행 가능합니다

## 사용 예시

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // 복합 객체 버전 튜플 인코딩: (도메인 레이블, 버킷 번호, 객체 키, 내림차순 타임스탬프).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // 정확한 반개방 접두사 구간을 계산하여 구분자 접기 점프 스캔을 지원합니다.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## 인터페이스 설명

- `KeyEncoder`: 연쇄 튜플 인코더로, 기본 타입의 오름차순 및 내림차순 변형, 종결 바이트 문자열, 미종결 접두사 작성을 지원합니다
- `KeySink`: 인코더 출력 추상화로, 기본 구현은 `Vec<u8>`입니다
- `KeyCursor`: 제로복사 순차 디코더로, `finish`는 말단 잔여 바이트가 없는지 엄격하게 검증합니다
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: 독립적 바이트 필드 인코딩/디코딩 함수
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: 정확한 반열린 접두사 상한, 제자리 증분, 직접 후계, 구간 계산 함수
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: 고정 길이 스택 배열 제로할당 인코딩/디코딩 함수
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: 벡터화 바이트 스캔 및 비트 반전 보조 함수
- `Error`: 인코딩 및 디코딩 오류 열거형으로, `Display`와 `core::error::Error`를 구현합니다
