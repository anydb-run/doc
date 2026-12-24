# anydb_base

Az anydb minden rétegénél használt alapvető típusok: szervezeti és objektumazonosítók, jogosultsági bitek, kulcstartományok, verzióidőbélyegek, PostgreSQL-számtípusok, nullamásolásos `Datum`-ok, oszlopalapú mikrobatch-ek és egységes hibaeszközök.

Ez a modul kizárólag az `anydb_int`-től függ, és semmilyen I/O műveletet nem végez. A felette lévő modulok segítségével írják le a szervezeti elkülönítést, a kulcsréteghatárokat, a hálózati átviteli típusokat és a hiba-szemantikát.

Az `OwnedDatum`, az `SqlDecimal` és az időbélyeg-típusokat egyszerre használja az SQL-motor, a `core/tuple` sor-kódolása és a `kv/tikv` dekódolási útvonala. Ezért a nagy pontosságú tizedesekkel és az idővel kapcsolatos függőségek crate-szinten megmaradnak megosztottként, és nem különülnek el SQL-dialektusonként különböző funkciókba.

## CPU-mérés lekérdezésenként

A `cpu::CpuMeter` az aszinkron feladatok indításakor és befejezésekor leolvassa a szál CPU-órajeleit. A hálózati vagy záras várakozás ideje nem kerül elszámolásra. A felügyelt szolgáltatások alapértelmezett csoportjának egyedi CPU-időkorlátja 1 másodperc.

Az `UsageSlice` egy rögzített, 128 bájtos rekord, amelyet a munka-magok továbbítanak a gyűjtőnek. Az `user_id` a hitelesítéskor használt, stabil adatbázisfelhasználó-azonosító; a nulla azt jelzi, hogy nincs hozzárendelve. Az `cpu_ns` a szál CPU-nanosecundumait őrzi meg, és felhasználónként összesítve alakítja át őket. A bejelentkezett szerepek és a mikroszekundumokban mért diagnosztikai számlálók nem kerülnek elszámolásra.

## Használati példa

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A 0-s szervezetet a rendszerkönyvtár fenntartja; az üzleti szervezeteknek nem nulla értéket kell használniuk.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Balról zárt, jobbról nyílt intervallum: [prefix, strinc(prefix)); a teljesen 0xFF-ből álló prefix a kulcsréteg végéig bővíthető.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // A PostgreSQL számtípusai támogatják a NaN-t, valamint a pozitív és negatív végtelent.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Az oszlopalapú mikrobatch-ek rögzített szélességű oszlopokat tárolnak, és külön bitmapben nyilvántartják az üres értékeket.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Felület

### Azonosítás és jogosultságok

- `OrgId`: `u64` típusú szervezeti azonosító; a `SYS` a 0-hoz tartozik, és a rendszerkönyvtár fenntartása céljából szolgál. A `check_user` elutasítja a rendszer-szervezetet.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: négy szintű névtér- és könyvtárobjektum-azonosítók.
- `RoleScope`: a szerepkör kezelési hatálya — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ez a definíció az egész kódbázisban egyedi; a `to_u8` / `from_u8` módszereket biztosítja a metaadatok kódolásához és dekódolásához.
- `StorageEpoch`: tárolási generáció. Az `advance` az O(1) időigényű csonkolást és a lejárt feladatok elkülönítését valósítja meg.
- `PrivFlag`: jogosultsági bitek a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` és `MAINTAIN` műveletekhez; támogatja a bitműveleteket és az `ALL` kombinációt.

### Tárolási rétegek

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; a forró útvonal alapértelmezése a `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: a `Copy` rétegzési és írási stratégiája; a `HOT_ONLY` a nullaköltségű alapértelmezés; az `is_hot_only` és az `allows_write` `const fn`; a `Cold` és a `ReadOnly` egyaránt elutasítja az írást.

### Kulcstartományok

- `KeyBound`: három végponttípus — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: fél nyílt intervallum `[begin, end)`; biztosít `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` és `fingerprint` műveleteket.
- `strinc`: a prefix közvetlen utódja; üres vagy teljesen `0xFF` prefix esetén `None` értéket ad vissza.

### Verzió és kulcstér

- `Tso`: a TiKV PD által kiosztott 64 bites, monoton növekvő időbélyeg-prediktor (46 bit magasrendű fizikai millimásodperc + 18 bit alacsonyrendű logikai számláló); biztosít `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` műveleteket.
- `KeyspaceId`: a TiKV API v2 24 bites fürt-kulcsréteg-azonosítójának ellenőrzése (felső határ: `MAX_KEYSPACE_ID = 0x00FF_FFFF`); az `api_v2_prefix` 4 bájtos `[b'x', b2, b1, b0]` kimenetet ad; az `api_v2_upper_bound` kizáró felső határt ad vissza, az utolsó kulcsréteghez pedig a TiKV nem üres `end_key` szabályának megfelelően `[b'y']` tartozik.
- `KeyPrefix`: a veremben inline tárolt fizikai kulcs-prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); biztosít `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` és `range` műveleteket.
- `RootScope`: TiKV-fürtszintű gyökér-elkülönítési tartomány, amely a `Default` (`"anydb"`), a `Named` (`named` segítségével létrehozva; ellenőrzi, hogy nem üres és nem tartalmaz `'/'` karaktert), valamint az `Id(KeyspaceId)` változatokat foglalja magában.

