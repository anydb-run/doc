# anydb_expr

anydb:n puhdaslaskentaperustainen skalaarilauseiden ydin.

Lauseet käännetään tasaiseksi viipaleeksi `ExprIr`; sama IR ohjaa sekä nolla-allokointista yksirivistä arviointia että `fearless_simd`-pohjaista sarakemuotoista mikropartioarviointia. Sisäiset funktiot kattavat PostgreSQL 19:n yleiset skalaarifunktiot, laajennetut kokonaislukupäätyypit sekä JSONB:n.

Ei riipu tulkitsijasta, hakemistosta eikä tallennusmoottorista, joten sitä voidaan käyttää offline-tilassa ilman tietokantayhteyttä.

## Käyttö

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Vakiolause: 2 + 3, joka sijoitetaan suoraan vain-lukuiseen osioon.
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

// Vakioleikkaus suoritetaan käännösaikana.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Yksirivinen arviointi: sarakkeen arvot toimittaa arviointiympäristö.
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

// Sarakemuotoinen arviointi: sama IR suodattaa mikropartiot ja päivittää valintavektorin.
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

Täydellinen esimerkki on tiedostossa `examples/expr.rs`.

## Ominaisuudet

Oletuksena mikään murrekohtainen ominaisuus ei ole käytössä; käännetään vain murresta riippumattomat skalaarytimet ja PostgreSQL-semantiikka.

- `pg`: PostgreSQL-semantiikka ja alaspäinohjauspäätökset.
- `mariadb`: MariaDB:n aritmetiikka, `ENUM`/`SET`, `YEAR`, vektorimuotoiset tekstimuunnokset sekä JSON- ja `MATCH AGAINST`-moduulit.
- `oracle`: Oracle-kohtaiset funktiot, kuten `NVL`, `DECODE`, `TO_CHAR`, päivämäärät sekä säännöllisten lausekkeiden haaroitus.

Jokainen ylämooduli (crate) aktivoi vain sen murrekielen, jonka se itse arvioi, joten Valkeyn ja hallintapinnan rakennuksissa ei käännä SQL-murrelauseita.

## Rajapinnat

- `ExprIr`, `ExprId`, `ExprNode`: tasainen lausepuu, jossa solmut ja parametrit säilytetään erillisinä viipaleina; tukee `'static const`-vakioita ja käännösaikaista leikkausta.
- `EvalCtx`, `eval_row`: yksirivinen arviointi, joka suorittaa laskennan iteratiivisesti kiinteällä pinorungolla; aritmetiikka ja vertailut eivät allokoi muistia.
- `eval_batch`, `eval_batch_project`: sarakemuotoinen mikropartioarviointi, jossa suodatus ja `int4`-aritmetiikan projektio hyödyntävät SIMD:tä sekä päivittävät `SelVec`-vektorin; tulos on sama kuin yksirivisessä arvioinnissa.
- `can_cast`, `type_class`: käännösaikainen muunnostaulukko, joka erottaa implisiittiset, määrittely- ja eksplisiittiset muunnokset.
- `FuncId`, `FUNC_BY_NAME`: `phf`-täydellisellä hashtauksella toteutettu sisäisten funktioiden rekisteri.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV:n alaspäinohjaussemantiikan arviointi, joka memoisoi `ExprIr`:n yhteiset osalauseet ja jonka aikavaativuus on `O(V + E)`.
- `SchemaHint`, `ColumnHint`: sarakkeiden ja parametrien staattiset tyypit, `numeric`-tarkkuudet sekä tekstin järjestämissäännöt.

## Sisäiset funktiot

- Merkkijonot: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alimerkkijonohaku perustuu `memchr::memmem`-toimintoon.
- Säännölliset lausekkeet: vain käyttäjän määrittelemät säännönlauseke-operaattorit sekä `regexp_*`-funktiot käyttävät `regex`- ja `fancy-regex`-kirjastoja.
- Aika ja UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sekä `uuidv4` ja `uuidv7`.
- JSONB: operaattoreihin `->`, `->>`, `#>`, `#>>`, `@>` ja `?` liittyvät funktiot, jotka perustuvat `sonic-rs`-kirjastoon.
- Matematiikka ja hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` jne.
- Vektorit: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroytimet ovat yhteensopivia TiKV:n `VectorFloat32`-tyypin kanssa.
- Laajennettujen kokonaislukutyyppien `i8`–`u128` ylivuoto- ja nollajako-tarkistukset delegoidaan `anydb_int`-moduulille.

## TiKV:n alaspäinohjaus

- `ExactPushable`: operaattorit, joiden semantiikka on täysin ekvivalentti TiKV:n kanssa, kuten kolmiarvoinen logiikka, `IS NULL`, kokonaislukujen ja kiinteäpituisten binaaristen arvojen vertailut sekä `vec_l2_norm` ja `vec_dims`.
- `GuardPushable`: operaattorit, jotka voidaan ohjata alaspäin vasta, kun suorituskerros on todistanut tarvittavat ehdot. Uimakomma-operaattorien operaandien ja tulosten on oltava äärellisiä; kokonaislukujen jakojen jakajan ei saa olla nolla eikä osamäärä saa ylivuotaa; vektorietäisyyksien `f32`-akumulaation ei saa ylivuotaa; kosinusetäisyyden tapauksessa vektorin ei myöskään saa olla nollavektori; `numeric`-tyypin tarkkuuden ei saa ylittää 38:aa.
- `LocalOnly`: operaattorit, joita ei voida pitää TiKV:n kanssa yhdenmukaisina, kuten uimakomman muuntaminen kokonaisluvuksi, rajoittamattomat tai yli 38-bittiset `numeric`-arvot, säännöllisten lausekkeiden `~`/`~*`, C-kielen järjestämissäännöistä poikkeavat järjestämissäännöt sekä `JSONB` ja `INET`, samoin kuin TiPB-kääntäjän ei pysty toteuttamaa `Int128`/`Uint128`/`Uuid`-literaaleja eikä korvaamattomia parametreja.

## Semantiikka

- Kolmiarvoinen logiikka: `AND` ja `OR` käyttävät oikosulkua; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ja `NULLIF` ovat yhteensopivia PostgreSQLin kanssa.
- Ylivuoto palauttaa koodin `22003` ja nollajako koodin `22012`.
- Erityiskäsittelyn suodatus säilyttää vain rivit, joiden tulos on `TRUE`; jo olemassa oleva valintavektori yhdistetään bittein leikkauksella.
