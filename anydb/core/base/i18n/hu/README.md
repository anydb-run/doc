# anydb_base

Az anydb minden rétegénél használt alapvető típusok: bérlői és objektumazonosítók, jogosultsági bitjelek, kulcstartományok, verziójelzők, PostgreSQL-számok, nullaköltségű `Datum`-ok, oszlopalapú mikrobatchek és egységes hibakezelés.

Kizárólag az `anydb_int`-től függ, és nem végez I/O-t. A felette lévő rétegek a bérlők elkülönítésének, a kulcstér határainak, az online típusoknak és a hibajelzési szemantikának a leírására használják.

Az `OwnedDatum`, az `SqlDecimal` és az időbélyeg-típusok egyszerre használhatók az SQL-motorban, a `core/tuple` sor-kódolásban és a `kv/tikv` dekódolási útvonalban; ezért a nagy pontosságú tizedesek és az időfüggések crate-szinten maradnak megosztva, és nem különülnek el SQL-dialektusonként.

## Használat

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // A 0. bérlőt a rendszerkönyvtárnak tartjuk fenn; a üzleti bérlők azonosítója nem lehet nulla.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Félnyílt intervallum: [prefix, strinc(prefix)); a teljesen 0xFF-ből álló prefix a kulcstér végéig terjed.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // A PostgreSQL numeric típusa támogatja a NaN-t, valamint a pozitív és negatív végtelent.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Az oszlopalapú mikrobatchek rögzített szélességű oszlopokat tárolnak, az üres értékeket pedig külön bitmapben jelölik.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfészek

### Azonosítók és jogosultságok

- `TenantId`: `u64` bérlőazonosító; a `SYS` értéke 0, és a rendszerkönyvtárnak van fenntartva; a `check_user` elutasítja a rendszerbérlőt.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: négy szintű névtér- és könyvtárobjektum-azonosítók (a `ScopeId` a Mode A megosztott sablonjainak előtag-alapú elkülönítésére szolgál, a `ColId` pedig egyben Fory Tag ID-ként is működik).
- `RoleScope`: a szerepkör adminisztrációs hatóköre; értékei: `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`. Az egész kódbázisban egyértelműen definiálva van; a `to_u8` / `from_u8` függvények a metaadatok kódolásához és dekódolásához szolgálnak.
- `StorageEpoch`: tárolási generáció; az `advance` az O(1) időigényű visszavágáshoz és a régi feladatok elkülönítéséhez használatos.
- `PrivFlag`: jogosultsági bitjelek: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; támogatja a bitműveleteket és az `ALL` kombinációt.

### Tárolási rétegek

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; a forró útvonal alapértelmezés szerint `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: a `Copy` rétegelválasztási és írási stratégiája; a `HOT_ONLY` a nullaköltségű alapértelmezés, az `is_hot_only` és az `allows_write` pedig `const fn`; a `Cold` és a `ReadOnly` egyaránt megtagadja az írást.

### Kulcstartományok

- `KeyBound`: háromféle végpont: `Unbounded`, `Included` és `Excluded`.
- `KeyRange`: félnyílt intervallum `[begin, end)`; a következő műveleteket biztosítja: `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` és `fingerprint`.
- `strinc`: a prefix közvetlen utódja; üres prefix vagy teljesen `0xFF`-ből álló prefix esetén `None` értéket ad vissza.

### Verziók és kulcsterek

- `Tso`: a TiKV PD által kiosztott 64 bites monoton Timestamp Oracle (felső 46 bit fizikai millimásodperc + alsó 18 bit logikai számláló); a következő műveleteket biztosítja: `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: a TiKV API v2 24 bites, klaszter-szintű keyspace-azonosítójának ellenőrzése (felső határ: `MAX_KEYSPACE_ID = 0x00FF_FFFF`); az `api_v2_prefix` négy bájtos `[b'x', b2, b1, b0]` kimenetet ad; az `api_v2_upper_bound` kizáró felső határt ad meg: az utolsó keyspace esetén `[b'y']` értéket ad vissza, hogy megfeleljen a TiKV nem üres `end_key`-szabályának.
- `KeyPrefix`: inline, veremen alapuló tárolású fizikai kulcs-prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); a következő műveleteket biztosítja: `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` és `range`.
- `RootScope`: TiKV-klaszterszintű gyökér-elkülönítési tartomány; a következőket tartalmazza: `Default` (`"anydb"`), `Named` (a `named` konstruktor létrehozza és ellenőrzi, hogy nem üres, és nem tartalmaz `'/'` karaktert), valamint `Id(KeyspaceId)`.

### Számok és típusok

