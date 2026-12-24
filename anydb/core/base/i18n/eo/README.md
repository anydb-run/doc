# anydb_base

La bazaj tipoj, komumataj de ĉiuj tavoloj de anydb: organizaj kaj objektaĵaj identigiloj, permesbitoj, ŝlosilintervaloj, versiaj tempomarkoj, nombraj tipoj de PostgreSQL, senkopia `Datum`, kolumnaj mikrobuĉoj kaj unuigita eraro.

Ĉi tiu modulo dependas nur de `anydb_int` kaj ne enhavas ajnan I/O-operacion. Superaj moduloj uzas ĝin por priskribi organizan izoladon, limojn de ŝlosilspaco, rettransmisiajn tipojn kaj malsukcessemantikon.

`OwnedDatum`, `SqlDecimal` kaj tempomarkaj tipoj estas samtempe uzataj de la SQL-motoro, la linia kodado en `core/tuple` kaj la malkoda vojo en `kv/tikv`. Tial la altprecizecaj dekmaloj kaj la temprilataj dependaĵoj restas kundivideblaj je crate-nivelo kaj ne estas dividataj laŭ SQL-dialektoj en diversajn ecojn.

## Mezurado de CPU laŭ petoj

`cpu::CpuMeter` legas la CPU-horloĝon de la fadeno ĉe la komenco kaj fino de asinkrona tasko. Tempo en suspendita stato pro atendado de reto aŭ ŝlosilo ne estas fakturata. La unuopa CPU-tempolimo por la defaŭlta grupo de gastigitaj servoj estas 1 sekundo.

`UsageSlice` estas fiksa 128-bajta registro, kiun la laborfadenaro transdonas al la kolektanto. `user_id` estas la stabila datumbaza uzantnumero dum aŭtentigo; nulo indikas neasignitecon. `cpu_ns` konservas la CPU-nanosekundojn de la fadeno; ili unue sumiĝas laŭ uzanto kaj poste konvertiĝas. Logiĝaj roloj kaj diagnozaj nombroj mezuritaj en mikrosekundoj ne partoprenas en la fakturado.

## Ekzemploj de uzo

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizo 0 estas rezervita por sistemaj katalogoj; komercaj organizoj devas havi nenulan valoron.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Maldekstre fermita, dekstre malferma intervalo [prefix, strinc(prefix)); prefikso tute el 0xFF povas etendiĝi ĝis la fino de la ŝlosilspaco.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // La nombraj tipoj de PostgreSQL subtenas NaN kaj pozitiva kaj negativa senfineco.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnaj mikrobuĉoj konservas kolumnojn de fiksa larĝo kaj uzas apartajn bilderojn por registri mankantajn valorojn.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaco

### Identeco kaj permesoj

- `OrgId`: organizidentigilo de tipo `u64`; `SYS` respondas al 0 kaj estas rezervita por sistemaj katalogoj. `check_user` rifuzas la sisteman organizon.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：identigiloj de kvarnivelaj nomspacoj kaj katalogaj objektoj。
- `RoleScope`: la administra amplekso de rolo — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tiu difino estas unika en la tuta kodlibrejo; ĝi provizas la metodojn `to_u8` / `from_u8` por la kodado kaj malkodado de metadatoj.
- `StorageEpoch`: stoka generacio. `advance` servas por efektivigi O(1)-trunkadon kaj izoli malnoviĝintajn taskojn.
- `PrivFlag`: permesbitoj respondantaj al `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` kaj `MAINTAIN`; subtenas bitajn operaciojn kaj la kombinaĵon `ALL`.

