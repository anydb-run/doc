# anydb_base

Mathemateg sylfaenol a rennir ym mhob haen o anydb: unigrywyr org a gwrthrychau, bitiau preintiau, ystodion allwedd, stampiau fersiwn, rhifau PostgreSQL, `Datum` sero-copi, micro-grwpiau colofnol, a chyfeithiadau unedig.

Nid yw'n dibynnu ar ddim ond `anydb_int` ac nid yw'n gwneud unrhyw I/O. Defnyddir ef gan haenau uchaf i ddisgrifio ymweithrediad org, ffiniau gofod allwedd, mathau gwifren, a semantig methiant.

Defnyddir `OwnedDatum`, `SqlDecimal`, a mathau tymherd ar yr un pryd gan y peiriant SQL, codio rhes `core/tuple`, a llwybr dadcodi `kv/tikv`. Felly, mae dibyniaethau degol a thymherd uchel-ddarganodraeth yn parhau i gael eu rhannu ar lefel y crate, ac nid ydynt yn cael eu rhannu'n nodweddion ar gyfer pob dialekt SQL.

## Defnydd

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Arbedir Org 0 ar gyfer catalog y system; rhaid i orgau busnes fod yn fwy na sero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Cyfwng hanner-agored [prefix, strinc(prefix)); mae rhagflaenydd 0xFF yn ymestyn hyd at ddiwedd y gofod allwedd.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Mae rhifau PostgreSQL yn cefnogi NaN ac anfeidredd positif/negyddol.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mae micro-grwpiau colofnol yn storio colofnau lled sefydlog ac yn defnyddio bitmap ar wahân i gofnodi nulls.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rhyngwyneb

### Hunaniaeth a Phreintiau

- `OrgId`: unigryw org `u64`; `SYS` yw 0 ac arbedir ar gyfer catalog y system. Mae `check_user` yn gwrthod yr org system.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: unigrywyr enwfan pedair lefel a gwrthrychau catalog (`ScopeId` yn darparu ymweithrediad arweiniol ar gyfer templedau cydweithredol Modd A; mae `ColId` hefyd yn gwasanaethu fel ID Tag Fory).
- `RoleScope`: ehangder gweinyddol rôl — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Dyma'r diffiniad unigol ym mhob rhan o'r repo; darperir `to_u8` / `from_u8` ar gyfer codio a dadcodi metaddata.
- `StorageEpoch`: y genhedlaeth storio. Defnyddir `advance` ar gyfer torri O(1) ac i wahanu tasgau hen.
- `PrivFlag`: bitiau preintiau ar gyfer `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, a `MAINTAIN`, gyda chefnogaeth ar gyfer gweithrediadau bit a'r cyfuniad `ALL`.

### Haenau storio

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; mae'r llwybr poeth yn rhagosodedig i `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: haenu a pholisï ysgrifennu ar gyfer `Copy`; `HOT_ONLY` yw'r rhagosodedd heb orben; mae `is_hot_only` a `allows_write` yn `const fn`; mae `Cold` neu `ReadOnly` yn gwrthod ysgrifennu.

### Ystodion allwedd

- `KeyBound`: tri math o derfynau — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: cyfwng hanner-agored `[begin, end)`; yn darparu `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, a `fingerprint`.
- `strinc`: cyfryw ar unwaith ar ôl rhagflaenydd; yn dychwelyd `None` ar gyfer rhagflaenydd gwag neu ragflaenydd sy'n cynnwys dim ond `0xFF`.

### Fersiwn a gofod allweddi

- `Tso`: Oracle Tâmsos monotonig 64-bit a neilltuir gan TiKV PD (46 bit milieiliad ffisegol ordd uchaf + 18 bit cyfrifnydd rhesymegol ordd isaf); yn darparu `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: yn dilysu ID gofod allweddi clwstwr 24-bit ar gyfer API v2 TiKV (uchafswm `MAX_KEYSPACE_ID = 0x00FF_FFFF`); mae `api_v2_prefix` yn cynhyrchu 4 byt `[b'x', b2, b1, b0]`; mae `api_v2_upper_bound` yn rhoi'r uchafswm eithriedig, gan ddychwelyd `[b'y']` ar gyfer y gofod allweddi olaf i gyd-fynd â rheol `end_key` anwag TiKV.
- `KeyPrefix`: rhagflaenydd allwedd ffisegol mewn stac mewnol (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); yn darparu `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, a `range`.
- `RootScope`: cwmpas ynysu gwreiddiol lefel clwstwr TiKV, sy'n cynnwys `Default` (`"anydb"`), `Named` (a luniwyd drwy `named`; wedi'i ddilysu fel na chaiff fod yn wag ac nad oes `/'` ynddo), a `Id(KeyspaceId)`.

### Rhifau a mathau

