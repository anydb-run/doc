# phonetic_code

零外部依赖的 `no_std` 古典语音编码算法库，规则与输出顺序全面对齐 PostgreSQL `contrib/fuzzystrmatch`，包含 Soundex、单码 Metaphone、Double Metaphone 与 Daitch-Mokotoff 六位语音码。

- [特性](#特性)
- [使用示例](#使用示例)
- [接口说明](#接口说明)

## 特性

- 零外部依赖、零 `unsafe` 代码，仅需 `core` 与 `alloc`
- `soundex` 返回四字节编码；无 ASCII 字母时返回四个零字节，行为与 PostgreSQL 一致
- `soundex_difference` 统计两个 Soundex 编码按位相同的数量（`0..=4`）
- `metaphone` 严格校验输入与输出长度的 255 字节上限，通过 `PhoneticErr` 返回错误
- `double_metaphone` 按 UTF-8 字符解码 `Ç`/`ç` 与 `Ñ`/`ñ` 并消除非拉丁首字节碰撞，返回四字节主码与可选的不同备选码
- `daitch_mokotoff` 基于首字节分桶规则切片并按 PostgreSQL 树遍历顺序输出全部六位语音码

## 使用示例

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // 计算四字节 Soundex 编码与按位相似度。
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // 计算单码 Metaphone，并校验 255 字节与非零输出限制。
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // 计算 Double Metaphone 主码、可选备选码及 UTF-8 规范化效果。
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // 按 PostgreSQL 顺序输出六位 Daitch-Mokotoff 语音码。
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## 接口说明

- `soundex(input: &str) -> [u8; 4]`：生成四字节 Soundex 编码（无 ASCII 字母时返回 `[0; 4]`）
- `soundex_difference(left: &str, right: &str) -> u8`：计算两个 Soundex 编码的相同位置数（`0..=4`）
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：生成单码 Metaphone，限制输入与输出不超过 255 字节
- `double_metaphone(input: &str) -> (String, Option<String>)`：生成四字节主码与可选的不同备选码
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：按 PostgreSQL 顺序生成全部六位 Daitch-Mokotoff 语音码
- `PhoneticErr`：错误枚举，包含 `InputTooLong`、`OutputTooLong` 与 `ZeroOutputLen`，实现 `Display` 与 `core::error::Error`