### Tavoligo de la konservilo

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la varma vojo defaŭlte estas `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratigaj kaj skribaj politikoj por `Copy`; `HOT_ONLY` estas la senkosta defaŭlta valoro; `is_hot_only` kaj `allows_write` estas `const fn`; kaj `Cold` kaj `ReadOnly` rifuzas skribadon.

### Ŝlosilintervaloj

- `KeyBound`: tri specoj de finpunktoj — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: duone malferma intervalo `[begin, end)`; provizas `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` kaj `fingerprint`.
- `strinc`: la rekta postulo de prefikso; malplena prefikso aŭ prefikso tute el `0xFF` donas `None`.

### Versio kaj ŝlosilspaco

- `Tso`: 64-bita monotone kreskanta tempomarka orakolo asignita de TiKV PD (46 altaj bitoj por fizikaj milisekundoj + 18 malaltaj bitoj por logika nombro); provizas `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: kontrolas la 24-bitan klustran ŝlosilspacan identigilon de TiKV API v2 (supra limo `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` eligas 4 bajtojn `[b'x', b2, b1, b0]`; `api_v2_upper_bound` donas la ekskluzivan supran limon, kaj la lasta ŝlosilspaco donas `[b'y']` por kongrui kun la regulo de TiKV pri ne-malplena `end_key`.
- `KeyPrefix`: enstaka fizika ŝlosilprefikso (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); provizas `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` kaj `range`.
- `RootScope`: klustrenivela radika izolada amplekso de TiKV, enhavanta `Default` (`"anydb"`), `Named` (kreata per `named`; kontrolas ke ĝi ne estas malplena kaj ne enhavas `'/'`) kaj `Id(KeyspaceId)`.

### Nombroj kaj tipoj

- `PgNumeric`: finiaj dekmaloj kaj `NaN`, `Infinity`, `-Infinity`; ordigo sekvas PostgreSQL; subtenas analizon, formatadon kaj duonforan nul-rondadon.
- `SqlType`: enkonstruitaj tipoj de PostgreSQL 19, sensignaj kaj larĝe etenditaj tipoj (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kaj tipoj `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` de MariaDB kaj Oracle; `oid` / `from_oid` ebligas ambaŭdirektan konvertadon; etenditaj tipoj portas ankaŭ antaŭenajn kaj inversajn arajn OID-mapaĵojn.
- `OidMap`: indiĝenaj OID-oj de PostgreSQL kaj la fiksa etenda gamo `EXT_BASE`.

### Datmodelo

- `Datum<'a>`：permesas senkopian malkodadon de tekstaj, bajtseriaj kaj numeraj valoroj; inkluzivas ankaŭ `Date` (tagoj ekde la Unix-epoko), `Time` / `TimeTz` (mikrosekundoj), `Interval`, `Vector`, `Oid` kaj `Jsonb`.
- `OwnedDatum`：posedas tekstojn, bajtseriojn kaj vektorojn, kaj povas denove esti pruntita kiel `Datum`.
- PostgreSQL-tipo `interval` konstituita el tri komponantoj: monatoj, tagoj kaj mikrosekundoj, kie monatoj kaj tagoj estas kalendarbazitaj tempokvantoj, ne valoroj kun fiksa daŭro.
- Linia strukturo, kiu rekte enlinias 16 valorojn en `SmallVec`.
- Enhavas buferojn de fikslaĝaj kolumnoj, bitan mapon de mankantaj valoroj kaj `SelVec`-n por selekti aktivajn vicojn; `SelVec` subtenas plenan selekton kaj bitajn maskojn.

### Tempolimo

- Kvin kategorioj de tempolimoj — instrukcio, transakcio, senaktiveco ene de transakcio, atendado de ŝlosilo kaj senaktiveco de sesio. `sqlstate` kaj `message` kongruas kun SQLSTATE kaj la originala mesaĝa teksto de PostgreSQL 19; `is_fatal` servas por distingi `ERROR` de `FATAL`.
- Malmolaj supraj limoj aplikitaj sur nivelo de organizaĵo, datumbazo aŭ rolo. `strict_multi_org` donas defaŭltan valoron por izolo de pluraj organizaĵoj; `0` signifas neniun limon sur tiu nivelo. `validate_child` rifuzas subnivelajn agordojn malpli striktajn ol la supernivelo; `validate_explicit_set` rifuzas valorojn ekster la permesata intervalo kaj eksplicite agorditan `0` kiam la supernivelo ne estas nulo (por heredo uzu `RESET`); `clamp_to` striktigas ekzistantajn agordojn dum funkciado por kongruigi ilin kun la supernivela limo.
- La tempolima valoro postulita de la sesio; `0` signifas, ke nenio estis postulitan, kaj neniu nenula supra limo povas esti preterpasita.
- `resolve` elektas la plej malgrandan nenulan valoron el la kvar niveloj: sesia postulo, organizaĵo, datumbazo kaj rolo; `lock_ttl_cap_ms` estas determinata nur de la lastaj tri niveloj, sen proceznivela tuteca supra limo.
- `resolve_conn_limit`: elektas la plej malgrandan validan supran limon de konektoj el la niveloj de organizaĵo, datumbazo kaj rolo; `0` aŭ negativa valoro signifas neniun limon sur tiu nivelo aŭ heredon de la supernivelo. Se neniu el la tri niveloj metas limon, ĝi retroas `0`.
- Enhavas tri grupojn da `Instant`-limtempoj por instrukcio, transakcio kaj ŝlosilo, kaj provizas `effective_deadline`, `remaining_ms`, `remaining_dur` kaj `expired_kind`. En egaleco la ŝlosila tempolimo havas antaŭecon; la transakcia tempolimo unue aktivigas sin, ĉar ĝia nivelo estas `FATAL`.

### Eraroj kaj Utilaĵoj

- Klasigitaj eraroj. `sqlstate` kongruas kun PostgreSQL SQLSTATE, `is_retryable` markas reprovuzeblajn konfliktajojn, kaj `to_pg_diag` konvertas ilin en retranssendajn diagnostikajn datumojn.
- Mapas la kampojn `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` en PostgreSQL v3 `ErrorResponse`; provizas `with_detail`, `with_hint`, `with_position`, `with_object` kaj konstruilojn por oftaj eraraj scenaroj.
- `pg_err`: 269 SQLSTATE-aj konstantoj kaj 3,603 erarmesaĝaj ŝablonoj generitaj de `tool/pgErrSync.js` el PostgreSQL 19; `lookup_errmsg_sqlstate` kongruigas mesaĝojn per literaj fragmentoj kaj retroas SQLSTATE.
- `Result<T>`: rezult-aliaso, kiu ĉiam uzas `Error`.
- `crc32`, `now_us`: kontrolsumoj kaj kruda horloĝo kun mikrosekunda precizeco.
