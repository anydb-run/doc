# anydb_base

Az anydb összes rétegében megosztott alapvető típusok: org- és objektumazonosítók, jogosultsági bitek, kulcstartományok, verziójelölések, PostgreSQL-s numerikus típusok, nullamásolásos `Datum`, oszlopos mikrobatchek és egységes hibakezelés.

Ez kizárólag az `anydb_int`-től függ, és nem végez I/O műveleteket. A felsőbb rétegek az org-különítést, a kulcstér határait, a hálózati típusokat és a hiba-szemantikát írják le vele.

Az `OwnedDatum`, az `SqlDecimal` és az időbélyeg típusokat egyidejűleg használja az SQL-motor, a `core/tuple` sor-kódolása és a `kv/tikv` dekódolási útvonala. Ezért a nagy pontosságú tizedes- és időfüggőségek a crate szintjén megosztottak maradnak, és nem különíthetők el SQL-dialektusonként funkciókba.

## Használat

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A 0-s org a rendszerkatalógus számára fenntartott; az üzleti org-oknak nullától különböző értéket kell kapniuk.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Nyitott-zárt intervallum: [prefix, strinc(prefix)); a teljesen 0xFF-ből álló prefix a kulcstér végéig terjed.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // A PostgreSQL numerikus típus támogatja a NaN-t, valamint a pozitív és negatív végtelent.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Az oszlopos mikrobatchek rögzített szélességű oszlopokat tárolnak, és külön bitmapet használnak a nullák nyilvántartására.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Felület

### Azonosság és jogosultságok

- Az `OrgId` egy `u64` org-azonosító; a `SYS` értéke 0, és a rendszerkatalógus számára fenntartott. A `check_user` elutasítja a rendszerorg-ot.
- A `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId` és `Oid` négy szintű névteret és katalógusobjektumot azonosító típusok (a `ScopeId` biztosítja a vezető különítést az A mód megosztott sablonjaihoz; a `ColId` egyben a Fory Tag ID-ként is szolgál).
- A `RoleScope` egy szerepkör adminisztrációs hatóköre — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ez az egyetlen definíció a teljes tárolóban; a `to_u8` / `from_u8` függvények a metaadatok kódolásához és dekódolásához szolgálnak.
- A `StorageEpoch` a tárolási generáció. Az `advance` függvényt O(1) időigényű csonkolásra és az elavult feladatok elkülönítésére használják.
- A `PrivFlag` jogosultsági bitek a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` és `MAINTAIN` műveletekhez, bitműveletek és az `ALL` kombináció támogatásával.

### Tárolási rétegek

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; a forró útvonal alapértelmezése `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: rétegzés és íráspolitika a `Copy` esetén; a `HOT_ONLY` a nulla többletköltséges alapértelmezés; az `is_hot_only` és az `allows_write` `const fn`; a `Cold` és a `ReadOnly` egyaránt elutasítja az írásokat.

### Kulcstartományok

- `KeyBound`: három végponttípus — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: félig nyitott intervallum `[begin, end)`; biztosít `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` és `fingerprint` műveleteket.
- `strinc`: egy prefix közvetlen utódja; üres prefix vagy minden bit `0xFF` értékű prefix esetén `None` értéket ad vissza.

### Verzió és kulcstér

- `Tso`: egy 64 bites monoton Timestamp Oracle, amelyet a TiKV PD rendel hozzá (46 magasabbrendű fizikai-millimásodperces bit + 18 alsórendű logikai-számlálós bit); biztosít `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` műveleteket.
- `KeyspaceId`: érvényesíti a TiKV API v2 24 bites fürtszintű kulcstér-azonosítóját (felső korlát: `MAX_KEYSPACE_ID = 0x00FF_FFFF`); az `api_v2_prefix` 4 bájtot ad ki `[b'x', b2, b1, b0]` formátumban; az `api_v2_upper_bound` megadja a kizárólagos felső korlátot, és az utolsó kulcstér esetén `[b'y']` értéket ad vissza, összhangban a TiKV nem üres `end_key` szabályával.
- `KeyPrefix`: a veremen elhelyezett fizikai kulcs-prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); biztosít `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` és `range` műveleteket.
- `RootScope`: TiKV fürtszintű gyökérizolációs tartomány, amely a `Default` (`"anydb"`), a `Named` (a `named` segítségével létrehozva; érvényesítve, hogy nem üres és nem tartalmaz `'/'` karaktert), valamint az `Id(KeyspaceId)` típusokat tartalmazza.

### Számtípusok és típusok

