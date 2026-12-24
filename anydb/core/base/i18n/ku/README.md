# anydb_base

Cureyên bingehîn ên ku di hemû qatên anydb de têne parvekirin: nasnameyên organîzasyon û objeyan, bitên destûran, navberên mifteyan, morkirên demê yên guhertoyan, cureyên hejmarî yên PostgreSQL, `Datum`-a bê-kopîkirinê, mîkropaketên stûnî û xeletiyên yekbûyî.

Ev modul tenê bi `anydb_int` ve girêdayî ye û tu operasyona I/O pêk nayîne. Modulên jorîn wê ji bo danasîna veqetandina organîzasyonî, sînorên fezaya mifteyan, cureyên veguhastinê yên torê û semantîka têkçûnê bi kar tînin.

`OwnedDatum`, `SqlDecimal` û cureyên morkirina demê ji aliyê motora SQL, kodkirina rêzan a `core/tuple` û rêyên şîfrekirinê yên `kv/tikv` ve bi hevdemî têne bikaranîn. Ji ber vê yekê, girêdayîbûnên dehyemî yên bi rastbûna bilind û yên têkildarî demê li asta crateê parve dimînin û li gorî dîalekta SQLê nayên veqetandin bo taybetmendiyên cuda.

## Pîvandina CPUyê li gorî daxwazê

`cpu::CpuMeter` di destpêk û dawiya xebitandina peywirên asînkron de saeta CPUyê ya têran dixwîne. Dema ku peywir tê darvekirin û li benda torê an kilîdan e, nayê hesabkirin. Sînorê demê yê CPUyê ji bo koma standard a xizmetên hostkirî her carê 1 saniye ye.

`UsageSlice` tomarkirineke sabît a 128 baytan e ku kernelên kar wê radestî berhevkar dikin. `user_id` hejmara stabîl a bikarhênerê daneyan e di dema nasnameyê de, sifir tê wateya ku nehatiye veqetandin. `cpu_ns` nanosekundên CPUyê yên têran diparêze û piştî komkirina li gorî bikarhêneran tê veguheztin. Rolên têketinê û hejmarên teşhîsê yên bi mîkrosekundan di fatûrekirinê de cih nagirin.

## Mînaka bikaranînê

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organîzasyona 0 ji bo kataloga pergalê hatiye veqetandin; organîzasyonên bazirganî divê nirxekî ne-sifir bin.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Navbera nîv-vekirî [prefix, strinc(prefix)); pêşgira ku hemû 0xFF e dikare heta dawiya fezaya mifteyan berfireh bibe.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Cureyên hejmarî yên PostgreSQL NaN û bêdawiyên erênî û neyînî piştgirî dikin.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mîkropaketên stûnî stûnên bi firehiya sabît diparêzin û ji bo tomarkirina nirxên vala bitmapên serbixwe bi kar tînin.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ڕووکار

### Nasname û destûr

- `OrgId`: nasnameya organîzasyonê ya cureya `u64`; `SYS` bi 0 re têkildar e û ji bo kataloga pergalê hatiye veqetandin. `check_user` organîzasyona pergalê red dike.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：nasnîkarên cihên navîn ên çar astan û objeyên katalogê.
- `RoleScope`: qada rêveberiya rolê — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ev pênase li seranserê bingeha kodê yekta ye; rêbazên `to_u8` / `from_u8` ji bo kodkirin û şîfrekirina metadaneyan peyda dike.
- `StorageEpoch`: nifşa depokirinê. `advance` ji bo pêkanîna qutkirina O(1) û veqetandina peywirên kevnare tê bikaranîn.
- `PrivFlag`: bitên destûran ên li gorî `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` û `MAINTAIN`; karên bitî û berhevka `ALL` piştgirî dikin.

### چینەبەندیی storage

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; rêya germ bi standardê `Hot` e.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratejiya qatkirin û nivîsandina `Copy`; `HOT_ONLY` nirxa standard a bê-xerc e; `is_hot_only` û `allows_write` `const fn` in; `Cold` an `ReadOnly` her du jî nivîsandinê red dikin.

### Navberên mifteyan

- `KeyBound`: sê cureyên dawiyan — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: navbera nîv-vekirî `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` û `fingerprint` peyda dike.
- `strinc`: paşverûyê rasterast ê pêşgirê; pêşgira vala an pêşgira ku hemû `0xFF` e `None` vedigerîne.

### Guhertoy û fezaya mifteyan

