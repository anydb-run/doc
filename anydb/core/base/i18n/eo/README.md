# anydb_base

Bazaj tipoj, komunaj al ĉiuj niveloj de anydb: tenanta- kaj objektidentigiloj, permesbitoj, klavaj intervaloj, versaj stampoj, PostgreSQL numeriko, nulkopia `Datum`, kolumnaj mikrobatoj kaj unuecaj eraroj.

Ĝi dependas nur de `anydb_int` kaj ne faras IO-n. Supraj niveloj uzas ĝin por priskribi tenantan izolon, klavspacajn limojn, dratotipojn kaj malsukcessemantikon.

`OwnedDatum`, `SqlDecimal` kaj tempovida tipoj estas samtempe uzataj de la SQL-motoro, la linia kodado en `core/tuple` kaj la minkodaj vojoj en `kv/tikv`; do alt-precizaj decimalaj kaj tempodependoj restas crate-nivele komunde haveblaj, ne dividataj laŭ SQL-dialektaj trajtoj.

## Uzado

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenanto 0 estas rezervita por sistemaj katalogoj; entreprenaj tenantoj devas esti ne-nulaj.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Duonmalferma intervalo [prefix, strinc(prefix)); plena 0xFF prefikso etendiĝas ĝis la fino de la klavspaco.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeriko subtenas NaN kaj pozitivan/negativan infinitecon.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnaj mikrobatoj konservas fiksllarĝajn kolumnojn kaj uzas sendependajn bitomaskojn por registri nulojn.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaco

### Identifiko kaj Permesoj

