# anydb_expr

Jezgra za čisti izračun skalarnih izraza u anydb-u.

Izrazi se kompiliraju u ravni isječak od `ExprIr`; isti IR upravlja i procjenom pojedinog retka bez dodjele memorije i stupčevom procjenom mikroskupina na temelju `fearless_simd`. Ugrađene funkcije pokrivaju uobičajene skalare PostgreSQL 19, proširene cijele brojeve i JSONB.

Ne ovisi o analizatoru, katalogu ni motoru pohrane te može raditi offline bez veze s bazom podataka.

## Uporaba

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, nalazi se izravno u segmentu za čitanje.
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

// Sabijanje konstanti obavlja se u vrijeme kompiliracije.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Procjena pojedinog retka: vrijednosti stupaca osigurava kontekst procjene.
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

// Stupčeva procjena: isti IR filtrira mikroskupinu i ažurira vektor odabira.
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

Pogledajte `examples/expr.rs` za kompletan primjer.

## Značajke

Zadano nijedna značajka dijalekata nije uključena; kompiliraju se samo dijalekt-nezavisna jezgra skalarne procjene i PostgreSQL semantika.

- `pg`: PostgreSQL semantika i određivanje pushdowna.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, pretvorba vektorskog teksta, JSON i modul `MATCH AGAINST`.
- `oracle`: Specifične Oracle funkcije, uključujući `NVL`, `DECODE`, `TO_CHAR`, grane za datume i redovne izraze.

Svaki nadređeni kufar omogućuje samo dijalekte koje doista evaluira; stoga se pri izgradnji Valkeyja i kontrolne razine ne kompiliraju izrazi SQL dijalekata.

## Sučelja

- `ExprIr`, `ExprId`, `ExprNode`: ravno stablo izraza u kojem su čvorovi i argumenti pohranjeni u dva zasebna resa, uz podršku za konstante `'static const` i kompilacijsko skraćenje.
- `EvalCtx`, `eval_row`: evaluacija jednog retka koja se iterativno izvršava na fiksnom stekovskom okviru; aritmetika i usporedbe ne izvode alokacije.
- `eval_batch`, `eval_batch_project`: stupčana evaluacija mikroslojeva; filtriranje i projekcije aritmetike `int4` koriste SIMD, ažuriraju `SelVec` te proizvode rezultate usklađene s evaluacijom jednog retka.
- `can_cast`, `type_class`: kompilacijska matrica pretvaranja koja razlikuje implicitna, dodjeljiva i eksplicitna pretvaranja.
- `FuncId`, `FUNC_BY_NAME`: ugrađeni registar funkcija koji koristi `phf` savršeno hasiranje.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: određivanje semantike prebacivanja u TiKV, memoizirano nad zajedničkim podizrazima u `ExprIr` sa složenošću `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statički tip, preciznost `numeric` i kolacija teksta za stupce i parametre.

## Ugrađene funkcije

- Nizovi znakova: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pretraživanje podnizova temelji se na `memchr::memmem`.
- Redoviti izrazi: samo korisnički definirani operatori regularnih izraza i funkcije `regexp_*` koriste `regex` i `fancy-regex`.
- Vrijeme i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kao i `uuidv4` i `uuidv7`.
- JSONB: funkcije koje odgovaraju operatorima `->`, `->>`, `#>`, `#>>`, `@>` i `?`, temeljene na `sonic-rs`.
- Matematika i hasiranje: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i ostalo.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojezgra je uskladena s `VectorFloat32` u TiKV-u.
- Provjere prelijevanja i dijeljenja nulom za proširene cijele brojeve (`i8` do `u128`) delegirane su na `anydb_int`.

## Prebacivanje u TiKV

- `ExactPushable`: operatori čija je semantika potpuno ekvivalentna TiKV-u, uključujući trovrednosnu logiku, `IS NULL`, usporedbe cijelih brojeva i binarnih podataka fiksne duljine, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: moguće gurnuti tek nakon što izvršni sloj potvrdi ispunjenost potrebnih uvjeta. Operatori s pomičnim zarezom zahtijevaju da operandi i rezultati budu konačni; cjelobrojno dijeljenje zahtijeva nenulti djelitelj i količnik koji ne uzrokuje prelijevanje; operatori za vektorsku udaljenost zahtijevaju da `f32` akumulacija ne uzrokuje prelijevanje; kosinusna udaljenost dodatno zahtijeva vektore različite od nule; `numeric` zahtijeva preciznost koja ne prelazi 38 znamenki.
- `LocalOnly`: operatori koji se ne mogu održavati u skladu s TiKV-om, poput pretvaranja brojeva s pomičnim zarezom u cjelobrojne vrijednosti, neograničenih ili `numeric` vrijednosti s više od 38 znamenki, regularnih izraza `~`/`~*`, kolacija koje nisu C, `JSONB` i `INET`, kao i literalnih vrijednosti `Int128`/`Uint128`/`Uuid` i nezamijenjenih parametara koje TiPB kompilator ne može izbaciti.

## Semantika

- Trovrjednosna logika: `AND` i `OR` primjenjuju kratko spojene operacije; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` slijede semantiku PostgreSQLa.
- Prelijevanje vraća `22003`; dijeljenje nulom vraća `22012`.
- Grupno filtriranje zadržava samo retke čiji je rezultat `TRUE`; postojeći vektor odabira presijeca se bit po bit.