- `PgNumeric`: degolion meidraidd ynghyd â `NaN`, `Infinity`, `-Infinity`; mae'r drefniant yn dilyn PostgreSQL; yn cefnogi dadansoddi, ffurfweddu, a chylchdroi hanner i ffwrdd o sero.
- `SqlType`: mathau mewnol PostgreSQL 19, mathau ymestynedig anarwydd a llydan (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ynghyd â `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` MariaDB ac Oracle; mae `oid` / `from_oid` yn ddeu-gyfeiriadol, ac mae mathau ymestynedig hefyd yn cario mapiau OID trefn i fyny ac i lawr.
- `OidMap`: OID brodorol PostgreSQL a'r ystod ymestyniad sefydlog `EXT_BASE`.

### Model Data

- `Datum<'a>`: yn benthyg testun, mynnau byta, a gwerthoedd rhifiadol ar gyfer dadgodio heb gopïo; yn cynnwys hefyd `Date` (dyddiau ers epoch Unix), `Time` / `TimeTz` (microeiliadau), `Interval`, `Vector`, `Oid`, a `Jsonb`.
- `OwnedDatum`: yn berchen ar destun, mynnau byta, a fectorau, a gellir ei ail-benthyg fel `Datum`.
- `PgInterval`: Ymddangosiad tri-chyfannedd o `interval` PostgreSQL mewn misoedd, dyddiau ac microeiliadau, lle mae misoedd a dyddiau yn gymaint sy'n seiliedig ar y calendr yn hytrach nag yn gyfnodau amser sefydlog.
- `RowSlice<'a>`: Rhes sy'n cynnwys 16 gwerth mewn `SmallVec`.
- `BatchChunk`: Mewnbynniad colofn lled-safonol, map null, a `SelVec` ar gyfer dethol rhesi gweithredol; mae `SelVec` yn cefnogi dewis pob un a mask bitiau.

### Amser-derfyn

- `TimeoutKind`: Pum categori o amser-derfyn—cyfarwyddyd, trafodiad, aros yn ddiactif mewn trafodiad, aros am glo, ac aros yn ddiactif y sesiwn. Mae `sqlstate` a `message` yn cyfateb i SQLSTATE a testun gwreiddiol y neges yn PostgreSQL 19; mae `is_fatal` yn gwahaniaethu rhwng `ERROR` a `FATAL`.
- `TimeoutCeiling`: Sefyllfa galed a osodir ar lefel yr sefydliad, y gronfa ddata, neu'r rôl. Mae `strict_multi_org` yn darparu'r rhagosodedig ar gyfer ymwalgáu aml-sefydliad; mae `0` yn golygu nad oes cyfyngiad ar y lefel honno. Mae `validate_child` yn gwrthod gosodiad ar lefel isos os yw'n llai llym na'i rieni; mae `validate_explicit_set` yn gwrthod gwerthoedd y tu hwnt i'r ystod a `0` eglur pan fydd y rhiant yn fwy na sero (defnyddiwch `RESET` i etifeddu yn lle hynny); mae `clamp_to` yn tynhau gosodiadau presennol ar y weithrediad i gyllell y rhiant.
- `TimeoutCfg`: Gwerth yr amser-derfyn a geisiodd y sesiwn; mae `0` yn golygu nad oedd wedi'i geisio ac ni all ymddwyn yn erbyn unrhyw gyllell nad yw'n sero.
- `EffectiveTimeout`: Mae `resolve` yn dewis y gwerth lleiaf nad yw'n sero ymhlith y pedair haen—ceisiad y sesiwn, yr sefydliad, y gronfa ddata, a'r rôl; caiff `lock_ttl_cap_ms` ei benderfynu'n unig gan y tri haen olaf, heb unrhyw gyllell gyffredinol ar lefel y broses.
- `resolve_conn_limit`: Dewisir y cyllell cysylltiad effeithiol leiaf ymhlith haenau'r sefydliad, y gronfa ddata, a'r rôl; mae `0` neu werth negyddol yn golygu nad oes cyfyngiad neu etifeddu ar yr haen honno. Os nad yw unrhyw un o'r tri haen yn gosod cyfyngiad, mae'n dychwelyd `0`.
- `TimeoutBudget`: Tri set o ddyddiadau terfyn `Instant` ar gyfer cyfarwyddydau, trafodion, a chloi, gan ddatgelu `effective_deadline`, `remaining_ms`, `remaining_dur`, a `expired_kind`. Os yw'r gwerthoedd yn hafal, mae amser-derfynau clo yn cael blaenoriaeth; mae amser-derfynau trafodiad yn cael eu dangos yn gyntaf oherwydd eu bod yn `FATAL`.

### Gwallau a Uthylïadau

- `Error`: Gwallau wedi'u categorïo. Mae `sqlstate` yn cyfateb i SQLSTATE PostgreSQL, mae `is_retryable` yn marcio gwrthdaro y gellir eu hailgeisio, ac mae `to_pg_diag` yn eu trosi i ddiagnostig ar y llinell.
- `PgDiag`: Mae'n mapio meysydd `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` o `ErrorResponse` fersiwn 3 PostgreSQL; mae'n darparu `with_detail`, `with_hint`, `with_position`, `with_object`, a chonstryctoriau ar gyfer achosion gwall cyffredin.
- `pg_err`: 269 o gysonion SQLSTATE a 3,603 o deimplau negeseuon camgymeriad a gynhyrchwyd o PostgreSQL 19 gan `tool/pgErrSync.js`; mae `lookup_errmsg_sqlstate` yn cyfateb negeseuon yn ôl darnau llythrennol ac yn dychwelyd y SQLSTATE.
- `Result<T>`: Enw galluogol canlyniad sy'n defnyddio `Error` bob amser.
- `crc32`, `now_us`: Cofnodwch gwyriadau a chloc â chyrain bras â chydraniad microeiliadau.
