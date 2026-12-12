# anydb_base

Základní typy sdílené napříč všemi vrstvami anydb: identifikátory tenantů a objektů, práva, rozsahy klíčů, verzní razítko, číselné typy PostgreSQL, `Datum` s nulovým kopírováním, sloupcové mikrodávky a jednotné chybové zpracování.

Závisí pouze na `anydb_int` a nevykonává žádné operace I/O. Vyšší vrstvy jej používají k popisu izolace tenantů, hranic prostoru klíčů, typů v provozním prostředí a sémantiky selhání.

`OwnedDatum`, `SqlDecimal` i typy časových razítek používají současně SQL engine, kódování řádků v `core/tuple` a dekódovací cesty v `kv/tikv`, takže vysoce přesné desetinné hodnoty a časové závislosti zůstávají sdílené na úrovni crate a funkce se nerozdělují podle SQL dialektů.

## Použití

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant s ID 0 je rezervován pro systémové adresáře; provozní tenanti musí mít nenulové ID.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Polootevřený interval [prefix, strinc(prefix)); prefix tvořený samými 0xFF se rozšiřuje až na konec prostoru klíčů.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Číselný typ PostgreSQL podporuje NaN i kladnou a zápornou nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sloupcové mikrodávky ukládají sloupce pevné šířky a nezávislou bitmapou zaznamenávají hodnoty NULL.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhraní

### Identifikátory a práva

