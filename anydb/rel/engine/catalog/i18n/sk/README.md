# anydb_catalog

Nekonečný adresár `u64` v anydb, jednokoľajový fyzický layout `phys_table_id` a invalidácia na úrovni milisekúnd.

Štvorúrovňový názvový priestor `OrgId -> DatabaseId -> SchemaId -> TableId` nemá hornú hranicu; metadáta sú uložené v rezervovaných systémových tabuľkách s `phys_table_id` v rozsahu `1..=1023`, jednotlivé objekty sa vyhľadávajú podľa potreby a množstvo trvalo držaných pamäti závisí iba od počtu aktívnych tabuľiek.


## Použitie

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globálne identifikátory prideľuje jednotne `anydb_autoid::SysIdAllocator`; vrstva adresára už nedisponuje lokálnym alokátorom.

## Rozhrania

### Názvové priestory a systémové tabuľky

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: riadky sú usporiadané podľa `(org, database, schema, table)` a umožňujú vyhľadávanie podľa kľúča.
- `SYS_META_OID`: spätné vyhľadávanie `(org, database, oid) -> obj_key`; hodnoty `1..=16383` sú pevne vyhradené pre vstavané zavádzacie objekty, používateľské objekty začínajú od `16384`.
- Rozsah metadát CDC je `[SYS_META_DB, 64)` a zahŕňa databázy, schémy, objekty, spätné OID, tabuľky rolí a systémové tabuľky organizácií; `meta_stream_range` používa ako hranice 9-bajtovú predponu tabuľky a pokrýva priestor riadkov `_r` aj priestor indexov `_i`.
- Koordinačné tabuľky sa nachádzajú v rozsahu `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; často používaná je aj `SYS_SSI_EPOCH=72`. Žiadna z nich nevstupuje do toku metadát CDC.
- Nesystémová oblasť mimo CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` pokrýva celý rozsah, kľúče sa kódujú a dekódujú tak, že končia vzorcom `org_id_be || db_id_be || ... || node_id`, čo umožňuje bezzamkovú aktualizáciu podľa uzla.
- `SYS_AUTOID`: hladina okna automatického inkrementovania, kľúč má tvar `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` určujú presný rozsah na vyčistenie podľa organizácie.
- `SYS_GC_LEASE`: nájom pre koordinátora GC každého Keyspace. Držiteľom je 128-bitový jedinečný identifikátor procesu a čas vypršania sa berie z fyzických milisekúnd PD TSO; `Catalog::acquire_gc_lease` pomocou rovnakého `start_ts` dokončí načítanie, overenie vypršania aj zápis CAS, chýbajúci riadok vyvolá `Assertion::NotExist`.
- `SYS_NODE_LEASE`: tepová frekvencia uzla, zaznamenáva číslo uzla, držiteľa nájomu, aplikovanú verziu schémy a `start_ts` najstaršej aktívnej transakcie.

Všetky systémové tabuľky dodržiavajú vzorec `b't' || encode_i64(id) || b"_r"` a môžu priamo využívať transakcie TiKV, Row v2 aj CDC. Adresár a vrstva automatického inkrementovania používajú spoločné jadro odosielania: pri zmene v jednej oblasti a počte kľúčov nepresahujúcom hornú hranicu sa skúša odoslanie v jednej fáze; pri zhode s `already_committed_ts` sa operácia okamžite úspešne dokončí; ak je prvá fáza stále nevyriešená, iba-read operácia overí stav primárneho kľúča; po prechode do druhej fázy sa pre sekundárne kľúče už neposielajú príkazy na odvolanie.

### Jednokoľajový fyzický layout `phys_table_id`

- Fyzické tabuľky, schémy, zobrazenia, sekvencie, OID, čísla riadkov, dokumenty GIN, čísla úloh GC a čísla úloh DDL prideľuje bezstavové monotónne okno `anydb_autoid`; všetky výpočetné uzly zdieľajú rovnaký riadok hladiny.

### Vyrovnávacia pamäť a invalidácia

- `BoundedLru`: sloty `hio_slab::Slab` v kombinácii s intruzívnym obojsmerným reťazcom; zásah, vloženie aj vyradenie majú zložitosť O(1); tabuľka slotov a indexy sa rozširujú podľa potreby, pri uvoľňovaní voľného miesta sa kontajnery orežú a uvoľnia.
- `CatalogCache` ukladá `Rc<TableMeta>` a rozšírenia dialektu; pri zásahu sa nevykonáva žiadna kópia a `get_cached` priamo vráti zdieľanú položku.
- `CatalogInvalidation`: správa typu `Copy` obsahujúca iba päť hodnôt `u64`, ktorú je možné cez mesh `hio` rozoslať medzi jadrámi; `table_id == 0` znamená vyprázdnenie celej vyrovnávacej pamäte, ostatné hodnoty invalidujú iba cieľovú tabuľku. `apply_invalidation` využíva iba `&self`.
- `MetaStream::invalidation`: premietne udalosti CDC z 9-bajtového rozsahu metadát na správy o invalidácii; kľúče mimo metadát sa preskočia bez alokácie.

### Model metadát

- `ColumnMeta`: `col_id >= 1`; `default_val` umožňuje dopĺňanie stĺpcov bez prepisovania v Row v2; `attgenerated` rozlišuje bežné, uložené generované a virtuálne generované stĺpce.
- Podporuje prvotriedne obmedzenia `NOT NULL` (`contype = 'n'`) v PostgreSQL 17+ vrátane `conenforced` a `conperiod`.
- Ukladá bajty výrazu indexu, `nulls_not_distinct`, stĺpce `INCLUDE` a stav online.
- `timeout_ceiling` predstavuje autoritu na najvyššej úrovni organizácie, `max_conn` obmedzuje počet pripojení organizácie (`0` znamená neobmedzene) a `require_tls` vynucuje TLS na úrovni organizácie.
- Okrem názvu databázy, vlastníka a informácií o zoradení sa pridávajú `timeout_ceiling` a `max_conn`; pri zápise nesmú byť širšie než príslušná organizácia.
- Ukladá sa podľa `(org_id, role_id)` a vytvára sa index názvu podľa `(org_id, name)`; obsahuje `scope`, `allowed_db_id`, príznaky prihlasovania a vytvárania databáz/rol/auditu/replikácie, `conn_limit`, `rolvaliduntil`, verifikátor SCRAM a `timeout_ceiling`. Rôzne organizácie môžu mať samostatne rovnaké roly s názvami `app` či `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: pri zápise sa overuje, že podúroveň nie je širšia než organizácia; prekročenie hranice vráti SQLSTATE `42501` a rovnaký názov roly v tej istej organizácii `42710`; vytvorenie a premenovanie zaručuje jedinečnosť indexu názvu prostredníctvom asercie neexistencie, zatiaľ čo odstránenie a premenovanie synchronizovane udržiava index názvu.
- `TableMeta.tier_policy`: stratégia chladného a teplého tieringu a zápisu, predvolene `HOT_ONLY`.
- Dopĺňa `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` a `ctype`.
- Kódovanie má iba jeden štandardný kompaktný formát: po pevných základných poliach nasleduje voliteľný koncový blok TLV pre dialekt. Pri poliach typu poľa sa súčasne zachovávajú konkrétne `*Array` aj `AnyArray + elem_type`; `elem_type` umožňuje bezstratný obojsmerný prenos.
- Všetky zložené operácie zápisu dokončia overenie čítania a predzápis v rámci rovnakého `start_ts`; `register_table` pred zápisom zaznamená pozorovanú hladinu neplatnosti a po potvrdení doplní vyrovnávaciu pamäť podľa aktuálnosti.
