# anydb_base

Bendras visų anydb sluoksnių bazinis tipas: tenanto ir objektų identifikatoriai, leidimų bitai, raktų intervalai, versijos žymos, PostgreSQL skaičiai, nulinio kopijavimo `Datum`, stulpeliniai mikrobatch'ai ir bendras klaidų tipas.

Jis priklauso tik nuo `anydb_int` ir neatlieka I/O. Aukštesni sluoksniai jį naudoja tenantų izoliacijai, raktų erdvės riboms, tinkliniams tipams ir klaidų semantikai apibūdinti.

`OwnedDatum`, `SqlDecimal` ir laiko žymos tipai vienu metu naudojami SQL variklio, `core/tuple` eilučių kodavimo ir `kv/tikv` dekodavimo takų; todėl didelės tikslumo dešimtainiai ir su laiku susiję priklausomybės išlieka bendri crate lygmeniu, o funkcionalumas neskirstomas pagal SQL dialektus.

## Naudojimas

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 numerio tenantas rezervuojamas sistemos katalogui; verslo tenantai privalo būti nenuliniai.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Pusiau atviras intervalas [prefix, strinc(prefix)); visi 0xFF prefiksai tęsiasi iki raktų erdvės pabaigos.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric palaiko NaN bei teigiamą ir neigiamą begalybę.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stulpeliniai mikrobatch'ai saugo pastovaus pločio stulpelius ir atskiru bitų žemėlapiu žymi tuščias reikšmes.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sąsajos

### Identifikatoriai ir leidimai

- `TenantId`: `u64` tenanto identifikatorius; `SYS` yra 0 ir rezervuojamas sistemos katalogui; `check_user` atmeta sistemos tenantus.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: keturių lygių erdvių pavadinimų ir katalogo objektų identifikatoriai (`ScopeId` naudojamas Mode A bendro šablono pradiniam izoliavimui, o `ColId` taip pat tarnauja kaip Fory Tag ID).
- `RoleScope`: vaidmens administracinis aprėpis – `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; viso saugykloje apibrėžtas tik vienas kartas, `to_u8` / `from_u8` naudojami metaduomenų kodavimui ir dekodavimui.
- `StorageEpoch`: saugojimo kartos žyma; `advance` naudojamas O(1) apkarpyti ir izoliuoti senas užduotis.
- `PrivFlag`: leidimų bitai – `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; palaikomos bitinės operacijos ir `ALL` derinys.

### Saugojimo sluoksniavimas

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; karštasis takas pagal numatytuosius nustatymus yra `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` sluoksniavimo ir rašymo politika; `HOT_ONLY` yra nulinės sąnaudos numatytoji reikšmė, o `is_hot_only` ir `allows_write` yra `const fn`; `Cold` arba `ReadOnly` atvejais rašymas atmetamas.

### Raktų intervalai

- `KeyBound`: trys galūnių tipai – `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: pusiau atviras intervalas `[begin, end)`; pateikia `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ir `fingerprint`.
- `strinc`: artimiausias prefikso sekantis elementas; tuščiam prefiksui arba visiems 0xFF prefiksams grąžina `None`.

### Versijos ir raktų erdvė

