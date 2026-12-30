# phonetic_code

외부 종속성 0개, `no_std` 고전 음운 인코딩 알고리즘 라이브러리로, 규칙 및 출력 순서가 PostgreSQL `contrib/fuzzystrmatch`와 완전히 일치하며 Soundex, 단일 코드 Metaphone, Double Metaphone 및 Daitch-Mokotoff 6자리 음운 코드를 포함합니다.

- [특성](#특성)
- [사용 예제](#사용-예제)
- [인터페이스 설명](#인터페이스-설명)

## 특성

- 외부 종속성 0개, `unsafe` 코드 0개, `core`와 `alloc`만 필요
- `soundex`는 4바이트 인코딩을 반환하며, ASCII 문자가 없으면 네 개의 영 바이트를 반환하여 PostgreSQL과 동일한 동작을 수행
- `soundex_difference`는 두 Soundex 인코딩이 비트 단위로 동일한 위치의 수를 계산(`0..=4`)
- `metaphone`은 입력 및 출력 길이의 255바이트 상한을 엄격히 검증하고 `PhoneticErr`를 통해 오류를 반환
- `double_metaphone`은 UTF-8 문자 기준으로 `Ç`/`ç`와 `Ñ`/`ñ`을 디코딩하고 비라틴 첫 바이트 충돌을 해소하며, 4바이트 주 코드와 선택 가능한 상이한 대안 코드를 반환
- `daitch_mokotoff`은 첫 바이트 버킷 분할 규칙에 따라 슬라이싱하고 PostgreSQL 트리 순회 순서로 모든 6자리 음운 코드를 출력

## 사용 예제

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // 4바이트 Soundex 인코딩 및 비트별 유사도 계산.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // 단일 코드 Metaphone 계산 및 255바이트, 비영 출력 제한 검증.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone 주 코드, 선택적 대안 코드 및 UTF-8 정규화 효과 계산.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("안녕"), (String::new(), None));

  // PostgreSQL 순서대로 6자리 Daitch-Mokotoff 음운 코드 출력.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## 인터페이스 설명

- `soundex(input: &str) -> [u8; 4]`: 4바이트 Soundex 인코딩 생성 (ASCII 문자가 없으면 `[0; 4]` 반환)
- `soundex_difference(left: &str, right: &str) -> u8`: 두 Soundex 인코딩의 동일 위치 수 계산(`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: 단일 코드 Metaphone 생성, 입력 및 출력을 255바이트 이내로 제한
- `double_metaphone(input: &str) -> (String, Option<String>)`: 4바이트 주 코드와 선택 가능한 상이한 대안 코드 생성
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL 순서대로 모든 6자리 Daitch-Mokotoff 음운 코드 생성
- `PhoneticErr`: `InputTooLong`, `OutputTooLong`, `ZeroOutputLen`을 포함하는 오류 열거형, `Display` 및 `core::error::Error` 구현
