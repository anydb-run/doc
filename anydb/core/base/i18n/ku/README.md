# anydb_base

Cureyên bingehîn ên ku di hemû qatên anydb de tên parvekirin: nasnameyên tenant û objeyan, bitên destûran, navberên mifteyan, mohoqên guhertoyê, nirxên PostgreSQL, `Datum`-ên bê-koopîkirin, mikropakêtên stûnî û xeletiyên yekbûyî.

Ew tenê bi `anydb_int` ve girêdayî ye û IO nake. Qatên jorîn wê ji bo danasîna veqetandina tenantan, sînorên valahiya mifteyan, cureyên serhêl û semantîka têkçûnê bi kar tînin.

`OwnedDatum`、`SqlDecimal` û cureyên timestampê bi hev re ji hêla motorê SQLê, kodekirina rêzên `core/tuple` û rêça dekodekirina `kv/tikv` ve tên bikaranîn, ji ber vê yekê deksîmalên hildana bilind û girêdayîbûna demê li asta crateê tên parvekirin, li gorî dialekta SQLê nayên veqetandin.

## Bikaran

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // kirêkara 0 ji bo kataloga pergalê hatiye veqetandin; kirêkariyên karê divê ne-sifir bin.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Navbera nîv-vekirî [prefix, strinc(prefix)); qanûnka 0xFF ya temam heta dawî cihê kîlan dirêj dibe.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // numeric ya PostgreSQL piştgirî dide NaN û bêdawiyên pozîtîf û negatîf.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mîkro-batchên stûnî stûnên firehiya sabît diparêzin û nirxên vala bi bitmapa serbixwe tomar dikin.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rûpel

### Navnîşan û destûr

