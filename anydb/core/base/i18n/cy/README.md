# anydb_base

Math sylfaenol a rennir rhwng haenau anydb: unigolyn tenantiaid a dynodwyr gwrthrychau, fflagiau awdurdod, ystodau allwedd, stempau fersiwn, gwerthoedd PostgreSQL, `Datum` sero-lipio, micro-batiau colofnol a chamgymeriadau unedig.

Dim ond `anydb_int` y mae'n dibynnu arno, heb wneud IO. Defnyddir gan haenau uchaf i ddisgrifio ymwalchiant tenantiaid, ffiniau gofod allwedd, mathau ar-lein a semantig methiant.

Defnyddir `OwnedDatum`, `SqlDecimal` a mathau stemp amser gan y peiriant SQL, codio rhesi `core/tuple` a llwybr dadgodio `kv/tikv` ar yr un pryd; felly, cadwir dibyniaethau degolion manwl ac amser i'w rhannu ar lefel crate, heb eu hangu yn ôl nodweddion dialect SQL.

## Defnydd

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Cadwir tenant rhif 0 i gyfres system; rhaid i tenantiaid busnes fod yn wahanol i sero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Ystod hanner-agored [prefix, strinc(prefix)); mae rhagflaen 0xFF cyfan yn ymestyn hyd at derfyn y gofod allwedd.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Mae numeric PostgreSQL yn cefnogi NaN a di-ben-draw positif a negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mae micro-batiau colofnol yn cadw colofnau lled cyson ac yn defnyddio map bit annibynnol i gofnodi gwerthoedd gwag.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rhyngwyneb

### Dynodwyr ac awdurdodau

- `TenantId`: dynodwr tenant `u64`; `SYS` yw 0 ac fe'i cadwir i gyfres system; mae `check_user` yn gwrthod tenantiaid system.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dynodwyr gwrthrychau cyfres ar bedair lefel o ofod enwau (`ScopeId` yn cael ei ddefnyddio ar gyfer ymwalchiant rhagflaen temlau cydweithredol Mod A, ac mae `ColId` hefyd yn gweithredu fel Fory Tag ID).
- `RoleScope`: eangder weinyddol rôl, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; diffiniad unigryw ar draws y stôr gyfan, gyda `to_u8` / `from_u8` ar gyfer codio a dadgodio metaddata.
- `StorageEpoch`: cenedlaeth storio; defnyddir `advance` ar gyfer torri O(1) ac ymwalchtau tasgau hyn.
- `PrivFlag`: fflagiau awdurdod `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; yn cefnogi gweithrediadau bit a chyfuniad `ALL`.

### Haenau storio

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; mae'r llwybr poeth yn defnyddio `Hot` yn ddiofyn.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: y strategaeth haenau a ysgrifennu ar gyfer `Copy`; `HOT_ONLY` yw'r diofyn heb gost, mae `is_hot_only` a `allows_write` yn `const fn`; mae `Cold` neu `ReadOnly` yn gwrthod ysgrifennu.

### Ystod allwedd

- `KeyBound`: tair math o derfyn: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ystod hanner-agored `[begin, end)`, yn darparu `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: y gwerth sy'n dilyn yn agos y rhagflaen; mae rhagflaen wag neu rhagflaen 0xFF cyfan yn dychwelyd `None`.

### Fersiynau a gofod allwedd