- `PgNumeric`: véges tizedesek, valamint `NaN`, `Infinity`, `-Infinity`; a rendezés a PostgreSQL szabályait követi; támogatja a beolvasást, formázást és a nullától távolra kerekítést.
- `SqlType`: a PostgreSQL 19 beépített típusai, előjel nélküli és széles kiterjesztett típusok (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), továbbá a MariaDB és az Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` típusai; az `oid` / `from_oid` kétirányú, a kiterjesztett típusok pedig előre- és visszafelé irányú tömb-OID-leképezéseket is hordoznak.
- `OidMap`: PostgreSQL natív OID-jei és a rögzített kiterjesztési tartomány, `EXT_BASE`.

### Adatmodell

- `Datum<'a>`: nullaköltségű dekódoláshoz kölcsönöz szöveget, bájtkarakterláncokat és numerikus értékeket; ezenkív
- Az OwnedDatum szövegeket, bájtkészleteket és vektorokat birtokol, továbbá Datum formájában újra kölcsönözhető.
- A PostgreSQL `interval` típus háromkomponensű reprezentációja hónapokban, napokban és mikromásodpercekben, ahol a hónapok és napok naptár-alapú mennyiségek, nem pedig rögzített időtartamok.
- Egy sor, amely 16 értéket belsőleg tárol egy `SmallVec`-ben.
- Rögzített szélességű oszloppuffer, nullbitmátrix és `SelVec` az aktív sorok kijelöléséhez; a `SelVec` támogatja az összes elem kijelölését és a bitmaszkos műveleteket.

### Időkorlát

- Öt időkorlát-kategória: utasítás, tranzakció, tranzakción belüli tétlenség, zárolási várakozás és munkamenet-tétlenség. Az `sqlstate` és a `message` a PostgreSQL 19 SQLSTATE-értékéhez és eredeti üzenet-szövegéhez kapcsolódik; az `is_fatal` megkülönbözteti az `ERROR`-t a `FATAL`-tól.
- A szervezeti, adatbázis- vagy szerepköri szinten alkalmazott szigorú felső határ. A `strict_multi_org` adja meg a többorgonás izoláció alapértelmezett értékét; a `0` azt jelenti, hogy azon a szinten nincs korlát. A `validate_child` elutasít egy olyan alacsonyabb szintű beállítást, amely lazább, mint a szülő szinté; a `validate_explicit_set` elutasít mind a tartományon kívüli értékeket, mind a kifejezett `0`-t, ha a szülő szint értéke nem nulla (ehelyett a `RESET`-tel lehet örökölni); a `clamp_to` futás közben szigorítja a meglévő beállításokat a szülő szint felső határának megfelelően.
- A munkamenet által kért időkorlát-érték; a `0` azt jelenti, hogy nem történt kérés, és nem kerülheti meg a nem nulla felső határt.
- A `resolve` a munkameneti kérés, a szervezet, az adatbázis és a szerepkör négy szintje közül kiválasztja a legkisebb nem nulla értéket; a `lock_ttl_cap_ms` kizárólag az utóbbi három szint alapján határozódik meg, folyamat-szintű globális korlát nélkül.
- `resolve_conn_limit`: A szervezet, az adatbázis és a szerepkör szintjei közül kiválasztja a legkisebb érvényes csatlakozási korlátot; a `0` vagy negatív érték azt jelenti, hogy azon a szinten nincs korlát, vagy öröklés történik. Ha a három szint egyikén sem van beállítva korlát, `0`-t ad vissza.
- Három `Instant` határidő-készlet utasításokhoz, tranzakciókhoz és zárolásokhoz, amelyek hozzáférést biztosítanak az `effective_deadline`, `remaining_ms`, `remaining_dur` és `expired_kind` értékekhez. Döntetlen esetén a zárolási időkorlátok élveznek elsőbbséget; a tranzakciós időkorlátok kerülnek először felszínre, mivel `FATAL` típusúak.

### Hibák és segédprogramok

- Kategóriákba sorolt hibák. Az `sqlstate` a PostgreSQL SQLSTATE-értékéhez kapcsolódik, az `is_retryable` megjelöli az újra megpróbálható ütközéseket, a `to_pg_diag` pedig hálózati diagnosztikává alakítja a hibát.
- Leképezi a PostgreSQL v3 `ErrorResponse` `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` mezőit; biztosít `with_detail`, `with_hint`, `with_position`, `with_object` módszereket, valamint konstruktorokat a gyakori hibaesetekhez.
- `pg_err`: 269 SQLSTATE-állandó és 3 603 hibaüzenet-sablon, a PostgreSQL 19-ből a `tool/pgErrSync.js` segítségével generálva; a `lookup_errmsg_sqlstate` szó szerinti darabok alapján egyezteti az üzeneteket, és visszaadja az SQLSTATE-értéket.
- `Result<T>`: Olyan eredmény-alias, amely mindig az `Error` típust használja.
- `crc32`, `now_us`: Ellenőrzőösszegek rögzítése és egy durva felbontású, mikromásodperc-precíziójú óra.