- `TenantId`: identifikátor tenantu typu `u64`; `SYS` má hodnotu 0 a je rezervován pro systémové adresáře; `check_user` odmítá systémové tenany.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory čtyřúrovňového namespacu a katalogových objektů (`ScopeId` slouží k izolaci předpony sdílené šablony Mode A, `ColId` se zároveň používá jako Fory Tag ID).
- `RoleScope`: rozsah správních rolí, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, jediná definice v celém repozitáři, `to_u8` / `from_u8` pro kódování a dekódování metadat.
- `StorageEpoch`: generace úložiště, `advance` slouží k oříznutí v O(1) a izolaci starších úloh.
- `PrivFlag`: příznakové bity `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, podporuje binární operace a kombinaci `ALL`.

### Vrstvení úložiště

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, výchozí pro horkou cestu je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: vrstva a záznamová politika pro `Copy`, `HOT_ONLY` je výchozí hodnota s nulovou přepočitatelnou zátěží, `is_hot_only` a `allows_write` jsou `const fn`; `Cold` i `ReadOnly` odmítají zápis.

### Rozsahy klíčů

- `KeyBound`: tři typy konců – `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polootevřený interval `[begin, end)`, nabízí `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: nejbližší následovník předpony; prázdná předpona nebo předpona složená pouze z `0xFF` vrací `None`.

### Verze a klícový prostor

- `Tso`: 64bitové monotónní Timestamp Oracle přidělované TiKV PD (horních 46 bitů fyzické milisekundy + dolních 18 bitů logický počítadlo), nabízí `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validovaný 24bitový cluster keyspace ID TiKV API v2 (horní mez `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` vrací 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` poskytuje exkluzivní horní mez, poslední keyspace vrací `[b'y']` dle pravidla TiKV pro nenulové `end_key`.
- `KeyPrefix`: fyzická předpona klíče v inline stack úložišti (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), nabízí `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: kořenová izolační doména na úrovni clusteru TiKV, obsahuje `Default` (`"anydb"`), `Named` (konstruktor `named` ověřuje neprázdnost a nepřítomnost `'/'`) a `Id(KeyspaceId)`.

### Číselné hodnoty a typy

- `PgNumeric`: konečná desítková hodnota s `NaN`, `Infinity`, `-Infinity`, řazení dle PostgreSQL; podporuje parsování, formátování a zaokrouhlení half-away-from-zero.
- `SqlType`: 19 vstavených typů PostgreSQL, bezznaménkové a širší rozšířené typy (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), dále `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` z MariaDB a Oracle; `oid` / `from_oid` obousměrné mapování, rozšířené typy nabízejí i přímé a inverzní mapování OID pole.
- `OidMap`: nativní OID PostgreSQL a pevný rozšířený interval `EXT_BASE`.

### Datový model

- `Datum<'a>`: zapůjčený text, bajtový řetězec a číselná hodnota, dekódování bez kopírování; dále `Date` (počet dnů od Unix epoch), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: vlastněný text, bajtový řetězec a vektor, lze znovu zapůjčit jako `Datum`.
- `PgInterval`: třídílný záznam měsíců, dnů a mikrosekund pro PostgreSQL `interval`; měsíc a den jsou kalendářní veličiny, ne pevná délka trvání.
- `RowSlice<'a>`: řádek s 16 inline hodnotami uvnitř `SmallVec`.
- `BatchChunk`: vyrovnávací paměť sloupců s pevnou šířkou, bitmapa prázdných hodnot a výběr aktivních řádků pomocí `SelVec`; `SelVec` podporuje výběr všech řádků i bitovou masku.

### Časový limit

- `TimeoutKind`: pět typů časových limitů – příkaz, transakce, nečinnost v transakci, čekání na zámek a nečinnost relace; `sqlstate` a `message` odpovídají SQLSTATE a původnímu textu v PostgreSQL 19, `is_fatal` rozlišuje `ERROR` a `FATAL`.
- `TimeoutCeiling`: pevný horní limit uložený na úrovni tenantu, databáze nebo role; `strict_multi_tenant` udává výchozí hodnotu pro izolaci více tenantů; `0` znamená, že daná úroveň limit nevyžaduje. `validate_child` odmítá konfiguraci podřízené úrovně, která je méně přísná než nadřízená; `validate_explicit_set` při nenulové hodnotě nadřízené úrovně odmítá jak hodnoty mimo mez, tak explicitní `0` (namísto toho použijte `RESET` pro přebírání); `clamp_to` za běhu zpřísní stávající konfiguraci podle nadřízené úrovně.
- `TimeoutCfg`: časový limit požadovaný relací; `0` znamená, že žádný limit nebyl požadován, a žádnou nenulovou horní hranici nelze obejít.
- `EffectiveTimeout`: `resolve` vybírá nejmenší nenulovou hodnotu ze čtyř úrovní – relace, tenantu, databáze a role; `lock_ttl_cap_ms` určují pouze poslední tři úrovně, žádný globální limit na úrovni procesu neexistuje.
- `resolve_conn_limit`: vybírá nejmenší platný horní limit počtu připojení ze tří úrovní – tenantu, databáze a role; `0` a záporné hodnoty znamenají, že daná úroveň nevyžaduje limit nebo jej přebírá z nadřízené úrovně; pokud žádná ze tří úrovní limit nenastaví, vrátí se `0`.
- `TimeoutBudget`: tři sady časů ukončení typu `Instant` pro příkazy, transakce a zámky; poskytuje `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`; při shodě mají přednost zámky, přičemž překročení limitu transakce se hlásí dříve kvůli `FATAL`.

### Chyby a nástroje

- `Error`: klasifikovaná chyba; `sqlstate` mapuje SQLSTATE z PostgreSQL, `is_retryable` označí opakovatelný konflikt a `to_pg_diag` převádí na online diagnostiku.
- `PgDiag`: mapuje pole `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` z `ErrorResponse` v PostgreSQL v3; poskytuje `with_detail`, `with_hint`, `with_position`, `with_object` a konstruktory pro časté chybové zprávy.
- `pg_err`: 269 konstant SQLSTATE a 3603 šablon chybových zpráv vygenerovaných nástrojem `tool/pgErrSync.js` z PostgreSQL 19; `lookup_errmsg_sqlstate` podle doslovných fragmentů zpráv vyhledá a vrátí příslušný SQLSTATE.
- `Result<T>`: alias pro výsledek, který vždy používá `Error`.
- `crc32`, `now_us`: ověření integrity záznamu a hrubozrnné hodiny s rozlišením v mikrosekundách.
