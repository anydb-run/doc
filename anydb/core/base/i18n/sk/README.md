# anydb_base

Základné typy zdieľané medzi všetkými vrstvami anydb: identifikátory organizácií a objektov, bity oprávnení, rozsahy kľúčov, verzičné pečiatky, číselné typy PostgreSQL, `Datum` bez kopírovania, slúpcové mikrobloky a jednotné chyby.

Závisí iba na `anydb_int` a nevykonáva žiadny vstupný/výstupný výkon. Vyššie vrstvy ho používajú na opísanie izolácie organizácií, hraníc kľúčových priestorov, typov prenosu a sémantiky zlyhaní.

`OwnedDatum`, `SqlDecimal` a typy časových pečiatok sú súčasne používané SQL enginom, kódovaním riadkov `core/tuple` a dekódovacou cestou `kv/tikv`. Závislosti na desatinných číslach s vysokou presnosťou a čase preto zostávajú zdieľané na úrovni crate a nie sú rozdelené do funkcií podľa jednotlivých SQL dialektov.

## Použitie

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizácia 0 je vyhradená pre systémový katalóg; podnikové organizácie musia mať nenulovú hodnotu.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Polootvorený interval [prefix, strinc(prefix)); prefix pozostávajúci výlučne z 0xFF sa rozširuje až po koniec kľúčového priestoru.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Číselný typ PostgreSQL podporuje NaN a kladné/záporné nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Slúpcové mikrobloky ukladajú stĺpce s pevnou šírkou a používajú samostatnú bitmapu na zaznamenávanie chýbajúcich hodnôt.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhranie

### Identita a oprávnenia

- `OrgId`: identifikátor organizácie typu `u64`; `SYS` má hodnotu 0 a je vyhradený pre systémový katalóg. `check_user` odmieta systémovú organizáciu.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory objektov štvorúrovňového priestoru mien a katalógu (`ScopeId` poskytuje vedúcu izoláciu pre zdieľané šablóny režimu A; `ColId` zároveň slúži ako ID tagu Fory).
- `RoleScope`: administratívny dosah úlohy — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ide o jedinú definíciu v celom úložisku; `to_u8` / `from_u8` sú poskytnuté na kódovanie a dekódovanie metadát.
- `StorageEpoch`: generácia úložiska. `advance` sa používa na orezávanie s časovou zložitkosťou O(1) a na izoláciu zastaraných úloh.
- `PrivFlag`: bity oprávnení pre `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` a `MAINTAIN`, s podporou bitových operácií a kombinácie `ALL`.

### Vrstvenie úložiska

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; predvolená hot cesta je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: vrstvenie a zápisová politika pre `Copy`; `HOT_ONLY` je predvolená hodnota bez dodatočnej záťaže; `is_hot_only` a `allows_write` sú `const fn`; `Cold` aj `ReadOnly` odmietajú zápisy.

### Rozsahy kľúčov

- `KeyBound`: tri typy koncových bodov — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polootvorený interval `[begin, end)`; poskytuje `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: bezprostredný nasledovník prefixu; pre prázdny prefix alebo prefix pozostávajúci výlučne zo znakov `0xFF` vracia `None`.

### Verzia a kľúčový priestor

- `Tso`: 64-bitové monotónne Timestamp Oracle pridelené TiKV PD (46 vysokých bitov fyzických milisekúnd + 18 nízkych bitov logického počítadla); poskytuje `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: overuje 24-bitové ID kľúčového priestoru klastra pre TiKV API v2 (horná hranica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vypíše 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vráti exkluzívnu hornú hranicu, pre posledný kľúčový priestor `[b'y']` v súlade s pravidlom TiKV pre neprázdny `end_key`.
- `KeyPrefix`: fyzický prefix kľúča v inline zásobníku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); poskytuje `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: koreňový izolovaný rozsah na úrovni klastra TiKV, ktorý obsahuje `Default` (`"anydb"`), `Named` (vytvorený cez `named`; overuje sa, že je neprázdny a neobsahuje `'/'`) a `Id(KeyspaceId)`.

### Číselné hodnoty a typy

- `PgNumeric`: konečné desatinné čísla plus `NaN`, `Infinity`, `-Infinity`; usporiadanie zodpovedá PostgreSQL; podporuje parsovanie, formátovanie a zaokrúhľovanie od nuly (half-away-from-zero).
- `SqlType`: vstavané typy PostgreSQL 19, bez znamienka a rozšírené široké typy (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus typy MariaDB a Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` sú obojsmerné a rozšírené typy navyše obsahujú dopredné a spätné zobrazenia OID polí.
- `OidMap`: natívne OID PostgreSQL a pevný rozsah rozšírení `EXT_BASE`.

