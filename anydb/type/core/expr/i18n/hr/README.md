# anydb_expr

Jezgra za čisti izračun skalarnih izraza u anydb-u.

Izrazi se kompiliraju u ravne rezanje tipa `ExprIr`; isti međupredstavnik pokreće i evaluaciju po redove bez dodjele memorije i stupčevnu mikro-batch evaluaciju na temelju `fearless_simd`. Ugrađene funkcije obuhvaćaju uobičajene skalare PostgreSQLa 19, proširene cijele brojeve i JSONB.

Ne ovisi o parseru, katalogu ni mehanizmu pohrane, pa može raditi izvan mreže bez veze s bazom podataka.

## Upotreba

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, izravno smješten u odjeljak samo za čitanje.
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

// Skraćivanje konstanti provodi se tijekom kompilacije.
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

// Stupčeva evaluacija: isti međupredstavnik filtrira mikro-batcheve i ažurira vektor selekcije.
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

Potpuni primjer potražite u `examples/expr.rs`.

## Značajke

Zadano nisu omogućene značajke nijednog dijalekta; kompiliraju se samo skalarni jezgre neovisni o dijalektu i semantika PostgreSQLa.

- `pg`: semantika PostgreSQLa i provjera prebacivanja dolje.
- `mariadb`: aritmetika MariaDB-a, `ENUM`/`SET`, `YEAR`, pretvorbe vektorskih tekstualnih podataka, JSON te modul `MATCH AGAINST`.
- `oracle`: Oracleove posebne funkcije, uključujući `NVL`, `DECODE`, `TO_CHAR`, datum te grananje regularnih izraza.

Svaki nadređeni crate omogućuje samo dijalekt koji doista evaluira; stoga se pri izgradnji Valkeyja i kontrolne razine ne kompiliraju izrazi SQL dijalekata.

## Sučelja

- `ExprIr`, `ExprId`, `ExprNode`: ravno stablo izraza u kojem su čvorovi i parametri pohranjeni u dva zasebna reznja, uz podršku za `'static const` konstante i skraćivanje tijekom kompilacije.
- `EvalCtx`, `eval_row`: evaluacija po redove koja se iterativno izvršava na fiksnoj steknoj okviru; aritmetičke i usporedne operacije ne dodjeljuju memoriju.
- `eval_batch`, `eval_batch_project`: stupčeva mikro-batch evaluacija; filtriranje i projekcija aritmetike tipa `int4` koriste SIMD, ažuriraju `SelVec` te generiraju rezultate usklađene s evaluacijom po redove.
- `can_cast`, `type_class`: matrica pretvorbi izrađena tijekom kompilacije koja razlikuje implicitne, dodjelne i eksplicitne pretvorbe.
- `FuncId`, `FUNC_BY_NAME`: registar ugrađenih funkcija koji koristi `phf` savršeno heširanje.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: provjere semantike prebacivanja dolje za TiKV, koje memoiziraju zajedničke podizraze u `ExprIr` uz složenost `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statički tipovi stupaca i parametara, preciznost tipa `numeric` te pravila sortiranja teksta.

## Ugrađene funkcije

- Nizovi znakova: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pretraživanje podnizova temelji se na `memchr::memmem`.
- Regularni izrazi: samo operator regularnih izraza koji definira korisnik i funkcije `regexp_*` koriste `regex` i `fancy-regex`.
- Vrijeme i UUID-ovi: `now`, `date_trunc`, `extract`, `age`, `timezone`, kao i `uuidv4` i `uuidv7`.
- JSONB: funkcije koje odgovaraju operatorima `->`, `->>`, `#>`, `#>>`, `@>` i `?`, uz podršku `sonic-rs`.
- Matematika i heširanje: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i drugo.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojezgra je usklađena s `VectorFloat32` u TiKV-u.
- Provjer prekoračenja i dijeljenja nulom za proširene cijele brojeve (od `i8` do `u128`) prepuštene su `anydb_int`.

## Prebacivanje u TiKV

- `ExactPushable`: operatori čija je semantika potpuno ekvivalentna TiKV-u, uključujući trovrednosnu logiku, `IS NULL`, usporedbe cijelih brojeva i binarnih podataka fiksne duljine, `vec_l2_norm` te `vec_dims`.
- `GuardPushable`: mogu se prebaciti dolje tek nakon što se na razini izvršavanja dokaže da su ispunjeni potrebni uvjeti. Operatori s pomičnim zarezom zahtijevaju da operandi i rezultat budu konačne vrijednosti; cijelobrojna dijeljenja zahtijevaju da divitelj bude različit od nule i da količnik ne dovede do prekoračenja; operatori vektorskih udaljenosti zahtijevaju da zbrajanje `f32` ne dovede do prekoračenja; kosinusna udaljenost dodatno zahtijeva da vektor ne bude nulti; `numeric` zahtijeva da preciznost ne premašuje 38 znamenki.
- `LocalOnly`: operatori čija se semantika ne može uskladiti s TiKV-om, poput pretvorbe pomičnog zarez u cijeli broj, `numeric` vrijednosti bez ograničenja ili s više od 38 znamenki, operatora regularnih izraza `~`/`~*`, pravila sortiranja koja nisu C, `JSONB` i `INET`, kao i literalnih vrijednosti tipova `Int128`/`Uint128`/`Uuid` koje kompilator TiPB-a ne može generirati te nezamijenjenih parametara.

## Semantika

- Trovrednosna logika: `AND` i `OR` podržavaju skraćeno izvršavanje; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` slijede semantiku PostgreSQLa.
- Prekoračenje vraća `22003`; dijeljenje nulom vraća `22012`.
- Masovno filtriranje zadržava samo retke čiji je rezultat `TRUE`; postojeći vektor selekcije obrađuje se operacijom logičkog I.
