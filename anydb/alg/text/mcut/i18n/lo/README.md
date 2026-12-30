# mcut

ຫໍສັ້ນຄັດຄຳ zero-copy, ໃຊ້ແມ່ນຊຶ້ນຕໍ່າ, throughput ສູງ, ຕື່ນຢູ່ການປະສົມຫຼາຍພາສາ (ຈີນອັກສອນດີລາຍ, ຈີນອັກສອນຂຶ້ນ, ຍີ່ປຸ່ນ, ໄທ, ແລະອື່ນໆ), ສຳລັບການຄົ້ນຫາເທັັກສະ, ການໜຽວຈຳກັດຕຳແໜ່ງ ແລະ ສະຖານທີ່ທີ່ມີຊັບພະຍາກອນຈຳກັດ.

ຄຳໃໝ່ ແລະ ຄຳສັດປັດຈຸບັນໃນຕຳແໜ່ງສັງຄົມ ສາມາດເຊື່ອງແຍກໄດ້ແບບຊຳລະພາບ ໂດຍບໍ່ຈຳເປັນຕ້ອງມີກົດແບບມືອາຊີບ (ເຊັ່ນ `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). ສຳລັບຄຳຈັງຫວະດ້ານເທັກໂນໂລຊີຂ້າມສະກິບັດ ເຊັ່ນ `C++`, `Rust语言`, `GPT-4o模型` ສາມາດລັອກຄຳເຕັມໄດ້ໂດຍກົງຜ່ານ ຫໍຄຳ `.mdict` ທີ່ສ້າງກະທານຂ້າງໜ້າ.

ສະທ້ອນສະເພາະ interface ຮັບຮູ້ພາສາຫຼາຍພາສາແບບອັດຕະໂນມັດຢ່າງເປັນໜຶ່ງ: ລັກສະນະ global instance `MCUT` ທີ່ໃຊ້ໄດ້ທັນທີ ແລະ `Cutter::builder()` ທີ່ຕັ້ງຄ່າໄດ້ ທັງສອງແມ່ນ real ເຮັດ zero-cost static dispatch trait `Cut`. ຄອນແຕ້້ນ logic crate `mcut` ກັບ ມໍເດວໂປກແຊກຕາມພາສາທີ່ເລືອກໄດ້ ແຍກຈາກກັນຢ່າງສົມບູນ (ເລີ່ມຕົ້ນ embed ຫໍຄຳໃຫຍ່, ຢ່າງໃດກໍຕາມເລືອກ ຫໍຄຳນ້ອຍ ຫຼື ຕັດໄຂ ແຕ້້ນຕໍ່ສູນຮູ້ຜ່ານ external); ມໍເດວທັງໝົດໃຊ້ `&'static [u8]` ສູນຈອມສະເພາະຈອມອ່ານ ຕ້ອງການແຕ່ page-mapped ຕາມຕ້ອງການ, ເລີ່ມຕົ້ນ cold ຮອບ zero heap allocation, ການສຶກສາໃຊ້ pure CJK stack fast path + `fearless_simd` ເວັກເຕີໄວເຊີ ບົດເຫດ, steady-state `cut_each` zero heap allocation, ທັງໝົດໃນ library `#![forbid(unsafe_code)]`.

## ການປະເມີນຫຼັກສູດ

${ ./bench.md }

## ການໃຊ້ ແລະ ຮູບແບບການສັ້ນຄັດ

ຕົວຢ່າງດ້ານລຸ່ມນີ້ມີເຫດຜົນສອດຄ່ອງກັບ [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. ລັກສະນະ global instance MCUT ທີ່ໃຊ້ໄດ້ທັນທີ ສະແດງຮູບແບບເລືອກແຍກແບບສະເພາະ, ແບບປະສານ ແລະ ແບບຄົ້ນຫາ
  let text = "ນະຄອນນານຈິງ ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. ຮັບຮູ້ພາສາປະສົມ, ຈີນອັກສອນຂຶ້ນ ແລະ ສັນຍາລັກພາສາອັງກິດ/ຕົວເລກ/ລະຫັດປັດໃໝ່ ແບບອັດຕະໂນມັດ
  let mixed = "Qdrant ໃນ code ທົດສອບ unit, Rust 1.85 ຮອງຮັບ UTF-8 ແລະ GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "PLETED中文與日本語テスト及Rust 1.85混合搜尋引擎";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. ສົ່ງອອກແບບ stream ທີ່ບໍ່ມີ heap allocation, ຮັກສາ byte offset ຂອງໂຫລ່້ນ ແລະ ເຄື່ອງໝາຍ
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, ໂລກ 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. ການຄອບຄຸມພາສາສານຜູ້ໃຊ້ .mdict ແບບ zero-copy ກ່ອນສ້າງ (ຮອງຮັບຄຳສະເພາະຂ้ามສະຄຣິບ ເຊັ່ນ: ພາສາ Rust / ໂມເດລ GPT-4o)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("ຫໍຄຳຜູ້ໃຊ້ຖືກຕ້ອງ");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("ຂ້ອຍມັກໃຊ້ພາສາ Rust ເພື່ອເອີ້ນ GPT-4o model", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. ຕໍ່ເຂົ້າພາສາໃໝ່ຜ່ານ LangCut, ຮັກສາການໂຍນປະສົມຫຼາຍພາສາໃນສັນຍານ
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ ນະຄອນນານຈິງ!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. ເບິ່ງຂໍ້ມູນສະຖິຕິຂອງ empty model ແບບ zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### ຮູບແບບການສັ້ນຄັດ

- `CutMode::Precise`: ເຊື່ອງແຍກແບບ single-pass ອັບທິມານຕາມຄະແນນ boundary ຕໍ່ໂຈດ, ຄຸ້ມຄອງການປ້ອງກັນ TCC ເສັງແຍກສຽງຂອງພາສາໄທ ແລະ hard boundary ຂອງ user dict.
- `CutMode::Search`: ໃນພື້ນຖານຄຳແບບ accurate, ເພີ່ມ sub-word ຕະໜ່ວຍ 2/3 ຕົວ ທີ່ຖືກຄົ້ນພົບໃນຫໍຄຳ ສຳລັບຄຳທີ່ມີຄວາມຍາວເກີນ 2 ຕົວ; ຄຳຍາວທີ່ບໍ່ຖືກທະບຽນ ທີ່ບໍ່ມີ sub-word ໃນຫໍຄຳ ຈະຖືກແຍກແບບ weak boundary ຕາມ negative threshold ແລ້ວສົ່ງຄຳເດີມອອກ, ເພື່ອເພີ່ມການຮັບ inverted index ຂອງ search engine.
- `CutMode::Full`: ຕັດຈັດທັງໝົດ prefix matching ໃນຫໍຄຳ (ລວມ user dict ຂ້າມສະກິບັດ), ເໝາະສຳລັບການວິເຄາະຄຳທີ່ພົບໃນຫໍຄຳ; ຕົວຈີນທີ່ບໍ່ມີຄຳໃນຫໍຄຳ ຈະແຍກແບບ 1 ຕົວ, ຍີ່ປຸ່ນແຍກຕາມ script segment ນ້ອຍໆ, ໄທແຍກຕາມ TCC cluster.

ກຸ່ມພາສາທີ່ບໍ່ແຍກດ້ວຍຫ່ວງ (ກີ່ວ, ອັງກິດ, ຣັດ, ແອຣັບ, ເກລິກ, ຮີບ໌ລາ, ດິນຈາ, ແລະອື່ນໆ) ໃນຮູບແບບ Precise ແລະ Search ຈະຮັກສາອັັດ, ຫ່າ, ຫ່າລຸ່ມ, ແລະ ການເຊື່ອງຕົວເລກ/ຈຸດເທັກສະ ເຊັ່ນ `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`, ຕົວເລກຈະຖືກບັນທຶກເປັນ `TokenKind::Number` ຢ່າງເປັນໜຶ່ງ.

### ການແບ່ງຫໍຄຳຕາມລະດັບ ແລະ ການຕັດຕອຍຕາມ feature

ນ້ອຍ model ແບ່ງຕາມ "ພາສາ × ຂະໜາດ" ເປັນ 6 ຕາມ crate ຂໍ້ມູນ zero-dependency `#![no_std]`, ແກ້ວຜ່ານ `dep:` ອັດຕາງການເຕັມຢ່າງງຽງ; ຫຼັງຈາກນັ້ນ upgrade ແຕ່ crate algorithm ຢ່າງດຽວ ບໍ່ຈຳເປັນຕ້ອງ download ຂໍ້ມູນຫໍຄຳໃໝ່. ເມື່ອ feature ຫໍຄຳໃຫຍ່/ນ້ອຍຂອງພາສາດຽວກັນເປີດພ້ອມກັນ (ເຊັ່ນ `--all-features` ຫຼື ຫຼາຍພາກສ່ວນເອົ້ຮ່າງ), ຈະເລືອກຫໍຄຳໃຫຍ່ທັນທີ ແລ້ວ linker ຈະລ້າງຄວາມສຳຄັນຂອງຫໍຄຳນ້ອຍ:

| Feature / ຫໍຄຳ | ຂະໜາດຫໍຄຳ / slot | ຂະໜາດຕົ້ນສະບັບ | ດາວໂຫລດຮັບ (`gz`) | ສຳເລັດປະເມີນ `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，ເລີ່ມຕົ້ນ） | 158,000 ຄຳ / 328,032 ຊ່ອງ | 4.15 MiB | 2.12 MiB | ງ່າຍ `0.9804`（ຂອບເຂດ `0.9930`）· ບູນ `0.9591` |
| `mcut_ja`（`ja`，ເລີ່ມຕົ້ນ） | 60,000 ຄຳ / 161,960 ຊ່ອງ | 2.09 MiB | 1.03 MiB | ພາສາຍີ່ປຸ່ນ `0.9843`（ຂອບເຂດ `0.9943`） |
| `mcut_th`（`th`，ເລີ່ມຕົ້ນ） | 35,000 ຄຳ / 158,360 ຊ່ອງ | 1.99 MiB | 1.00 MiB | ພາສາໄທ `0.9214`（ຂອບເຂດ `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 ຄຳ / 101,360 ຊ່ອງ | 1.35 MiB | 0.68 MiB | ງ່າຍ `0.9162`（ຂອບເຂດ `0.9695`）· ບູນ `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 ຄຳ / 60,328 ຊ່ອງ | 0.82 MiB | 0.39 MiB | ພາສາຍີ່ປຸ່ນ `0.9816`（ຂອບເຂດ `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 ຄຳ / 108,576 ຊ່ອງ | 1.37 MiB | 0.68 MiB | ພາສາໄທ `0.9015`（ຂອບເຂດ `0.9629`） |

- ຕົ້ນຕາເລີ່ມຕົ້ນ：`default = ["global", "lg"]`（ເປີດໃຊ້ `MCUT` ລະດັບປົກກະສິດ ແລະ ອັດສ່າງຄຳໃຫຍ່ `zh`/`ja`/`th`，ລວມສາມພາສາ `8.23 MiB` ມູ / ດາວໂຫຼດ `4.15 MiB` `gz`）。
- ກະທານ edge ນ້ອຍ: `default-features = false, features = ["global", "sm"]` (ຫໍຄຳນ້ອຍສາມພາສາລວມ `3.54 MiB` ຕົ້ນສະບັບ / `1.76 MiB` `gz` ດາວໂຫລດ).
- ຕັດຕອຍຕາມພາສາ ແລະ ປະສົມ: ຮອງຮັບເປີດແຕ່ `zh` ຫຼື ປະສົມເຊັ່ນ `["global", "zh", "ja-sm"]`.
- external zero-embed: `default-features = false` ບໍ່ embed ມໍເດວ ແລະ `MCUT` ທຸກກ່າວ, ຮ່ວມກັບ `Model::from_slice` / `UserDict::from_slice` ຕັ້ງແບບ zero-copy ຕາມ runtime `mmap` slice; ເມື່ອໃຊ້ `Cutter::builder().with_model(model)` ລາມພາສາດ້ວຍກັນ, `.rodata` page ທີ່ອຳລັກຈະບໍ່ຖືກເຊີນ.

## ຜົນການສັ້ນຄັດປ້າຍຈີນແບບທົ່ວໄປ

ຂ້າມລຸ່ມນີ້ແມ່ນ `mcut_bench -- --sample` ແທດຈິງ `MCUT` ໃນປ້າຍຈີນຂົ່ນ, ຈີນຂຶ້ນ ແລະ ປ້າຍປະສົມຫຼາຍພາສາ:

| ຕົ້ນສະບັບ | ແບບ Precise | ແບບ Search |
|---|---|---|
| ນະຄອນນານຈິງ ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ | ນະຄອນນານຈິງ / ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ | ນານຈິງ / ນະຄອນນານຈິງ / ແມ່ນ້ຳຢາງເຈີງ / ຂົວໃຫຍ່ / ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ |
| ການແຕ່ງງານຂອງ ແລະ ຜູ້ທີ່ຍັງບໍ່ແຕ່ງງານ | ແຕ່ງງານ / ຂອງ / ແລະ / ຍັງບໍ່ / ແຕ່ງງານ / ຂອງ | ແຕ່ງງານ / ຂອງ / ແລະ / ຍັງບໍ່ / ແຕ່ງງານ / ຂອງ |
| ຄົ້ນຄວ້າຕົ້ນກຳເນີດຂອງຊີວິດ | ຄົ້ນຄວ້າ / ຊີວິດ / ຂອງ / ຕົ້ນກຳເນີດ | ຄົ້ນຄວ້າ / ຊີວິດ / ຂອງ / ຕົ້ນກຳເນີດ |
| ບານປິງປອງຖືກປະມູນໝົດແລ້ວ | ບານປິງປອງ / ປະມູນ / ໝົດແລ້ວ | ປິງປອງ / ບານປິງປອງ / ປະມູນ / ໝົດແລ້ວ |
| ມື້ຝົນໃຫ້ແຂກຢູ່ ຟ້າໃຫ້ຄົນຢູ່ ບໍ່ໃຫ້ຢູ່ | ມື້ຝົນ / ໃຫ້ຢູ່ / ແຂກ / ມື້ / ໃຫ້ຄົນຢູ່ / ບໍ່ໃຫ້ຢູ່ | ຝົນຕົກ / ມື້ຝົນ / ມື້ຝົນ / ໃຫ້ຢູ່ / ແຂກ / ມື້ / ໃຫ້ຄົນຢູ່ / ບໍ່ໃຫ້ຢູ່ |
| ພະນັກງານຍິງກະຊວງອຸດສາຫະກຳ ແລະ ເຕັກໂນໂລຊີ ທຸກເດືອນຜ່ານພະແນກລູກນ້ອງ ຕ້ອງຊີ້ແຈງດ້ວຍປາກ ກ່ຽວກັບການຕິດຕັ້ງອຸປະກອນເຕັກນິກ ເຊັ່ນ switch 24 ປາກ | ວຽກ / ຂ່າວ / ຍິງບໍລິສຸດ / ພະນັກງານ / ທຸກເດືອນ / ຜ່ານ / ລູກນ້ອງ / ພະແນກ / ທັງໝົດ / ຕ້ອງ / ດ້ວຍປາກ / ຊີ້ແຈງ / 24 / ປາກ / switch / ແລະອື່ນໆ / ເຕັກນິກ / ອຸປະກອນ / ຂອງ / ການຕິດຕັ້ງ / ວຽກ | ວຽກ / ຂ່າວ / ຍິງບໍລິສຸດ / ພະນັກງານ / ທຸກເດືອນ / ຜ່ານ / ລູກນ້ອງ / ພະແນກ / ທັງໝົດ / ຕ້ອງ / ດ້ວຍປາກ / ຊີ້ແຈງ / 24 / ປາກ / ແລກປ່ຽນ / switch / ແລະອື່ນໆ / ເຕັກນິກ / ເຕັກນິກ / ອຸປະກອນ / ຂອງ / ການຕິດຕັ້ງ / ວຽກ |
| ທະນາຄານປະຊາຊົນຈີນປະກາດຫຼຸດອັດຕາສຳຮອງເງິນຝາກ | ທະນາຄານປະຊາຊົນຈີນ / ປະກາດ / ຫຼຸດລົງ / ເງິນຝາກ / ເງິນສຳຮອງ / ອັດຕາ | ຈີນ / ຄົນຈີນ / ປະຊາຊົນ / ທະນາຄານ / ຄົນຈີນ / ທະນາຄານປະຊາຊົນຈີນ / ປະກາດ / ຫຼຸດລົງ / ເງິນຝາກ / ກຽມ / ເງິນສຳຮອງ / ອັດຕາ |
| Rust 1.85 ຮອງຮັບ UTF-8, GPT-4o ແລະ v1.20.3 ຄົ້ນຫາເອກະສານເຕັມຮູບແບບປະສິດທິພາບສູງ | Rust / 1.85 / ຮອງຮັບ / UTF-8 / GPT-4o / ແລະ / v1.20.3 / ປະສິດທິພາບສູງ / ເອກະສານເຕັມ / ຄົ້ນຫາ | Rust / 1.85 / ຮອງຮັບ / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / ແລະ / v1.20.3 / v1 / 20 / 3 / ປະສິດທິພາບ / ປະສິດທິພາບສູງ / ເອກະສານເຕັມ / ຄົ້ນຫາ |
| ຂ້ອຍໃຊ້ C++ ແລະ ພາສາ Rust ພັດທະນາ search engine | ຂ້ອຍ / ໃຊ້ / C / ແລະ / Rust / ພາສາ / ພັດທະນາ / search engine | ຂ້ອຍ / ໃຊ້ / C / ແລະ / Rust / ພາສາ / ພັດທະນາ / ຄົ້ນຫາ / ດັດຊະນີ / engine / search engine |
| ມື້ນີ້ໄປຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ ນະຄອນນານຈິງ. ມື້ອື່ນຈະທົດສອບຢູ່ໂຕກຽວ. | ມື້ນີ້ / ໄປ / ນະຄອນນານຈິງ / ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ / ມື້ອື່ນ / は / ໂຕກຽວ / で / テスト / し / ます | ມື້ນີ້ / ໄປ / ນານຈິງ / ນະຄອນນານຈິງ / ແມ່ນ້ຳຢາງເຈີງ / ຂົວໃຫຍ່ / ຂົວໃຫຍ່ແມ່ນ້ຳຢາງເຈີງ / ມື້ອື່ນ / は / ໂຕກຽວ / で / テス / スト / テスト / し / ます |
| search engine ຈີນອັກສອນຂຶ້ນ ແລະ ລະບົບຖານຂໍ້ມູນ AI | ຈີນອັກສອນຂຶ້ນ / ຈີນ / ຄົ້ນຫາ / engine / ແລະ / AI / ຖານຂໍ້ມູນ / ລະບົບ | ຈີນອັກສອນຂຶ້ນ / ຈີນ / ຄົ້ນຫາ / engine / ແລະ / AI / ປັນຍາ / AI / ຂໍ້ມູນ / ຖານຂໍ້ມູນ / ລະບົບ |
| ລັດຖະບານນະຄອນໄທເປ ສົ່ງເສີມລົດໄຟຄວາມໄວສູງ ແລະ ເຕັກໂນໂລຊີປະມວນພາສາທຳມະຊາດ | ນະຄອນໄທເປ / ລັດຖະບານ / ສົ່ງເສີມ / ລົດໄຟຄວາມໄວສູງ / ແລະ / ພາສາທຳມະຊາດ / ປະມວນຜົນ / ເຕັກນິກ | ໄທເປ / ນະຄອນໄທເປ / ລັດຖະບານ / ສົ່ງເສີມ / ຄວາມໄວສູງ / ລົດໄຟ / ລົດໄຟຄວາມໄວສູງ / ແລະ / ທຳມະຊາດ / ພາສາ / ພາສາທຳມະຊາດ / ປະມວນຜົນ / ເຕັກນິກ |
| ເຄື່ອງມືຊອກຫາແບບປະສົມປະສານລະຫວ່າງຈີນຕົວເຕັມ ແລະ ຍີ່ປຸ່ນ ພ້ອມທັງ Rust 1.85 | ຕົວເຕັມ / ຈີນ / ແລະ / ຍີ່ປຸ່ນ / ພາສາ / ການທົດສອບ / ພ້ອມທັງ / Rust / 1.85 / ການປະສົມປະສານ / ການຊອກຫາ / ເຄື່ອງມື | ຕົວເຕັມ / ຈີນ / ແລະ / ຍີ່ປຸ່ນ / ພາສາ / ການທົດສອບ / ການທົດສອບ / ພ້ອມທັງ / Rust / 1.85 / ການປະສົມປະສານ / ການຊອກຫາ / ເຄື່ອງມື |

ຄຳໃໝ່ ແລະ ຄຳຮ້ອນໃນສື່ສັງຄົມປັດຈຸບັນ ກໍ່ບໍ່ຕ້ອງໃຊ້ກົດໝາຍມື ແຕ່ແບ່ງຄຳໄດ້ໂດຍອັດສ່າຍ（ເຊັ່ນ `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。ສຳລັບຄຳສະເພາະເພດຂະໜາດຍ້ານຫຼາຍສະໜາມ ເຊັ່ນ `C++`、`Rust语言`、`GPT-4o模型` ສາມາດກອບລັກຄຳເຕັມໂດຍກົງຜ່ານດຳລີຄານຜູ້ໃຊ້ `.mdict` ທີ່ສ້າງໄວ້ກ່ອນ（ເບິ່ງຂໍ້ 4 ຢູ່ພາກກ່ອນໜ້ານີ້）。

## ອນໄລວ໌ ແລະ ການອອກແບບ

- ການແຕກແຍກຊ້ອນແບບເວັກເຕີ໌ຈຸດປະເພດເສັ້ນຊື່ (PLC): ເອີ້ນຕາມ [Vaporetto](https://arxiv.org/abs/2406.17185) ທີ່ລວງການແຕກຄຳເປັນການບັນທຶກຄະແນນເສັ້ນຊື່ແຕ່ລະຊ່ອງຫວ່າງຕົວອັກສອນ, ຕັດເກມ Viterbi ແລະ ເອຣເຣ້ຊອນໂຕ້ມາມຂອງ heap ອອກໄປໄດ້ທັງໝົດ. ເສັ້ນທາງທຳມະດາໃຊ້ບັບເບີຟເອຣ້ສະຕັກຕໍ່ເນື່ອງ 128 ຊ່ອງ ຢ່າງຄົງທີ່ ພ້ອມກັບ [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` ເພື່ອຕັດຄຳຫຼັງ ແລະ ຕັດສິນຂອບເຂດແບບລາຍການຈຸມູ່; ຄຳບາດສັ້ນຂອງຕົວເຈີນ BMP ພຽງແຕ່ ຈະຕົກລົງເສັ້ນທາງດ່ວນສະຕັກນ້ອຍສຸດເພີ່ມເຕີມ, ເຊື່ມຄຳເປັນບາຍ 3 ໄບຕໍ່ເທື່ອ, ພ້ອມຄ່າປ່ຽນແປງແບບ `HAN4` ທີ່ຝັ່ງບ່ວງໄວ້ກ່ອນ, ແລະ ໃຊ້ຄຳສັ່ງດຽວ `wrapping_add` ເພື່ອບວກຕໍ່ ໂດຍອີງໃສ່ການຕ້ອງເລຂາວ່າບໍ່ເກີດການເກີນຂອບ `i16`, ເຄື່ອງມືເຄີດເພີ່ມຕື່ມຄົງທີ່ $O(1)$. ໂຕກມູນຄ່າ `Search` ຄຸ້ມຮູ້ຜົນການກວດພົບຄຳຄຳສັບ 2/3 ອັກສອນ ທີ່ບັນທຶກໄວ້ໃນ bitmask `u64`/`u128` ໃນໄລຍະບັນທຶກຄະແນນ, ຕັດການຄົ້ນຫາຄັ້ງທີ 2 ສຳຫຼັບຄຳຍາວ.
- 8 ຊ່ອງ SWAR SwissTable ໂຄມໄຕ້ເປັນໜຶ່ງ (`FusedTrie`): ພົມຄ່າຫນັກຂອງຕົວອັກສອນດຽວ, ຄ່າຫນັກຂອງ 2/3-gram, ແລະ ການຄົບຄຳຫຼັງຂອງຄຳສັບສອງລະດັບ ເຂົ້າໃນໂຄງສ້າງສະຕາຕິກບໍ່ຄຸມຂໍ້ມູນດຽວກັນ, ແລະ ກວດສອບແບບຕັດໂຄງຂອງໂກມູ່ຈຳນວນຊ່ອງຄົງທີ່ໃນໄລຍະໂຫຼດ, ເພື່ອຫຼີກລ່າງການແຕກຕົວ ແລະ ຄ່າໃຊ້ຂອງການຫານໃນເສັ້ນທາງຮ້ອນ. ນາເຈີນ BMP ໃນເຂດຮ້ອນ ຕັດສິນໂດຍກົງຈາກແອຣເຣ້ງ ໄປຫາລະຫອດຕົວອັກສອນ compact 14-bit; ຕາແບບຄ່າຫນັກຂອງຕົວອັກສອນດຽວ 4 ໄບ ຍິນຢູ່ໃນ cache L1; ຊ່ອງໂດຍສະເລ່ຍລະດັບ ≥ 2 ໃຊ້ 8 ຊ່ອງຕໍ່ໂກມູ່ `u64` ບໍ່ມີ carry SWAR ຕັດສິນລາຍການ 7-bit ແບບດຽວກັນ, ປະມານ 95% ຂອງຄຳຖາມທີ່ບໍ່ກວດພົບ ຈະຈົບລົງຫຼັງຈາກໂຫຼດຄຳສັບຄວບຄຸມຂອງຕົວອັກສອນດຽວ ໂດຍບໍ່ກະທຳຕາແບບຊ່ອງຫຼັກ; ໂໜດພາຍໃນ ຮວມຜອມໂຟລຕເກີມລາຍການ 20-bit ຂອງໂໜດຍີ່ຫໍ້ ແລະ ຄວາມແຮງ 2-bit ຂອງລະດັບຄຳສັບ, ເປີຍການສຸດສະເໜີຂໍ້ມູນ 4 ຄຳ ຂ້າງຫຼັງ ເພື່ອບັງເອີດຄວາມຊ້າຂອງການເຂົ້າເຖິງເຄື່ອງມືເຄີດ.
- SIMD sentence-boundary scan ແລະ cross-script routing: ລາຍຍ່ອງທີ່ບໍ່ມີ kana ຈະໃຊ້ `fearless_simd` `u8x16` ສັງເກດຂໍ້ມູນທັງໝົດແບບ rapid ແລ້ວ skip sentence segmentation ຈົ່ງໜ້າ; CJK punctuation ແລະ full-width symbols ຕັ້ງ range fast path ເພື່ອມີ Unicode slow-table lookup; ລາຍຍ່ອງທີ່ມີ kana ຈະຈັບ kana ກັບ 515 ຕົວ CJK ທີ່ຈັບກັນໄດ້ລະຫວ່າງຈີນ-ຍີ່ປຸ່ນ (`O(1)` compile-time `[u64; 328]` bitmap lookup) ເພື່ອຈັບການຕັດສິນ Chinese, Japanese ຫຼື intra-sentence mixed segmentation routing ຢ່າງອັດຕະໂນມັດ.
- zero-cost unified trait abstraction: `Cut` ລວມເອົາ entry point ຂອງ `MCUT`, `Cutter`, `PlcSegmenter` ເປັນໜຶ່ງ, `LangCut` ແລະ `LangPack` ຜ່ານ compile-time generic chain `LangChain<L, E>` (ຫຼື slice/`Vec`) ຂະຫຍາຍພາສາໃໝ່, zero-size placeholder `NoLang::IS_EMPTY` ຕັດລອກ branch ທີ່ເກີນຄວາມຈຳເປັນໃນ compile-time.
- `.mcut` ແລະ `.mdict` binary format: `.mcut` (80-byte file header ລວມ 30-byte dual-level dict weight + type table + `FusedTrie`) ແລະ `.mdict` (32-byte file header + mixed-script marker + Daciuk minimal acyclic FST) ທັງສອງມີ magic number, load-time bounds check ແລະ `ihash::hash32` checksum, ຜ່ານ checksum ແລ້ວ reference ໄດ້ແບບ zero-copy.

## ການບູລາດ offline ແລະ ຫໍຄຳທີ່ກະທານຂ້າງໜ້າ

ດຳລີຄາສ້າງໄວ້ກ່ອນຍັງຮັກສາການເນີຕິ້ນອັບເດດ ອັດສ່າງຂໍ້ມູນພາສາຊິ່ງຖອກແກ້ງໄວກວ່າດຳລີຄາສະຖາຕິກແບບປ່າມປະເພນີ：ນອກຈາກ `Ultra-FineWeb-zh`、`FineWeb-2` ແລະ ອັດສ່າງພື້ນຖານ Universal Dependencies ແລ້ວ ກໍ່ໄດ້ເຊື່ອມຕໍ່ຄຳຮ້ອນແບບຖັງໂລກໃນສື່ສັງຄົມແທ້ຈິງ [Bluesky](https://bsky.network/) ນຳດ້ວຍ ເຮັດໃຫ້ຄຳໃໝ່ປັດຈຸບັນ ເຊັ່ນ `嘉豪`、`情绪价值`、`硬控`、`草台班子`、`打工人`、`大模型`、`小红书`、`脆友`、`松弛感`、`智能体`、`豆包`、`青鳥` ແບ່ງຄຳໄດ້ແກ້ງແບບເປີດຫວ່ານກໍ່ໃຊ້ໄດ້ທັນທີ。

corpus ປະສານ, crawlers ແລະ training tools ຖືກ host ແຍກອອກຢູ່ [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- ການຊຸກກໍ່ງອັດສ່າງສື່ສັງຄົມໂດຍອີງໃສ່ PageRank（`mcut_train crawl`）：ກໍ່ງຂວັນໂມກຳມະພັດຮອບແໜ້ນຫຼາຍພາສາໂດຍເຊື່ອມຕໍ່ຕຽ່ມໂລກ ແລະ ເພດກະຕິບໂມກຳມະພັດ ຜ່ານການສຸ່ງເລືອກໂອກອັນແກ້ງດ້ວຍ Personalized PageRank ທີ່ຮອບແໜ້ນກັບໂມກຳມະພັດ（ເລີ່ມຕົ້ນ `min_follower = 10`、ເນີນຈີນບູນ ແລະ ເນີນຈີນງ່າຍ ບໍ່ກຳນົດຂີ່ຂ້າງເທິງ ມີເທື່ອໃດກໍ່ຈັບເທື່ອນັ້ນ） ກອກລັກໂອກອັນທີ່ສັ່ງຊ້ານເພີ່ນໜັກ ແລະ ຮວມມີແນວໃຈກອບໂພຊລ໌ ກ່ອນ ຈຶ່ງອາຍລະຫັດຊາຣະກອນແບບແບ່ງຕາມພາສາໃນ `data/{zh,zh-TW,ja,th}` ເຊິ່ງຕາມຄົນໜຶ່ງໜຶ່ງ [NestedText](https://nestedtext.org/)（`.nt`）ໂຟລ໌ເກັບຮັກສາ；ກ່ອນລົງທະນາຄານ ຈະປັບແກ້ງຄວາມຊ້ອງແບບໂອກອັນດຽວກັນ ແລະ SimHash ແບບອັດສ່າຍ ແລະ ຮອງຮັບການແກ້ງອັດສ່າງແບບຊ່ວງຕາມ `last_rkey`。
- semantic hash dedup (`mcut_train dedup`): ໃຊ້ 64-bit Charikar SimHash ແລະ 5-segment LSH (Hamming distance ≤ 4 ແປສະໜາຍ similar) cross-post dedup ແລະ split ເປັນ independent clauses, ສົ່ງ corpus stream ທີ່ມີ author ID ເພື່ອ measure cross-author distribution.
- dual-stream unsupervised new-word mining (`mcut_train mine`): ເຊື່ອມ multi-shard web corpus ກັບ social multi-author corpus stream, ລວມ Min-Split Mutual Information (PMI), left/right branch entropy ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), adjacency type count ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) ແລະ C-value substring absorption correction ເພື່ອ discover new words, ແລ້ວຜ່ານ `filter/*.txt` ແລະ ການກວດສອບ manual lexicon ເພື່ອກັ່ນຕອນ fragments ແລະ noise.
- AutoPhrase POS boundary + word-level MDL EM self-distillation (`mcut_train em-segment`): ຮຽນຈາກ [AutoPhrase](https://arxiv.org/abs/1702.04457) ແລະ Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), ພຽງແຕ່ high-cohesion new words ທີ່ຜ່ານ POS boundary ແລະ word-level MDL compression gain test ຈະຖືກລວມເຂົ້າ lexicon, run 3 rounds EM Viterbi re-segmentation ແລະ OpenCC (`s2twp`/`s2hk`) ແລະ real traditional-Chinese social new words ເພື່ອ generate dual-level core/extended lexicon.
- L1-L2 linear SVM ແລະ influence pruning (`mcut_train train`): coordinate descent solve L1-regularized L2-loss linear SVM, ເລືອກ high-yield n-grams ຕາມ frequency-weighted influence $\sum |w| \cdot \sqrt{f}$ ແລ້ວ quantize ແລະ pack ເປັນ `.mcut`.

ເມື່ອຕ້ອງ crawl latest social corpus ແລະ retrain ເພື່ອ update ຫໍຄຳ, ແກ້ວຕາມຂັ້ນຕອນຂ້າມລຸ່ມ:

```bash
# 1. Clone ເອົາ corpus ແລະ training repo ແຍກອອກ
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank-based incremental crawl ເອົາ latest Bluesky corpus ເຂົ້າ data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semantic hash dedup, dual-stream new-word mining, EM re-segmentation ແລະ retrain 6-tier models ເຂົ້າ mcut_dict
./script/train_all.sh

# 4. Audit ຫໍຄຳ OOV ໃໝ່ ແລະ compare ຜົນ segmentation ລະຫວ່າງ model ເກົ່າກັບໃໝ່ (ເພີ່ມ noise words ເຂົ້າ filter/zh.txt ແລ້ວ re-run ໄດ້)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compile text lexicon ເປັນ zero-copy .mdict binary dict, ຫຼື ເບິ່ງ model/dict statistics
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## ລາຍລະອຽດການປະເມີນຫຼັກສູດ

${ ./bench/detail.md }
