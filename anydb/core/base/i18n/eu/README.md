# anydb_base

anydb moduluko geruza guztiek partekatutako oinarrizko motak: erakunde- eta objektu-identifikatzaileak, baimen-bitak, giltza-tarteak, bertsio-zigiluak, PostgreSQL-ren zenbakizko motak, zero-kopiako `Datum`-ak, zutabeko mikro-batzordeak eta akats-sistema bateratua.

Modulua `anydb_int`-en soilik dago oinarrituta, eta ez du I/O eragiketarik egiten. Goiko geruzako modulek erakunde-bereizketa, giltza-espazio-mugak, sare-transmisio-motak eta porrotatzearen semantika deskribatzeko erabiltzen dute.

`OwnedDatum`, `SqlDecimal` eta zigilu-motak SQL motorrak, `core/tuple`-ko ilara-kodetzeak eta `kv/tikv`-ko deskodetze-bideek aldi berean erabiltzen dituzte. Horregatik, doitasun handiko zenbaki hamartarrei eta denborari lotutako mendekotasunak crate mailan partekatuta geratzen dira, eta ez dira SQL dialektoaren arabera ezaugarri desberdinetan banatzen.

## CPU eskaeraren arabera neurtzea

`cpu::CpuMeter`-ek hariaren CPU-erlojua irakurtzen du zeregin asinkronoak abiarazi eta amaitzean. Sarearen edo blokeoen zain egoteko denbora ez da kontabilitzatu. Zerbitzu kudeatuen talde lehenetsiako eskaera bakoitzeko CPU mugaldia 1 segundoa da.

`UsageSlice` lan-nukleoak bildumagailuari emandako 128 byte-ko erregistro finkoa da. `user_id` autentifikazioan erabilitako datu-baseko erabiltzaile-zenbaki egonkorra da; zero balioak erabiltzailerik esleituta ez dagoela adierazten du. `cpu_ns`-ek hariaren CPU nanosegundoak gordetzen ditu; erabiltzailearen arabera biltzen dira eta ondoren bihurtzen dira. Saio-hasierako erabiltzaileak eta mikrosegundotan neurtutako diagnostiko-kontagailuak ez dira kontabilitzazioan sartzen.

## Erabilera-adibidea

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 0 erakundea sistema-direktorioetarako gordetzen da; negozio-erakundeek ez-zero balioa izan behar dute.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Ezkerrean itxita eta eskuinean irekita den tartea: [prefix, strinc(prefix)); guztiz 0xFF diren prefijoei giltza-espazioaren amaieraraino zabaldu dakieke.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-ren zenbakizko motek NaN eta infinitu positibo eta negatiboak onartzen dituzte.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Zutabeko mikro-batzordeek zabalera finkoko zutabeak gordetzen dituzte, eta bit-map bereiziak erabiltzen dituzte balio hutsak erregistratzeko.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfazea

### Identitatea eta baimenak

- `OrgId`: `u64` motako erakunde-identifikatzailea; `SYS` 0 baliotik dagokio, eta sistema-direktorioetarako gordetzen da. `check_user`-ek erakunde sistemikoak baztertzen ditu.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：Lau mailako izen-espazioen eta direktorio-objektuen identifikatzaileak。
- `RoleScope`: rolaren kudeaketa-eremua — `ClusterSuperuser`, `OrgAdmin` eta `DatabaseScoped`. Definizio hau bakarra da kode-base osoan; `to_u8` / `from_u8` metodoak eskaintzen ditu metadaten kodetzea eta deskodetzea egiteko.
- `StorageEpoch`: biltegiratze-belaunaldia. `advance` O(1) mozketa gauzatzeko eta iragandako zereginak isolatzeko erabiltzen da.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` eta `MAINTAIN` baimenei dagozkien bitak; bit-mailako eragiketak eta `ALL` konbinazioa onartzen ditu.

### Biltegiratze-geruzaketa

- `StorageTier`: `Hot`, `Hybrid` eta `Cold`; bide beroaren balio lehenetsia `Hot` da.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`-ren geruzaketa eta idazte-politika; `HOT_ONLY` kostu zero duen balio lehenetsia da; `is_hot_only` eta `allows_write` `const fn` dira; `Cold` eta `ReadOnly` biak idazketak baztertzen dituzte.

### Giltza-tarteak

