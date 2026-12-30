# anydb_catalog

anydb:s oändliga `u64`-katalog, fysisk layout med ett spår `phys_table_id` och misslyckanden på millisekundnivå.

Den fyranivåiga namnrymden `OrgId -> DatabaseId -> SchemaId -> TableId` har ingen övre gräns. Metadata lagras i reserverade systemtabeller där `phys_table_id` är `1..=1023`. Enskilda objekt slås upp vid behov, och den ständigt i minnet befintliga data beror enbart på antalet heta tabeller.


## Användning

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globala identifierare allokeras enhetligt av `anydb_autoid::SysIdAllocator`. Katalognivån håller inte längre en lokal allokerare.

## Gränssnitt

### Namnrymd och systemtabeller

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organiserade efter `(org, database, schema, table)` för uppslag av enskilda rader.
- `SYS_META_OID`: omvänd uppslag `(org, database, oid) -> obj_key`; `1..=16383` är reserverat för inbyggda startobjekt, medan användarobjekt börjar från `16384`.
- CDC-metadataintervallet är `[SYS_META_DB, 64)` och innehåller databaser, scheman, objekt, omvänd OID, rolltabeller samt organisationsystemtabeller; `meta_stream_range` använder ett nio-bytes tabellprefix som gräns och täcker både `_r`-radutrymmet och `_i`-indexutrymmet.
- Koordineringstabellerna ligger i `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; den frekvent använda `SYS_SSI_EPOCH=72`. De ingår alla inte i CDC-metadataströmmen.
- Det icke-CDC-systemområde som ligger i `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` täcker hela intervallet, och nyckelkodning och -avkodning slutar med `org_id_be || db_id_be || ... || node_id`, vilket möjliggör låsfri uppdatering per nod.
- `SYS_AUTOID`: vattenståndet för inkrementella fönster, med nyckeln `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` anger det exakta intervallet för rensning per organisation.
- `SYS_GC_LEASE`: hyresavtal för varje Keyspace-GC-koordinator. Innehavaren representeras av en 128-bitars unik processidentifierare, och utgångstiden hämtas från PD TSO i fysiska millisekunder; `Catalog::acquire_gc_lease` använder samma `start_ts` för att utföra läsning, utgångsbedömning och CAS-skrivning; om posten saknas returneras `Assertion::NotExist`.
- `SYS_NODE_LEASE`: nodens hjärtslag, som registrerar nodnummer, hyresinnehavare, tillämpad schemaversion samt den äldsta aktiva transaktionens `start_ts`.

Alla systemtabeller följer formatet `b't' || encode_i64(id) || b"_r"` och kan direkt använda TiKVs transaktioner, Row v2 och CDC. Katalog- och inkrementella lager delar samma inlämningskärna: när en region är enskild och antalet nycklar inte överskrider gränsen försöker den utföra en etappinlämning; om `already_committed_ts` matchas slutförs operationen direkt; om etapp ett är olöst utförs en läsbarhetskontroll av primärnyckelns status; efter att etapp två inletts skickas inga återkallelser till sekundärnycklar.

### Fysisk layout med ett spår `phys_table_id`

- Fysiska tabeller, scheman, vyer, sekvenser, OID, radnummer, GIN-dokumentnummer, GC-uppgiftsnummer och DDL-jobbnummer allokeras enhetligt av `anydb_autoid` med ett tillståndslöst monotont fönster. Alla beräkningsnoder delar samma vattenståndsrad.

### Caching och misslyckanden

- `BoundedLru`: en `hio_slab::Slab`-platsbyggd med en invasiv dubbellänkad lista; träff, insättning och borttagning är alla O(1). Platsbyggan och indexet växer vid behov, och vid återvinning av ledigt utrymme trimmas och frigörs behållaren.
- `CatalogCache` lagrar `Rc<TableMeta>` och dialektutökningar; vid träff sker nollkopiering, och `get_cached` returnerar direkt en delad post.
- `CatalogInvalidation`: ett `Copy`-meddelande som endast innehåller fem `u64` och kan sändas över kärnor via `hio`-meshen; `table_id == 0` innebär att hela cachen rensas, medan övriga värden enbart rensar den angivna tabellen. `apply_invalidation` lånar endast `&self`.
- `MetaStream::invalidation`: projicerar CDC-händelser inom det nio-bytes metadataintervallet till misslyckandemeddelanden; nycklar som inte tillhör metadata hoppas över utan allokeringskostnad.

### Metadatamodell

- `ColumnMeta`: `col_id >= 1`; `default_val` stöder nollskrivning vid tillägg av kolumner i Row v2, och `attgenerated` skiljer mellan vanliga, lagrat genererade och virtuellt genererade kolumner.
- `ConstraintMeta`: stöder villkor av första klassen `NOT NULL` i PostgreSQL 17+ (`contype = 'n'`) samt `conenforced` och `conperiod`.
- `IndexMeta`: lagrar indexeringsuttrycksbytes, `nulls_not_distinct`, `INCLUDE`-kolumner och online-status.
- `OrgMeta`: `timeout_ceiling` är organisationens auktoritativa gräns på toppnivå, `max_conn` begränsar organisationens antalet anslutningar (`0` innebär obegränsat), `require_tls` genomför TLS per organisation.
- `DatabaseMeta`: utöver databasnamn, ägare och sortordningsinformation lägs `timeout_ceiling` och `max_conn` till; vid skrivning får värderna inte vara bredare än den tillhörande organisationens.
- `RoleMeta`: lagras efter `(org_id, role_id)`, namnindex på `(org_id, name)`; innehåller `scope`, `allowed_db_id`, inloggnings- samt databas-/rollskaaps-/audit-/replikationsflaggor, `conn_limit`, `rolvaliduntil`, SCRAM-verifierare och `timeout_ceiling`. Olika organisationer kan var och ha roller med samma namn, t.ex. `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: vid skrivning verifieras att undernivaå inte är bredare än organisationen; gränsöverskridande returnerar SQLSTATE `42501`, liknamnad roll i samma organisation returnerar `42710`; skapande och namnändring säkerställer namnindexets entydighet genom icke-existensassertioner, borttagning och namnändring underhåller namnindexet synkront.
- `TableMeta.tier_policy`: kall-/varmtiering och skrivstrategi, standard `HOT_ONLY`.
- `DatabaseMeta`: kompletteras med `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodningen har endast ett normerat kompakt format: fasta kärnfält följda av ett valfritt dialekt-TLV-slut. Arraykolumner behåller både den specifika `*Array`- och `AnyArray + elem_type`-representationen; `elem_type` är förlustfri rundresa.
- Alla sammansatta skrivoperationer slutför läsanvalidering och förskrivning inom samma `start_ts`; `register_table` registrerar den observerade inaktiveringsvattennivån före skrivning och backar in cachen efter commit baserat på fräschetsgrad.
