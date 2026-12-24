# anydb_int

anydb 엔진이 공유하는 고정 너비 정수 코어입니다.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`을 포괄합니다. 모든 연산은 검사됩니다: 오버플로, 0으로 나누기, 유효하지 않은 시프트가 각각 다른 오류를 반환합니다.

래퍼 타입 이름은 비트 너비로 명명됩니다. `Int16`은 16비트 부호 있는 정수를 나타냅니다. SQL 방언에서는 `int2`, `int4`, `int8`이 바이트 수로 명명되므로, 본 모듈의 비트 너비 명명 방식과 다릅니다 — 계층 간 매핑 시 이 차이점에 유의해야 합니다.

외부 런타임 종속성이 없으며 `#![no_std]`로 빌드됩니다. 10진수 포맷팅은 스택 버퍼를 사용하며, 출력 대상은 호출 측에서 지정합니다.

## 사용법

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // 오버플로 시 None을 반환합니다. try_*는 구체적인 오류 원인을 보존합니다.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 바이너리 인코딩/디코딩은 고정 너비 빅 엔디안 형식을 사용합니다.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 10진수 텍스트는 Display를 통해 출력되며, 내부적으로 스택 버퍼를 재사용합니다.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: 10가지 너비에서 공통으로 사용하는 검사 기반 산술 연산, 비트 연산, 시프트 연산 및 텍스트/바이너리 인코딩·디코딩.
- `checked_*`: 오버플로 또는 0으로 나누기 시 `None`을 반환하며, 표준 라이브러리 동작과 일치합니다.
- `try_*`: 덧셈, 뺄셈, 곱셈, 나눗셈, 나머지 연산 시 `ExtIntError`를 반환하며 `OutOfRange`와 `DivisionByZero`를 구분합니다.
- `parse_text`: 10진수 파싱으로 선택적 부호를 지원합니다. 부호 없는 타입은 음수 부호를 거부하며, 앞뒤의 ASCII 공백은 무시됩니다.
- `ExtIntError`: `InvalidInput`(잘못된 형식의 텍스트), `OutOfRange`(범위 초과), `DivisionByZero`(0으로 나누기), `InvalidShift`(유효하지 않은 시프트), `BufferTooSmall`(목표 버퍼가 너무 작음).
- `encode_be` / `decode_be`: 고정 너비 빅 엔디안 바이트 인코딩/디코딩. 길이 불일치 시 오류를 반환합니다.
- `encode_memcmp` / `decode_memcmp`: 순서를 보존하는 빅 엔디안 인코딩으로, 인덱스 키 및 유사한 시나리오에 재사용할 수 있습니다.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: 너비 간 변환. 범위 초과 시 `OutOfRange`를 반환합니다.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: 구체적인 타입들입니다.
