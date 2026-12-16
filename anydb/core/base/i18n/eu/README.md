# anydb_base

Eduki oinarriak, anydb-ko geruza guztietan partekatzen direnak: erakunde- eta objektu-identifikatzaileak, pribilegio-bitak, giltza-tarteak, bertsio-markak, PostgreSQL-ko zenbakiak, zero-kopia `Datum`-ak, kutuniko mikro-lanpartak eta akats bateratuak.

`anydb_int`-en soilik oinarritzat hartzen du eta ez du I/O ekintzarik egiten. Goiko geruzek erakundearen isolamendua, giltza-espazioaren mugak, sareko motak eta hutsaren semantika deskribatzeko erabiltzen dute.

`OwnedDatum`, `SqlDecimal` eta uneko motak aldi berean erabiltzen dira SQL motorean, `core/tuple` ilara-kodetzean eta `kv/tikv` deskodetze-bidean. Horregatik, zehaztasun handiko hamarreko eta denbora mendekotasunak kaxa mailan partekatuta mantentzen dira, eta ez dira SQL dialekto bakoitzeko ezaugarrietan banatzen.

## Erabilera

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 0 erakundea sistema-katalogorako erreserbatuta dago; negozio-erakundeek ez-nulua izan behar dute.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Tartea erdi-irekia [prefix, strinc(prefix)); 0xFF guztiz osatutako prefiso batek giltza-espazioaren amaieraraino hedatzen du.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-ko zenbakiak NaN eta infinitu positibo/negatiboak onartzen ditu.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kutuniko mikro-lanpartek zabalera finkoko zutabeak gordetzen dituzte, eta bit-mapa bereizia erabiltzen dute balio hutsak erregistratzeko.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfazea

### Identitatea eta Pribilegioak

- `OrgId`: `u64` motako erakunde-identifikatzailea; `SYS` 0 da eta sistema-katalogorako erreserbatuta dago. `check_user`-k erakunde sistemikoa baztertzen du.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: lau-mailako espazio-izeneko eta katalogoko objektuen identifikatzaileak (`ScopeId`-k A moduko partekatutako ereduetarako isolamendu hasierala ematen du; `ColId`-k Fory Tag ID gisa ere balio du).
- `RoleScope`: rol baten administrazio-eremua — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Errepositorio osoan definizio bakarra da; `to_u8` / `from_u8` funtzioak metadatuak kodetzeko eta deskodetzeko ematen dira.
- `StorageEpoch`: biltegiratzearen belaunaldia. `advance` funtzioa O(1) trinkotzean eta zeregin zaharkituak isolatzeko erabiltzen da.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` eta `MAINTAIN` pribilegioetarako bitak, bit-eragiketak eta `ALL` konbinazioa onartuz.

### Biltegiratze-geruzaketa

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; bide beroak `Hot` balio lehenetsia du.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`rako geruzaketa eta idazte-politika; `HOT_ONLY` da gainkosturik gabeko balio lehenetsia; `is_hot_only` eta `allows_write` `const fn` dira; `Cold` edo `ReadOnly` biak idazketak baztertzen dituzte.

### Gako-tarteak

