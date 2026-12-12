# anydb_base

Základné typy spoločné pre všetky vrstvy anydb: identifikátory tenantov a objektov, bity oprávnení, rozsahy k

Závisí iba na `anydb_int` a nevykonáva žiadny vstupný/výstupný výkon. Vyššia vrstva ho používa na popis izolácie tenantov, hraníc kľúčového priestoru, online typov a sémantiky zlyhaní.

`OwnedDatum`, `SqlDecimal` a typy časových pečiatok sú súčasne použité v SQL engine, kódovaní riadkov `core/tuple` a dekódovacích cestách `kv/tikv`, preto sa vysokopresné desatinné čísla a časové závislosti udržiavajú ako zdieľané na úrovni crate a nepodelia sa na funkcionality podľa SQL dialektov.

## Použitie

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant s ID 0 je vyhradený pre systémový adresár; podnikoví tenanti musia mať nenulové ID.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Polootvorený interval [prefix, strinc(prefix)); prefix pozostávajúci výlučne z 0xFF sa rozširuje až po koniec kľúčového priestoru.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Typ numeric v PostgreSQL podporuje NaN a kladný aj záporný nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stĺpcové mikrodávkové ukladanie zachováva stĺpce s pevnou šírkou a pre záznam chýbajúcich hodnôt používa samostatný bitový obrázok.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhrania

### Identifikátory a oprávnenia

