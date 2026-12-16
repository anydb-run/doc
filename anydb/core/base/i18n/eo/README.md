# anydb_base

Bazaj tipoj komune uzataj en ĉiuj tavoloj de anydb: identigiloj de organizoj kaj objektoj, privilegiaj bitoj, ŝlosilintervaloj, versiaj markoj, PostgreSQL-numeraj tipoj, senkopiecaj `Datum`, kolumnaj mikrogruoj kaj unuigitaj eraroj.

Ĝi dependas nur de `anydb_int` kaj ne faras I/O. Supraj tavoloj uzas ĝin por priskribi izoladon de organizoj, limojn de la ŝlosilspaco, retprotokolajn tipojn kaj la semantikon de fiaskoj.

`OwnedDatum`, `SqlDecimal` kaj tempomarkaj tipoj estas samtempe uzataj de la SQL-motoro, la vica kodado de `core/tuple` kaj la malkodada vojo de `kv/tikv`. Tial dependoj pri altprecizaj dekoj kaj tempoj restas komune uzataj je la nivelo de la krateo kaj ne estas dividataj laŭ SQL-dialektoj.

## Uzo

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizo 0 estas rezervita por la sistema katalogo; komercaj organizoj devas esti nenulaj.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Duonmalferma intervalo [prefikso, strinc(prefikso)); prefikso konsistanta nur el 0xFF etendiĝas ĝis la fino de la ŝlosilspaco.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-numeraj tipoj subtenas NaN kaj pozitivajn/negativajn senfinecojn.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnaj mikrogruoj konservas kolumnojn kun fiksa larĝo kaj uzas apartan bitan bildon por registri nulajn valorojn.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaco

### Identeco kaj privilegioj

- `OrgId`: `u64`-identigilo de organizo; `SYS` estas 0 kaj rezervita por la sistema katalogo. `check_user` rifuzas la sisteman organizon.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identigiloj de objektoj en kvar-nivela nomspaco kaj katalogo (`ScopeId` provizas la gvidan izoladon por kundivideblaj ŝablonoj de Reĝimo A; `ColId` ankaŭ funkcias kiel la Fory-tagidentigilo).
- `RoleScope`: la administra amplekso de rolo — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ĝi estas la sola difino tra la tuta repozitorio; `to_u8` / `from_u8` estas provizitaj por kodado kaj malkodado de metadatoj.
- `StorageEpoch`: la generacio de la konservilo. `advance` estas uzata por O(1)-trunkado kaj por izoli malnovajn taskojn.
- `PrivFlag`: privilegiaj bitoj por `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` kaj `MAINTAIN`, kun subteno por bitaj operacioj kaj la kombino `ALL`.

### Tavoligo de la konservilo

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la varma vojo defaŭlte estas `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: tabelado kaj skribpolitiko por `Copy`; `HOT_ONLY` estas la senkostanta defaŭlto; `is_hot_only` kaj `allows_write` estas `const fn`; `Cold` aŭ `ReadOnly` ambaŭ rifuzas skribadon.

### Ŝlosilintervaloj

- `KeyBound`: tri finpunktaj tipoj — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: duonmalferma intervalo `[begin, end)`; disponigas `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, kaj `fingerprint`.
- `strinc`: la tuj sekva elemento de prefikso; redonas `None` por malplena prefikso aŭ prefikso nur el `0xFF`.

### Versio kaj ŝlosilspaco

- `Tso`: 64-bita monota Tempostamp-Orakolo asignita de TiKV PD (46 altordaj bitoj de fizikaj milisekundoj + 18 malaltordaj bitoj de logika nombrilo); disponigas `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validigas la 24-bitan klustaran ŝlosilspacan identigilon por TiKV API v2 (supra limo `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` eligas 4 bajtojn `[b'x', b2, b1, b0]`; `api_v2_upper_bound` donas la ekskluzivan supran limon, eligante `[b'y']` por la lasta ŝlosilspaco, por kongrui kun la regulo de TiKV pri ne-malplena `end_key`.
- `KeyPrefix`: fizika ŝlosila prefikso en enlinia stako (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); disponigas `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, kaj `range`.
- `RootScope`: TiKV klustarnivela radika izola amplekso, enhavanta `Default` (`"anydb"`), `Named` (konstruita per `named`; validigita por esti ne-malplena kaj sen `'/'`), kaj `Id(KeyspaceId)`.

### Nombroj kaj tipoj