- `KeyBound`: hiru mutur mota — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: `[begin, end)` tartea, ezkerrean itxia eta eskuinean irekia; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` eta `fingerprint` eskaintzen ditu.
- `strinc`: aurreabide baten ondorengoa zuzenean; `None` itzultzen du aurreabide huts baterako edo `0xFF` guztiz betetako aurreabide baterako.

### Bertsioa eta gako-espazioa

- `Tso`: 64 biteko Orakulu Monotonikoaren Timestamp bat, TiKV PD-k esleitua (46 bit gorengo fisikoko milisegundoak + 18 bit beheko logikoko kontagailuak); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` eskaintzen ditu.
- `KeyspaceId`: TiKV API v2-rako 24 biteko klusterreko gako-espazioaren IDa baliozkotzen du (goiko muga `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix`-ek 4 byte ateratzen ditu `[b'x', b2, b1, b0]`; `api_v2_upper_bound`-ek goiko muga esklusiboa ematen du, eta `[b'y']` itzultzen du azken gako-espaziorako, TiKVren `end_key` huts ezaren arauarekin bat etor dadin.
- `KeyPrefix`: gako fisikoaren aurreabidea pilako barruan (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` eta `range` eskaintzen ditu.
- `RootScope`: TiKV kluster-mailako isolamendu-eremu nagusia; honek `Default` (`"anydb"`), `Named` (`named` bidez eraikia; ez-hutsa dela eta `'/'` karaktererik ez duela baliozkotzen) eta `Id(KeyspaceId)` barne hartzen ditu.

### Zenbakizkoak eta tipak

- `PgNumeric`: hamaerkako finituak, baita `NaN`, `Infinity` eta `-Infinity` ere; ordena PostgreSQL-enaren araberakoa da; analysia, formatua eta erdira biribiltzea (zeroarengandik urruntzeko) bermatzen ditu.
- `SqlType`: PostgreSQL 19ren barneko motak, zenbaki sinatu gabeetako eta zabalera handiko motak zabaltzekoak (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), baita MariaDBko eta Oracleko `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` motak ere; `oid` / `from_oid` bi noranzkotakoak dira, eta mota zabaltzekoek aurrerako/atzera doien array-OID mapaketa ere daramatzate.
- `OidMap`: PostgreSQLren jatorrizko OIDa eta hedapen-tarte finkoa, `EXT_BASE`.

### Datu-eredua

- `Datum<'a>`: testua, byte-kateak eta balio zenbakizkoak maileguan hartzen ditu kopia gabe deskodetzeko; halaber, `Date` (Unix hasieratik igarotako egunak), `Time` / `TimeTz` (mikrosegundoak), `Interval`, `Vector`, `Oid` eta `Jsonb` barne hartzen ditu.
- `OwnedDatum`: testua, byte-kateak eta bektoreak bereganatzen ditu, eta `Datum` gisa berriro maileguan har daiteke.
- `PgInterval`: PostgreSQL `interval` motaren hiru osagaizko adierazpena, hilabeteetan, egunetan eta mikrosegundotan; hilabeteak eta egunak egutegian oinarritutako magnitudeak dira, ez denbora-tarte finkoak.
- `RowSlice<'a>`: `SmallVec` baten barruan 16 balio zuzenean integratzen dituen errenkada bat.
- `BatchChunk`: Zabalera finkoko zutabe-buferra, bit-mapa hutsa eta `SelVec` bat errenkada aktiboen hautapenerako; `SelVec`-ek denak-hautatu eta maskara bitarra onartzen ditu.

### Denbora-muga

- `TimeoutKind`: Bost denbora-muga kategoriak: esamoldea, transakzioa, transakzio barruan inaktiboa, blokeoaren itxaropena eta saioa inaktiboa. `sqlstate` eta `message` PostgreSQL 19ren SQLSTATEra eta jatorrizko mezu-testura mapeatzen dira; `is_fatal`-ek `ERROR` eta `FATAL` bereizten ditu.
- `TimeoutCeiling`: Erakunde-, datu-base- edo rol-mailan ezarritako gailur zorrotza. `strict_multi_org`-ek erakunde anitzeko isolamendurako balio lehenetsia ematen du; `0` balioak ez du mugarik adierazten maila horretan. `validate_child`-ek ukatu egiten du gurasoa baino lasaia den haurren mailako konfigurazio bat; `validate_explicit_set`-ek ukatu egiten ditu tartetik kanpoko balioak eta gurasoa zero ez bada `0` esplizitua ere (hura heredatzeko `RESET` erabili beharrean); `clamp_to`-ek denbora-errealiz dagoeneko konfigurazioak guraso-mailaren gailurrera murrizten ditu.
- `TimeoutCfg`: Saioak eskatutako denbora-muga-balioa; `0` balioak ez dela eskatu adierazten du, eta ezin du zero ez den gailurrik gainditu.
- `EffectiveTimeout`: `resolve`-ek lau mailen (saio-eskaera, erakundea, datu-basea eta rola) arteko zero ez den balio txikiena aukeratzen du; `lock_ttl_cap_ms` azken hiru mailen arabera bakarrik zehazten da, prozesu-mailako gailur globalik gabe.
- `resolve_conn_limit`: Erakunde-, datu-base- eta rol-mailen arteko konexio-gailur eraginkor txikiena aukeratzen du; `0` edo balio negatiboak maila horretan ez dagoela mugarik edo muga heredatu egiten dela adierazten du. Hiru mailetarik inork mugarik ezartzen ez badu, `0` itzultzen du.
- `TimeoutBudget`: `Instant` motako hiru epe-multzo, esamoldeetarako, transakzioetarako eta blokeoetarako; `effective_deadline`, `remaining_ms`, `remaining_dur` eta `expired_kind` eskaintzen ditu. Balioak berdintzen direnean, blokeoen denbora-mugak lehentasuna dute; transakzioen denbora-mugak lehenik agertzen dira `FATAL` motakoak direlako.

### Akatsak eta utilitarioak

- `Error`: Sailkatutako akatsak. `sqlstate` PostgreSQLren SQLSTATEra mapeatzen da, `is_retryable`-k berriro saia daitezkeen gatazkak markatzen ditu, eta `to_pg_diag`-ek sareko diagnostiko batera bihurtzen du.
- `PgDiag`: PostgreSQL v3ko `ErrorResponse`-ren `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` eremuak mapeatzen ditu; `with_detail`, `with_hint`, `with_position` eta `with_object` metodoak eskaintzen ditu, baita ohiko akats-egoeretarako eraikitzaileak ere.
- `pg_err`: 269 SQLSTATE konstante eta 3.603 errore-mezu-eredu sortu PostgreSQL 19tik `tool/pgErrSync.js` tresnaren bidez; `lookup_errmsg_sqlstate` funtzioak mezuak fragmentu literaletan baliatzen ditu, eta SQLSTATEa itzultzen du.
- `Result<T>`: Beti `Error` erabiltzen duen emaitza-aliase bat.
- `crc32`, `now_us`: Txostenak eta mikrosegundoko bereizmeneko ordu groso bat erregistratzen dituzte.
