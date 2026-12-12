# anydb_base

`anydb`-ren geruza guztietan partekatutako oinarrizko motak: arrendatzaile- eta objektu-identifikatzaileak, baimen-bitak, giltza-tarteak, bertsio-txapak, PostgreSQL-ko zenbakiak, zero-kopiatuzko `Datum`ak, zutabe-estiloko mikro-loteak eta akats-sistema bateratua.

`anydb_int`-ren mende baino ez dago, eta ez du IOrik egiten. Geruza goragoek arrendatzaileen isolamendua, giltza-espazioko mugak, online motak eta hutsegitearen semantika deskribatzeko erabiltzen dute.

`OwnedDatum`, `SqlDecimal` eta timestamp motak SQL motorrak, `core/tuple`-ren ilara-kodetzeak eta `kv/tikv`-ren deskodetze-bideek batera erabiltzen dituzte; beraz, doitasun handiko zenbaki hamartarrak eta denborarekin lotutako mendekotasunak crate-mailan partekatzen dira, ez SQL dialektoaren arabera bereizita.

## Erabilera

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 zenbakiko arrendatzailea sistema-direktorioarentzat gordetzen da; negozio-arrendatzaileek ez-zeroak izan behar dute.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // [prefix, strinc(prefix)) tarte erdi-jeita; 0xFF guztizkoa den prefijoa giltza-espazioaren amaieraraino hedatzen da.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-ko numeric motak NaN eta infinitu positibo/negatiboak onartzen ditu.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Zutabe-estiloko mikro-loteek zabalera finkoko zutabeak gordetzen dituzte, eta bit-mapa independenteak erabiltzen dituzte balio hutsak erregistratzeko.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfazeak

### Identifikatzaileak eta baimenak

- `TenantId`: `u64` motako arrendatzaile-identifikatzailea; `SYS` 0 da eta sistema-direktorioarentzat gordetzen da; `check_user`-k arrendatzaile sistemikoak baztertzen ditu.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: lau mailako izendapen-espazioko eta direktorio-objektuetako identifikatzaileak (`ScopeId` Mode A-ko partekatutako ereduen aurreko isolamendurako erabiltzen da, `ColId` Fory Tag ID gisa ere bai).
- `RoleScope`: rolaren administrazio-eremua; `ClusterSuperuser`, `TenantAdmin` eta `DatabaseScoped` balioak. Biltegi osoan bakarra da, eta `to_u8` / `from_u8` metadaten kodetze-deskodetzean erabiltzen dira.
- `StorageEpoch`: biltegiratzearen belaunaldia; `advance` O(1) trukatzean eta zeregin zaharrak isolatzean erabiltzen da.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` baimen-bitak; bit-operazioak eta `ALL` konbinazioa onartzen ditu.

### Biltegiratze-geruzak

- `StorageTier`: `Hot`, `Hybrid` eta `Cold`; bide beroak `Hot` du lehenetsita.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` eta `ReadOnly`.
- `TierPolicy`: `Copy`-ren geruzaketa eta idazte-politika; `HOT_ONLY` kosturik gabeko balio lehenetsia da, eta `is_hot_only` eta `allows_write` `const fn` dira; `Cold` edo `ReadOnly` moduek idazketak baztertzen dituzte.

### Giltza-tarteak

