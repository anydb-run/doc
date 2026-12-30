# anydb_catalog

Óendanlegur `u64` katalogi anydb, einsrása eðlislegur uppsetningur `phys_table_id` og útrúningur á millisekúðugræða.

`OrgId -> DatabaseId -> SchemaId -> TableId` fjögurra stiga nafnrúm án takmarkana; gögn geymd í varðbergstökum þar sem `phys_table_id` er `1..=1023`; punktaafurð á einn hlut eftir þörf, fastur minnisnotkun tengist aðeins fjölda hitaþátta.


## Notkun

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Almennar auðkenningar úthlutaðar af `anydb_autoid::SysIdAllocator`; katalogslag heldur ekki lengur staðbundinni úthlutun.

## Rafmót

### Nafnrúm og kerfistöflur

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: punktaafurðar röðin samræmd `(org, database, schema, table)`.
- `SYS_META_OID`: öfug leit `(org, database, oid) -> obj_key`; `1..=16383` fastur til innbyggðra ræsishluta; notendahlutir frá `16384`.
- CDC-gagnasvæðið `[SYS_META_DB, 64)`, inniheldur gagnagrunna, mynstur, hluti, öfuga OID, rollutöflur og stofnanakerfistöflur; `meta_stream_range` notar níu byltja töfluþátt sem mörk, tekur til bæði `_r` röðasvæði og `_i` vísasvæði.
- Samstillingartöflur staðsettar `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; hár tíðni í `SYS_SSI_EPOCH=72`. Engar ganga í CDC-gagnaráð.
- Kerfisvæði utan CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` dekkur allri tösku, lykilráð klórar með `org_id_be || db_id_be || ... || node_id`, styður uppfærslur án spjalds hnit fyrir hnit.
- `SYS_AUTOID`: sjálauka vökuvettvangur, lykill `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` gefa nákvæman hreiningsreiti fyrir hvern stofnun.
- `SYS_GC_LEASE`: leasur fyrir hvern Keyspace GC samstillara. Haldandi er 128-bita einskost ferlarauðkenning, útrúningstími tekur PD TSO líkamlega millisekúðu; `Catalog::acquire_gc_lease` notar sama `start_ts` til að lesa, meta útruningu og skrá CAS, vantar röð fer `Assertion::NotExist`.
- `SYS_NODE_LEASE`: hnita slettuhraði, skráir hnitanúmer, leasuhaldanda, samræmdan mynsturversion og elsta virk gagnaskipti `start_ts`.

Allar kerfistöflur fylgja `b't' || encode_i64(id) || b"_r"`; TiKV gagnaskipti, Row v2 og CDC beint í notkun. Katalogi og sjálauka lag deila sama skrákjarna: þegar eitt svæði er í gildi og lykilatala er undir takmarki er reynir á eina stigs skrá; á `already_committed_ts` er árangur beint; þegar eina stigi er ólöst er lesið aðeins aðstöðu frumlykla; eftir að farið er í annað stig er ekki skilað afturkrá fyrir hliðlyklar.

### Einsrása eðlislegur uppsetningur `phys_table_id`

- Eðlislegir þættir, mynstur, sýnir, raðir, OID, röðanúmer, GIN skjalanúmer, GC verkefnanúmer og DDL verkefnanúmer úthlutaðir af stöðulausri einlægrum glugga `anydb_autoid`, allir reiknihnitar deila sama vatnsstóðaröð。

### Geymsla og útrúningur

- `BoundedLru`: `hio_slab::Slab` slóðir með inkrumandi tvíbundnum raðlista, áfundur, mót, útrúningur allt O(1); slóðatöflur og vísar vaxa eftir þörf, við frekara endurupptöku er skorað og opnaðir farangur.
- `CatalogCache` geymir `Rc<TableMeta>` og málnefndargagn, áfundur án afrita; `get_cached` skilar samstilltum lið beint.
- `CatalogInvalidation`: `Copy` boð sem inniheldur aðeins fimm `u64`, má boða um `hio` mesh á milli kjarna; `table_id == 0` þýðir að hreinsa allan búsið, í öðrum tilfellum eyðist aðeins markaðri töflu。`apply_invalidation` lænar aðeins `&self`。
- `MetaStream::invalidation`: spilar CDC atburði innan níu byltja gagnasvæðis sem útrúningargögn, ekki-gagnalyklar slepptir án úthlutunar.

### Metafræðimódel

- `ColumnMeta`: `col_id >= 1`, `default_val` styður Row v2 án endurskriftar við dálkareyðingu, `attgenerated` greinir venjulega, geymda innvinnslu og hliðvarp innvinnslu.
- `ConstraintMeta`: Styður fyrsta stigs `NOT NULL`-skilyrði (`contype = 'n'`) í PostgreSQL 17+ ásamt `conenforced` og `conperiod`.
- `IndexMeta`: Geymir bíta úr vismunartjáningu, `nulls_not_distinct`, `INCLUDE`-dálka og netstöðu.
- `OrgMeta`: `timeout_ceiling` er yfirvald á efsta stigi stofnunarinnar, `max_conn` takmarkar fjölda tenginga stofnunarinnar (`0` þýðir engin takmörk), `require_tls` krefst TLS eftir stofnun.
- `DatabaseMeta`: Auk nafns gagnagrunns, eiganda og röðunarupplýsinga bætast `timeout_ceiling` og `max_conn` við; við
- `RoleMeta`: Geymt samkvæmt `(org_id, role_id)`, nafnagreyðsluyfirlestur `(org_id, name)`; inniheldur `scope`, `allowed_db_id`, vísir fyrir innskráningu og gagnagrunnsstofnun/rollustofnun/greiningar/afritun, `conn_limit`, `rolvaliduntil`, SCRAM-stöðvaramynd og `timeout_ceiling`. Ólíkar samtök geta hver um sig átt hluti með sömu nafni, t.d. `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Við ritskipun er staðfest að undirlag sé ekki breiðara en samtök; of markavottur skilar SQLSTATE `42501`, hluti með sama nafni í sömu samtökum skilar `42710`; stofnun og nafnbreyting tryggja eiginleika nafnagreyðsluyfirlests með ótilverusögn, eyðing og nafnbreyting halda nafnagreyðsluyfirlesti samstilltum.
- `TableMeta.tier_policy`: Hita- og kólatími og ritskipunarstefna, sjálfgefið `HOT_ONLY`.
- `DatabaseMeta`: Útfært með `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kóðun hefur aðeins eitt staðlað þétt snið: fastir kjarnavirkar síðan valfrjáls talmálsvist TLV-enda. Raðvirkar geyma samtíð bæði tölfræðilega `*Array` og `AnyArray + elem_type` tákn; `elem_type` með glaukri hringferð.
- Allar samsettar ritskipanir klára lesstaðfestingu og framritun innan þess sama `start_ts`; `register_table` skráður upplifaða ógildunarmerkjastöðu áður en ritskipun, og endurgildir gjaldskrá eftir uppgjörun samkvæmt fræsku.
