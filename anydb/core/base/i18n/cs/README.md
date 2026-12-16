# anydb_base

Základní typy sdílené napříč všemi vrstvami anydb: identifikátory org a objektů, bity oprávnění, rozsahy klíčů, verzní značky, číselné typy PostgreSQL, bezkopírovací `Datum`, sloupcové mikrodávkové bloky a jednotné chyby.

Závisí pouze na `anydb_int` a nevykonává žádný vstup/výstup. Vyšší vrstvy jej používají k popisu izolace org, hranic klíčového prostoru, typů datového rozhraní a sémantiky selhání.

`OwnedDatum`, `SqlDecimal` a typy časových razítek jsou současně používány SQL enginem, kódováním řádků `core/tuple` a dekódovací cestou `kv/tikv`. Závislosti na desetinných typech s vysokou přesností a čase proto zůstávají sdílené na úrovni crate a nejsou rozdělovány podle jednotlivých SQL dialektů.

## Použití

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 je rezervován pro systémový katalog; podnikové org musí mít nenulovou hodnotu.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Polootevřený interval [prefix, strinc(prefix)); prefix tvořený samými 0xFF se rozšiřuje až na konec klíčového prostoru.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Číselný typ PostgreSQL podporuje NaN a kladné/záporné nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sloupcové mikrodávkové bloky ukládají sloupce s pevnou šířkou a používají samostatnou bitovou masku k zaznamenání nulových hodnot.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhraní

### Identita a oprávnění

- `OrgId`: identifikátor org typu `u64`; `SYS` má hodnotu 0 a je rezervován pro systémový katalog. `check_user` zamítá systémový org.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory čtyřúrovňového prostoru jmen a objektů katalogu (`ScopeId` zajišťuje počáteční izolaci pro sdílené šablony režimu A; `ColId` zároveň slouží jako ID tagu Fory).
- `RoleScope`: administrativní dosah role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Jde o jedinou definici v celém úložišti; pro kódování a dekódování metadat jsou k dispozici `to_u8` / `from_u8`.
- `StorageEpoch`: generace úložiště. `advance` se používá k oříznutí v čase O(1) a k izolaci zastaralých úloh.
- `PrivFlag`: bity oprávnění pro `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` a `MAINTAIN`, včetně podpory bitových operací a kombinace `ALL`.

### Vrstvení úložiště

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; výchozí hodnotou pro rychlou cestu je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: vrstvení a zásada zápisu pro `Copy`; `HOT_ONLY` je výchozí hodnota s nulovou reží; `is_hot_only` a `allows_write` jsou `const fn`; `Cold` i `ReadOnly` odmítají zápisy.

### Rozsahy klíčů

- `KeyBound`: tři typy okrajových bodů — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polootevřený interval `[begin, end)`; poskytuje `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: bezprostřední následovník prefixu; pro prázdný prefix nebo prefix složený výhradně z `0xFF` vrací `None`.

### Verze a klíčový prostor

- `Tso`: 64bitové monotónní Timestamp Oracle přidělované TiKV PD (46 vysokých bitů fyzických milisekund + 18 nízkých bitů logického čítače); poskytuje `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ověřuje 24bitové ID klíčového prostoru clusteru pro TiKV API v2 (horní mez `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vygeneruje 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` poskytuje exkluzivní horní mez a pro poslední klíčový prostor vrací `[b'y']`, aby odpovídalo pravidlu TiKV pro neprázdné `end_key`.
- `KeyPrefix`: prefix fyzického klíče uložený v inline zásobníku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); poskytuje `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: izolovaný kořenový rozsah na úrovni clusteru TiKV, který obsahuje `Default` (`"anydb"`), `Named` (vytvořený přes `named`; ověřeno, že je neprázdný a neobsahuje `'/'`) a `Id(KeyspaceId)`.

### Číselné údaje a typy

- `PgNumeric`: konečné desetinné hodnoty, `NaN`, `Infinity`, `-Infinity`; uspořádání odpovídá PostgreSQL; podporuje parsování, formátování a zaokrouhlování na nejbližší od nuly.
- `SqlType`: vestavěné typy PostgreSQL 19, bez znaménka a široké rozšířené typy (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), dále MariaDB a Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` jsou obousměrné a rozšířené typy navíc obsahují mapování OID polí do obou směrů.
- `OidMap`: nativní OID PostgreSQL a pevný rozsah rozšíření `EXT_BASE`.

