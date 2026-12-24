# anydb_base

Mathau sylfaenol a rennir ar draws haenau anydb: dynodwyr sefydliad a gwrthrych, didau caniatâd, amrediadau allwedd, stampiau amser fersiwn, mathau rhifol PostgreSQL, `Datum` copi-sero, microbathau colofnog, a gwall unedig.

Dim ond ar `anydb_int` y mae'r modiwl hwn yn dibynnu, ac nid yw'n ymwneud ag unrhyw weithrediadau I/O. Mae modiwlau uwch yn ei ddefnyddio i ddisgrifio ynysu sefydliadau, ffiniau gofod allwedd, mathau trosglwyddo rhwydwaith, a semanteg methiant.

Mae `OwnedDatum`, `SqlDecimal`, a mathau stamp amser yn cael eu defnyddio ar yr un pryd gan yr injan SQL, amgodio rhesi `core/tuple`, a llwybrau datgodio `kv/tikv`. Felly, mae dibyniaethau degol manwl uchel a rhai cysylltiedig ag amser yn cael eu rhannu ar lefel y crate, ac ni chânt eu rhannu'n nodweddion gwahanol yn ôl tafodiaith SQL.

## Mesur CPU fesul cais

Mae `cpu::CpuMeter` yn darllen cloc CPU yr edau pan fydd tasg async yn dechrau a gorffen rhedeg. Ni chaiff amser a dreulir wedi'i atal wrth ddisgwyl am y rhwydwaith a chloeau ei gyfrif. Mae terfyn amser CPU un-tro grŵp diofyn y gwasanaeth a reolir yn 1 eiliad.

Mae `UsageSlice` yn gofnod sefydlog o 128 beit y mae'r cnewyllyn gwaith yn ei drosglwyddo i'r casglwr. Rhif defnyddiwr cronfa ddata sefydlog ar adeg dilysu yw `user_id`; mae sero yn golygu nad yw'n perthyn i neb. Mae `cpu_ns` yn cadw nanosecs CPU yr edau, ac fe'u cyfrifir fesul defnyddiwr cyn eu trosi. Nid yw rolau mewngofnodi a chyfrifon diagnostig mewn microsecondau yn rhan o'r bilio.

## Enghraifft o ddefnydd

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Mae sefydliad 0 wedi'i gadw ar gyfer cyfeiriaduron system; rhaid i sefydliadau busnes fod yn werthoedd di-sero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Cyfwng caeedig ar y chwith, agored ar y dde [prefix, strinc(prefix)); gellir ymestyn rhagddodiad 0xFF llawn hyd at ddiwedd y gofod allweddau.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Mae mathau rhifol PostgreSQL yn cefnogi NaN yn ogystal â diddymdra positif a negyddol.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mae storio micro-batiau colofnog yn storio colofnau o led sefydlog, ac yn defnyddio mapiau didau ar wahân i gofnodi gwerthoedd gwag.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rhyngwyneb

### Hunaniaeth a Chaniatadau

- `OrgId`: dynodydd sefydliad o fath `u64`; mae `SYS` yn cyfateb i 0, wedi'i gadw ar gyfer catalog y system. Bydd `check_user` yn gwrthod sefydliad system.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dynodyddion ar gyfer gofodau enw lefel pedwar a gwrthrychau catalog.
- `RoleScope`: cwmpas rheoli'r rôl — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Mae'r diffiniad hwn yn unigryw yn y codbae cyfan; mae'n darparu dulliau `to_u8` / `from_u8` ar gyfer amgodio a dadgodio metadata.
- `StorageEpoch`: epoc storio. Defnyddir `advance` i weithredu torri O(1) ac ynysu tasgau darfodedig.
- `PrivFlag`: didau caniatâd sy'n cyfateb i `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` a `MAINTAIN`; yn cefnogi gweithrediadau didau a chyfuniad `ALL`.

### Haenau storio

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; mae'r llwybr poeth yn ddiofyn i `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: haenu a pholisi ysgrifennu `Copy`; `HOT_ONLY` yw'r gwerth diofyn dim cost; mae `is_hot_only` a `allows_write` yn `const fn`; mae `Cold` neu `ReadOnly` ill dau yn gwrthod ysgrifennu.

### Ystod allweddau

- `KeyBound`: tri math o benbwynt — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: cyfwng hanner-agored `[begin, end)`; mae'n darparu `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: olynydd uniongyrchol rhagddodiad; rhagddodiad gwag neu ragddodiad pob `0xFF` yn dychwelyd `None`.

### Fersiwn a gofod allweddi