- `TenantId`: identifikátor tenanta typu `u64`, pričom `SYS` má hodnotu 0 a je vyhradený pre systémový adresár; `check_user` odmieta systémových tenantov.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory štvorúrovňového menového priestoru a objektov adresára (`ScopeId` sa používa na izoláciu predpony zdieľaných š
- `RoleScope`: administratívny rozsah role – `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; jediná definícia v celom repozitáriu, `to_u8` / `from_u8` slúžia na kódovanie a dekódovanie metadát.
- `StorageEpoch`: generácia úložiska, `advance` slúži na truncáciu a izoláciu starších úloh v O(1).
- `PrivFlag`: bitové príznaky oprávnení – `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; podpora bitových operácií a kombinácie `ALL`.

### Tierovanie úložiska

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; výchozí hotová cesta je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: hierarchia a stratégia zápisu pre `Copy`; `HOT_ONLY` je predvolená hodnota s nulovou cenou, `is_hot_only` a `allows_write` sú `const fn`; `Cold` aj `ReadOnly` odmieta zápis.

### Rozsahy kľúčov

- `KeyBound`: tri typy hraníc – `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polootvorený interval `[begin, end)`, ponúka `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: okamžitý nástupca predpony; prázdna predpona alebo predpona zložená iba z `0xFF` vráti `None`.

### Verzie a kľúčové priestory

- `Tso`: 64-bitový monotónny Timestamp Oracle pridelený PD v TiKV (horné 46 bitov – fyzikálne milisekundy + dolné 18 bitov – logický počítadlo), ponúka `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validácia 24-bit clusterového keyspace ID pre TiKV API v2 (horná hranica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vypíše 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vráti exkluzívnu hornú hranicu, posledný keyspace vráti `[b'y']` v súlade s pravidlom nenulového `end_key` v TiKV.
- `KeyPrefix`: fyzikálna predpona kľúča s inline stackovým uložiskom (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), ponúka `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: koreňová izolačná oblasť na úrovni klastra TiKV, zahŕňa `Default` (`"anydb"`), `Named` (konštrukcia pomocou `named` s validáciou, že nie je prázdny a neobsahuje `'/'`) a `Id(KeyspaceId)`.

### Číselné hodnoty a typy

- `PgNumeric`: konečné desatinné čísla plus `NaN`, `Infinity`, `-Infinity`; zoradenie podľa PostgreSQL; podpora parsovania, formátovania a zaokrhlovania na najbližšie od nuly.
- `SqlType`: 19 vestavaných typov PostgreSQL, rozšírené typy bez znaku a s vyššou bitovou šírkou (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) ako aj `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` z MariaDB a Oracle; obojsmerné mapovanie `oid` / `from_oid`, rozšírené typy zároveň ponúkajú priame aj inverzné mapovanie OID polí.
- `OidMap`: natívne OID PostgreSQL a pevný rozsah rozšírenia `EXT_BASE`.

### Dátový model

- `Datum<'a>`: referenciálne textové reťazce, byte reťazce a čísel
- `OwnedDatum`: vlastní text, bytový reťazec a vektor, možno ho opäť požičať ako `Datum`.
- `PgInterval`: trojčlenné vyjadrenie v mesiacoch, dňoch a mikrosekundách pre PostgreSQL `interval`; mesiac a deň sú kalendárne veličiny, nie pevné trvanie.
- `RowSlice<'a>`: riadok, ktorý `SmallVec` inline ukladá 16 hodnôt.
- `BatchChunk`: vyrovnávacia pamäť stĺpcov s pevnou šírkou, bitová mapa nulových hodnôt a `SelVec` na výber aktívnych riadkov; `SelVec` podporuje výber všetkých aj bitové masky.

### Časový limit

- `TimeoutKind`: päť typov časových limitov – príkaz, transakcia, nečinnosť v rámci transakcie, čakanie na zámok a nečinnosť relácie; `sqlstate` a `message` zodpovedajú SQLSTATE a pôvodnému textu v PostgreSQL 19, `is_fatal` rozlišuje `ERROR` a `FATAL`.
- `TimeoutCeiling`: pevný horný limit nastavený na úrovni zákazníka, databázy alebo úlohy; `strict_multi_tenant` určuje predvolenú hodnotu pre izoláciu viacerých zákazníkov; `0` znamená, že na danej úrovni nie je limit. `validate_child` odmieta konfiguráciu podúrovne, ktorá je menej prísna než nadradená úroveň; `validate_explicit_set` pri nenulovej hodnote nadradenej úrovne odmieta hodnoty prekračujúce limit aj explicitne nastavené `0` (namiesto toho sa použije dedenie cez `RESET`); `clamp_to` počas prevádzky prispôsobí existujúcu konfiguráciu hodnotám nadradenej úrovne.
- `TimeoutCfg`: časové limity požadované reláciou; `0` znamená, že žiadny limit nebol požadovaný, a nemožno ním obísť žiadny nenulový horný limit.
- `EffectiveTimeout`: `resolve` berie minimálnu nenulovú hodnotu z požiadavky relácie a zo štyroch úrovní – zákazníka, databázy a úlohy; `lock_ttl_cap_ms` určujú iba posledné tri úrovne a neexistuje globálny horný limit na úrovni procesu.
- `resolve_conn_limit`: berie minimálny platný horný limit pripojení z troch úrovní – zákazníka, databázy a úlohy; `0` a záporné hodnoty znamenajú, že na danej úrovni nie je limit alebo sa používa dedenie; ak žiadna z troch úrovní limit nenastaví, vráti sa `0`.
- `TimeoutBudget`: tri skupiny časových bodov ukončenia typu `Instant` pre príkazy, transakcie a zámky; poskytuje `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`; pri rovnosti má prednosť zámok a časový limit transakcie sa hlási skôr, pretože ide o `FATAL`.

### Chyby a nástroje

- `Error`: klasifikovaná chyba; `sqlstate` mapuje SQLSTATE v PostgreSQL, `is_retryable` označuje konflikt, ktorý možno opätovne skúsiť, `to_pg_diag` prevádza na online diagnostiku.
- `PgDiag`: mapuje polia `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` v `ErrorResponse` PostgreSQL v3 a poskytuje `with_detail`, `with_hint`, `with_position`, `with_object` a konštruktory pre bežné chyby.
- `pg_err`: 269 konštánt SQLSTATE a 3603 šablón chybových správ generovaných nástrojom `tool/pgErrSync.js` z PostgreSQL 19; `lookup_errmsg_sqlstate` podľa fragmentov doslovných hodnôt nájde správu a vráti príslušný SQLSTATE.
- `Result<T>`: alias pre výsledok, ktorý vždy používa `Error`.
- `crc32`, `now_us`: záznam kontrolnej sumy a hrubozrnné hodiny s rozlíšením na mikrosekundy.