### Datový model

- `Datum<'a>`: požičiava text, bajtové reťazce a číselné hodnoty pre dekódovanie bez kopírovania; zahŕňa aj `Date` (počet dní od Unix epochy), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: vlastní text, bajtové reťazce a vektory a možno ho opäť požičať ako `Datum`.
- Trojzložková reprezentácia PostgreSQL typu `interval` v mesiacoch, dňoch a mikrosekundách, pričom mesiace a dni sú kalendárne veličiny, nie pevné časové úseky.
- Riadok, ktorý inline uloží 16 hodnôt do `SmallVec`.
- Pevne šírky buffer stĺpca, bitmapa null hodnôt a `SelVec` na výber aktívnych riadkov; `SelVec` podporuje výber všetkých aj bitovú masku.

### Časový limit

- `TimeoutKind`: Päť kategórií časových limitov — príkaz, transakcia, nečinnosť v transakcii, čakanie na zámok a nečinnosť relácie. `sqlstate` a `message` zodpovedajú SQLSTATE a pôvodnému textu správy v PostgreSQL 19; `is_fatal` rozlišuje `ERROR` od `FATAL`.
- `TimeoutCeiling`: Pevný horný limit stanovený na úrovni organizácie, databázy alebo úlohy. `strict_multi_org` určuje predvolenú hodnotu pre izoláciu viacerých organizácií; `0` znamená, že na danej úrovni nie je žiadny limit. `validate_child` odmieta nastavenie na podradenej úrovni, ktoré je voľnejšie než nadradené; `validate_explicit_set` odmieta hodnoty mimo rozsahu aj explicitné `0`, keď nadradená úroveň má nenulovú hodnotu (namiesto toho použite `RESET` na dedičné prebratie); `clamp_to` počas behu sprísňuje existujúce nastavenia až po horný limit nadradenej úrovne.
- `TimeoutCfg`: Hodnota časového limitu požadovaná reláciou; `0` znamená, že nie je požadovaná a nemožno ňou obísť žiadnu nenulovú hornú hranicu.
- `EffectiveTimeout`: `resolve` vyberie najmenšiu nenulovú hodnotu zo štyroch úrovní — požiadavka relácie, organizácia, databáza a úloha; `lock_ttl_cap_ms` určujú výlučne posledné tri úrovne, pričom neexistuje globálny limit na úrovni procesu.
- `resolve_conn_limit`: Vyberie najmenší efektívny limit počtu pripojení medzi úroveň organizácie, databázy a úlohy; `0` alebo záporná hodnota znamená, že na danej úrovni nie je žiadny limit alebo sa limit dedí z nadradenej úrovne. Ak žiadna z troch úrovní limit nenastaví, vráti sa `0`.
- `TimeoutBudget`: Tri sady lehôt typu `Instant` pre príkazy, transakcie a zámky, s exponovaným `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`. V prípade rovnosti majú prednosť časové limity zámkov; časové limity transakcií sa zobrazujú ako prvé, pretože majú úroveň `FATAL`.

### Chyby a pomocné nástroje

- `Error`: Chyby zoradené podľa kategórií. `sqlstate` zodpovedá SQLSTATE v PostgreSQL, `is_retryable` označuje konflikty, ktoré možno opätovne skúsiť, a `to_pg_diag` konvertuje chybu na diagnostickú správu pre sieťové rozhranie.
- `PgDiag`: Mapuje polia `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` v odpovedi `ErrorResponse` verzie 3 protokolu PostgreSQL; poskytuje metódy `with_detail`, `with_hint`, `with_position`, `with_object` a konštruktory pre bežné prípady chýb.
- `pg_err`: 269 konštánt SQLSTATE a 3 603 šablón chybových hlásení vygenerovaných z PostgreSQL 19 pomocou `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` porovnáva hlásenia podľa doslovných fragmentov a vracia SQLSTATE.
- `Result<T>`: Alias výsledku, ktorý vždy používa `Error`.
- `crc32`, `now_us`: Zaznamenávajú kontrolné súčty a hrubozrnné hodiny s mikrosekundovým rozlíšením.
