# anydb_base

Základné typy spoločné pre všetky vrstvy anydb: identifikátory organizácií a objektov, bity oprávnení, rozsahy kľúčov, verzie časových pečiatok, číselné typy PostgreSQL, `Datum` s nulovou kópiou, stĺpcové mikrodávkové záznamy a jednotné chyby.

Tento modul závisí iba od `anydb_int` a nezahŕňa žiadne operácie I/O. Vyššie moduly ho používajú na popis organizačnej izolácie, hraníc kľúčového priestoru, typov sieťového prenosu a sémantiky zlyhaní.

Typy `OwnedDatum`, `SqlDecimal` a časové pečiatky sa súčasne používajú SQL enginom, kódovaním riadkov v `core/tuple` a dekódovacou cestou `kv/tikv`. Preto sa závislosti na vysokopresných desatinných číslach a časových údajoch udržiavajú zdieľané na úrovni crate a nerozdeľujú sa podľa SQL dialektov do odlišných prepníkov.

## Meranie CPU podľa požiadaviek

`cpu::CpuMeter` číta CPU časovač vlákna pri spustení a ukončení asynchrónnych úloh. Čas strávený pozastavením pri čakaní na sieť alebo zamknutie sa do účtovania nezapočítava. Jednorazový časový limit CPU pre predvolenú skupinu spravovaných služieb je 1 sekunda.

`UsageSlice` je pevný 128-bajtový záznam, ktorý pracovné jadro odovzdáva zberaču. `user_id` je stabilné databázové ID používateľa pri overovaní; hodnota nula znamená, že záznam nie je priradený. `cpu_ns` uchováva CPU nanosekundy vlákna, ktoré sa po súhrne podľa jednotlivých používateľov následne prepočítajú. Prihlasovacie úlohy a diagnostické počítadlá v mikrosekundách sa do účtovania nezapočítavajú.

## Príklad použitia

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizácia 0 je vyhradená pre systémový adresár; obchodné organizácie musia mať nenulovú hodnotu.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Zľava uzavretý, zprava otvorený interval [prefix, strinc(prefix)); prefix pozostávajúci výlučne z 0xFF možno rozšíriť až po koniec priestoru kľúčov.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Číselný typ PostgreSQL podporuje NaN ako aj kladné a záporné nekonečno.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stĺpcové mikrodávky ukladajú stĺpce s pevnou šírkou a na zaznamenanie chýbajúcich hodnôt používajú samostatný bitový obrázok.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rozhranie

### Identita a oprávnenia

- `OrgId`: identifikátor organizácie typu `u64`; `SYS` zodpovedá hodnote 0 a je vyhradený pre systémový adresár. `check_user` odmieta systémovú organizáciu.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikátory objektov štyrochúrovného priestoru mien a katalógu.
- `RoleScope`: rozsah správy úlohy — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Táto definícia je v celom kóde jedinečná; poskytuje metódy `to_u8` / `from_u8` na kódovanie a dekódovanie metadát.
- `StorageEpoch`: generácia úložiska. `advance` sa používa na implementáciu orezania v čase O(1) a izoláciu prekonaných úloh.
- `PrivFlag`: bity oprávnení zodpovedajúce `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` a `MAINTAIN`; podporuje bitové operácie aj kombináciu `ALL`.

### Vrstvenie úložiska

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; horúca cesta má predvolene hodnotu `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratifikácia a politika zápisu pre `Copy`; `HOT_ONLY` je predvolená hodnota bez dodatočných nákladov; `is_hot_only` a `allows_write` sú `const fn`; `Cold` aj `ReadOnly` odmietajú zápis.

### Rozsah kľúčov

- `KeyBound`: tri typy koncových bodov — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polotvorený interval `[begin, end)`; poskytuje `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` a `fingerprint`.
- `strinc`: priamy nástupca prefixu; prázdny prefix alebo prefix pozostávajúci výlučne z `0xFF` vracia `None`.

### Verzia a kľúčový priestor

- `Tso`: 64-bitový monotónne rastúci orákul časových pečiatok pridelený TiKV PD (46 vysokých bitov fyzických milisekúnd + 18 nízkych bitov logického počítadla); poskytuje `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: overenie 24-bitového ID kľúčového priestoru klastra pre TiKV API v2 (horná hranica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vracia 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vracia exkluzívnu hornú hranicu, pričom posledný kľúčový priestor vracia `[b'y']` v súlade s pravidlom TiKV, že `end_key` nesmie byť prázdny.
- `KeyPrefix`: fyzický prefix kľúča alokovaný na zásobníku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); poskytuje `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` a `range`.
- `RootScope`: koreňový izolačný rozsah na úrovni klastra TiKV, ktorý zahŕňa `Default` (`"anydb"`), `Named` (vytvorený pomocou `named`; overuje, že hodnota nie je prázdna a neobsahuje `'/'`) a `Id(KeyspaceId)`.