- `TenantId`: `u64`-a tenanta identigilo; `SYS` estas 0 kaj rezervita por sistemaj katalogoj; `check_user` rifuzas sistemajn tenantojn.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: kvarnivela nomspaco kaj katalogaj objektidentigiloj (`ScopeId` por Mode A komuna ŝablona antaŭizolo, `ColId` ankaŭ uzata kiel Fory Tag ID).
- `RoleScope`: rola administracia gamo — `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; la sola difino en la tuta deponejo, `to_u8` / `from_u8` por metadatum-kodado/denkodado.
- `StorageEpoch`: stoka generacio; `advance` por O(1)-a tranĉado kaj izolo de malnovaj taskoj.
- `PrivFlag`: permesbitoj — `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` — subtenante bitoperaciojn kaj la `ALL`-kunbinaĵon.

### Stoka Hieraĥio

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la varma vojo defaŭlte uzas `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`-a stoka hieraĥio kaj skribo-politiko; `HOT_ONLY` estas nul-kostuma defaŭlto, `is_hot_only` kaj `allows_write` estas `const fn`; `Cold` aŭ `ReadOnly` ambaŭ rifuzas skribadon.

### Klavaj Intervaloj

- `KeyBound`: tri finpunktoj — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: duonmalferma intervalo `[begin, end)`; provizas `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` kaj `fingerprint`.
- `strinc`: la rekta sekvaĵo de prefikso; malplena aŭ tute `0xFF` prefikso revenas `None`.

### Versio kaj Klavspaco

- `Tso`: 64-bituna monotona Timestamp Oracle atribuita de TiKV PD (altaj 46 bitoj fizikaj milisekundoj + malaltaj 18 bitoj logika nomburilo); provizas `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: kontrolas la 24-bitan ĉar-nivelan keyspace ID-on de TiKV API v2 (supra limo `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` eldonas 4-baŭtan `[b'x', b2, b1, b0]`; `api_v2_upper_bound` donas ekskluzivan supran limon, la lasta keyspace revenas `[b'y']` por kongrui kun la ne-nul-`end_key`-regulo de TiKV.
- `KeyPrefix`: enskribte stoke fizika klava prefikso (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); provizas `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` kaj `range`.
- `RootScope`: TiKV-ĉar-nivela radica izola domeno, enhavante `Default` (`"anydb"`), `Named` (konstruita per `named`, kontrolita ne-nula kaj sen `'/'`) kaj `Id(KeyspaceId)`.

### Nombroj kaj Tipoj

- `PgNumeric`: finaj decimaloj plus `NaN`, `Infinity`, `-Infinity`; ordigo sekvas PostgreSQL; subtenas analizadon, formatacion kaj duon-malproksiman-de-nul rondigon.
- `SqlType`: PostgreSQL 19 enkonstruitaj tipoj, nesignitaj kaj larĝbitaj etendaj tipoj (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus MariaDB kaj Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` duvoja mapado, etendaj tipoj ankaŭ provizas direktan kaj inversan arajn OID-mapon.
- `OidMap`: PostgreSQL indĝenaj OID-oj kaj fiksa etenda intervalo `EXT_BASE`.

### Datummodelo

- `Datum<'a>`: pruntita teksto, baŭtaroj kaj nombroj, nulkopia minkodado; ankaŭ `Date` (Unix epoka tagoj), `Time` / `TimeTz` (mikrosekundoj), `Interval`, `Vector`, `Oid` kaj `Jsonb`.
- `OwnedDatum`: havanta tekston, baŭtarojn kaj vektorojn; re-pruntebla kiel `Datum`.
- `PgInterval`: PostgreSQL `interval` kiel trifoja monata-taga-mikrosekunda reprezento; monatoj kaj tagoj estas kalendaraj kvantoj, ne fiksa daŭro.
- `RowSlice<'a>`: vico, kiu enlinie tenas 16 valorojn en `SmallVec`.
- `BatchChunk`: fikslarĝa kolumna bufro, bita mapo por nulvaloroj kaj elekto de aktivaj vicoj per `SelVec`; `SelVec` subtenas ĉiuselektadon kaj bitan maskon.

### Tempolimoj

- `TimeoutKind`: kvin specoj de tempolimoj — por instrukcioj, transakcioj, senagado ene de transakcio, atendado de seruro kaj senagado de sesio; `sqlstate` kaj `message` respondas al la SQLSTATE kaj la origina teksto de PostgreSQL 19, kaj `is_fatal` distingas `ERROR` disde `FATAL`.
- `TimeoutCeiling`: rigida supra limo trudata de iu ajn nivelo — luanto, datumbazo aŭ rolo; `strict_multi_tenant` donas la defaŭltan valoron por izolado de plur-luantoj; `0` signifas, ke tiu nivelo ne starigas limon. `validate_child` rifuzas agordon de subnivelo, kiu estas pli malstrikta ol tiu de la gepatra nivelo; `validate_explicit_set` rifuzas samtempe valorojn ekster la limo kaj eksplicitan `0` kiam la gepatra nivelo estas ne-nula (anstataŭe uzu `RESET` por heredi); `clamp_to` dum la rulado malvastigas la ekzistantan agordon laŭ la gepatra nivelo.
- `TimeoutCfg`: tempolimaj valoroj petitaj de la sesio; `0` signifas ne petita, kaj ĝi ne povas ĉirkaŭiri iun ajn ne-nulan supran limon.
- `EffectiveTimeout`: `resolve` elektas la plej malgrandan ne-nulan valoron inter la peto de la sesio kaj la kvar niveloj — luanto, datumbazo kaj rolo; `lock_ttl_cap_ms` estas determinata nur de la lastaj tri niveloj, kaj ne ekzistas proceznivela ĝenerala supra limo.
- `resolve_conn_limit`: elektas la plej malgrandan validan supran limon de konektoj el la tri niveloj — luanto, datumbazo kaj rolo; `0` kaj negativaj nombroj signifas, ke tiu nivelo ne limigas aŭ heredas, kaj se neniu el la tri niveloj starigas limon, ĝi redonas `0`.
- `TimeoutBudget`: tri grupoj da `Instant`-limdatoj — por instrukcioj, transakcioj kaj seruroj; ĝi provizas `effective_deadline`, `remaining_ms`, `remaining_dur` kaj `expired_kind`; ĉe egaleco seruro havas prioritaton, kaj transakcia tempolimo pro `FATAL` raportiĝas unue.

### Eraroj kaj iloj

- `Error`: kategoriigita eraro; `sqlstate` mapas al PostgreSQL SQLSTATE, `is_retryable` markas konfliktojn, kiujn eblas reprovi, kaj `to_pg_diag` konvertas ĝin al reta diagnozo.
- `PgDiag`: mapas la kampojn `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de PostgreSQL v3 `ErrorResponse`, kaj provizas `with_detail`, `with_hint`, `with_position`, `with_object` kaj konstruilojn por oftaj eraroj.
- `pg_err`: 269 konstantoj SQLSTATE kaj 3603 ŝablonoj de erarmesaĝoj generitaj de `tool/pgErrSync.js` el PostgreSQL 19; `lookup_errmsg_sqlstate` kongruigas mesaĝojn laŭ fragmentoj de literalo kaj redonas SQLSTATE.
- `Result<T>`: rezulta aliaso, kiu ĉiam uzas `Error`.
- `crc32`, `now_us`: kontrolsumo de rikordoj kaj malglata horloĝo je mikrosekunda nivelo.