- `PgNumeric`: véges tizedes számok, valamint `NaN`, `Infinity` és `-Infinity`; rendezése a PostgreSQL szabályait követi; támogatja a beolvasást, a formázást és a nullától távolodó fél-kerekítést.
- `SqlType`: PostgreSQL 19 beépített típusai, előjel nélküli és nagy bit-szélességű bővített típusok (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), továbbá a MariaDB és az Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` típusai; az `oid` / `from_oid` kétirányú leképezést biztosít, a bővített típusok pedig az array OID-k pozitív és fordított leképezését is kínálják.
- `OidMap`: PostgreSQL natív OID-jei és a rögzített bővítési tartomány, az `EXT_BASE`.

### Adatmodell

- `Datum<'a>`: szöveg, bájttömb és számok kölcsönvett hivatkozásai nullaköltségű dekódoláshoz; ezenkívül elérhető a `Date` (Unix-epocha szerinti napok száma), a `Time` / `TimeTz` (mikromásodpercek), az `Interval`, a `Vector`, az `Oid` és a `Jsonb`.
- `OwnedDatum`: szöveg, bájttömb és vektorok tulajdonosa; ezekből `Datum` hivatkozások újra kölcsönözhetők.
- `PgInterval`: a PostgreSQL `interval` típusának háromrészes reprezentációja hónapokban, napokban és mikromásodpercekben; a hónapok és napok naptári mennyiségek, nem rögzített időtartamok.
- `RowSlice<'a>`: a `SmallVec` 16 értéket inline tároló sora.
- `BatchChunk`: rögzített szélességű oszloppuffer, nullbit-térkép és `SelVec` aktív sorok kiválasztása; a `SelVec` támogatja a teljes kijelölést és a bitmaszkot.

### Időtúllépés

- `TimeoutKind`: öt típusú időtúllépés: utasítás, tranzakció, tranzakción belüli tétlenség, zárvárakozás és munkamenet-tétlenség; az `sqlstate` és a `message` a PostgreSQL 19 SQLSTATE-jéhez és eredeti szövegéhez igazodik, az `is_fatal` az `ERROR` és a `FATAL` megkülönböztetésére szolgál.
- `TimeoutCeiling`: a bérlő, az adatbázis vagy a szerepkör szintjén alkalmazott merev felső korlát; a `strict_multi_tenant` megadja a többbérlős izoláció alapértelmezett értékét; a `0` azt jelenti, hogy az adott szinten nincs korlát. A `validate_child` elutasítja a szülőszintnél lazább alszint-konfigurációkat, a `validate_explicit_set` akkor, ha a szülőszint értéke nem nulla, a határokon túli értékeket és az explicit `0`-t is elutasítja (ehelyett `RESET` használatával öröklődik), a `clamp_to` futásidőben a szülőszintnek megfelelően szigorítja a meglévő konfigurációt.
- `TimeoutCfg`: a munkamenet által kért időtúllépési értékek; a `0` azt jelenti, hogy nem történt kérés, és egyetlen nem nulla felső korlátot sem lehet megkerülni.
- `EffectiveTimeout`: a `resolve` a munkamenet kérésének, valamint a bérlő, az adatbázis és a szerepkör négy szintjének legkisebb nem nulla értékét veszi; a `lock_ttl_cap_ms`-t kizárólag az utolsó három szint határozza meg, folyamat szintű globális felső korlát nem létezik.
- `resolve_conn_limit`: a bérlő, az adatbázis és a szerepkör három szintjének legkisebb érvényes csatlakozási felső határát adja; a `0` és a negatív értékek azt jelzik, hogy az adott szinten nincs korlát, illetve öröklődik; ha egyik szint sem állít be korlátot, `0`-t ad vissza.
- `TimeoutBudget`: az utasítások, a tranzakciók és a zárolások három `Instant` lejárati ideje; biztosítja az `effective_deadline`, a `remaining_ms`, a `remaining_dur` és az `expired_kind` értékeket; döntetlen esetén a zárolás kap prioritást, a tranzakciós időtúllépést pedig a `FATAL` miatt elsőként jelentik.

### Hibák és segédprogramok

- `Error`: hibák osztályozása; az `sqlstate` a PostgreSQL SQLSTATE-jéhez van leképezve, az `is_retryable` megjelöli az újrapróbálható ütközéseket, a `to_pg_diag` pedig online diagnosztikai formátumra alakítja.
- `PgDiag`: a PostgreSQL v3 `ErrorResponse` `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` mezőinek leképezése; biztosítja a `with_detail`, a `with_hint`, a `with_position`, az `with_object` és a gyakori hibaüzenetekhez készült konstruktorokat.
- `pg_err`: a `tool/pgErrSync.js` által a PostgreSQL 19-ből generált 269 SQLSTATE-állandó és 3603 hibaüzenet-sablon; a `lookup_errmsg_sqlstate` szöveges fragmentumok alapján illeszti az üzeneteket, és visszaadja a hozzájuk tartozó SQLSTATE-et.
- `Result<T>`: az `Error`-t használó eredmények rögzített típusaliasa.
- `crc32`, `now_us`: ellenőrzési értékek rögzítéséhez, illetve mikroszekundumos durva szemléletű órához.
