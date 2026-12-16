# anydb_expr

Anydb:n puhdas laskentaan perustuva skalaari-ilmausydin.

Ilmaukset käännetään tasaiseksi `ExprIr`-viipaleeksi; sama IR ohjaa sekä nollamuistialloita käyttävää yhden rivin arviointia että `fearless_simd`-pohjaista sarakemuotoista mikropaketti-arviointia. Sisäänrakennetut funktiot kattavat yleiset PostgreSQL 19 -skaalarit, laajennetut kokonaisluvut ja JSONB:n.

Sillä ei ole riippuvuuksia kaavoittimeen, luetteloon tai tallennusmoottoriin, ja se voi toimia offline-tilassa ilman tietokantayhteyttä.

## Käyttö

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Vakioilmaus: 2 + 3, sijaitsee suoraan vain-luku-osiossa.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// Vakiojen sievennys suoritetaan käännösaikana.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Yhden rivin arviointi: sarakkeiden arvot toimitetaan arviointiympäristön kautta.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Sarakemuotoinen arviointi: sama IR suodattaa mikropaketin ja päivittää valintavektorin.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Katso täydellinen esimerkki tiedostosta `examples/expr.rs`.

## Ominaisuudet

Oletusarvoisesti mikään dialektiin liittyvä ominaisuus ei ole käytössä; mukaan käännetään vain dialektiin liittymätön skalaariydin ja PostgreSQL-semantiikka.

- `pg`: PostgreSQL-semantiikka ja alaspäin ohjauksen määritys.
- `mariadb`: MariaDB:n aritmetiikka, `ENUM`/`SET`, `YEAR`, vektoritekstien muunnos, JSON sekä `MATCH AGAINST`-moduuli.
- `oracle`: Oracleen omat funktiot, mukaan lukien `NVL`, `DECODE`, `TO_CHAR` sekä päivämäärä- ja säännöllisen lausekkeen haarat.

Jokainen upstream-kirjasto ottaa käyttöön vain ne dialektit, joita se todella arvioi; Valkeyn ja hallintataason rakennukset eivät siksi käännä SQL-dialektien ilmaisuja.

## Käyttöliittymät

- `ExprIr`, `ExprId`, `ExprNode`: tasainen ilmaisupuu, jossa solmut ja argumentit tallennetaan kahteen erilliseen viipaleeseen ja joka tukee `'static const`-vakioita sekä käännönaikaisia laskentatoimia.
- `EvalCtx`, `eval_row`: yhden rivin arviointi, joka suoritetaan iteratiivisesti kiinteällä pinorungolla; aritmetiikka ja vertailut eivät tee allokointeja.
- `eval_batch`, `eval_batch_project`: sarakemuotoinen mikropakettien arviointi; suodatus ja `int4`-aritmetiikan projektio käyttävät SIMD:ää, päivittävät `SelVec`-tietorakenteen ja tuottavat yhden rivin arvioinnin mukaista tulosta.
- `can_cast`, `type_class`: käännönaikainen muunnostaulukko, joka erottaa implisiittiset, määrittely- ja eksplisiittiset muunnokset.
- `FuncId`, `FUNC_BY_NAME`: sisäänrakennettujen funktioiden rekisteri, joka käyttää `phf`-täydellistä hashausta.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV:n alaspäin siirron semantiikan määrittäminen, joka memooidaan `ExprIr`-rakenteen yhteisten alailmausten perusteella `O(V + E)` -kompleksisuudella.
- `SchemaHint`, `ColumnHint`: sarakkeiden ja parametrien staattinen tyyppi, `numeric`-tarkkuus sekä tekstin kollationointi.

## Sisäänrakennetut funktiot

- Merkkijonot: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; osajonojen haku perustuu `memchr::memmem`-kirjastoon.
- Säännölliset lausekkeet: vain käyttäjän määrittelemät regex-operaattorit ja `regexp_*`-funktiot käyttävät `regex`- ja `fancy-regex`-kirjastoja.
- Aika ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sekä `uuidv4` ja `uuidv7`.
- JSONB: funktiot, jotka vastaavat `->`, `->>`, `#>`, `#>>`, `@>` ja `?`-operaattoreita, ja jotka perustuvat `sonic-rs`-kirjastoon.
- Matematiikka ja hashaus: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ja muita.
- Vektorit: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroydin on yhteensopiva TiKV:n `VectorFloat32`-tietotyypin kanssa.
- Ylivuoto- ja nollalla jakamisen tarkistukset laajennetuille kokonaisluvuille (`i8`–`u128`) delegoidaan `anydb_int`-kirjastolle.

## TiKV:n alaspäin siirto

- `ExactPushable`: operaattorit, joiden semantiikka vastaa täysin TiKV:n semantiikkaa, mukaan lukien kolmiarvoinen logiikka, `IS NULL`, kokonaislukujen ja kiinteäpituisten binääriarvojen vertailut, `vec_l2_norm` sekä `vec_dims`.
- `GuardPushable`: pushattavissa vasta kun suorituskerros osoittaa, että vaaditut ehdot täyttyvät. Puteoperaattorit vaativat, että operaatioluvut ja tulokset ovat äärellisiä; kokonaislukujako vaatii nollasta poikkeavan jakajan ja osamäärän, joka ei aiheuta ylijuoksua; vektorietäisyysoperaattorit vaativat, ettei `f32`-summaus aiheuta ylijuoksua; kosinietäisyys vaatii lisäksi nollasta poikkeavat vektorit; `numeric` vaatii, ettei tarkkuus ylitä 38 merkkiä.
- `LocalOnly`: operaattorit, joita ei voi pitää yhteensopivina TiKV:n kanssa, kuten kavalulukosta kokonaislukuun muuntaminen, rajoittamattomat tai yli 38 merkin `numeric`-arvot, säännölliset lausekkeet `~`/`~*`, C:stä poikkeavat vertailujärjestelmät, `JSONB` ja `INET` sekä `Int128`/`Uint128`/`Uuid`-literals, joita TiPB-kääntäjä ei voi tuottaa.

## Merkitys

- Kolmiarvoinen logiikka: `AND` ja `OR` toimivat short-circuit-periaatteella; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ja `NULLIF` noudattavat PostgreSQLin semantiikkaa.
- Ylijuoksi palauttaa `22003`; jakaminen nollalla palauttaa `22012`.
- Eräsuodatus säästää vain ne rivit, joiden tulos on `TRUE`; olemassa oleva valintavektori leikataan bittikohtaisesti.