- `Tso`: TiKV PD skiriamas 64 bitų monotoniškas Timestamp Oracle (aukštieji 46 bitai – fizinės milisekundės + apatiniai 18 – loginis skaitiklis); pateikia `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: patikrina TiKV API v2 24 bitų klasterio keyspace ID (viršutinė riba `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` grąžina 4 baitus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` pateikia išskirtinę viršutinę ribą, o paskutinis keyspace grąžina `[b'y']`, kad atitiktų TiKV taisyklę, pagal kurią `end_key` negali būti tuščias.
- `KeyPrefix`: vidinės krūvos saugojimo fizinio rakto prefiksas (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pateikia `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ir `range`.
- `RootScope`: TiKV klasterio lygio pagrindinė izoliacijos sritis, apimanti `Default` (`"anydb"`), `Named` (sukuriama naudojant `named` ir tikrinama, kad būtų ne tuščia ir neturėtų `'/'`) bei `Id(KeyspaceId)`.

### Skaičiai ir tipai

- `PgNumeric`: baigtinis dešimtainis skaičius su `NaN`, `Infinity` ir `-Infinity`; rūšiavimas atitinka PostgreSQL; palaiko parsavimą, formatavimą ir apvalinimą pusiau tolyn nuo nulio.
- `SqlType`: PostgreSQL 19 įdiegti tipai, be ženklo ir didelės bitų apimties papildomi tipai (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), taip pat MariaDB ir Oracle tipai `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` užtikrina abipusį atvaizdavimą, o papildomi tipai taip pat pateikia masyvų OID tiesioginį ir atvirkštinį atvaizdą.
- `OidMap`: PostgreSQL natūralūs OID ir fiksuotas papildomų tipų intervalas `EXT_BASE`.

### Duomenų modelis

- `Datum<'a>`: pasiskolintas tekstas, baitų sekos ir skaičiai, dekodavimas be kopijavimo; taip pat yra `Date` (dienų skaičius nuo Unix epochos), `Time` / `TimeTz` (mikrosekundės), `Interval`, `Vector`, `Oid` ir `Jsonb`.
- `OwnedDatum`: tekstas, baitų sekos ir vektoriai, priklausančių objektui; juos galima iš naujo pasiskolinti kaip `Datum`.
- `PgInterval`: PostgreSQL `interval` atstovavimas trimis dalimis – mėnesiais, dienomis ir mikrosekundėmis; mėnesiai ir dienos yra kalendoriniai dydžiai, o ne fiksuoto trukmės vienetai.
- `RowSlice<'a>`: `SmallVec` eilutė su 16 inline reikšmių.
- `BatchChunk`: fiksuoto pločio stulpelių buferiai, nullų bitinė masė ir `SelVec` aktyvių eilučių atranka; `SelVec` palaiko pilną atranką ir bitų kaukes.

### Laiko baigimai

- `TimeoutKind`: penki laiko baigimų tipai – sakinys, transakcija, neveiklumas transakcijos viduje, spynų laukimas ir sesijos neveiklumas; `sqlstate` ir `message` atitinka PostgreSQL 19 SQLSTATE ir originalų žinutės tekstą, `is_fatal` atskiria `ERROR` nuo `FATAL`.
- `TimeoutCeiling`: kietas limitas, taikomas bet kuriame – nuomininko, duomenų bazės ar vaidmens – lygmenyje; `strict_multi_tenant` nustato kelių nuomininkų izoliacijos numatytąją reikšmę; `0` reiškia, kad tame lygmenyje limitas netaikomas. `validate_child` atmėša dukterinio lygmens konfigūracijas, platesnes už tėvų lygmenį; `validate_explicit_set`, kai tėvų lygmuo ne nulis, atmėša tiek ribas viršijančias reikšmes, tiek eksplisitus `0` (vietoj to naudoti `RESET` paveldėjimui); `clamp_to` vykdomojoje aplinkoje pagal tėvų lygmenį daro esamus nustatymus griežtesnius.
- `TimeoutCfg`: sesijos prašomas laiko baigimo reikšmė; `0` reiškia, kad neprašyta, ir negalima apeiti jokio ne nulio limito.
- `EffectiveTimeout`: `resolve` paima mažiausią ne nulinę reikšmę iš keturių lygmenų: sesijos prašymo, nuomininko, duomenų bazės ir vaidmens; `lock_ttl_cap_ms` nustatoma tik paskeliais trimis lygmenimis, procesų lygio globalaus limito nėra.
- `resolve_conn_limit`: paima mažiausią veiksmingą jungčių limitą iš nuomininko, duomenų bazės ir vaidmens lygmenų; `0` ir neigiamos reikšmės atitinkamai reiškia, kad tame lygmenyje limitas netaikomas arba paveldimas, kai nė vienas iš trijų lygmenų limito netaiko, grąžinamas `0`.
- `TimeoutBudget`: trys `Instant` laiko baigimų grupės – sakinio, transakcijos ir spynų; pateikiamos `effective_deadline`, `remaining_ms`, `remaining_dur` ir `expired_kind`; esant lygumui spynų limitas turi prioritetą, transakcijos laiko baigimas dėl `FATAL` pranešamas pirmiausia.

### Klaidos ir įrankiai

- `Error`: klasifikuota klaida; `sqlstate` atitinka PostgreSQL SQLSTATE, `is_retryable` ženkliną kartojamus konfliktus, `to_pg_diag` konvertuoja į protokolo diagnostiką.
- `PgDiag`: atspindi PostgreSQL v3 `ErrorResponse` laukus `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`, pateikia `with_detail`, `with_hint`, `with_position`, `with_object` bei dažnų klaidų konstruktoriai.
- `pg_err`: 269 SQLSTATE konstantos ir 3603 klaidų šablonai, generuojami iš PostgreSQL 19 per `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` pagal literalinus fragmentus atitinka žinutes ir grąžina SQLSTATE.
- `Result<T>`: rezultatų alias, fiksuojantis `Error` naudojimą.
- `crc32`, `now_us`: įrašų patikrinimas ir mikrosekundių tikslumo grubaus grūdis laikrodis.