### Datový model

- `Datum<'a>`: Půjčuje texty, řetězce bajtů a číselné hodnoty pro dekódování bez kopírování; zahrnuje také `Date` (dny od Unix epochy), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: Vlastní texty, řetězce bajtů a vektory; lze ho znovu půjčit jako `Datum`.
- Tří složkové znázornění PostgreSQL `interval` v měsících, dnech a mikrosekundách, přičemž měsíce a dny představují kalendářní veličiny, nikoli pevně dané časové úseky.
- Řádek, který inline ukládá 16 hodnot do `SmallVec`.
- Pevně šířkový sloupcový buffer, bitmapa nulových hodnot a `SelVec` pro výběr aktivních řádků; `SelVec` podporuje výběr všech prvků i bitovou masku.

### Časový limit

- Pět kategorií časových limitů — příkaz, transakce, nečinnost v transakci, čekání na zámek a nečinnost relace. `sqlstate` a `message` odpovídají SQLSTATE a původnímu textu zprávy v PostgreSQL 19; `is_fatal` rozlišuje `ERROR` od `FATAL`.
- Txrdý horní limit stanovený na úrovni organizace, databáze nebo role. `strict_multi_org` určuje výchozí hodnotu pro izolaci více organizací; `0` znamená, že na dané úrovni není žádný limit. `validate_child` zamítá nastavení na nižší úrovni, které je méně přísné než nastavení nadřazené úrovně; `validate_explicit_set` zamítá jak hodnoty mimo rozsah, tak explicitní `0`, pokud je nadřazená úroveň nastavena na nenulovou hodnotu (místo toho použijte `RESET` pro převzetí nastavení); `clamp_to` během běhu zpřísní stávající nastavení na horní limit nadřazené úrovně.
- Hodnota časového limitu požadovaná relací; `0` znamená, že limit nebyl požadován a nelze jím obejít žádný nenulový horní limit.
- `resolve` vybírá nejmenší nenulovou hodnotu ze čtyř úrovní — požadavku relace, organizace, databáze a role; `lock_ttl_cap_ms` určují pouze poslední tři úrovně, přičemž žádný globální limit na úrovni procesu neexistuje.
- `resolve_conn_limit`: Vybere nejmenší efektivní limit počtu připojení mezi úrovněmi organizace, databáze a role; `0` nebo záporná hodnota znamená, že na dané úrovni není žádný limit nebo se přebírá nastavení z nadřazené úrovně. Pokud žádná ze tří úrovní limit nenastaví, vrátí se `0`.
- Tři soubory okamžitých deadlineů `Instant` pro příkazy, transakce a zámky, které poskytují `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`. V případě shody mají přednost časové limity zámků; časové limity transakcí jsou vykazovány jako první, protože mají úroveň `FATAL`.

### Chyby a pomocné funkce

- Chyby rozdělené podle kategorií. `sqlstate` odpovídá SQLSTATE v PostgreSQL, `is_retryable` označuje konflikty, které lze znovu zkusit, a `to_pg_diag` převádí chybu na diagnostickou zprávu pro přenos po lince.
- Mapuje pole `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` odpovědi `ErrorResponse` v PostgreSQL v3; poskytuje metody `with_detail`, `with_hint`, `with_position`, `with_object` a konstruktory pro běžné případy chyb.
- `pg_err`: 269 konstant SQLSTATE a 3 603 šablon chybových hlášení vygenerovaných z PostgreSQL 19 pomocí `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` porovnává hlášení podle doslovných fragmentů a vrací SQLSTATE.
- `Result<T>`: Alias výsledku, který vždy používá `Error`.
- `crc32`, `now_us`: Kontrolní součty a hrubě rozlišené hodiny s rozlišením na mikrosekundy.
