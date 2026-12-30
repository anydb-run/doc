# 位元組萬用字元配對

直接配對任意位元組字串，包含零位元組與無效的 UTF-8，不需要字元解碼。適用於鍵篩選、主機規則與 SQL 的 `LIKE` 判斷。配對會涵蓋整個輸入，全程不配置記憶體。

## 位元組萬用字元

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` 會區分大小寫。`*` 配對任意長度，`?` 配對一個位元組。`[a-z]` 與 `[z-a]` 表示相同的範圍，開頭的 `^` 會對集合進行反轉。反斜線會轉義下一個位元組，未閉合的左方括號會視為字面配對。

## SQL 的 LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % 配對任意個數的字元，_ 配對一個字元而非一個位元組。
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // 僅折疊英文字母的大小寫。
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' 會將緊隨其後的百分號轉成字面量。
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // 模式結尾不能是轉義字元。
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`：區分大小寫，預設使用反斜線進行轉義。
- `like_match_ci`：不區分英文字母的大小寫，預設使用反斜線進行轉義。
- `like_match_with`：可自訂轉義字元，傳入 `None` 會關閉轉義，使用 `Fold::Ascii` 會折疊英文字母。

`_` 會以 Unicode 碼點計數，一個中文字或一個表情符號各佔一個 `_`。轉義判斷會先於萬用字元執行，因此 `ESCAPE '%'` 能配對字面意義的百分號。若需要完整的 Unicode 大小寫折疊，請先將兩端轉成小寫，再使用 `like_match`。

## 取捨

`LIKE` 只會保留最後一個 `%` 的回溯位置，回溯只會向後推進。當模式固定時，耗時會隨文字長度線性增長，最壞情況下不會超過文字長度乘以模式長度。開頭的字面量會以一次切片比較處理，`%` 之後區分大小寫的連續字面量則會以一次字元搜尋來定位。

位元組萬用字元同樣只會記錄最後一個可變長度萬用字元的位置，但回溯時可能會重複比較模式的後綴，長模式與重複輸入會增加耗時。

兩者都適用於短模式與短文字。若要針對同一個模式在極長的文字上反覆配對，應改用倒排索引或預編譯的正規表示式。
