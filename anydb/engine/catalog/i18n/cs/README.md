# anydb_catalog

Nekonečný adresář `u64` v anydb, jednokolejové fyzické uspořádání `phys_table_id` a milisekundové zneplatnění.

Čtyřúrovňový prostor názvů `OrgId -> DatabaseId -> SchemaId -> TableId` nemá horní mez; metadata jsou uložena v rezervovaných systémových tabulkách, kde `phys_table_id` nabývá hodnot `1..=1023`. Jednotlivé objekty lze podle potřeby vyhledávat podle klíče a množství trvale obsazené paměti závisí pouze na počtu často využívaných tabulek.


## Použití

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globální identifikátory jsou jednotně přidělovány prostřednictvím `anydb_autoid::SysIdAllocator`; vrstva adresáře již nepoužívá lokální alokátor.

## Rozhraní

### Prostor názvů a systémové tabulky

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: řádky pro vyhledávání podle klíče jsou organizovány podle `(org, database, schema, table)`.
- `SYS_META_OID`: zpětné vyhledávání `(org, database, oid) -> obj_key`; hodnoty `1..=16383` jsou pevně vyhrazeny pro vestavěné zaváděcí objekty, zatímco uživatelské objekty začínají hodnotou `16384`.
- Rozsah metadata CDC je `[SYS_META_DB, 64)` a zahrnuje databáze, schémata, objekty, zpětné OID, tabulky rolí a systémové tabulky organizací; `meta_stream_range` používá jako hranici devítibajtový prefix tabulky a současně pokrývá prostor řádků `_r` i prostor indexů `_i`.
- Koordinační tabulky se nacházejí v `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; často využívaná je také `SYS_SSI_EPOCH=72`. Žádná z nich nevstupuje do toku metadata CDC.
- Systémová oblast mimo CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` pokrývá celý tento rozsah. Kódy i dekódy klíčů končí sekvencí `org_id_be || db_id_be || ... || node_id`, což umožňuje aktualizace bez zámků podle jednotlivých uzlů.
- `SYS_AUTOID`: hladina okna automatického inkrementování, kde klíč tvoří `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` udávají přesný rozsah pro čištění podle organizace.
- `SYS_GC_LEASE`: pronájem koordinátora GC pro každý Keyspace. Držitelem je 128bitový jedinečný identifikátor procesu a čas vypršení vychází z fyzických milisekund TSO v PD; `Catalog::acquire_gc_lease` pomocí stejného `start_ts` dokončí čtení, odhad vypršení i zápis pomocí CAS; chybějící položka vyvolá `Assertion::NotExist`.
- `SYS_NODE_LEASE`: tepová zpráva uzlu, která zaznamenává číslo uzlu, držitele pronájmu, již aplikovanou verzi schématu a nejstarší aktivní transakci `start_ts`.

Všechny systémové tabulky dodržují vzorec `b't' || encode_i64(id) || b"_r"` a lze je přímo používat s transakcemi TiKV, Row v2 a CDC. Adresářová vrstva a vrstva automatického inkrementování sdílejí stejné jádro pro odesílání změn: pokud se operace omezuje na jednu oblast a počet klíčů nepřekračuje horní mez, pokusí se o odeslání v jedné fázi; při shodě s `already_committed_ts` operace okamžitě úspěšně skončí; pokud je první fáze nevyřízená, provede se pouze čtení stavu primárního klíče; po vstupu do druhé fáze již nejsou pro vedlejší klíče odesílány operace odvolání.

### Jednokolejové fyzické uspořádání `phys_table_id`

- Fyzické tabulky, schémata, zobrazení, posloupnosti, OID, čísla řádků, dokumenty GIN, čísla úloh GC a čísla úloh DDL jsou jednotně přidělována bezstavovým monotonním oknem `anydb_autoid`; všechny výpočetní uzly sdílejí stejný řádek hladiny.

### Mezipaměť a zneplatnění

- `BoundedLru`: kombinace slotů `hio_slab::Slab` s intruzivním obousměrným řetězcem; zásah, vložení i vyřazení mají složitost O(1); tabulka slotů a indexy se zvětšují podle potřeby a při uvolňování volného místa se ořezávají a jejich kontejnery se uvolňují.
- `CatalogCache` ukládá `Rc<TableMeta>` a rozšíření pro konkrétní databázový dialekt; zásah do mezipaměti nevyžaduje kopírování a `get_cached` přímo vrací sdílenou položku.
- `CatalogInvalidation`: zpráva typu `Copy` obsahující pouze pět hodnot `u64`, kterou lze prostřednictvím sítě `hio` šířit mezi jádry; `table_id == 0` znamená vyprázdnění celé mezipaměti, jinak se zneplatní pouze cílová tabulka. `apply_invalidation` pouze přebírá `&self`.
- `MetaStream::invalidation`: promítá události CDC z devítibajtového rozsahu metadata na zprávy o zneplatnění; klíče mimo rozsah metadata se přeskočí bez alokace.

### Model metadata

- `ColumnMeta`: `col_id >= 1`; `default_val` podporuje doplnění sloupců bez přepisování v Row v2 a `attgenerated` rozlišuje běžné, uložené generované a virtuálně generované sloupce.
- `ConstraintMeta`: podpora prvořadého omezení `NOT NULL` v PostgreSQL 17+ (`contype = 'n'`) včetně `conenforced` a `conperiod`.
- `IndexMeta`: ukládá bajty výrazu řazení, `nulls_not_distinct`, sloupce `INCLUDE` a stav online.
- `OrgMeta`: `timeout_ceiling` je vrcholová autorita organizace, `max_conn` omezuje počet připojení organizace (`0` znamená neomezeně), `require_tls` vynucuje TLS na úrovni organizace.
- `DatabaseMeta`: kromě názvu databáze, vlastníka a informací o řazení byly přidány `timeout_ceiling` a `max_conn`; při zápisu nesmí být volnější než nadřazená organizace.
- `RoleMeta`: ukládáno podle `(org_id, role_id)`, index názvu podle `(org_id, name)`; obsahuje `scope`, `allowed_db_id`, příznaky pro přihlášení a vytváření databáze/role/auditu/replikace, `conn_limit`, `rolvaliduntil`, kontrolní podřídok SCRAM a `timeout_ceiling`. Různé organizace mohou mít vlastní role se stejným názvem, např. `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: při zápisu se ověřuje, že podřazená úroveň není volnější než organizace; překročení hranice vrací SQLSTATE `42501`, role se stejným názvem ve stejné organizaci vrací `42710`; vytvoření a přejmenování zajišťují jednoznačnost indexu názvu pomocí assertion o neexistenci, mazání a přejmenování synchronizovaně udržují index názvu.
- `TableMeta.tier_policy`: vrstvení studených a teplých dat a strategie zápisu, výchozí hodnota `HOT_ONLY`.
- `DatabaseMeta`: doplněno `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodování má pouze jeden normativní kompaktní formát: pevná jádrová pole následovaná volitelnou dialektovou TLV příponou. Sloupce se seznamem zároveň zachovávají obě formy – konkrétní `*Array` i `AnyArray + elem_type` – a `elem_type` prochází bez ztrát tam a zpět.
- Všechny kompozitní zápisové operace dokončí čtení, validaci a předzpis v rámci stejného `start_ts`; `register_table` před zápisem zaznamená pozorovanou hladinu expirace, po commitu doplní mezipaměť podle čerstvosti.
