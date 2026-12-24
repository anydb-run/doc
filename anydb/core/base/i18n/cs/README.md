# anydb_base

Základní typy sdílené všemi vrstvami anydb: identifikátory organizací a objektů, bity práv, rozsahy klíčů, verzní časová razítka, číselné typy PostgreSQL, `Datum` s nulovým kopírováním, sloupcové mikrodávky a jednotné chyby.

Tento modul závisí pouze na `anydb_int` a nevykonává žádné operace I/O. Nadřazené moduly jej používají k popisu organizační izolace, hranic klíkového prostoru, typů síťového přenosu a sémantiky selhání.

`OwnedDatum`, `SqlDecimal` a typy časových razítek jsou současně používány SQL enginem, kódováním řádků v `core/tuple` i dekódovacími cestami v `kv/tikv`. Proto se závislosti na vysoce přesných desetinných číslech a čase drží sdílené na úrovni crate a nerozdělují se podle jednotlivých SQL dialektů do odlišných funkcí.

## Měření CPU podle požadavků

`cpu::CpuMeter` při spuštění i ukončení asynchronní úlohy načítá CPU hodiny vlákna. Čas strávený pozastavením při čekání na sí

`UsageSlice` je pevný 128bytový záznam, který pracovní jádro předá sběrači. `user_id` je stabilní identifikátor uživatele databáze při ověření, nula znamená nepřisuzený. `cpu_ns` uchovává CPU nanosekundy vlákna, které se po agregaci podle uživatele převádějí. Přihlašovací role a diagnostické počty v mikrosekundách se do fakturace nezapočítávají.

## Příklad použití

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizace 0 je rezervována pro systémové adresáře; provozní organizace musí mít nenulovou hodnotu.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Polootevřený interval [prefix, strinc(prefix)); prefix ze samých 0xFF lze rozšířit až na konec klíkového prostoru.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Číselné typy PostgreSQL podporují NaN, kladnou i zápornou nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sloupcové mikrodávky ukládají sloupce s pevnou šířkou a používají samostatnou bitmapu k zaznamenání nulových hodnot.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhraní

### Identita a práva

- `OrgId`: identifikátor organizace typu `u64`; `SYS` odpovídá 0, rezervováno pro systémové adresáře. `check_user` zamítne systémovou organizaci.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory čtyřúrovňového názvového prostoru a objektů katalogu.
- `RoleScope`: správní rozsah role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tato definice je v celém kódu jedinečná; poskytuje metody `to_u8` / `from_u8` pro kódování a dekódování metadat.
- `StorageEpoch`: generace úložiště. `advance` slouží k provedení oříznutí v O(1) a izolaci zastaralých úloh.
- `PrivFlag`: bity práv odpovídající `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` a `MAINTAIN`; podporuje bitové operace i kombinaci `ALL`.

### Vrstvení úložiště

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; výchozí pro horkou cestu je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: strategie vrstvení a zápisu pro `Copy`; `HOT_ONLY` je výchozí hodnota s nulovými náklady; `is_hot_only` a `allows_write` jsou `const fn`; `Cold` i `ReadOnly` odmítají zápis.

### Rozsahy klíčů