- `KeyBound`: hiru mutur-mota: `Unbounded`, `Included` eta `Excluded`.
- `KeyRange`: `[begin, end)` tarte erdi-jeita; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` eta `fingerprint` eskaintzen ditu.
- `strinc`: prefijoaren hurrengo hurbilena; prefijo hutsak edo 0xFF guztizkoa denak `None` itzultzen du.

### Bertsioak eta giltza-espazioa

- `Tso`: TiKV PD-k esleitutako 64 biteko Timestamp Oracle monotonoa (goiko 46 bitek milisegundo fisikoak, beheko 18ek zenbaketa logikoa); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` eskaintzen ditu.
- `KeyspaceId`: TiKV API v2-ko 24 biteko klusterrako keyspace IDa egiaztatzen du (goi-muga `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix`-k 4 byteko `[b'x', b2, b1, b0]` itzultzen du; `api_v2_upper_bound`-k goi-muga esklusiboa ematen du, eta azken keyspace-ak `[b'y']` itzultzen du, TiKVren `end_key` ez-hutsaren arauarekin bat etorriko.
- `KeyPrefix`: barruko stackean biltegiratutako giltza fisikoaren prefijoa (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` eta `range` eskaintzen ditu.
- `RootScope`: TiKV klusterraren mailako isolamendu-eremu nagusia; `Default` (`"anydb"`), `Named` (`named`-k sortzen du eta ez-hutsa dela eta `'/'`-rik ez duela egiaztatzen du) eta `Id(KeyspaceId)` barne hartzen ditu.

### Zenbakiak eta motak

- `PgNumeric`: doitasun finituko zenbaki hamartarrak, baita `NaN`, `Infinity` eta `-Infinity` ere; ordenamendua PostgreSQL-renari jarraiki. Azpizpena, formatatzea eta zeroarekiko erdibideko (half-away-from-zero) biribiltzea onartzen ditu.
- `SqlType`: PostgreSQL 19-ren barne-motak, sinatu gabeko motak eta zabalera handiko hedapen-motak (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), baita MariaDB-ren eta Oracleko `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` eta `clob` motak ere; `oid` / `from_oid` bidezko bi noranzkoeko mapaketa, eta hedapen-motek arrayen OIDetarako aurrera eta atzerako mapaketa ere eskaintzen dute.
- `OidMap`: PostgreSQL-ren jatorrizko OIDak eta `EXT_BASE` hedapen-tarte finkoa.

### Datu-eredua

- `Datum<'a>`: testu-, byte-kate- eta zenbaki-erreferentziak; zero-kopiatuz deskodetzen dira. Halaber, `Date` (Unix-en jatorrizko egun kopurua), `Time` / `TimeTz` (mikrosegundoak), `Interval`, `Vector`, `Oid` eta `Jsonb` daude.
- `OwnedDatum`: testu-, byte-kate- eta bektore-jabekuntza duena; berriro `Datum` gisa maileguan eman daiteke.
- `PgInterval`: PostgreSQLko `interval` motaren hiru ataleko adierazpena: hilabeteak, egunak eta mikrosegundoak; hilabeteak eta egunak egutegi-kopuruak dira, ez denbora-tarte finkoak.
- `RowSlice<'a>`: `SmallVec`-ek 16 balio lerrokoak inlinean gordetzen ditu.
- `BatchChunk`: zabalera finkoko zutabe-buferrak, balio hutsen bit-mapak eta `SelVec`-ren lerro aktiboen hautapena; `SelVec`-k hautapen osoa eta bit-maskarak onartzen ditu.

### Denbora-muga

- `TimeoutKind`: bost denbora-muga mota — esaldienak, transakzioenak, transakzio barruko lasaitasunak, blokeo-itxaropenak eta saioaren lasaitasunak; `sqlstate` eta `message` PostgreSQL 19ko SQLSTATEarekin eta jatorrizko mezuarekin bat datoz, eta `is_fatal`-k `ERROR` eta `FATAL` bereizten ditu.
- `TimeoutCeiling`: inquilinoaren, datu-basearen edo rolaren edozein geruzan ezar daitekeen goren-muga gogorra; `strict_multi_tenant`-ek hainbat inquilinoren isolamendurako balio lehenetsia ematen du; `0`-k geruza horretan mugarik ez dagoela adierazten du. `validate_child`-k guraso-geruzakoa baino zabalagoa den azpigeruzaren konfigurazioa baztertzen du; `validate_explicit_set`-k, guraso-geruzan balio ez-zeroa dagoenean, muga gainditzen duten balioak eta `0` esplizitua biak batera baztertzen ditu (`RESET` bidez oinordetzan hartzera aldatuz); `clamp_to`-k, exekuzioan, guraso-geruzaren arabera estutzen du dagoeneko ezarritako konfigurazioa.
- `TimeoutCfg`: saioak eskatutako denbora-mugak; `0`-k eskatu ez dela adierazten du, eta ezin du inolako goren-muga ez-zeroa saihestu.
- `EffectiveTimeout`: `resolve`-k saioaren eskaera eta inquilinoaren, datu-basearen eta rolaren lau geruzetako balio ez-zero txikiena hartzen du; `lock_ttl_cap_ms` azken hiru geruzek bakarrik zehazten dute, eta ez dago prozesu-mailako goren-muga globalik.
- `resolve_conn_limit`: inquilinoaren, datu-basearen eta rolaren hiru geruzetako konekzio-goren-muga eraginkor txikiena hartzen du; `0` eta balio negatiboek geruza horretan mugarik ez dagoela edo oinordetzan hartzen dela adierazten dute, eta hiru geruzetan mugarik ez badago, `0` itzultzen du.
- `TimeoutBudget`: esaldien, transakzioen eta blokeoen `Instant` amaiera-puntu hiru talde; `effective_deadline`, `remaining_ms`, `remaining_dur` eta `expired_kind` eskaintzen ditu. Berdinketan blokeoek dute lehentasuna; transakzioen denbora-muga, berriz, `FATAL` delako lehenbailehen jakitarazten da.

### Akatsak eta tresnak

- `Error`: akatsen sailkapena; `sqlstate` PostgreSQLren SQLSTATEarekin mapatzen da, `is_retryable`-k berriro saia daitezkeen gatazkak markatzen ditu, eta `to_pg_diag` lineako diagnostikora bihurtzen du.
- `PgDiag`: PostgreSQL v3ko `ErrorResponse`-ren `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` eremuak mapatzen ditu; `with_detail`, `with_hint`, `with_position`, `with_object` eta akats ohikoen eraikitzaileak eskaintzen ditu.
- `pg_err`: `tool/pgErrSync.js` tresnak PostgreSQL 19tik sortutako 269 SQLSTATE konstante eta 3603 akats-eredu; `lookup_errmsg_sqlstate`-k mezuak literalen fragmentuen arabera parekatzen ditu eta SQLSTATEa itzultzen du.
- `Result<T>`: `Error` erabiltzen duen emaitza-aliase finkoa.
- `crc32`, `now_us`: baliozkotze-erregistroak eta mikrosegundoko zehaztasun groseko ordua.
