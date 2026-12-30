# 字节通配符匹配

直接匹配任意字节串，包括零字节和无效的 UTF-8，不需要字符解码。适合键过滤、主机规则和 SQL 的 `LIKE` 判断。匹配覆盖整个输入，全程不分配内存。

## 字节通配符

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` 区分大小写。`*` 匹配任意长度，`?` 匹配一个字节。`[a-z]` 与 `[z-a]` 表示相同区间，开头的 `^` 对集合取反。反斜杠转义下一个字节，没有闭合的左方括号按字面匹配。

## SQL 的 LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % 匹配任意多个字符，_ 匹配一个字符而不是一个字节。
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // 只折叠英文字母的大小写。
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' 把紧跟其后的百分号转成字面量。
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // 模式不能以转义字符结尾。
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`：区分大小写，默认用反斜杠转义。
- `like_match_ci`：不区分英文字母的大小写，默认用反斜杠转义。
- `like_match_with`：自定义转义字符，传 `None` 关闭转义，用 `Fold::Ascii` 折叠英文字母。

`_` 按 Unicode 码点计数，一个汉字或一个表情各占一个 `_`。转义判断先于通配符，所以 `ESCAPE '%'` 能匹配字面的百分号。需要完整的 Unicode 大小写折叠时，先把两端转成小写，再用 `like_match`。

## 取舍

`LIKE` 只保留最后一个 `%` 的回退位置，回退只向后推进。模式固定时耗时随文本长度线性增长，最坏不超过文本长度乘以模式长度。开头的字面量用一次切片比较，`%` 之后区分大小写的连续字面量用一次字符搜索定位。

字节通配符同样只记录最后一个可变长度通配符的位置，但回退可能重复比较模式后缀，长模式和重复输入会增加耗时。

两者都面向短模式和短文本。同一个模式要在很长的文本上反复匹配时，应改用倒排索引或预编译的正则表达式。