- `KeyBound`: tři typy konců — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polootevřený interval `[begin, end)`; poskytuje `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: bezprostřední následovník předpony; prázdná předpona nebo předpona složená výhradně z `0xFF` vrací `None`.

### Verze a klíčový prostor

- `Tso`: 64bitový monotónně rostoucí časový oracle přidělovaný službou TiKV PD (horních 46 bitů – fyzikální milisekundy + spodních 18 bitů – logický čítač); poskytuje `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ověřuje 24bitový identifikátor prostoru klíčů klastru pro TiKV API v2 (horní hranice `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vypisuje 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vrací exkluzivní horní hranici, poslední prostor klíčů vrací `[b'y']` v souladu s pravidlem TiKV pro neprázdný `end_key`.
- `KeyPrefix`: na zásobníku inlinovaná fyzická předpona klíče (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); poskytuje `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: clusterový kořenový rozsah izolace TiKV, obsahující `Default` (`"anydb"`), `Named` (konstruováno přes `named`; ověřuje neprázdnost a absence znaku `'/'`) a `Id(KeyspaceId)`.

### Číselné údaje a typy

- `PgNumeric`: konečná racionální čísla a `NaN`, `Infinity`, `-Infinity`; řazení odpovídá PostgreSQL; podpora analýzy, formátování a zaokrouhlování na půlku daleko od nuly.
- `SqlType`: 19 vestavěných typů PostgreSQL, bezznaménkové a široké rozšířené typy (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), dále `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` z MariaDB a Oracle; dvousměrná konverze `oid` / `from_oid`, rozšířené typy navíc nesou přímé a odvrácené OID mapování polí.
- `OidMap`: nativní OID PostgreSQL a pevný rozsah rozšíření `EXT_BASE`.

### Datový model

- `Datum<'a>`: umožňuje dekodování bez kopírování pomocí textu, řetězců bajtů a číselných hodnot; zahrnuje také `Date` (počet dní od Unix epochy), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: vlastní text, řetězce bajtů a vektory a lze je znovu způSTIT jako `Datum`.
- Typ PostgreSQL `interval` vyjádřený třemi složkami – měsícem, dnem a mikrosekundami; měsíc a den představují časové veličiny založené na kalendáři, nikoli hodnoty s pevnou délkou.
- Struktura řádku, která přímo inline ukládá 16 hodnot v rámci `SmallVec`.
- Obsahuje vyrovnávací paměti sloupců s pevnou šířkou, bitmapu nulových hodnot a `SelVec` pro výběr aktivních řádků; `SelVec` podporuje výběr všech řádků i bitové masky.

### Časový limit

- Pět kategorií časových limitů – příkaz, transakce, nečinnost uvnitř transakce, čekání na zámek a nečinnost relace. `sqlstate` a `message` odpovídají SQLSTATE a původnímu textu zprávy v PostgreSQL 19; `is_fatal` rozlišuje `ERROR` a `FATAL`.
- Pevný horní limit uplatňovaný na úrovni organizace, databáze nebo role. `strict_multi_org` poskytuje výchozí hodnotu pro izolaci více organizací; `0` znamená, že na dané úrovni není žádný limit. `validate_child` odmítá podřízená nastavení, která jsou uvolněnější než nadřízená; `validate_explicit_set` odmítá hodnoty mimo rozsah i explicitně nastavenou hodnotu `0`, pokud nadřízená úroveň není nulová (pro převzetí použijte `RESET`); `clamp_to` během běhu zpřísní stávající nastavení tak, aby odpovídalo hornímu limitu nadřízené úrovně.
- Časový limit požadovaný relací; `0` znamená, že žádný limit nebyl požadován a nelze obejít žádný nenulový horní limit.
- `resolve` vybírá nejmenší nenulovou hodnotu ze čtyř úrovní – relace, organizace, databáze a role; `lock_ttl_cap_ms` určují pouze poslední tři úrovně a neexistuje žádný globální limit na úrovni procesu.
- `resolve_conn_limit`: vybírá nejmenší platný horní limit počtu připojení z úrovní organizace, databáze a role; `0` nebo záporná hodnota znamená, že na dané úrovni není limit nebo se přebírá z nadřízené úrovně. Pokud žádná ze tří úrovní limit nenastaví, vrátí se `0`.
- Obsahuje tři soubory časů ukončení `Instant` pro příkazy, transakce a zámky a poskytuje `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`. Při shodě mají přednost časové limity zámků; časový limit transakce se aktivuje jako první, protože má úroveň `FATAL`.

### Chyby a pomocné funkce

- Chyba klasifikovaná podle kategorie. `sqlstate` odpovídá SQLSTATE v PostgreSQL, `is_retryable` označuje, zda lze konflikt zopakovat, a `to_pg_diag` převádí chybu na diagnostické informace pro přenos po síti.
- Mapuje pole `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` v odpovědi PostgreSQL v3 `ErrorResponse`; poskytuje `with_detail`, `with_hint`, `with_position`, `with_object` a konstruktory pro běžné chybové scénáře.
- `pg_err`: 269 konstant SQLSTATE a 3 603 šablon chybových zpráv generovaných nástrojem `tool/pgErrSync.js` z PostgreSQL 19; `lookup_errmsg_sqlstate` hledá zprávy podle literálních fragmentů a vrací příslušný SQLSTATE.
- `Result<T>`: alias pro výsledek, který vždy používá `Error`.
- `crc32`, `now_us`: zaznamenávají kontrolní součet a hrubé hodiny s přesností na mikrosekundy.
