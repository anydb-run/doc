# nt_syntax

A [NestedText](https://nestedtext.org) elemzésekor a lexikai felosztás, a behúzás ellenőrzése és az értékfa felépítése többmenetes beolvasásra bontva többszörös halomkiosztást és másolást eredményez.

A `nt_syntax` egyetlen beolvasási menetben végzi el a szintaxis ellenőrzését, a nulla másolású értékfa-elemzést, a sorszintű streaming beolvasást és az i18n részhalmaz kinyerését.

Az egysoros kulcsok és értékek közvetlenül a bemeneti szeletből kölcsönöznek.

A felső szintű [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) és [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) modulok mind erre a szintaktikai rétegre épülnek.

## Használat

A bemutatókódért lásd a [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) fájlt.

Futtatási parancs: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText ellenőrzése és elemzése, valamint a sorszámozott i18n részhalmazfa kinyerése

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("nem üres dokumentum");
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

## Felület

### check

`pub fn check(src: &str) -> Result<()>`

Egymenetes szintaxisellenőrzés, amely ezenfelül elutasítja a soron belüli csupasz CR-t, megakadályozva a sorok visszaírásakor fellépő eltolódást.

A szintaxishibák megelőzik a részhalmaz-korlátozási hibákat; nem megfelelő bemenet esetén nem ad téves csupasz CR-korlátozási hibát.

### validate

`pub fn validate(src: &str) -> Result<()>`

Csak a dokumentum szintaxisát ellenőrzi, nem épít konténert, és nem fűz össze többsoros karakterláncokat.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

A dokumentumot `Value` típussá elemzi; üres dokumentum vagy csak megjegyzéseket és üres sorokat tartalmazó bemenet esetén `None`-t ad vissza.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Elemzi a nemzetköziesítési részhalmazfát, és 1-től induló sorszámozású `Entry`-k listáját adja vissza.

Támogatja a gyökérszótárat, a beágyazott szótárakat, az egysoros vagy többsoros karakterláncokat és a tisztán karakterláncokból álló listákat.

A részhalmazon kívüli írásmódok (nem szótár típusú legfelső szint, soron belüli gyűjtemények, többsoros kulcsok, beágyazott listák, soron belüli csupasz CR) először végigfutnak a szintaxisellenőrzésen.

Ezután jelentik a `SyntaxError::Unsupported` hibát.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Először lefuttatja a `check`-et, majd beolvassa a fordítható értékszakaszokat, és visszaadja a bájtintervallumot, a behúzást, a sor szerkezetét és a szöveget; üres értékekhez nem hoz létre bejegyzést.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Nulla másolású elemzéssel egysoros `[...]` vagy `{...}` soron belüli gyűjteményeket `Value` típussá alakít.

### line_iter és Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streaming módon állít elő nem üres és nem megjegyzés jellegű `Line`-okat:

- `line_no`: sorszám
- `start` / `end` / `after`: az aktuális sor kezdő és záró eltolása, valamint a következő sor kezdő bájteltolása
- `depth` / `rest`: behúzási szóközök száma és a behúzás nélküli szövegtörzs

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` és `into_owned` metódusokat biztosít.

### Entry és Node

Az `Entry<'a>` a `key` szótárkulcsot, a `line_no` sorszámot és a `node` értékcsomópontot rögzíti.

A `Node<'a>` megkülönbözteti a `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` és `Dict(Vec<Entry<'a>>)` változatokat.

### Item és Kind

Az `Item<'a>` a `span` bájtintervallumot, az `indent` behúzási szóközszámot, a `kind` sorszerkezetet és a `text` szöveget tárolja.

A `Kind<'a>` megkülönbözteti a `Block` (`>` többsoros blokk), a `List` (`-` lista elem) és a `Dict(&'a str)` (kettősponttal ellátott szótárcímke) változatokat.

### render_inline, render_block és push_indent

Visszaíró primitívek:

- `render_inline(out, indent, tag, text)`: egysoros címkét és értéket ír ki; ha a `text` sortörést tartalmaz, vagy a listaelem `key: val` alakú, `>` blokká alakítja
- `render_block(out, indent, text)`: többsoros `>` blokként írja ki, a `\r\n` és `\r` karaktereket `\n`-re egységesíti
- `push_indent(out, indent)`: kötegelt módon írja ki a kezdő behúzási szóközöket

### SyntaxError és Result

A `SyntaxError` két részre oszlik: `Line { line_no, msg }` szintaxishibára és `Unsupported { line_no, msg }` részhalmaz-korlátozásra.

`line`, `unsupported`, `is_unsupported` és `dup_key` metódusokat biztosít.

A `Result<T>` a `Result<T, SyntaxError>` típus álneve.

## Szemantika

- Az állapotgép egyetlen bejárás során végzi el a sorok osztályozását, a behúzás ellenőrzését, az ismétlődő kulcsok vizsgálatát és a fa felépítését; a `validate` ugyanazt az állapotgépet használja, de nem foglal konténert
- Az egysoros kulcsok és egysoros értékek a bemeneti szeletből kölcsönöznek; karakterlánc csak többsoros `>` blokkok összevonásakor kerül kiosztásra
- A hivatalos NestedText tesztkészlet mind a 148 esete átmegy; a 66 UTF-8 esetnél tételesen összeveti a szöveget és a sorszámot, további 2 nem UTF-8 eset pedig a dekódolási rétegben elutasításra kerül
- A beágyazási mélység felső határa 256; túllépéskor hibát ad vissza, és nem okoz veremtúlcsordulást a hívó szálon
- Az üres sorok és megjegyzések eltávolítása után az azonos behúzású szomszédos `>` sorok egyetlen értékké olvadnak össze; a `scan` `span`-ja a teljes többsoros blokkra kiterjed
- Kiterjesztett támogatás a `- <key>: <value>` listán belüli inline leképezéshez (a kulcs csak ASCII betűket, számokat és `_`/`-`/`.` karaktereket tartalmazhat); a `parse_tree` és a `scan` elutasítja ezt az írásmódot