- `Tso`: peygamberê morkirina demê yê 64 bitî yê yekalî zêdebûyî ku ji aliyê TiKV PD ve tê veqetandin (46 bitên jorîn mîlîçirkeyên fizîkî + 18 bitên jêrîn jimêrkerê mantiqî); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` peyda dike.
- `KeyspaceId`: nasnameya fezaya mifteya klasterê ya 24 bitî ya TiKV API v2 verast dike (sînorê jorîn `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytên `[b'x', b2, b1, b0]` derdixe; `api_v2_upper_bound` sînorê jorîn ê têderxistinê vedigerîne, û fezaya mifteya dawî `[b'y']` vedigerîne da ku li gorî qaîdeya `end_key`-a nevala ya TiKV be.
- `KeyPrefix`: pêşgira fizîkî ya mifteyê ya di hundirê stakê de (inline) (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` û `range` peyda dike.
- `RootScope`: qada veqetandina kokê ya asta klasterê ya TiKV, ku `Default` (`"anydb"`), `Named` (bi `named` tê çêkirin; verast dike ku vala nîne û `'/'` tê de nîne) û `Id(KeyspaceId)` dihewîne.

### Hejmar û cureyên hejmarî

- `PgNumeric`: dehî yên bi sînor û `NaN`, `Infinity`, `-Infinity`; rêzkirin li gorî PostgreSQL e; şîfrekirin, formatkirin û nêzîkkirina nîv-dûrî ji sifirê piştgirî dike.
- `SqlType`: cureyên hundirîn ên PostgreSQL 19, cureyên bênîşan û berfireh (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), û herwiha `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` yên MariaDB û Oracle; `oid` / `from_oid` veguheztina dualî pêk tînin, û cureyên berfireh herwiha nexşeyên OID-ên rêzeyan ên ber bi pêş û berevajî digel xwe tînin.
- `OidMap`: OID-ên xwecihî yên PostgreSQL û qada berfireh a sabît `EXT_BASE`.

### Modela daneyan

- `Datum<'a>`: ji bo dekodekirina bê-klonkirinê ji metnê, rêzikên bytean û hejmaran sûd werdigire; herwiha `Date` (hejmara rojan ji destpêka kalendara Unixê ve), `Time` / `TimeTz` (mîkroçirqe), `Interval`, `Vector`, `Oid` û `Jsonb` dihewîne.
- `OwnedDatum`: metn, rêzikên bytean û vektoran xwedî dike û dikare ji nû ve wekî `Datum` were deynkirin.
- Tîpa `interval` a PostgreSQL ku ji sê pêkhateyan—meh, roj û mîkroçirqe—pêk tê; meh û roj pîvanên demê yên li gorî takvîmê ne, ne jî hejmarên bi demeke sabît.
- Avahiya rêzeke ku 16 nirxan rasterast di nav `SmallVec` de bi awayê navxweyî dihewîne.
- Bufereyên stûnên bi firehiya sabît, bitmapa nirxên vala û `SelVec` ji bo hilbijartina rêzên çalak dihewîne; `SelVec` hilbijartina hemûyan û maska bitan piştgirî dike.

### Dema bendê

- Pênc kategoriyên dema bendê—daxuyanî, tranzaksiyon, valahiya di tranzaksiyonê de, bendeya kilîdê û valahiya civînê. `sqlstate` û `message` bi SQLSTATE û metna peyama bingehîn a PostgreSQL 19 re li hev tên; `is_fatal` ji bo cudakirina `ERROR` û `FATAL` tê bikaranîn.
- Sînorê hişk ku li asta saziyê, bingehdana daneyan an rolê tê sepandin. `strict_multi_org` ji veqetandina pir saziyan nirxa bingehîn peyda dike; `0` tê wê wateyê ku li vê astê tu sînor tune ye. `validate_child` mîhengên zarokê yên ji yên dêûbavê siviktir red dike; `validate_explicit_set` hejmarên derveyî qadê û `0`-a ku dema nirxa dêûbavê ne-sifir be bi awayekî eşkere hatiye mîhengkirin red dike (ji bo mîrasgirtinê `RESET` bi kar bînin); `clamp_to` di dema xebatê de mîhengên heyî teng dike da ku bi sînorê dêûbavê re li hev bikin.
- Nirxa dema bendê ya ku civîn daxwaz dike; `0` tê wê wateyê ku tu daxwaz nehatiye kirin û tu sînorê ne-sifir nayê derbaskirin.
- `resolve` ji çar astên daxwaza civînê, saziyê, bingehdana daneyan û rolê, nirxa herî biçûk a ne-sifir hilbijêre; `lock_ttl_cap_ms` tenê ji aliyê sê astên dawî ve tê diyarkirin û tu sînorê giştî yê asta pêvajoyê nîne.
- `resolve_conn_limit`: ji astên saziyê, bingehdana daneyan û rolê, sînorê herî biçûk ê hejmara girêdanên derbasdar hilbijêre; `0` an nirxekî neyînî tê wê wateyê ku li vê astê tu sînor tune ye an jî ji asta jorîn tê mîrasgirtin. Heke di her sê astan de tu sînor nehatiye danîn, `0` vedigere.
- Sê komên demên dawî yên `Instant` ji bo daxuyanî, tranzaksiyonan û kilîdan dihewîne û `effective_deadline`, `remaining_ms`, `remaining_dur` û `expired_kind` peyda dike. Dema ku dem li hev tên, dema bendeya kilîdê pêşî tê girtin; dema bendeya tranzaksiyonê pêşî çalak dibe, ji ber ku asta wê `FATAL` e.

### Çewtiyên û Amûran

- Xeletiyên dabeşkirî. `sqlstate` bi SQLSTATE ya PostgreSQL re li hev tê, `is_retryable` nakokiyên ku dikarin ji nû ve bên ceribandin nîşan dide, û `to_pg_diag` wan vediguherîne agahiyên teşxîsê yên veguhastina torê.
- Qadên `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` di `ErrorResponse` ya PostgreSQL v3 de nexş dike; `with_detail`, `with_hint`, `with_position`, `with_object` û avakerên ji bo rewşên hevpar ên xeletiyê peyda dike.
- `pg_err`: 269 sabîtên SQLSTATE û 3,603 şablonên peyamên xeletiyê yên ku ji aliyê `tool/pgErrSync.js` ve ji PostgreSQL 19 hatine çêkirin; `lookup_errmsg_sqlstate` bi lihevhatina perçeyên metnî peyaman digere û SQLSTATE vedigere.
- `Result<T>`: navê din ê encamekê ku her tim `Error` bi kar tîne.
- `crc32`, `now_us`: tomara checksuman û saetekî ne hûrgil ku hûrgiliya mîkroçirqe lê heye.