- `Tso`: oracl stamp amser monotonaidd 64-did a ddyrannwyd gan TiKV PD (46 did uchel milisecend ffisegol + 18 did isel cownter rhesymegol); yn darparu `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: yn dilysu ID gofod allwedd clwstwr 24-did TiKV API v2 (terfyn uchaf `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` yn allbynnu 4 beit `[b'x', b2, b1, b0]`; `api_v2_upper_bound` yn dychwelyd terfyn uchaf eithriol, mae'r gofod allwedd olaf yn dychwelyd `[b'y']` i gydymffurfio â rheol `end_key` nad yw'n wag TiKV.
- `KeyPrefix`: rhagddodiad allwedd ffisegol mewnlin ar y stac (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); yn darparu `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: cwmpas ynysu gwraidd lefel clwstwr TiKV, yn cynnwys `Default` (`"anydb"`), `Named` (a adeiladir trwy `named`; yn dilysu nad yw'n wag ac nad oes `'/'` ynddo) a `Id(KeyspaceId)`.

### Rhifau a mathau

- `PgNumeric`: degolion meidraidd a `NaN`, `Infinity`, `-Infinity`; mae'r trefnu yn dilyn PostgreSQL; yn cefnogi parsio, fformatio a thalgrynnu hanner i ffwrdd o sero.
- `SqlType`: mathau mewnol PostgreSQL 19, mathau estyniad di-lofnod a llydan (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), yn ogystal â `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` MariaDB ac Oracle; trosi dwyffordd `oid` / `from_oid`, mae mathau estyniad hefyd yn cario mapio OID arae ymlaen/yn ôl.
- `OidMap`: OID brodorol PostgreSQL ac ystod estyniad sefydlog `EXT_BASE`.

### Model Data

- `Datum<'a>`: dadgodiad sero-lipio drwy fenthygu testun, bytedd a gwerthoedd rhifol; mae hefyd yn cynnwys `Date` (nifer y dyddiau ers dechrau'r cyfnod Unix), `Time` / `TimeTz` (microeiliadau), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: mae'n berchen ar destun, bytedd a fector, ac yn gallu cael ei fenthygu eto fel `Datum`.
- Math `interval` PostgreSQL a gynrychiolir gan dri chydran—mis, diwrnod a microeiliadau—lle mae'r mis a'r diwrnod yn feintiau amser seiliedig ar y calendr, yn hytrach na gwerthoedd sy'n cynrychioli cyfnod amser sefydlog.
- Strwythur rhes sy'n cynnwys 16 gwerth yn uniongyrchol (inline) mewn un `SmallVec`.
- Mae'n cynnwys byffer colofnau lled sefydlog, map bitiau gwerthoedd gwag, a `SelVec` ar gyfer dewis rhesi gweithredol; mae `SelVec` yn cefnogi dewis holl res a maskiau bit.

### Amser-derfyn

- Pum categori amser terfyn—geiriad, trafodiad, aros heb weithgymryd o fewn trafodiad, aros am glo, a sesiwn heb weithgymryd. Mae `sqlstate` a `message` yn cyfateb i SQLSTATE a thestun gwreiddiol y neges yn PostgreSQL 19; defnyddir `is_fatal` i wahanu rhwng `ERROR` a `FATAL`.
- Uchafswm gorfodol a osodir ar lefel yr sefydliad, y gronfa ddata neu'r rôl. Mae `strict_multi_org` yn darparu gwerth rhagosodedig ar gyfer g wahoddi rhwng sefydliadau lluosog; mae `0` yn golygu nad oes cyfyngiad ar y lefel honno. Mae `validate_child` yn gwrthod gosodiadau plentyn sy'n llai llym na'r rhiant; mae `validate_explicit_set` yn gwrthod gwerthoedd y tu hwnt i'r ystod, yn ogystal ag `0` a osodir yn benodol pan nad yw gwerth y rhiant yn sero (defnyddiwch `RESET` os bydd angen etifeddu); mae `clamp_to` yn tynnu'r gosodiadau presennol yn ystod rhedeg er mwyn eu gwneud yn gyson â uchafswm y rhiant.
- Gwerth amser terfyn a geir gan y sesiwn; mae `0` yn golygu nad oes cais wedi'i wneud, ac ni ellir osgoi unrhyw uchafswm nad yw'n sero.
- Mae `resolve` yn dewis y gwerth lleiaf nad yw'n sero o'r pedair lefel: cais y sesiwn, sefydliad, gronfa ddata a rôl; mae `lock_ttl_cap_ms` dim ond yn cael ei bennu gan y tri lefel olaf, heb unrhyw uchafswm cyffredinol ar lefel y broses.
- `resolve_conn_limit`: dewis yr uchafswm cyd-destunol lleiaf ar gyfer nifer y cysylltiadau ymhlith y lefelau sefydliad, gronfa ddata a rôl; mae `0` neu werth negyddol yn golygu nad oes cyfyngiad ar y lefel honno neu ei bod yn etifeddu oddi wrth y lefel uwch. Os nad oes cyfyngiad wedi'i osod ar unrhyw un o'r tri lefel, dychwellyd `0`.
- Mae'n cynnwys tri set o ddyddiadau terfyn `Instant` ar gyfer geiriadau, trafodion a chloeon, sy'n darparu `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`. Pan fydd amseroedd terfyn yn cyd-daro, caiff amser terfyn y clo flaenoriaeth; mae amser terfyn y trafodiad yn cael ei driglo yn gyntaf, gan fod ei lefel yn `FATAL`.

### Gwallau a Uthylïadau

- Gwall wedi'i graddnodi. Mae `sqlstate` yn cyfateb i SQLSTATE PostgreSQL, mae `is_retryable` yn marcio gwrthdaro y gellir eu hailgeisio, ac mae `to_pg_diag` yn eu trosi'n wybodaeth diagnosis trosglwyddo dros y rhwydwaith.
- Mae'n mapio meysydd `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` yn `ErrorResponse` PostgreSQL v3; mae'n darparu `with_detail`, `with_hint`, `with_position`, `with_object` a chonstryktorion ar gyfer senarios gwall cyffredin.
- `pg_err`: 269 o gysonion SQLSTATE a 3,603 o dempledi neges gwall a wnaeth `tool/pgErrSync.js` eu hawnhoni o PostgreSQL 19; mae `lookup_errmsg_sqlstate` yn cyfateb negesau drwy ffitio ffragmennau llythrennol ac yn dychwelyd y SQLSTATE.
- `Result<T>`: enw arall ar ganlyniad sy'n defnyddio `Error` bob amser.
- `crc32`, `now_us`: record ymchwilydd a chloc crwydro gyda manwlusrwydd microeiliad.
