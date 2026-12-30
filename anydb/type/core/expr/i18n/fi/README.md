# anydb_expr

Anydb:n puhdas laskentaan perustuva skalaari-ilmausydin.

Lauseke käännetään `ExprIr`-tyypin tasaiseksi viipaleeksi; sama väliesitys ohjaa sekä nollakäytön yksirivistä arviointia että `fearless_simd`-pohjaista sarakemuotoista mikropartioarviointia. Sisäiset funktiot kattavat yleiset PostgreSQL 19 -skalaarit, laajennetut kokonaisluvut sekä JSONB:n.

Se ei ole riippuvainen jäsentimestä, hakemistosta eikä tallennusmoottorista, joten se voi toimia offline-tilassa ilman tietokantayhteyttä.

## Käyttö

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Vakioilmaus: 2 + 3, joka sijaitsee suoraan vain-lukualueella.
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

// Vakioleikkaus tehdään käännösaikana.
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

// Sarakemuotoinen arviointi: sama väliesitys suodattaa mikropartiot ja päivittää valintavektorin.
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

Oletusarvoisesti mikään dialektiominaisuus ei ole käytössä; käännetään ainoastaan dialektista riippumattomat skalaariytimet sekä PostgreSQL-semantiikka.

- `pg`: PostgreSQL-semantiikka ja alaspäin työntämisen arviointi.
- `mariadb`: MariaDB:n aritmetiikka, `ENUM`/`SET`, `YEAR`, vektorimuotoiset tekstimuunnokset, JSON sekä `MATCH AGAINST`-moduuli.
- `oracle`: Oracleen spesifiset funktiot, kuten `NVL`, `DECODE`, `TO_CHAR`, päivämäärät sekä säännöllisten lausekkeiden haaroitus.

Jokainen ylävirran crate ottaa käyttöön vain sen itse arvioiman dialektin; siksi Valkey- ja hallintatasorakennukset eivät käännä SQL-dialektin ilmaisuja.

## Käyttöliittymät

- `ExprIr`, `ExprId`, `ExprNode`: Tasainen ilmauspuu, jonka solmut ja parametrit tallennetaan kahteen erilliseen viipaleeseen; se tukee `'static const`-vakioita ja käännösaikaista leikkausta.
- `EvalCtx`, `eval_row`: Yksirivinen arviointi, joka suoritetaan iteratiivisesti kiinteällä pinorungolla; aritmetiikka ja vertailut eivät varaa muistia.
- `eval_batch`, `eval_batch_project`: Sarakemuotoinen mikropartioarviointi; suodatus ja `int4`-aritmetiikan projektio käyttävät SIMD:tä, päivittävät `SelVec`-vektorin ja tuottavat yksirivisen arvioinnin kanssa yhdenmukaiset tulokset.
- `can_cast`, `type_class`: Käännösaikainen muunnostaulukko, joka erottaa implisiittiset muunnokset, määrittelymuunnokset ja eksplisiittiset muunnokset.
- `FuncId`, `FUNC_BY_NAME`: Sisäisten funktioiden rekisteri, joka käyttää `phf`-täydellistä hashausta.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV:n alaspäin työntämisen semantiikan arvioijat, jotka memoisoivat `ExprIr`-tyypin yhteiset osailmaukset; aikavaativuus on `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Sarakkeiden ja parametrien staattiset tyypit, `numeric`-tarkkuus sekä tekstin järjestämissäännöt.

## Sisäänrakennetut funktiot

- Merkkijonot: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alimerkkijonon haku perustuu `memchr::memmem`-toimintoon.
- Säännölliset lausekkeet: Ainoastaan käyttäjän määrittelemät regex-operaattorit ja `regexp_*`-funktiot käyttävät `regex`- ja `fancy-regex`-kirjastoja.
- Aika ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sekä `uuidv4` ja `uuidv7`.
- JSONB: Operaattoreita `->`, `->>`, `#>`, `#>>`, `@>` ja `?` vastaavat funktiot, jotka perustuvat `sonic-rs`-kirjastoon.
- Matematiikka ja hashaus: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` jne.
- Vektorit: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroydin on yhdenmukainen TiKV:n `VectorFloat32`-tyypin kanssa.
- Laajennettujen kokonaislukujen (`i8`–`u128`) ylivuoto- ja nollalla jakamisen tarkistukset delegoidaan `anydb_int`-kirjastolle.

## TiKV:n alaspäin siirto

- `ExactPushable`: Operaattorit, joiden semantiikka on täysin yhdenmukainen TiKV:n kanssa; niihin kuuluvat kolmen arvon logiikka, `IS NULL`, kokonaislukujen ja kiinteäpituisten binaaristen arvojen vertailut, `vec_l2_norm` sekä `vec_dims`.
- `GuardPushable`: Alaspäin työntäminen on sallittua vasta, kun suorituskerroksessa on todistettu, että vaaditut ehdot täyttyvät. Liukulukuoperaattoreiden tapauksessa sekä operandien että tuloksen on oltava äärellisiä; kokonaislukujen jakolaskussa jakajan on oltava nollasta poikkeava eikä osamäärä saa ylivuotaa; vektorietäisyysoperaattoreiden tapauksessa `f32`-summauksen ei saa ylivuotaa; kosinusetäisyyden tapauksessa vektorin on lisäksi oltava nollasta poikkeava; `numeric`-tyypin tarkkuus saa olla enintään 38 numeroa.
- `LocalOnly`: Operaattorit, joiden semantiikkaa ei voida pitää yhdenmukaisena TiKV:n kanssa; niihin kuuluvat liukulukujen muuntaminen kokonaisluvuiksi, rajoittamattomat tai yli 38 numeron `numeric`-arvot, säännöllisten lausekkeiden operaattorit `~`/`~*`, muut kuin C-kielen järjestämissäännöt, `JSONB` ja `INET` sekä TiPB-kääntäjän tuottamattomat `Int128`/`Uint128`/`Uuid`-literaalit ja korvaamattomat parametrit.

## Merkitys

- Kolmen arvon logiikka: `AND` ja `OR` tukevat oikosulkuarviointia; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ja `NULLIF` noudattavat PostgreSQL-semantiikkaa.
- Ylivuoto palauttaa koodin `22003`; nollalla jakaminen palauttaa koodin `22012`.
- Eräsuodatus säilyttää vain rivit, joiden tulos on `TRUE`; olemassa olevaan valintavektoriin tehdään bitittäinen AND-operaatio.
