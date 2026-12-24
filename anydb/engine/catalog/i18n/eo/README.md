# anydb_catalog

La senfina `u64`-katalogo, la unurela fizika dismeto `phys_table_id` kaj la milisekunda nevalidigo de anydb.

La kvarnivela nomspaco `OrgId -> DatabaseId -> SchemaId -> TableId` havas nenan supran limon; la metadatumoj konserviĝas en la rezervaj sistemitabeloj kun `phys_table_id` de `1..=1023`, per punktokonsulto de po unu objekto laŭ bezono; la daŭra memora uzado rilatas nur al la nombro da varmetabloj.


## Uzado

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

La tut-globalaj identigiloj estas unue dividitaj de `anydb_autoid::SysIdAllocator`; la kataloga nivelo ne plu tenas lokalan dividilon.

## Interfaco

### Nomspaco kaj sistemitabeloj

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organizitaj punktokonsultaj linioj laŭ `(org, database, schema, table)`.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` inversa serĉo; `1..=16383` fiksate rezervita por enkonstruitaj gvidaj objektoj; uzobjektoj komenciĝas de `16384`.
- La CDC-metadatuma intervalo estas `[SYS_META_DB, 64)`, kovrante databazon, skemon, objektojn, inversan OID, roltabelon kaj organizan sistemitablon; `meta_stream_range` uzas naŭbajtan tabelan prefikson kiel randojn, samtempe kovrante la `_r` linspaco kaj la `_i` indikspacon.
- La koordinatoraj tabeloj troviĝas en `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; la altegusta `SYS_SSI_EPOCH=72`. Ili ĉiuj ne eniras la CDC-metadatuman fluon.
- La ne-CDC sistemaro `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` kovras la tutan intervalon, la ŝlosila kodo/dekodo finiĝas per `org_id_be || db_id_be || ... || node_id`, subtenante senŝlosilan ĝisdatigon laŭ nodo.
- `SYS_AUTOID`: akvumono de la aŭtomata-pligrandiga fenestro, ŝlosilo estas `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` donas precizan intervalon por organiz-bazita purigo.
- `SYS_GC_LEASE`: leaspo de la GC-koordinatoro por ĉiu Keyspace. La tenanto estas 128-bita procezo-unika identigilo; la ekspiro prenas PD TSO fizikajn milisekundojn; `Catalog::acquire_gc_lease` uzas sam `start_ts` por kompletigi legadon, ekspiro-juĝon kaj CAS-scrivon; manko de linio iras per `Assertion::NotExist`.
- `SYS_NODE_LEASE`: nodo-bategulo, registras nodonumero, leaspo-tenanton, aplikitan skemon-version kaj plej malnovan aktivan transakcion `start_ts`.

Ĉiuj sistemitabeloj sekvas `b't' || encode_i64(id) || b"_r"`, kaj povas rektaĵe uzi TiKV-transakciojn, Row v2 kaj CDC. La katalogo kaj la aŭtokreska nivelo dividas saman komitokernon: se estas unu sola areo kaj la ŝlosilnombro ne superas la limon, oni provas unufazan komiton; se trafo de `already_committed_ts`, rekta sukceso; se unufaza pendanta, nur-legade esploras la ĉefŝlosilan staton; post eniro al la dua fazo, ne plu sendas refolegon al sekundaj ŝlosiloj.

### Unurela fizika dismeto `phys_table_id`

- Fizikaj tabeloj, skemoj, vidoj, sekvencoj, OID-oj, linionumeroj, GIN-dokumentnombroj, GC-taskonumeroj kaj DDL-operandonumeroj estas unue dividitaj de la senstata monotona fenestro de `anydb_autoid`; ĉiuj komputaj nodoj dividas saman akvumolinion.

### Kaŝmemoro kaj nevalidigo

- `BoundedLru`: `hio_slab::Slab`-slotoj kun invazia duoblige ligita listo; trovo, enmeto kaj forigo estas ĉiuj O(1); la slototabelo kaj la indikilo kreskas laŭ bezono, kaj dum libera purigo, oni trankas kaj liberigas la contenajon.
- `CatalogCache` tenas `Rc<TableMeta>` kaj dialektajn etendaĵojn; trovo kun nul-kopio; `get_cached` rekte revenas la komunan eniron.
- `CatalogInvalidation`: mesaĝo kun `Copy` enhavanta nur kvin `u64`-ojn, per `hio`-mesh inter-nukle dissendebla; `table_id == 0` signifas purigi tutan kaŝmemoron, la restaj forigas nur la celon. `apply_invalidation` nur pruntas `&self`.
- `MetaStream::invalidation`: projekcias CDC-eventojn en la naŭbaja metadatuma intervalo kiel nevalidigajn mesaĝojn; nemetadatuma ŝlosiloj estas saltitaj kun nul-alogo.

### Metadatuma modelo

- `ColumnMeta`: `col_id >= 1`, `default_val` subtenas Row v2 nul-reakribadon por aldoni kolumnojn, `attgenerated` distingas ordinarajn, stokitajn-ĝeneritajn kaj virtualajn-ĝeneritajn kolumnojn.
- `ConstraintMeta`: subtenas unu-rangajn `NOT NULL`-konstruojn de PostgreSQL 17+ (`contype = 'n'`) kiel ankaŭ `conenforced` kaj `conperiod`.
- `IndexMeta`: konservas la bajarojn de la ordena ebuo, `nulls_not_distinct`, `INCLUDE`-kolumnojn kaj la enretan staton.
- `OrgMeta`: `timeout_ceiling` estas la ĉefa autoritato de la organiza supra nivelo, `max_conn` limas la konektojn de la organizo (`0` = senlimo), `require_tls` devigas TLS-n laŭ organizo.
- `DatabaseMeta`: krom la datumbaznomo, posedanto kaj ordena informo, novaj `timeout_ceiling` kaj `max_conn`; ĉe skribo ili ne devas esti pli larĝaj ol tiuj de la parenta organizo.
- `RoleMeta`: stribla laŭ `(org_id, role_id)`, nomindekso laŭ `(org_id, name)`; enhavas `scope`, `allowed_db_id`, flagojn por ensignado, datumbaz-creo, rol-creo, aŭitado kaj kopiado, `conn_limit`, `rolvaliduntil`, SCRAM-verifilojn kaj `timeout_ceiling`. Diversaj organizoj povas ĉiu posedi `app`, `readonly` kaj aliajn samnomajn rolojn.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: ĉe skribo kontrolu ke la subnivele ne estas pli larĝa ol la organizo; translimo donas SQLSTATE `42501`, sam-nomaj roloj en sama organizo donas `42710`; kreado kaj renomado per aserto pri neekzisto garantias la unikecon de la nomindekso, forigo kaj renomado sinkronie subtenas la nomindekso-n.
- `TableMeta.tier_policy`: varma-malvarma eto kaj skribo-estrategio, defaŭlte `HOT_ONLY`.
- `DatabaseMeta`: plenigi `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- La enkodigo havas nur unu norman kompaktan formaton: fiksaj kernaj kampoj sekvataj de elektebla dialekta TLV-kaodo. Arujaj kolumnoj konservas ambaŭ konkretajn `*Array` kaj `AnyArray + elem_type` reprezentojn; `elem_type` pasas senperdan ronditiron.
- Ĉiuj komponitaj skribo-agoj komplezas la lega-kontrolon kaj antaŭskribon ene de sama `start_ts`; `register_table` antaŭ skribo registras la observitan nevalidan akvonivelon kaj, post submeto, plenigas la kaŝmemoron laŭ freŝeco.