- `TenantId`: navnîşana kirêkar a `u64`, `SYS` wekî 0 hatiye veqetandin ji bo kataloga pergalê; `check_user` kirêkariyên pergalê red dike.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: nîşanên navê cihê çar-qat û mijarên katalogê (`ScopeId` ji bo parastina qanûnka şablona hevpar a Mode A ye, `ColId` di heman demê de wekî Fory Tag ID tê bikaranîn).
- `RoleScope`: firehiya îdarî ya rolê, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, taybînameya yekta ya tevahî depoyê, `to_u8` / `from_u8` ji bo kodkirin û derkoderkirina daneyên meta.
- `StorageEpoch`: nifşa depokirinê, `advance` ji bo qirtandina O(1) û veqetandina karên kevn tê bikaranîn.
- `PrivFlag`: bîtên destûrê `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, piştgirî operasyonên bîtî û kombînasyona `ALL` dike.

### Rêzkirina depokirinê

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, rêya germ bi xwe `Hot` e.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: rêzkirin û polîsa nivîsînê ya `Copy`, `HOT_ONLY` nirxa bi xwe ya sifir-xezer e, `is_hot_only` û `allows_write` wekî `const fn` in; `Cold` an `ReadOnly` her du nivîsînê red dikin.

### Navbera kîlan

- `KeyBound`: sê cure xalên serê navberê: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: navbera nîv-vekirî `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` û `fingerprint` peyda dike.
- `strinc`: peşvegiha nêzîk a qanûnkê; qanûnka vala an qanûnka 0xFF ya temam `None` vedigere.

### Versiyon û cihê kîlan

- `Tso`: Timestamp Oracle ya 64-bîtî ya monotonek a belavkirî ji aliyê TiKV PD ve (46 bîtên jorîn milîsaniyên fîzîkî + 18 bîtên jêrîn hejmarbijiya lojîkî), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` peyda dike.
- `KeyspaceId`: kontrolkirina keyspace ID ya 24-bîtî ya komûnê TiKV API v2 (sînorê jorîn `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` 4 bayt `[b'x', b2, b1, b0]` derdixe; `api_v2_upper_bound` sînorê jorînê ekzklûzîv dide, keyspace ya dawî `[b'y']` vedigere da ku li qebara `end_key` a ne-vala ya TiKV bikeve.
- `KeyPrefix`: qanûnka kîlê fîzîkî ya depokirina pêlîsteya stokê (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` û `range` peyda dike.
- `RootScope`: navçeya veqetandina kokê ya asta komûnê TiKV, dihewîne `Default` (`"anydb"`), `Named` (`named` ava dike û kontrol dike ne-vala be û `'/'` nehewîne) û `Id(KeyspaceId)`.

### Nirx û cûre

- `PgNumeric`: desîmalê sînorkirî bi `NaN`, `Infinity`, `-Infinity`, rêzkirin li gorî PostgreSQL e; piştgirî analîzkirin, formatkirin û qutkirina nîv-dûr-ji-sifirê dike.
- `SqlType`: cûreyên bingehîn ên PostgreSQL 19, cûreyên firehkirî yên bê-nîşan û firehiya bilind (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), û `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ên MariaDB û Oracle; `oid` / `from_oid` nixumbarîya du-alî, cûreyên firehkirî her wiha nixumbarîya erênî û negatîf a OID ya rêzê peyda dikin.
- `OidMap`: OID yên xwezayî yên PostgreSQL û navbera firehkirina sabît `EXT_BASE`.

### Model a daneyan

- `Datum<'a>`: erîşî metnê, rêzeke baytan û nirxan, derkoderkirina bê-kopî; her wiha `Date` (rojên ji zemanê Unix), `Time` / `TimeTz` (mîkroçirîk), `Interval`, `Vector`, `Oid` û `Jsonb` hene.
- `OwnedDatum`: xwedî metn, rêzeke baytan û vektor e, dikare dîsa wekî `Datum` were erîşkirin.
- `PgInterval`: nîşandana sê-parçeyî ya meh, roj û mîkroçirîkan ji bo `interval` a PostgreSQL, meh û roj mîqdarên rojnameyî ne, ne dema sabît.
- `RowSlice<'a>`: Rêzek e ku di `SmallVec` de 16 nirx bi awayê inline dihewîne.
- `BatchChunk`: Bûfera stûnên bi firehiya sabît, bitmapa nirxên vala û `SelVec` ji bo hilbijartina rêzên çalak; `SelVec` hilbijartina hemûyan û maska bitan piştgirî dike.

### Demjimêra derbasbûnê

- `TimeoutKind`: Pênc cureyên demjimêra derbasbûnê: daxuyanî, tranzaksiyon, bêçalakî di nav tranzaksiyonê de, bendana kilîdê û bêçalakîya rûniştinê; `sqlstate` û `message` bi SQLSTATE û nivîsa orîjînal a PostgreSQL 19 re li hev tên, û `is_fatal` di navbera `ERROR` û `FATAL` de cudahiyê çêdike.
- `TimeoutCeiling`: Sînorê hişk e ku di asta tenant, bingeha daneyan an rolê de tê sepandin; `strict_multi_tenant` nirxên bingehîn ji bo veqetandina pir-tenantan peyda dike; `0` tê wê wateyê ku di wê astê de tu sînor tune ye. `validate_child` konfigûrasyona astên jêrîn ên ji asta bavê firehtir red dike; `validate_explicit_set`, dema ku asta bavê ne-sifir be, hem nirxên derveyî sînorê hem jî `0`-a eşkere red dike (li şûna wê `RESET` ji bo mîrasgirtinê tê bikaranîn); `clamp_to` di dema xebatê de konfigûrasyona heyî li gorî asta bavê teng dike.
- `TimeoutCfg`: Nirxên demjimêra derbasbûnê yên ku rûniştinê daxwaz dike; `0` tê wê wateyê ku daxwaz nehatiye kirin û nikare tu sînorê ne-sifir derbas bike.
- `EffectiveTimeout`: `resolve` ji daxwaza rûniştinê û çar astên tenant, bingeha daneyan û rolê, nirxa herî biçûk a ne-sifir digire; `lock_ttl_cap_ms` tenê ji aliyê sê astên dawî ve tê diyarkirin û tu sînorê giştî di asta pêvajoyê de tune ye.
- `resolve_conn_limit`: Ji sê astên tenant, bingeha daneyan û rolê, herî biçûk sînorê girêdanê yê derbasdar digire; `0` û hejmarên neyînî tê wê wateyê ku wê astê sînor tune ye an mîras tê girtin, û dema ku tu yek ji sê astan sînor nesebîne, `0` vedigere.
- `TimeoutBudget`: Sê komên demjimêrên dawiyê yên `Instant` ji bo daxuyanî, tranzaksiyon û kilîdê; `effective_deadline`, `remaining_ms`, `remaining_dur` û `expired_kind` peyda dike; di wekheviyê de kilîd pêşî tê girtin, û ji ber ku `FATAL` pêşeng e, demjimêra derbasbûna tranzaksiyonê zûtir tê ragihandin.

### Çewtî û amûr

- `Error`: Çewtiyên li gorî kategoriyê; `sqlstate` bi SQLSTATE-a PostgreSQL re tê girêdan, `is_retryable` nakokiyên ku dikarin ji nû ve bên ceribandin nîşan dide, û `to_pg_diag` wan vediguherîne agahiyên teşhîsê yên serhêl.
- `PgDiag`: Qadên `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ên `ErrorResponse` a PostgreSQL v3 vediguherîne; `with_detail`, `with_hint`, `with_position`, `with_object` û avakerên ji bo çewtiyên pirpeyda peyda dike.
- `pg_err`: 269 sabîtên SQLSTATE û 3603 şablonên peyamên çewtiyê ku ji aliyê `tool/pgErrSync.js` ve ji PostgreSQL 19 hatine çêkirin; `lookup_errmsg_sqlstate` li gorî parçeyên peyamê yên bi navê rastî digere û SQLSTATE vedigere.
- `Result<T>`: Navê alternatîf ê encamê ye ku her tim `Error` bi kar tîne.
- `crc32`, `now_us`: Kontrolkirina tomaran û saetên bi hûrgulîya nizm a mîkroçirkeyan.
