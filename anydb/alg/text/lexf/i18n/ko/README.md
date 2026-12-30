# lexf

전체 텍스트 검색에서 사용자가 `cut`을 검색하면 `cutting`이 매칭되고, `数据库`을 검색하면 `數據庫`가 매칭되며, `1000.5`를 검색하면 `1,000.50`이 매칭되길 원합니다.

`lexf`는 분사된 각 단어를 여러 검색 형태로 확장합니다: 먼저 정규화된 원형을 제시한 뒤 어근과 변형을 제시합니다.

인덱스 생성과 검색은 동일한 규칙으로 확장하므로 양쪽이 자연스럽게 일치하며, 굴절 형태 간·번체/간체 간·표기 형식 간에서도 모두 결과를 반환할 수 있습니다.

규칙은 모두 알고리즘과 내장 코드 테이블에 기반하며, 사전이나 모델을 로드하지 않고 외부 의존성이 없으며 `unsafe`를 포함하지 않습니다.

설계상 [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md)의 `CutMode::Search` 분어 결과와 함께 사용하도록 하며, 출력은 PostgreSQL 호환 전체 텍스트 인덱스에 직접 기록할 수 있습니다.

## 사용

```rust
//! 검색 단어를 정규화된 형태와 어간으로 확장

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // 인덱스 측: 각 단어에 대해 원형 및 어근·변형을 제시
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("데이터베이스", cfg), ["데이터베이스", "데이터베이스"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // 검색 측: 접두사 검색과 정확 구문은 어간을 추출하지 않음
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut과 함께: 전체 텍스트를 한 번 언어 감지하고, 모든 단어가 동일한 버퍼 집합을 재사용
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

출력:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## 확장 규칙

모든 단어에 대해 먼저 공통 정규화를 수행합니다: 소문자 변환, 전각 문자를 반각으로, 각 문자 체계의 10진수를 ASCII 숫자로, 곡선 따옴표·다양한 하이픈·공백 통일, 결합 부가 기호 제거.

이 후 단어에 포함된 문자 체계별로 처리를 분기합니다:

| 문자 체계 | 정규화 | 어간 |
|---|---|---|
| 라틴 알파벳 | 다이어크리틱 제거(`café` → `cafe`); 독일어 이중 문자 표기(`häuser` → `haeuser`); 하이픈으로 연결된 두 부분의 단어 병합(`e-mail` → `email`) | 영어는 Snowball Porter2에 표제어 추출 추가(`studies` → `study`); 독일어, 프랑스어, 스페인어, 포르투갈어, 이탈리아어, 네덜란드어, 스웨덴어, 터키어는 간소화된 Snowball 규칙 사용 |
| 한자 | 번체→간체(OpenCC 코드 테이블) | 없음 |
| 일본 가나 | 반각 카타카나를 전각으로, 카타카나를 히라가나로 변환 | 공손체 및 활용 어미 제거(`ます`·`ました` 등) |
| 한글 | 없음 | 조사 및 어미 제거(`를`·`에서` 등) |
| 키릴 문자 | `ё` → `е` | Snowball 러시아어 |
| 아랍 문자 | 모음 부호 제거, alef·taa marbuta 등 변형 통일 | Light10 접두·접미사 제거 |
| 그리스 문자 | 강세 부호 제거, `ς` → `σ` | 일반 굴절 접미사 |

숫자와 알파벳-숫자 혼합 단어는 별도 처리:

- 순수 숫자: 천 단위 콤마 제거(콤마 뒤가 모두 3자리씩인 경우만, `3,14`는 영향 없음), 소수점 뒤 끝자리 0 제거.
- 알파벳-숫자 혼합(`gpt-4o`·`v1.2.0`): 정규화만 수행, 어간 추출 없음.

하이픈이 포함된 라틴 단어는 어간을 추출하지 않음.

## 인터페이스

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

단어를 확장할 때 각 형태가 생성될 때마다 `emit`을 한 번 호출합니다.

출력 순서는 고정: 정규화된 원형이 먼저, 그 다음 정규화된 변형, 마지막으로 어간입니다.

출력은 중복 제거되어 있으며, 빈 형태는 출력하지 않고 `cfg.max_form`개까지 출력합니다.

양쪽 끝 공백은 무시되며, 공백 단어는 어떤 형태도 출력하지 않습니다.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each`의 편리한 버전으로, 결과를 `Vec<String>`으로 수집합니다.

매 호출마다 새 버퍼를 생성하며, 배치 처리 시에는 `expand_each`를 사용합니다.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: 언어 힌트, 기본값 `LangHint::Auto`. 한자·가나·한글 등은 문자 자체로 처리 방식이 결정되며, 이 필드는 주로 라틴 문자 단어가 어느 언어의 어간 규칙을 사용하는지에 영향을 줍니다.
- `max_form`: 단어별 최대 출력 형태 수, 기본값 `DEFAULT_MAX_FORM`(6). 0이면 출력하지 않음.
- `mode`: 확장 깊이, 기본값 `Mode::NormAndStem`.

`lang`이 `Auto`일 때, 라틴 알파벳 단어는 각 단어 자체의 다이어크리틱에 따라 단어별로 언어를 판단하며, 다이어크리틱이 없으면 영어로 처리합니다.

`lang`이 중국어·일본어 등 비라틴 언어로 지정되면, 포함된 라틴 문자 단어는 영어로 처리합니다.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: 정규화만 수행. 접두사 검색(예: `'cutin':*`)과 정확 구문에 사용하며, 어간이 접두사를 변경하는 것을 방지합니다.
- `NormAndStem`: 정규화 + 어간, 인덱스 생성과 일반 검색에 사용.

### Scratch

```rust
pub struct Scratch
```

재사용 가능한 작업 버퍼.

루프에서 동일한 `Scratch`를 반복해서 전달하면 각 단어 처리 시 힙 메모리를 추가로 할당하지 않습니다.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

언어 힌트.

`LangHint::from_code`는 ISO 코드 또는 PostgreSQL 전체 텍스트 검색 구성명을 수신하며, 대소문자를 구분하지 않습니다(예: `"de"`, `"German"`). 식별하지 못하면 `None`을 반환합니다.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

텍스트의 주요 언어를 감지하며, 문서 전체를 한 번 감지한 후 결과를 `LexConfig::lang`에 넣는 용도로 적합합니다.

비라틴 문자는 문자가 속한 Unicode 블록별로 카운트하여 가장 많은 것을 선택합니다. 가나 비율이 충분히 높으면 같은 구문의 한자를 일본어로 계산합니다.

라틴 문자는 언어 고유의 다이어크리틱과 Snowball 불용어 목록에서 각 언어에만 있는 기능어를 결합하여 점수를 매깁니다.

지원되는 문자 체계의 문자가 포함되지 않으면 `LangHint::Other`를, 라틴 문자를 구분할 수 없으면 `LangHint::En`을 반환합니다.