### Számtípusok és típusok

- `PgNumeric`: véges tizedesek, valamint `NaN`, `Infinity` és `-Infinity`; rendezése a PostgreSQL szabályait követi; támogatja a kiértékelést, formázást és a nullától félútra történő kerekítést.
- `SqlType`: PostgreSQL 19 beépített típusai, előjel nélküli és szélesített kiterjesztett típusok (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), továbbá a MariaDB és az Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` típusai; az `oid` / `from_oid` kétirányú átalakítást biztosít, a kiterjesztett típusok pedig előre és visszafelé irányuló tömb-OID-leképezést is hordoznak.
- `OidMap`: PostgreSQL natív OID-jei és az `EXT_BASE` rögzített kiterjesztési tartománya.

### Adatmodell

- `Datum<'a>`: a zsalagmásolás nélküli dekódolást biztosító kölcsönzött szöveg, bájtlánc és numerikus értékek; magában foglalja a `Date` (napok a Unix-epoch óta), `Time` / `TimeTz` (mikroszekundum), `Interval`, `Vector`, `Oid` és `Jsonb` típusokat is.
- `OwnedDatum`: saját szöveget, bájtláncot és vektorokat tartalmaz; újra kölcsönözhető `Datum`-ként.
- Hónap, nap és mikroszekundum három komponensből álló PostgreSQL `interval` típus, amelyben a hónap és a nap naptáralapú időtartamot jelent, nem pedig rögzített hosszú numerikus értéket.
- `SmallVec`-ben közvetlenül 16 értéket inline tároló sorstruktúra.
- Rögzített szélességű oszlopbuffert, null bitmapot és az aktív sorkiválasztásért felelős `SelVec`-t tartalmaz; a `SelVec` teljes kiválasztást és bitmaszkot támogat.

### Időkorlát

- Öt időtúllépési kategória – nyilatkozat, tranzakció, tranzakcióban tétlenység, lock-várakozás és munkameneti tétlenység. A `sqlstate` és `message` a PostgreSQL 19 SQLSTATE-éhez és nyers üzenetkódához felel meg; az `is_fatal` az `ERROR` és `FATAL` megkülönböztetésére szolgál.
- Szervezeti, adatbázis- vagy szerepszinten alkalmazott szigorú korlátok. A `strict_multi_org` a több szervezeti elszigetelés alapértékét adja; a `0` azt jelenti, hogy az adott szinten nincs korlát. A `validate_child` elutasítja a szülőnél lazaabb gyermekbeállítást; a `validate_explicit_set` elutasítja a tartományon kívüli értékeket, valamint a szülő nem nulla esetén az explicit `0`-t (az örökléshez a `RESET` használatát javasoljuk); a `clamp_to` futás idején szigorítja a meglévő beállításokat, hogy azok megfeleljenek a szülői korlátot.
- A munkamenet által kért időtúllépési érték; a `0` azt jelenti, hogy nincs kérvényezve, és nem kerülhető meg semmilyen nem nulla korlát.
- A `resolve` a munkameneti, szervezeti, adatbázis- és szerepszint közül a legkisebb nem nulla értéket választja; a `lock_ttl_cap_ms` kizárólag az utolsó három szintetől függ, folyamat-szintű globális felső korlát nélkül.
- `resolve_conn_limit`: a szervezeti, adatbázis- és szerepszint közül a legkisebb hatékony kapcsolati korlátot választja; a `0` vagy negatív érték azt jelenti, hogy az adott szinten nincs korlát vagy örökli a felső szintet. Ha mindhárom szinten nincs korlát, `0`-t ad vissza.
- Nyilatkozat, tranzakció és lock határidőket tartalmazó három `Instant` csoport; `effective_deadline`, `remaining_ms`, `remaining_dur` és `expired_kind` függvényeket biztosít. Egyidejűség esetén a lock időtúllépése élvez elsőséget; a tranzakciós időtúllépés először lép fel, mert szintje `FATAL`.

### Hibák és segédprogramok

- Besorolt hiba. A `sqlstate` a PostgreSQL SQLSTATE-éhez felel meg, az `is_retryable` a újbóli próba esetén kezelhető ütközéseket jelöli, a `to_pg_diag` hálózati szállítási diagnosztikai információként konvertálja.
- A PostgreSQL v3 `ErrorResponse` `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` mezőinek leképezése; `with_detail`, `with_hint`, `with_position`, `with_object` és gyakori hibaszinteket leíró konstruktort biztosít.
- `pg_err`: a `tool/pgErrSync.js` által a PostgreSQL 19-ből generált 269 SQLSTATE-állandó és 3603 hibaüzenet-sablon; a `lookup_errmsg_sqlstate` szövegszelet-egyezítés alapján keresi az üzenetet és visszatéríti a SQLSTATE-t.
- `Result<T>`: olyan eredmény alias, amely mindig `Error`-t használ.
- `crc32`, `now_us`: ellenőrzőösszeg rögzítése és mikroszekundum pontosságú durva óra.