- `PgNumeric`: finiaj dekoj plus `NaN`, `Infinity`, `-Infinity`; ordigo sekvas PostgreSQL; subtenas analizon, formatadon, kaj duon-for-de-nulo rondigon.
- `SqlType`: enkonstruitaj tipoj de PostgreSQL 19, sensignaj kaj larĝaj vastigitaj tipoj (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus MariaDB kaj Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` estas dulingvaj, kaj vastigitaj tipoj ankaŭ portas antaŭenajn/renversajn matrica-OID mapojn.
- `OidMap`: nacia OID de PostgreSQL kaj fiksa vastiga intervalo `EXT_BASE`.

### Datmodelo

- `Datum<'a>`: Pruntediras tekston, bajtŝnurojn, kaj nombrajn valorojn por senkopia malkodigo; ankaŭ inkluzivas `Date` (tagoj ekde la epoko de Unix), `Time` / `TimeTz` (mikrosekundoj), `Interval`, `Vector`, `Oid`, kaj `Jsonb`.
- `OwnedDatum`: Posedas tekston, bajtŝnurojn, kaj vektorojn, kaj povas esti re-pruntedonita kiel `Datum`.
- `PgInterval`: Trikomponenta prezento de PostgreSQL-`interval` per monatoj, tagoj kaj mikrosekundoj, kie monatoj kaj tagoj estas kalendarbazitaj kvantoj anstataŭ fiksitaj daŭroj.
- `RowSlice<'a>`: Vico, kiu enlinias 16 valorojn ene de `SmallVec`.
- `BatchChunk`: Fikslarĝa kolumna bufero, nula bitbildo kaj `SelVec` por elektado de aktivaj vicoj; `SelVec` subtenas elekti-ĉion kaj bitmaskon.

### Tempolimo

- `TimeoutKind`: Kvin tempolimaj kategorioj—deklaro, transakcio, senaktiveco en transakcio, atendado de bloko kaj sesia senaktiveco. `sqlstate` kaj `message` kongruas kun la SQLSTATE kaj originala mesaĝa teksto de PostgreSQL 19; `is_fatal` distingas `ERROR` de `FATAL`.
- `TimeoutCeiling`: Fiksa supro, imposita je la nivelo de organizaĵo, datumbazo aŭ rolo. `strict_multi_org` provizas la defaŭltan valoron por plurorganiza izoleco; `0` signifas neniun limon je tiu nivelo. `validate_child` rifuzas subnivelan agordon, kiu estas malpli strikta ol tiu de ĝia patro; `validate_explicit_set` rifuzas kaj valorojn ekster la intervalo kaj eksplicitan `0`, kiam la patro estas nenula (uzu `RESET` por heredigi anstataŭe); `clamp_to` streĉas ekzistantajn agordojn dumfunkcie al la supro de la patro.
- `TimeoutCfg`: La tempolima valoro postulata de la sesio; `0` signifas, ke ĝi ne estis postulata kaj ne povas preterpasi iun ajn nenulan supron.
- `EffectiveTimeout`: `resolve` elektas la plej malgrandan nenulan valoron inter la kvar niveloj: sesia postulo, organizaĵo, datumbazo kaj rolo; `lock_ttl_cap_ms` estas determinata nur de la lastaj tri niveloj, sen ĝenerala supro je proceza nivelo.
- `resolve_conn_limit`: Elektas la plej malgrandan efektivan limon de konektoj inter la niveloj de organizaĵo, datumbazo kaj rolo; `0` aŭ negativa valoro signifas neniun limon aŭ heredon je tiu nivelo. Se neniu el la tri niveloj difinas limon, revenas `0`.
- `TimeoutBudget`: Tri aroj da `Instant`-limdatoj por deklaroj, transakcioj kaj blokoj, kiuj disponeigas `effective_deadline`, `remaining_ms`, `remaining_dur` kaj `expired_kind`. Ĉe egaleco, bloka tempolimo havas antaŭecon; transakcia tempolimo estas prezentata unue, ĉar ĝi estas `FATAL`.

### Eraroj kaj Utilaĵoj

- `Error`: Kategorigitaj eraroj. `sqlstate` kongruas kun PostgreSQL-SQLSTATE, `is_retryable` markas ripeteblajn konfliktojn, kaj `to_pg_diag` konvertas al reta diagnoza mesaĝo.
- `PgDiag`: Kongruas kun la kampoj `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de PostgreSQL v3 `ErrorResponse`; disponigas `with_detail`, `with_hint`, `with_position`, `with_object` kaj konstruilojn por oftaj erarokazoj.
- `pg_err`: 269 SQLSTATE-konstantoj kaj 3,603 ŝablonoj de erarmesaĝoj generitaj el PostgreSQL 19 per `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` kongruigas mesaĝojn laŭ literalaj fragmentoj kaj returnas la SQLSTATE.
- `Result<T>`: Rezulta aliaso, kiu ĉiam uzas `Error`.
- `crc32`, `now_us`: Registras kontrolsumojn kaj malprecizan horloĝon kun mikrosekunda rezolucio.