- `Tso`: Oracle Amser 64-bit monotonig a neilltuir gan PD TiKV (46 bit uchaf o ffilliyseddau ffisegol + 18 bit isaf o gownter rhesymegol), yn darparu `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: gwirio ID gofod allwedd 24-bit grwp TiKV API v2 (uchafswm `MAX_KEYSPACE_ID = 0x00FF_FFFF`); mae `api_v2_prefix` yn gweithredu 4 bait `[b'x', b2, b1, b0]`; mae `api_v2_upper_bound` yn rhoi'r terfyn uchaf eithredol, mae'r gofod allwedd olaf yn dychwelyd `[b'y']` i gyd-fynd â rheol TiKV bod `end_key` yn anwag.
- `KeyPrefix`: rhagflaen allwedd ffisegol a storir ar y stack mewnol (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), yn darparu `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: parth ymwalchiant gwreiddiol ar lefel grwp TiKV, yn cynnwys `Default` (`"anydb"`), `Named` (a luniwyd gan `named` a gwirir nad yw'n wag ac nad oes `'/'` ynddo) ac `Id(KeyspaceId)`.

### Gwerthoedd a mathau

- `PgNumeric`: degolion cyfyngedig ynghyd â `NaN`, `Infinity`, `-Infinity`; mae trefniant yn dilyn PostgreSQL; yn cefnogi dadansoddi, ffurfweddu a chylchdroi hanner i ffwrdd o ser.
- `SqlType`: mathau mewnol 19 PostgreSQL, mathau estynedig di-signal ac eang (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), yn ogystal â `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` MariaDB ac Oracle; mae `oid` / `from_oid` yn mapio dwyochrog, ac mae mathau estynedig hefyd yn darparu mapio blaen a chefn ar gyfer OIDau fector.
- `OidMap`: OIDau gwreiddiol PostgreSQL a'r ystod estynedig sefydlog `EXT_BASE`.

### Model data

- `Datum<'a>`: mabwysiad testun, bydd-ffatri a gwerthoedd, dadcodio sero-lipio; yn ogystal, `Date` (dinoedd ers epoc Unix), `Time` / `TimeTz` (micro-eiliadau), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: perchnogaeth testun, bydd-ffatri a fectorau; gellir ei a-mabwysiadu fel `Datum`.
- `PgInterval`: tri ran o `interval` PostgreSQL: misoedd, dyddiau a micro-eiliadau; mae misoedd a dyddiau yn ddefnyddiadau calendr, nid amseroedd sefydlog.
- `RowSlice<'a>`: Rhes sy'n ymgorffori 16 gwerth yn ymlaen gyda `SmallVec`.
- `BatchChunk`: Cefnfor colofnau lled sefydlog, map bitiau gwerthoedd gwag a dewis rhesi gweithredol trwy `SelVec`; mae `SelVec` yn cefnogi dewis pob rhes a maskiau bitiau.

### Cyfnodau terfyn

- `TimeoutKind`: Pum math o gyfnodau terfyn: ymholiadau, trafodion, aros diweithred o fewn trafodiad, aros clo ac aros diweithred sesiwn; mae `sqlstate` a `message` yn cyfateb i SQLSTATE a'r neges wreiddiol mewn PostgreSQL 19, ac mae `is_fatal` yn gwahaniaethu rhwng `ERROR` a `FATAL`.
- `TimeoutCeiling`: Cyfyngiad caled a osodir ar unrhyw lefel gan denant, cronfa ddata neu rôl; mae `strict_multi_tenant` yn darparu'r gwerth rhagosol ar gyfer ymwalgáu aml-denant; mae `0` yn golygu nad oes cyfyngiad ar y lefel honno. Mae `validate_child` yn gwrthod gosodiadau is-lefel sy'n llai cael na'r lefel gad; mae `validate_explicit_set` yn gwrthod gwerthoedd y tu hwnt i'r terfyn neu `0` a osodir yn benodol pan nad yw'r lefel gad yn sero (defnyddiwch `RESET` i etifeddu yn hytrach); mae `clamp_to` yn tynnu'r gosodiadau presennol yn galet yn ôl y lefel gad wrth weithredio.
- `TimeoutCfg`: Gwerthoedd cyfnod terfyn a ofynnir gan y sesiwn; mae `0` yn golygu nad oes cais wedi'i wneud, ac ni ellir troi draw unrhyw gyfyngiad nad yw'n sero.
- `EffectiveTimeout`: Mae `resolve` yn dewis y gwerth isaf nad yw'n sero o'r pedair lefel: cais sesiwn, tenant, cronfa ddata a rôl; dim ond y tri lefel olaf sy'n pennu `lock_ttl_cap_ms`, ac nid oes cyfyngiad cyffredinol ar lefel y broses.
- `resolve_conn_limit`: Dewis y cyfyngiad cysylltiadau effeithiol isaf o'r tri lefel—tenant, cronfa ddata a rôl; mae `0` a rhifau negyddol yn golygu nad oes cyfyngiad ar y lefel honno neu ei bod yn etifeddu; os nad oes cyfyngiad wedi'i osod ar unrhyw un o'r tri lefel, mae'n dychwelyd `0`.
- `TimeoutBudget`: Tri set o ddyddiadau cau `Instant` ar gyfer ymholiadau, trafodion a chloeon; mae'n darparu `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`; os oes cyfartaledd, caiff cloeon flaenoriaeth, ac os yw trafodiad yn gororodi, caiff ei hysbysu yn flaenoriaethol oherwydd `FATAL`.

### Gwallau aOffer

- `Error`: Gwallau wedi'u dosbarthu; mae `sqlstate` yn mapio i SQLSTATE PostgreSQL, mae `is_retryable` yn marcio gwrthdaro gellir eu hail-ysgrifennu, ac mae `to_pg_diag` yn eu troi'n ddiagnosis ar-lein.
- `PgDiag`: Mae'n mapio meysydd `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` o `ErrorResponse` v3 PostgreSQL, ac yn darparu `with_detail`, `with_hint`, `with_position`, `with_object` a chonstryctorion ar gyfer gwallau a geir yn aml.
- `pg_err`: 269 o gysonion SQLSTATE a 3603 o dempledi negeseuon gwall a gynhyrchwyd gan `tool/pgErrSync.js` o PostgreSQL 19; mae `lookup_errmsg_sqlstate` yn cyfateb negeseuon yn ôl darnau testun llythrennol ac yn dychwelyd SQLSTATE.
- `Result<T>`: Enw arall ar gyfer canlyniad sy'n defnyddio `Error` yn barhaus.
- `crc32`, `now_us`: Arwyddion gwiriadu a chlociau bras ar lefel micro-eiliad.
