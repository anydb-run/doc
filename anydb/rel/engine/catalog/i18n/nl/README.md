# anydb_catalog

De oneindelijke `u64`-catalogus van anydb, de fysieke lay-out met één spoor `phys_table_id` en de invalidering op milliseconden-niveau.

De viertrapsnaamruimte `OrgId -> DatabaseId -> SchemaId -> TableId` kent geen limiet, metadata staat in gereserveerde systeemtabellen met `phys_table_id` in het bereik `1..=1023`, op aanvraag wordt een enkel object via puntquery opgehaald, en het constante geheugengebruik hangt uitsluitend af van het aantal hot-tables.


## Gebruik

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale identificatoren worden uniform toegewezen door `anydb_autoid::SysIdAllocator`; de cataloguslaag houdt geen lokale toewijzer meer vast.

## Interface

### Naamruimtes en systeemtabellen

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: puntquery-rijen georganiseerd op `(org, database, schema, table)`.
- `SYS_META_OID`: omgekeerde opslag `(org, database, oid) -> obj_key`; `1..=16383` is vast ingeruimd voor ingebouwde bootstrap-objecten, gebruikersobjecten beginnen bij `16384`.
- Het CDC-metadabereik is `[SYS_META_DB, 64)`, inclusief databases, schemas, objecten, omgekeerde OID, roltabellen en organisatiesysteemtabellen; `meta_stream_range` gebruikt een negenbytes-tabelprefix als grens en dekt zowel de `_r`-rijruimte als de `_i`-indexruimte.
- Coördinatietabellen staan in `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; de high-frequency `SYS_SSI_EPOCH=72`. Geen van deze komt in de CDC-metadastroom terecht.
- Niet-CDC-systeemgebied `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` dekt het volledige bereik, sleutel-codering/decodering eindigt op `org_id_be || db_id_be || ... || node_id` en ondersteunt vergrendelvrij per-node bijwerken.
- `SYS_AUTOID`: waterstand van het auto-incrementvenster, sleutel is `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` geven het exacte bereik voor per-organisatie-opruimen.
- `SYS_GC_LEASE`: lease per keyspace-GC-coördinator. De houder is een 128-bits unieke proces-identificator, de vervaltijd is de PD-TSO-fysieke milliseconden; `Catalog::acquire_gc_lease` voltooit lezen, vervaltijdsbeoordeling en CAS-schrijven met dezelfde `start_ts`; ontbrekende rijen gaan via `Assertion::NotExist`.
- `SYS_NODE_LEASE`: node-heartbeat, registreert node-ID, leasehouder, toegepaste schema-versie en `start_ts` van de oudste actieve transactie.

Alle systeemtabellen volgen `b't' || encode_i64(id) || b"_r"` en kunnen direct TiKV-transacties, Row v2 en CDC gebruiken. De cataloguslaag en de auto-incrementlaag delen dezelfde commit-kern: bij één region en aantal sleutels niet boven de limiet wordt eenfase-commit geprobeerd; bij een hit op `already_committed_ts` slaagt het direct; bij onbeslepen fase 1 wordt read-only de primaire-sleutelstatus gepeild; na overgang naar fase 2 wordt geen rollback meer op nevensleutels gezonden.

### Fysieke lay-out met één spoor `phys_table_id`

- Fysieke tabellen, schemas, weergaven, sequenties, OID's, rijnummers, GIN-documentnummers, GC-taaknummers en DDL-jobbnummers worden uniform toegewezen door het stateless monotone venster van `anydb_autoid`; alle compute-nodes delen dezelfde waterstandsrij.

### Cache en invalidatie

- `BoundedLru`: `hio_slab::Slab`-sloten plus een invasieve dubbelgekoppelde lijst; hit, invoeging en uitstoting zijn allemaal O(1); de slotentabel en index groeien op aanvraag en worden bij vrijruimte-herstel bijgesneden en de containers vrijgegeven.
- `CatalogCache` bewaart `Rc<TableMeta>` en dialectextensies met nul-copie bij een hit; `get_cached` retourneert het gedeelde item direct.
- `CatalogInvalidation`: een `Copy`-bericht met slechts vijf `u64`'s, kan via het `hio`-mesh cross-kern geruild worden; `table_id == 0` betekent dat de gehele cache wordt gewist, de rest valideert alleen de doel-tabel. `apply_invalidation` leent alleen `&self`.
- `MetaStream::invalidation`: projecteert CDC-gebeurtenissen binnen het negenbytes-metadabereik naar invalidatiemeldingen; niet-metadatasleutels worden met nul allocatie overgeslagen.

### Metadamodel

- `ColumnMeta`: `col_id >= 1`, `default_val` ondersteunt nul-overschrijfkolomtoevoeging in Row v2, `attgenerated` onderscheidt gewone, opgeslagen tegenereerde en virtueel tegenereerde kolommen.
- `ConstraintMeta`: ondersteunt eersteklas `NOT NULL`-beperkingen (PostgreSQL 17+) (`contype = 'n'`) also wel `conenforced` en `conperiod`.
- `IndexMeta`: bewaart de bytes van de indexexpressie, `nulls_not_distinct`, `INCLUDE`-kolommen en online-status.
- `OrgMeta`: `timeout_ceiling` is de autoriteit op organisatietopniveau, `max_conn` beperkt het aantal organisatieverbindingen (`0` = onbeperkt), `require_tls` forceert TLS per organisatie.
- `DatabaseMeta`: naast de databasenaam, eigenaar en sorteervoorkeuren, zijn `timeout_ceiling` en `max_conn` toegevoegd; bij het schrijven mogen deze niet ruimer zijn dan de bovenliggende organisatie.
- `RoleMeta`: opgeslagen per `(org_id, role_id)`, met een naamindex op `(org_id, name)`; bevat `scope`, `allowed_db_id`, inlog-, databasemaken-, rolmaken-, audit- en replicatievlaggen, `conn_limit`, `rolvaliduntil`, SCRAM-verifier en `timeout_ceiling`. Verschillende organisaties kunnen elk hun eigen `app`-, `readonly`- en andere rollen met dezelfde naam hebben.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: bij het schrijven wordt geverifieerd dat subniveaus niet ruimer zijn dan de organisatie; bij overschrijding wordt SQLSTATE `42501` geretourneerd, bij een rol met dezelfde naam in dezelfde organisatie wordt `42710` geretourneerd; het aanmaken en hernoemen garandeert via een assertie op afwezigheid de uniekheid van de naamindex, het verwijderen en hernoemen onderhouden de naamindex gesynchroniseerd.
- `TableMeta.tier_policy`: hot/cold-tiering en schrijfstrategie, standaard `HOT_ONLY`.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` en `ctype` zijn toegevoegd.
- De codering kent slechts één normatief compact formaat: een vast kernveldblok gevolgd door een optionele dialect-TLV-staart. Arraykolommen bewaren zowel de specifieke `*Array`- als de `AnyArray + elem_type`-voorstelling; `elem_type` maakt verliesloze rondreizen mogelijk.
- Alle samengestelde schrijfoperaties voltooien het lezen, verifieren en vooraf schrijven binnen dezelfde `start_ts`; `register_table` registreert voor het schrijven het geobserveerde vervaltijdstip en vult na commit de cache bij op basis van versheid.
