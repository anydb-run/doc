# serde_nt

[NestedText](https://nestedtext.org) ສຳລັບໄຟລ໌ການຕັ້ງຄ່າ ແລະ ຂໍ້ຄວາມທີ່ມະນຸດແກ້ໄຂ。

ເມື່ອເຊື່ອມຕໍ່ກັບລະບົບນິເວດ [serde](https://serde.rs) ການສ້າງຕົ້ນໄມ້ກາງກ່ອນແລ້ວຈຶ່ງແປງຈະເພີ່ມຄ່າໃຊ້ຈ່າຍໃນການຈັດສັນ heap ແລະ ການ copy。

`serde_nt` ອີງໃສ່ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ເພື່ອສະໜອງການຖອດແລະການຈັດຮູບແບບຂໍ້ມູນແບບສະໄຕຣມ.

ການ deserialize ຮອງຮັບການ borrow ແບບ zero-copy `&str` ແລະ `Cow<str>`, ຄ່າ leaf ຖືກແມບຈາກ string ເປັນ ຕົວເລກ, boolean, char ແລະ enum。

## ການໃຊ້ງານ

ເບິ່ງໂຄດຕົວຢ່າງໄດ້ທີ່ [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

ຄຳສັ່ງລັນ：`cargo run -p serde_nt --example conf`

```rust
//! ແປງ NestedText ເປັນ struct, ແລ້ວ serialize ກັບເປັນຂໍ້ຄວາມ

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

## ອິນເຕີເຟດ

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

ແບບ streaming ຮອບດຽວແປງຂໍ້ຄວາມ NestedText ເປັນ `T`, ບໍ່ສ້າງຕົ້ນໄມ້ກາງ, ສາມາດ borrow `&str` ຫຼື `Cow<'_, str>` ໄດ້ໂດຍກົງ。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

deserialize ຈາກ value tree `nt_syntax::Value` ທີ່ parse ແລ້ວເປັນ `T`。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

serialize ແບບ streaming ຮອບດຽວເປັນຂໍ້ຄວາມ NestedText, ບໍ່ຈັດສັນ value tree `Value` ກາງ, ຜົນລັບມີ newline ຢູ່ທ້າຍ。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

serialize `T` ເປັນ `nt_syntax::Value<'static>` ທີ່ມີຄວາມເປັນເຈົ້າຂອງ。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

ຂຽນ value tree `nt_syntax::Value` ກັບເປັນຂໍ້ຄວາມ, ກົດການຈັດຮູບແບບຄືກັບ `to_string`。

### Error ແລະ Result

`Error` ປະກອບມີ `Syntax(nt_syntax::SyntaxError)` ແລະ `Msg(String)`, ສະໜອງ `Error::msg` ສຳລັບສ້າງ semantic error。

`Result<T>` ເປັນ alias ຂອງ `Result<T, Error>`。

## ການຈັບຄູ່ປະເພດ

- string ແມບຕາມເດີມ; ຕົວເລກ, boolean (`true`/`yes` ແລະ `false`/`no`, ບໍ່ສົນຕົວພິມໃຫຍ່ນ້ອຍ), `char` ແລະ ປະເພດ `FromStr` ຖືກ parse ຕາມ string
- `Option<T>`：ຄ່າຫວ່າງເທົ່າກັບ `None`, ຄ່າບໍ່ຫວ່າງເທົ່າກັບ `Some`
- list, tuple, mapping ແລະ struct ເທົ່າກັບ list ແລະ dictionary ຂອງ NestedText
- enum ເທົ່າກັບ string ຫຼື dictionary ທີ່ມີກຸນແຈດຽວ, ຮອງຮັບ unit variant ແລະ variant ທີ່ມີຂໍ້ມູນ
- ຮອງຮັບ `#[serde(untagged)]` ແລະ `#[serde(borrow)]`; ການ deserialize ແບບ borrow ເປັນ zero-copy

## ກົດລະບຽບການຂຽນຄືນ

- indent ຄົງທີ່ 2 ຊ່ອງ; string ທີ່ມີ newline ຫຼື ຊ່ອງວ່າງຕົ້ນ-ທ້າຍ ຂຽນເປັນ block ຫຼາຍແຖວ `>`
- key ທີ່ຂຽນໃນແຖວດຽວບໍ່ໄດ້ (ມີ `: `, ຊ່ອງວ່າງຕົ້ນ-ທ້າຍ, newline, ຫຼື ເລີ່ມດ້ວຍ syntax indicator) ຂຽນຄືນເປັນ key ຫຼາຍແຖວ `: `
- list ຫວ່າງຂຽນ `[]`, dictionary ຫວ່າງຂຽນ `{}`, string ຫວ່າງຂຽນເປັນ `key:`
- `\r\n` ແລະ `\r` ເປົ່າ ຖືກຂຽນເປັນ `\n` ຢ່າງສະໝໍ່າສະເໝີ

## ຂໍ້ຜິດພາດ

NestedText ບໍ່ມີຂໍ້ຈຳກັດຮູບແບບ, syntax error ຖືກລາຍງານຕາມແຖວ。

ຂໍ້ຄວາມກົງກັບ implementation ທາງການແບບຄຳຕໍ່ຄຳ, ເຊັ່ນ `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`。

type mismatch ຂອງ `from_str` ແລະ `from_value` ຖືກຈັດເປັນ `Error::Msg`, ບໍ່ມີເລກແຖວ。

## ປະສິດທິພາບ

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) ຜົນການວັດແທກຈິງ: ດັດຊະນີແບບເຊິ່ງກັນແລະກັນ 200 ແຖບ, `aarch64`, `--profile bench`, ເວລາໃຊ້ແຕ່ລະຄັ້ງດຳເນີນການ ແລະ ຈຳນວນຄັ້ງ heap allocation.

| ການດຳເນີນການ               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | ຈຳນວນຄັ້ງແຈກແຈງ |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| ການກວດສອບວິໄນຍາກ           | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| ການວິເຄາະເປັນຕົ້ນໄມ້ຄ່າ    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ການດີ-ສີເຣໄລ໌（ມີເອກະຊັບ） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ການດີ-ສີເຣໄລ໌（ກູ້）       | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| ການສີເຣໄລ໌                 | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## ຂໍ້ຈຳກັດ

- ບໍ່ຮອງຮັບ byte array, NestedText ບໍ່ມີປະເພດ binary
- key ຂອງ dictionary ຕ້ອງ serialize ເປັນ string, ການໃຊ້ list ຫຼື dictionary ເປັນ key ຈະລາຍງານ error

ການທົດສອບ consistency ຄອບຄຸມ 148 test case ຂອງຊຸດທົດສອບທາງການ; ເອກະສານທີ່ຖືກຕ້ອງ ຫຼັງຂຽນກັບແລ້ວ parse ຄືນ ຍັງຮັກສາ value tree ຄືເກົ່າ。

ການປຽບທຽບຂໍ້ຄວາມ error ແລະ ເລກແຖວແບບຄຳຕໍ່ຄຳ ເບິ່ງໄດ້ໃນ test ຂອງ `nt_syntax`。
