# lexf

Trong tìm kiếm toàn văn, người dùng tìm `cut` kỳ vọng khớp `cutting`, tìm `数据库` kỳ vọng khớp `數據庫`, tìm `1000.5` kỳ vọng khớp `1,000.50`.

`lexf` mở rộng mỗi từ sau phân từ thành một số hình dạng tra cứu: trước tiên đưa ra dạng gốc đã chuẩn hóa, sau đó đưa ra từ gốc và các biến thể.

Lập chỉ mục và truy vấn dùng cùng một bộ quy tắc để mở rộng, hai đầu tự động căn bằng, vượt qua chia cách, chữ phồn/giản và định dạng viết khác nhau đều có thể truy xuất.

Tất cả quy tắc đều dựa trên thuật toán và bảng mã tích hợp sẵn, không nạp từ điển hay mô hình, không phụ thuộc bên ngoài, không chứa `unsafe`.

Về mặt thiết kế, kết quả phân từ của `CutMode::Search` trong [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) có thể được sử dụng trực tiếp, và đầu ra có thể ghi vào chỉ mục toàn văn tương thích với PostgreSQL.

## Sử dụng

```rust
//! Mở rộng từ tra cứu thành các dạng chuẩn hóa và từ gốc

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Phía chỉ mục: mỗi từ đưa ra dạng gốc cùng từ gốc và biến thể
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("cơ sở dữ liệu", cfg), ["cơ sở dữ liệu", "cơ sở dữ liệu"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Phía truy vấn: truy vấn tiền tố và cụm từ chính xác không trích xuất từ gốc
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Phối hợp mcut: phát hiện ngôn ngữ cho toàn đoạn một lần, tất cả từ dùng chung một nhóm bộ đệm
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

Đầu ra:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Quy

Mọi từ trước tiên được chuẩn hóa chung: chuyển hoa thành thường, ký tự toàn góc chuyển thành nửa góc, số thập phân của mọi hệ chữ viết chuyển thành số ASCII, dấu ngoặc thông minh, các loại gạch nối và khoảng trắng được thống nhất, loại bỏ ký tự kết hợp bổ trợ.

Sau đó phân luồng xử lý theo kiểu chữ viết xuất hiện trong từ:

| Kiểu chữ | Chuẩn hóa | Từ gốc |
|---|---|---|
| Chữ Latinh | Bỏ dấu（`café` → `cafe`）；chữ đôi tiếng Đức（`häuser` → `haeuser`）；gộp từ gạch nối hai đoạn（`e-mail` → `email`） | Tiếng Anh dùng Snowball Porter2 kèm chuyển đổi hình từ（`studies` → `study`）；Đức, Pháp, Tây Ban Nha, Bồ Đào Nha, Ý, Hà Lan, Thụy Điển, Thổ Nhĩ Kỳ dùng quy tắc Snowball rút gọn |
| Chữ Hán | Phồn thể chuyển giản thể（bảng mã OpenCC） | Không |
| Kana (Nhật) | Katakana nửa góc chuyển toàn góc, katakana chuyển hiragana | Bỏ đuôi thể kính và đuôi biến hình（`ます`、`ました` v.v.） |
| Chữ Hàn | Không | Bỏ trợ từ và đuôi từ（`를`、`에서` v.v.） |
| Chữ Kirill | `ё` → `е` | Snowball tiếng Nga |
| Chữ Ả Rập | Bỏ ký hiệu nguyên âm, thống nhất các biến thể alef, taa marbuta v.v. | Tách tiền tố/hậu tố Light10 |
| Chữ Hy Lạp | Bỏ dấu thanh, `ς` → `σ` | Hậu tố chia cách phổ biến |

Từ thuần số và từ hỗn hợp chữ-số được xử lý riêng:

- Số thuần: bỏ dấu phẩy phân nghìn（chỉ khi sau phẩy đều là nhóm ba chữ số, `3,14` không bị ảnh hưởng）, bỏ số 0 cuối phần thập phân.
- Hỗn hợp chữ-số（`gpt-4o`、`v1.2.0`）：chỉ chuẩn hóa, không trích xuất từ gốc.

Từ Latinh có gạch nối không trích xuất từ gốc.

## Giao diện

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Mở rộng một từ, mỗi khi có một dạng thì gọi một lần `emit`.

Thứ tự đầu ra cố định: dạng gốc chuẩn hóa trước, tiếp theo là biến thể chuẩn hóa, cuối cùng là từ gốc.

Đầu ra đã loại trùng, dạng rỗng không hiển thị, tối đa `cfg.max_form` dạng.

Khoảng trắng đầu cuối bị bỏ qua, từ trống không hiển thị bất kỳ dạng nào.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Phiên bản tiện lợi của `expand_each`, kết quả thu thập thành `Vec<String>`.

Mỗi lần gọi đều tạo mới bộ đệm; khi xử lý hàng loạt nên dùng `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: gợi ý ngôn ngữ, mặc định `LangHint::Auto`. Chữ Hán, kana, chữ Hàn v.v. do chính kiểu chữ quyết định cách xử lý; trường này chủ yếu ảnh hưởng việc chọn quy tắc từ gốc ngôn ngữ nào cho từ Latinh.
- `max_form`: số dạng tối đa đầu ra cho mỗi từ, mặc định `DEFAULT_MAX_FORM`（6）. Bằng 0 thì không đầu ra.
- `mode`: mức độ mở rộng, mặc định `Mode::NormAndStem`.

Khi `lang` là `Auto`, từ Latinh được xác định ngôn ngữ theo dấu (accent) của từng từ; khi không có dấu thì xử lý theo tiếng Anh.

Khi `lang` chỉ định tiếng Trung, tiếng Nhật và các ngôn ngữ không Latinh khác, các từ Latinh trong đó được xử lý theo tiếng Anh.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: chỉ chuẩn hóa. Dùng cho truy vấn tiền tố（như `'cutin':*`）và cụm từ chính xác, tránh từ gốc làm thay đổi tiền tố.
- `NormAndStem`: chuẩn hóa cộng từ gốc, dùng cho lập chỉ mục và truy vấn thông thường.

### Scratch

```rust
pub struct Scratch
```

Bộ đệm làm việc có thể tái sử dụng.

Trong vòng lặp truyền cùng một `Scratch`, khi xử lý mỗi từ không còn phân bổ bộ nhớ heap thêm.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Gợi ý ngôn ngữ.

`LangHint::from_code` nhận mã ISO hoặc tên cấu hình tìm kiếm toàn văn PostgreSQL, không phân biệt hoa thường, như `"de"`, `"German"`; khi không nhận dạng được trả về `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Phát hiện ngôn ngữ chính của một đoạn văn bản, phù hợp phát hiện một lần cho toàn bộ tài liệu rồi đưa kết quả vào `LexConfig::lang`.

Chữ viết không Latinh được đếm theo khối Unicode mà ký tự thuộc về, lấy khối nhiều nhất. Khi tỷ lệ kana đủ cao, chữ Hán cùng đoạn được tính vào tiếng Nhật.

Chữ viết Latinh đánh điểm kết hợp dấu (accent) đặc trưng của từng ngôn ngữ và các từ chức năng riêng trong bảng từ loại Snowball.

Khi không chứa ký tự thuộc chữ viết được hỗ trợ thì trả về `LangHint::Other`; khi chữ viết Latinh không phân biệt được thì trả về `LangHint::En`.
