# nt_syntax

[NestedText](https://nestedtext.org)를 파싱할 때, 어법 토큰화, 들여쓰기 검증, 값 트리 구성을 여러 패스 스캔으로 나누면 다수의 힙 할당과 복사가 발생한다.

`nt_syntax`는 단일 패스 스캔 내에서 구문 검증, 제로-카피 값 트리 파싱, 라인 단위 스트리밍 스캔, 국제화 하위집합 추출을 모두 수행한다.

단일 라인 키와 값은 모두 입력 슬라이스를 직접 빌로우한다.

상위 계층의 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) 및 [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt)는 모두 이 구문 계층을 기반으로 합니다.

## 사용

예시 코드는 [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)를 참조하세요.

실행 명령: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText를 검증하고 파싱하여, 라인 번호가 포함된 i18n 하위집합 트리를 추출

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("비어 문서 아님");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## 인터페이스

### check

`pub fn check(src: &str) -> Result<()>`

단일 패스 구문 검증을 수행하며, 추가로 라인 내 bare CR을 거부하여 라인 단위 write-back 오정렬을 방지한다.

구문 오류가 하위집합 제한 오류보다 우선하며, 입력이 비합규할 때 bare CR 제한으로 오보고하지 않는다.

### validate

`pub fn validate(src: &str) -> Result<()>`

문서 구문만 검증하며, 컨테이너를 구성하지 않고 다중 라인 문자열도 결합하지 않는다.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

문서를 `Value`로 파싱한다. 빈 문서나 주석 및 빈 라인만 포함된 입력은 `None`을 반환한다.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

국제화 하위집합 트리를 파싱하고, 1부터 시작하는 라인 번호가 포함된 `Entry` 목록을 반환한다.

루트 딕셔너리, 중첩 딕셔너리, 단일 또는 다중 라인 문자열, 순수 문자열 목록을 지원한다.

하위집합을 초과하는 구문(최상위 비딕셔너리, 인라인 컬렉션, 다중 라인 키, 목록 중첩, 라인 내 bare CR)은 먼저 구문 검증을 완료한다.

그 다음 `SyntaxError::Unsupported`를 보고한다.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

먼저 `check`를 실행한 후 번역 가능한 값 세그먼트를 스캔하여 바이트 구간, 들여쓰기, 라인 구조, 텍스트를 반환하며, 빈 값은 항목을 생성하지 않는다.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

제로-카피로 단일 라인 `[...]` 또는 `{...}` 인라인 컬렉션을 `Value`로 파싱한다.

### line_iter 및 Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

비어있지 않고 주석이 아닌 `Line`을 스트리밍으로 생성:

- `line_no`: 라인 번호
- `start` / `end` / `after`: 현재 라인 시작/종료 오프셋 및 다음 라인 시작 바이트 오프셋
- `depth` / `rest`: 들여쓰기 공백 수 및 들여쓰기 제거 후 본문

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict`, `into_owned` 메서드를 제공한다.

### Entry 및 Node

`Entry<'a>`는 딕셔너리 키 `key`, 라인 번호 `line_no`, 값 노드 `node`를 기록한다.

`Node<'a>`는 `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)`, `Dict(Vec<Entry<'a>>)`을 구분한다.

### Item 및 Kind

`Item<'a>`는 바이트 구간 `span`, 들여쓰기 공백 수 `indent`, 라인 구조 `kind`, 텍스트 `text`를 저장한다.

`Kind<'a>`는 `Block`(`>` 다중 라인 블록), `List`(`-` 목록 항목), `Dict(&'a str)`(콜론이 있는 딕셔너리 태그)을 구분한다.

### render_inline, render_block 및 push_indent

write-back 프�리미티브:

- `render_inline(out, indent, tag, text)`: 단일 라인 태그와 값을 출력. `text`에 개행이 있거나 `key: val` 형태의 목록 항목이면 `>` 블록으로 변환
- `render_block(out, indent, text)`: 다중 라인 `>` 블록으로 출력, `\r\n`과 `\r`을 `\n`으로 통일
- `push_indent(out, indent)`: 선행 들여쓰기 공백을 일괄 작성

### SyntaxError 및 Result

`SyntaxError`는 구문 오류 `Line { line_no, msg }`와 하위집합 제한 `Unsupported { line_no, msg }`으로 구분된다.

`line`, `unsupported`, `is_unsupported`, `dup_key` 메서드를 제공한다.

`Result<T>`는 `Result<T, SyntaxError>`의 별칭이다.

## 의미론

- 상태 머신은 단일 패스 반복 동안 라인 분류, 들여쓰기 검증, 중복 키 검사, 트리 구성을 완료한다. `validate`는 동일한 상태 머신을 사용하지만 컨테이너를 할당하지 않는다
- 단일 라인 키와 값은 입력 슬라이스를 빌로우하며, 다중 라인 `>` 블록을 병합할 때만 문자열을 할당한다
- 공식 NestedText 테스트 스위트 148개 케이스가 모두 통과. 66개 UTF-8 케이스는 항목별 문구와 라인 번호를 대조하고, 2개 비-UTF-8 케이스는 디코딩 레벨에서 거부됨
- 중첩 깊이 상한 256, 초과 시 오류를 반환하며 호출 스레드 스택 오버플로우가 발생하지 않는다
- 빈 라인과 주석을 제거한 후, 동일한 들여쓰기의 인접 `>` 라인은 하나의 값으로 병합되며, `scan`의 `span`은 다중 라인 블록 전체를 포함한다
- `- <key>: <value>` 목록 인라인 매핑 확장 지원(키는 ASCII 알파벳, 숫자, `_`/`-`/`.`로 제한); `parse_tree` 및 `scan`은 해당 구문을 거부한다