### Číselné hodnoty a typy

- `PgNumeric`: konečné desatinné čísla a `NaN`, `Infinity`, `-Infinity`; zoradenie sa riadi PostgreSQL; podporuje analýzu, formátovanie a zaokrúhľovanie s polovičnou vzdialenosťou od nuly.
- `SqlType`: vstavané typy PostgreSQL 19, bez znamienka a široké rozšírené typy (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ako aj typy `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` z MariaDB a Oracle; `oid` / `from_oid` umožňujú obojsmernú konverziu, pričom rozšírené typy navyše obsahujú mapovanie OID-ov pole dopredu a dozadu.
- `OidMap`: pôvodné OID PostgreSQL a pevný rozsah rozšírení `EXT_BASE`.

### Datový model

- `Datum<'a>`: dekodovanie bez kopírovania pre text, bytové reťazce a číselné hodnoty; zahŕňa aj `Date` (počet dní od Unixovej epochy), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` a `Jsonb`.
- `OwnedDatum`: vlastní text, bytové reťazce a vektory; možno ho opätovne požičať ako `Datum`.
- Typ PostgreSQL `interval` zastúpený tromi zložkami – mesiacmi, dňami a mikrosekundami, pričom mesiace a dni sú časové veličiny založené na kalendári, nie hodnoty s pevnou dĺžkou.
- Štruktúra riadka, ktorá v `SmallVec` priamo inline obsahuje 16 hodnôt.
- Obsahuje vyrovnávacie pamäte pre stĺpce s pevnou šírkou, bitovú mapu pre hodnoty NULL a `SelVec` na výber aktívnych riadkov; `SelVec` podporuje výber všetkých aj bitové masky.

### Časový limit

- Päť kategórií časových limitov – príkaz, transakcia, nečinnosť v rámci transakcie, čakanie na zámok a nečinnosť relácie. `sqlstate` a `message` zodpovedajú SQLSTATE a pôvodnému textu správy v PostgreSQL 19; `is_fatal` rozlišuje medzi `ERROR` a `FATAL`.
- Pevný horný limit uplatňovaný na úrovni organizácie, databázy alebo úlohy. `strict_multi_org` poskytuje predvolenú hodnotu pre izoláciu viacerých organizácií; `0` znamená, že na danej úrovni neexistuje limit. `validate_child` odmieta podriadené nastavenia, ktoré sú voľnejšie než nadradené; `validate_explicit_set` odmieta hodnoty mimo povoleného rozsahu aj explicitne nastavenú hodnotu `0`, ak nadradená úroveň nie je nulová (na dedenie použite `RESET`); `clamp_to` počas prevádzky sprísňuje existujúce nastavenie tak, aby zodpovedalo hornému limitu nadradenej úrovne.
- Časový limit požadovaný reláciou; `0` znamená, že žiadny limit nebol požadovaný a nemožno obísť žiadny nenulový horný limit.
- `resolve` vyberá najmenšiu nenulovú hodnotu zo štyroch úrovní – požiadavky relácie, organizácie, databázy a úlohy; `lock_ttl_cap_ms` určujú iba posledné tri úrovne a neexistuje globálny horný limit na úrovni procesu.
- `resolve_conn_limit`: vyberá najmenší platný horný limit počtu pripojení z úrovní organizácie, databázy a úlohy; `0` alebo záporná hodnota znamená, že na danej úrovni neexistuje limit alebo sa dedí z nadradenej úrovne. Ak žiadna z troch úrovní neobsahuje nastavený limit, vráti sa `0`.
- Obsahuje tri skupiny koncových časov typu `Instant` – pre príkazy, transakcie a zámky – a poskytuje `effective_deadline`, `remaining_ms`, `remaining_dur` a `expired_kind`. Pri zhode má prednosť časový limit zámku; časový limit transakcie sa aktivuje ako prvý, pretože má úroveň `FATAL`.

### Chyby a pomocné nástroje

- Klasifikovaná chyba. `sqlstate` zodpovedá SQLSTATE v PostgreSQL, `is_retryable` označuje, či možno konflikt skúsiť znova, a `to_pg_diag` ho prevádza na diagnostické informácie určené na prenos po sieti.
- Mapuje polia `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` v odpovedi PostgreSQL v3 `ErrorResponse`; poskytuje `with_detail`, `with_hint`, `with_position`, `with_object` a konštruktory pre bežné chybové scenáre.
- `pg_err`: 269 konštánt SQLSTATE a 3 603 šablón chybových správ generovaných nástrojom `tool/pgErrSync.js` z PostgreSQL 19; `lookup_errmsg_sqlstate` nájde správu pomocou zhody s doslovnými fragmentmi a vráti príslušný SQLSTATE.
- `Result<T>`: alias pre výsledok, ktorý vždy používa `Error`.
- `crc32`, `now_us`: zaznamenávajú kontrolný súčet a hrubozrnné hodiny s presnosťou na mikrosekundy.
