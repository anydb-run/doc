# serde_nt

[NestedText](https://nestedtext.org)는 구성 파일과 사람이 편집하는 텍스트를 대상으로 한다.

[serde](https://serde.rs) 생태계와 연동할 때 중간 트리를 먼저 구성한 뒤 변환하면 힙 할당과 복사 오버헤드가 증가한다.

`serde_nt`는 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax)를 기반으로 스트리밍 역직렬화 및 직렬화를 제공합니다.

역직렬화는 제로 카피로 `&str`과 `Cow<str>`을 빌려올 수 있으며, 리프 값은 문자열에 따라 숫자, 불리언, 문자, 열거형으로 매핑된다.

## 사용

데모 코드는 [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)를 참조하세요.

실행 명령:`cargo run -p serde_nt --example conf`

```rust
//! NestedText를 구조체로 역직렬화한 다음 텍스트로 다시 직렬화한다

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## 인터페이스

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

한 번 통과하는 스트리밍 방식으로 NestedText 텍스트를 `T`로 역직렬화하며, 중간 트리를 구축하지 않고 `&str` 또는 `Cow<'_, str>`을 직접 빌려올 수 있다.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

이미 파싱된 `nt_syntax::Value` 값 트리에서 `T`로 역직렬화한다.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

한 번 통과하는 스트리밍 방식으로 NestedText 텍스트로 직렬화하며, 중간 `Value` 트리를 할당하지 않고 출력 끝에 줄바꿈이 붙는다.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T`를 소유권을 가진 `nt_syntax::Value<'static>`으로 직렬화한다.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` 값 트리를 텍스트로 다시 쓰며, 레이아웃 규칙은 `to_string`과 동일하다.

### Error와 Result

`Error`에는 `Syntax(nt_syntax::SyntaxError)`와 `Msg(String)`이 포함되며, `Error::msg`로 의미 오류를 생성할 수 있다.

`Result<T>`는 `Result<T, Error>`의 별칭이다.

## 타입 매핑

- 문자열은 그대로 매핑된다; 숫자, 불리언(`true`/`yes`와 `false`/`no`, 대소문자 구분 없음), `char` 및 `FromStr` 타입은 문자열로 파싱된다
- `Option<T>`: 빈 값은 `None`에 해당하고, 비어 있지 않은 값은 `Some`에 해당한다
- 리스트, 튜플, 매핑, 구조체는 NestedText 리스트와 딕셔너리에 대응한다
- 열거형은 문자열 또는 단일 키 딕셔너리에 대응하며, 단위 변형과 데이터가 있는 변형을 지원한다
- `#[serde(untagged)]`와 `#[serde(borrow)]`를 지원한다; 차용 역직렬화는 제로 카피이다

## 쓰기 규칙

- 들여쓰기는 2칸으로 고정된다; 줄바꿈 또는 앞뒤 공백을 포함하는 문자열은 `>` 여러 줄 블록으로 쓴다
- 한 줄로 쓸 수 없는 키( `: `, 앞뒤 공백, 줄바꿈을 포함하거나 구문 유도 문자로 시작)는 `: ` 여러 줄 키로 다시 작성한다
- 빈 리스트는 `[]`로, 빈 딕셔너리는 `{}`로, 빈 문자열은 `key:`로 쓴다
- `\r\n`과 맨 `\r`은 통일하여 `\n`으로 쓴다

## 오류

NestedText에는 스키마 제약이 없으며, 구문 오류는 줄 단위로 보고된다.

문구는 공식 구현과 글자 단위로 일치한다, 예: `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str`과 `from_value`의 타입 불일치는 `Error::Msg`로 분류되며, 줄 번호를 포함하지 않는다.

## 성능

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) 실측: 중첩 딕셔너리 200개, `aarch64`, `--profile bench` 기준, 작업별 소요 시간 및 힙 할당 횟수.

| 작업             | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | 할당 횟수       |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| 구문 검증        | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| 값 트리로 파싱   | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| 역직렬화（소유） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| 역직렬화（대차） | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| 직렬화           | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## 제한

- 바이트 배열은 지원하지 않는다, NestedText에는 바이너리 타입이 없다
- 딕셔너리 키는 반드시 문자열로 직렬화해야 하며, 리스트나 딕셔너리를 키로 사용하면 오류가 발생한다

적합성 테스트는 공식 테스트 세트의 148개 케이스를 커버하며, 유효한 문서를 다시 쓴 후 재파싱해도 값 트리가 변하지 않는다.

오류 문구와 줄 번호의 글자 단위 비교는 `nt_syntax` 테스트를 참조한다.