- `KeyBound`: hiru mutur mota — `Unbounded`, `Included` eta `Excluded`.
- `KeyRange`: `[begin, end)` tartea, ezkerrean itxita eta eskuinean irekita; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` eta `fingerprint` metodoak eskaintzen ditu.
- `strinc`: prefijoren hurrengo zuzena; prefijo hutsarentzat edo guztiz 0xFF diren prefijorentzat `None` itzultzen du.

### Bertsioa eta gako-espazioa

- `Tso`: TiKV PD-k esleitutako 64 biteko zigilu monotono eta gero eta handiagoen prognosatzailea (46 bit goikoak milisegundo fisikoetarako + 18 bit behekoak kontagailu logikorako); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` metodoak eskaintzen ditu.
- `KeyspaceId`: TiKV API v2ren 24 biteko klusterrako giltza-espazioen IDa egiaztatzen du (goiko muga `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix`-ek 4 byte-ko `[b'x', b2, b1, b0]` sortzen du; `api_v2_upper_bound`-ek muga esklusiboa itzultzen du, eta azken giltza-espazioak `[b'y']` itzultzen du, TiKVren `end_key` ez-hutsaren arauarekin bat etorrita.
- `KeyPrefix`: stack barruan linealki gordetako giltza fisikoaren prefijoa (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` eta `range` metodoak eskaintzen ditu.
- `RootScope`: TiKV klusterraren mailako isolamendu-eremu erroa; `Default` (`"anydb"`), `Named` (`named` bidez sortua; ez-hutsa eta `'/'` karaktererik ez duela egiaztatzen da) eta `Id(KeyspaceId)` hartzen ditu barne.

### Zenbakizkoak eta tipak

- `PgNumeric`: zenbaki hamartar mugatuak eta `NaN`, `Infinity` eta `-Infinity`; ordenamendua PostgreSQL-renekin bat dator; analisia, formatatzea eta zerotik urrunerako erdiratze erdibitua onartzen ditu.
- `SqlType`: PostgreSQL 19ren barneko motak, mota sinatu gabekoak eta hedapen-mota zabalak (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), baita MariaDBren eta Oracleko `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` eta `clob` motak ere; `oid` / `from_oid` bidez bi noranzkoetan bihur daiteke, eta hedapen-motek aurreranzko eta atzeranzko zerrenda-OIDen mapaketak ere daramatzate.
- `OidMap`: PostgreSQL-ren jatorrizko OIDak eta `EXT_BASE` hedapen-tarte finkoa.

### Datu-eredua

- `Datum<'a>`: testuak, byte-kateak eta balio numerikoak maileguan erabiliz zero-kopiatuko deskodetzea ahalbidetzen du; halaber, `Date` (Unix-eko hasieratik zenbatutako egunak), `Time` / `TimeTz` (mikrosegundotan), `Interval`, `Vector`, `Oid` eta `Jsonb` barne hartzen ditu.
- `OwnedDatum`: testuak, byte-kateak eta bektoreak bere propietate gisa ditu, eta `Datum` gisa berriz maileguan eman daitezke.
- Hileta, eguna eta mikrosegundoa osagai hauen bidez adierazitako PostgreSQL `interval` mota; hileta eta eguna egutegian oinarritutako denbora-kantitateak dira, ez luzera finkoko balioak.
- 16 balio zuzenean barnean dituen `SmallVec` baten errenkada-egitura.
- Zabalera finkoko zutabe-buferrak, balio hutsen bit-mapak eta errenkada aktiboen hautaketarako `SelVec` barne hartzen ditu; `SelVec`-ek denak hautatzea eta bit-maskarak erabiltzea ahalbidetzen du.

### Denbora-muga

- Denbora-mugarren bost kategoria: eskaera, transakzio, transakzio barruko lasaitasuna, blokeo-itxaropena eta saioaren lasaitasuna. `sqlstate` eta `message` PostgreSQL 19ko SQLSTATEari eta jatorrizko mezu-testuari dagozkio; `is_fatal`-ek `ERROR` eta `FATAL` bereizten ditu.
- Erakunde, datu-base edo rol mailan ezarritako gora-muga zorrotza. `strict_multi_org`-ek erakunde anitzeko isolamendurako balio lehenetsia eskaintzen du; `0`-k maila horretan mugarik ez dagoela adierazten du. `validate_child`-ek gurasoaren baino arinagoak diren haur-mailako konfigurazioak baztertzen ditu; `validate_explicit_set`-ek balioak muga kanpoan uzten ditu eta gurasoaren balioa zero ez bada `0` balioa esplizituki ezartzea ere baztertzen du (herentziaz lortu nahi bada, erabili `RESET`); `clamp_to`-k, exekuzioan, egungo konfigurazioa gurasoaren gora-mugara egokitzen du.
- Saioak eskatutako denbora-muga; `0`-k eskatu ez dela adierazten du, eta ezin da zero ez den inolako gora-muga saihestu.
- `resolve`-k saio-eskaeraren, erakundearen, datu-basearen eta rolaren lau mailetako zero ez den balio txikiena aukeratzen du; `lock_ttl_cap_ms` azken hiru mailek bakarrik zehazten dute, eta ez du prozesu-mailako gora-muga globalik ezartzen.
- `resolve_conn_limit`: erakunde, datu-base eta rol mailen artean baliozko konexio-kopuruaren goi-muga txikiena hautatzen du; `0` edo balio negatiboak maila horretan mugarik ez dagoela edo goi-mailatik heredatzen dela adierazten du. Hiru mailetan mugarik ezarri ez bada, `0` itzultzen du.
- Adierazpen, transakzio eta blokeo hiru `Instant` epemuga-multzo biltzen ditu, eta `effective_deadline`, `remaining_ms`, `remaining_dur` eta `expired_kind` eskaintzen ditu. Berdinketa badago, blokeoaren denbora-mugak du lehentasuna; transakzioaren denbora-muga lehenago aktibatzen da, haren maila `FATAL` delako.

### Akatsak eta utilitarioak

- Sailkapen-errorea. `sqlstate` PostgreSQL SQLSTATEari dagokio, `is_retryable` gatazka berriro saia daitekeen markatzen du, eta `to_pg_diag` sareko transmisiorako diagnostiko-informazio bihurtzen du.
- PostgreSQL v3 `ErrorResponse`-eko `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` eremuak mapatzen ditu; `with_detail`, `with_hint`, `with_position`, `with_object` eta ohiko errore-eszenetarako eraikitzaileak eskaintzen ditu.
- `pg_err`: `tool/pgErrSync.js`-ek PostgreSQL 19tik sortutako 269 SQLSTATE konstante eta 3.603 errore-mezu-txantiloi; `lookup_errmsg_sqlstate` funtzioak mezuaren literal-zatiak parekatzen ditu eta SQLSTATE itzultzen du.
- `Result<T>`: beti `Error` erabiltzen duen emaitza-aliasa.
- `crc32`, `now_us`: egiaztapen-batuketa eta mikrosegundo-mailako zehaztasuna duen erloju lodi-korneria erregistratzen dituzte.
