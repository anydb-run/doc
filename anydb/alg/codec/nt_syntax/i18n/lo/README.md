# nt_syntax

ການແຍກວິເຄາະ [NestedText](https://nestedtext.org) ໂດຍການແບ່ງຄຳສັບ、ການກວດສອບການຍົກລະດັບ ແລະ ການສ້າງຕົ້ນໄມ້ຄ່າແຍກອອກເປັນການສະແກນຫຼາຍຮອບຈະນຳມາເຊິ່ງການຈັດສັນ ແລະ ການຄັດລອກໃນ heap ຫຼາຍຄັ້ງ。

`nt_syntax` ສຳເລັດການກວດສອບໄວຍາກອນ、ການແຍກວິເຄາະຕົ້ນໄມ້ຄ່າແບບບໍ່ຄັດລອກ、ການສະແກນແບບສະຕຣີມລະດັບແຖວ ແລະ ການດຶງຊຸດຍ່ອຍສາກົນໃນການສະແກນຮອບດຽວ。

ກະແຈ ແລະ ຄ່າແບບແຖວດຽວລ້ວນແຕ່ຢືມສະໄລສ໌ຂອງຂໍ້ມູນເຂົ້າໂດຍກົງ。

ຊັ້ນເທິງຂອງ [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ແລະ [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ລ້ວນແຕ່ອີງໃສ່ຊັ້ນໄວຍາກາດນີ້.

## ການໃຊ້

ເບິ່ງຄອດສາທິດໄດ້ທີ່ [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

ຄຳສັ່ງລັນ：`cargo run -p nt_syntax --example parse`

```rust
//! ກວດສອບ ແລະ ແຍກວິເຄາະ NestedText，ດຶງຕົ້ນໄມ້ຊຸດຍ່ອຍ i18n ທີ່ມີໝາຍເລກແຖວ

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ເອກະສານບໍ່ຫວ່າງ");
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

## ອິນເຕີເຟສ

### check

`pub fn check(src: &str) -> Result<()>`

ກວດສອບໄວຍາກອນໃນຮອບດຽວ ແລະ ປະຕິເສດ CR ເປົ່າໃນແຖວເພີ່ມເຕີມ ເພື່ອປ້ອງກັນການຂຽນກັບຄືນແຖວໃຫ້ຜິດຕຳແໜ່ງ。

ຂໍ້ຜິດພາດທາງໄວຍາກອນມີບຸລິມະສິດກວ່າຂໍ້ຜິດພາດຂໍ້ຈຳກັດຊຸດຍ່ອຍ，ເມື່ອຂໍ້ມູນເຂົ້າບໍ່ຖືກຕ້ອງຈະບໍ່ລາຍງານຜິດເປັນຂໍ້ຈຳກັດ CR ເປົ່າ。

### validate

`pub fn validate(src: &str) -> Result<()>`

ກວດສອບພຽງແຕ່ໄວຍາກອນຂອງເອກະສານ，ບໍ່ສ້າງພາຊະນະ ແລະ ບໍ່ຕໍ່ສະຕຣິງຫຼາຍແຖວ。

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ແຍກວິເຄາະເອກະສານເປັນ `Value`；ເອກະສານຫວ່າງ ຫຼື ຂໍ້ມູນເຂົ້າທີ່ມີພຽງຄຳເຫັນ ແລະ ແຖວຫວ່າງຈະສົ່ງຄືນ `None`。

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

ແຍກວິເຄາະຕົ້ນໄມ້ຊຸດຍ່ອຍສາກົນ，ສົ່ງຄືນລາຍການ `Entry` ທີ່ມີໝາຍເລກແຖວເລີ່ມຕົ້ນທີ່ 1。

ຮອງຮັບພົດຈະນານຸກົມຮາກ、ພົດຈະນານຸກົມຊ້ອນກັນ、ສະຕຣິງແຖວດຽວ ຫຼື ຫຼາຍແຖວ ແລະ ລາຍການສະຕຣິງລ້ວນໆ。

ຮູບແບບການຂຽນທີ່ເກີນຊຸດຍ່ອຍ（ລະດັບເທິງບໍ່ແມ່ນພົດຈະນານຸກົມ、ຊຸດໃນແຖວ、ກະແຈຫຼາຍແຖວ、ລາຍການຊ້ອນກັນ、CR ເປົ່າໃນແຖວ）ຈະຮັນການກວດສອບໄວຍາກອນໃຫ້ສຳເລັດກ່ອນ。

ຫຼັງຈາກນັ້ນຈຶ່ງລາຍງານ `SyntaxError::Unsupported`。

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ຮັນ `check` ກ່ອນ，ແລ້ວສະແກນຊ່ວງຄ່າທີ່ແປໄດ້，ສົ່ງຄືນຊ່ວງໄບຕ໌、ການຍົກລະດັບ、ໂຄງສ້າງແຖວ ແລະ ຂໍ້ຄວາມ，ຄ່າຫວ່າງຈະບໍ່ຜະລິດລາຍການ。

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

ແຍກວິເຄາະຊຸດໃນແຖວ `[...]` ຫຼື `{...}` ເປັນ `Value` ແບບບໍ່ຄັດລອກ。

### line_iter ແລະ Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

ຜະລິດ `Line` ທີ່ບໍ່ຫວ່າງ ແລະ ບໍ່ແມ່ນຄຳເຫັນແບບສະຕຣີມ：

- `line_no`：ໝາຍເລກແຖວ
- `start` / `end` / `after`：ຕຳແໜ່ງເລີ່ມ ແລະ ສິ້ນສຸດຂອງແຖວປັດຈຸບັນ ແລະ ຕຳແໜ່ງໄບຕ໌ເລີ່ມຕົ້ນຂອງແຖວຕໍ່ໄປ
- `depth` / `rest`：ຈຳນວນຊ່ອງວ່າງຍົກລະດັບ ແລະ ເນື້ອຫາທີ່ຕັດການຍົກລະດັບອອກແລ້ວ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

ສະໜອງວິທີການ `empty_str`、`as_str`、`as_list`、`as_dict` ແລະ `into_owned`。

### Entry ແລະ Node

`Entry<'a>` ບັນທຶກກະແຈຂອງພົດຈະນານຸກົມ `key`、ໝາຍເລກແຖວ `line_no` ແລະ ໂນດຄ່າ `node`。

`Node<'a>` ຈຳແນກ `Str(Cow<'a, str>)`、`List(Vec<(u32, Cow<'a, str>)>)` ແລະ `Dict(Vec<Entry<'a>>)`。

### Item ແລະ Kind

`Item<'a>` ເກັບຊ່ວງໄບຕ໌ `span`、ຈຳນວນຊ່ອງວ່າງຍົກລະດັບ `indent`、ໂຄງສ້າງແຖວ `kind` ແລະ ຂໍ້ຄວາມ `text`。

`Kind<'a>` ຈຳແນກ `Block`（`>` ບລັອກຫຼາຍແຖວ）、`List`（`-` ລາຍການ）ແລະ `Dict(&'a str)`（ປ້າຍກຳກັບພົດຈະນານຸກົມທີ່ມີເຄື່ອງໝາຍຈຸດສອງເທົ່າ）。

### render_inline、render_block ແລະ push_indent

ປະຕິບັດການຂຽນກັບຄືນ：

- `render_inline(out, indent, tag, text)`：ຂຽນປ້າຍກຳກັບ ແລະ ຄ່າແບບແຖວດຽວ；ເມື່ອ `text` ມີການຂຶ້ນແຖວໃໝ່ ຫຼື ລາຍການທີ່ມີຮູບແບບ `key: val` ໃຫ້ປ່ຽນເປັນບລັອກ `>`
- `render_block(out, indent, text)`：ຂຽນເປັນບລັອກ `>` ຫຼາຍແຖວ，ລວມ `\r\n` ແລະ `\r` ໃຫ້ເປັນ `\n` ດຽວກັນ
- `push_indent(out, indent)`：ຂຽນຊ່ອງວ່າງຍົກລະດັບນຳໜ້າເປັນຊຸດ

### SyntaxError ແລະ Result

`SyntaxError` ແບ່ງເປັນຂໍ້ຜິດພາດທາງໄວຍາກອນ `Line { line_no, msg }` ແລະ ຂໍ້ຈຳກັດຊຸດຍ່ອຍ `Unsupported { line_no, msg }`。

ສະໜອງວິທີການ `line`、`unsupported`、`is_unsupported` ແລະ `dup_key`。

`Result<T>` ເປັນນາມແຝງຂອງ `Result<T, SyntaxError>`。

## ຄວາມໝາຍ

- ເຄື່ອງຈັກສະຖານະສຳເລັດການຈັດປະເພດແຖວ、ການກວດສອບການຍົກລະດັບ、ການກວດສອບກະແຈຊ້ຳ ແລະ ການສ້າງຕົ້ນໄມ້ໃນການເດີນທາງຄັ້ງດຽວ；`validate` ໃຊ້ເຄື່ອງຈັກສະຖານະດຽວກັນ ແຕ່ບໍ່ຈັດສັນພາຊະນະ
- ກະແຈແຖວດຽວ ແລະ ຄ່າແຖວດຽວຢືມສະໄລສ໌ຂອງຂໍ້ມູນເຂົ້າ，ຈະຈັດສັນສະຕຣິງສະເພາະເມື່ອລວມບລັອກ `>` ຫຼາຍແຖວເທົ່ານັ້ນ
- ຊຸດທົດສອບ NestedText ທາງການຜ່ານທັງໝົດ 148 ກໍລະນີ；66 ກໍລະນີ UTF-8 ຖືກປຽບທຽບຂໍ້ຄວາມ ແລະ ໝາຍເລກແຖວເປັນລາຍການ，ອີກ 2 ກໍລະນີທີ່ບໍ່ແມ່ນ UTF-8 ຖືກປະຕິເສດໃນຊັ້ນຖອດລະຫັດ
- ຂີດຈຳກັດຄວາມເລິກຂອງການຊ້ອນກັນແມ່ນ 256，ເມື່ອເກີນຈະສົ່ງຄືນຂໍ້ຜິດພາດ，ຈະບໍ່ລົ້ນສະແຕັກຂອງກະທູ້ທີ່ເອີ້ນໃຊ້
- ຫຼັງຈາກລຶບແຖວຫວ່າງ ແລະ ຄຳເຫັນອອກແລ້ວ，ແຖວ `>` ທີ່ຢູ່ຕິດກັນທີ່ມີການຍົກລະດັບດຽວກັນຈະຖືກລວມເປັນຄ່າດຽວ；`span` ຂອງ `scan` ກວມຄຸມບລັອກຫຼາຍແຖວທັງໝົດ
- ສ່ວນຂະຫຍາຍຮອງຮັບການແມັບລາຍການແບບອິນລາຍ `- <key>: <value>`（ກະແຈຈຳກັດຢູ່ຕົວອັກສອນ ASCII、ຕົວເລກ ແລະ `_`/`-`/`.`）；`parse_tree` ແລະ `scan` ປະຕິເສດການຂຽນນີ້
