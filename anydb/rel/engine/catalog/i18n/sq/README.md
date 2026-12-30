# anydb_catalog

Katalogu i paufunduar `u64` i anydb, shpërndarja fizike një-kalim `phys_table_id` dhe pavlefësimi me saktësi milisekonde.

Hapësira emëruese katërshekullore `OrgId -> DatabaseId -> SchemaId -> TableId` pa kufi; metadatat ruhen në tabela sisteme rezervuar me `phys_table_id` nga `1..=1023`, pyetje pike për objekte të vetme sipas kërkesës; prezenca në kujtesë varet vetëm nga numri i tabelave të nxehta.


## Përdorimi

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Identifikatorët globalë ndahen uniformisht nga `anydb_autoid::SysIdAllocator`; shtresa e katalogut nuk mban më ndarës lokal.

## Interfaqet

### Hapësirat emëruese dhe tabelat sisteme

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: rreshtat e pyetjeve pike strukturohen sipas `(org, database, schema, table)`.
- `SYS_META_OID`: kërkim i anasjelltë `(org, database, oid) -> obj_key`; `1..=16383` janë të fiksuar për objektet e ngarkuara, objektet e përdoruesit fillojnë nga `16384`.
- Intervalli i metadaten CDC është `[SYS_META_DB, 64)`, përfshin bazat, skematat, objektet, OID-et e anasjellta, tabelat e rolave dhe tabelat sisteme të organizacionit; `meta_stream_range` përdor paraqitjen me nëntë bajte si kufi, duke mbuluar njëkohësisht hapësirën e rreshtave `_r` dhe hapësirën e indeksëve `_i`.
- Tabelat e koordinimit gjenden në `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` me frekuencë të lartë. Asnjëra prej tyre nuk hyn në flushtin e metadaten CDC.
- Zona e jashtë-CDC sisteme `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` e mban të gjithë zonën, kodimi dhe dekodimi i çelave mbaron me `org_id_be || db_id_be || ... || node_id`, mbështet përditësim pa gjurmim sipas nyje.
- `SYS_AUTOID`: ujsa e dritares së rritjes automatike, çelasi është `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` japin intervallin e saktë për pastrim sipas organizacioni.
- `SYS_GC_LEASE`: leja për çdo koordinues GC të Keyspace. Mbajtësi është identifikues i vetëm procesi me 128 bite, e mprehur merr milisekondat fizike të PD TSO; `Catalog::acquire_gc_lease` përdor të njëjtën `start_ts` për lexim, vlerësim të mbarueshmërisë dhe shkrim CAS; rreshti mbarues ndjek `Assertion::NotExist`.
- `SYS_NODE_LEASE`: zemër nyjeje, regjistron numrin e nyje, mbajtësin e lejes, versionin e skemës së aplikuar dhe `start_ts` të transaksionit më të vjetër aktiv.

Të gjitha tabelat sisteme ndjekin `b't' || encode_i64(id) || b"_r"`, mund të përdorin direkt TiKV transaksionet, Row v2 dhe CDC. Katalogu dhe shtresa e rritjes automatike përdorin të njëjtën bërës dërgimi: kur është një zonë dhe numri i çelave nuk e tejkalon kufirin, provon dërgim me një fazë; goditja në `already_committed_ts` kalon direkt; kur një faza është e paqartë, lexon vetëm gjendjen e çelast kryesor; pas hyrjes në fazën e dytë, nuk dërgon më zbardhje për çelatë kufitar.

### Shpërndarja fizike një-kalim `phys_table_id`

- Tabelat fizike, skematat, pamjet, sekuencat, OID-et, numrat e rreshtave, numrat e dokumenteve GIN, numrat e detyrave GC dhe numrat e detyrave DDL ndahen uniformisht nga dritare monotone pa gjendje e `anydb_autoid`, të gjitha nyjet llogarese shfrytëzojnë të njëjtën rresht ujor.

### Kryesuarit dhe pavlefësimi

- `BoundedLru`: `hio_slab::Slab` vend me lidhje dyfish e pavarur, goditja, vendosja dhe eliminimi janë O(1); tabela e vendeve dhe indeksi rriten sipas kërkesës, gjatë rikthimit të lirisë reduktohet dhe çlihet enë.
- `CatalogCache` ruan `Rc<TableMeta>` dhe zgjerime dialekti, goditja pa kopjim; `get_cached` kthen direkt hyrjen e përbashkët.
- `CatalogInvalidation`: mesazh `Copy` me vetëm pesë `u64`, mund të transmetohet me `hio` mesh nëpër bërës; `table_id == 0` nënkupton zhdukjen e tërë kryesuar, të tjerat eliminohen vetëm tabela e synuar. `apply_invalidation` merr vetëm `&self`.
- `MetaStream::invalidation`: projeron ngjarjet CDC brenda intervalit të metadaten me nëntë bajte si mesazhe pavlefësimi, çelatë jo-metadate shkojnë pa shpenzim.

### Modeli i metadaten

- `ColumnMeta`: `col_id >= 1`, `default_val` mbështet plotësim kolonash me Row v2 pa rishkrim, `attgenerated` dallon kolonat e zakonshme, të llogaritura me ruajtje dhe të llogaritura virtuale.
- `ConstraintMeta`: mbështet kufizimet parësore `NOT NULL` të PostgreSQL 17+ (`contype = 'n'`) si dhe `conenforced`, `conperiod`.
- `IndexMeta`: ruaj byte-et e shprehjes së rendit, `nulls_not_distinct`, kolonat `INCLUDE` dhe gjendjen në linjë.
- `OrgMeta`: `timeout_ceiling` është autoriteti kryesor në nivelin më të lartë të organizatës, `max_conn` kufizon numrin e lidhjeve të organizatës (`0` do të thotë pa kufizim), `require_tls` e detyron TLS sipas organizatës.
- `DatabaseMeta`: përveç emrit të bazës, pronësit dhe informacionit të renditjes, shtohen `timeout_ceiling` dhe `max_conn`; gjatë shkrimit vlerat nuk duhet të jenë më të gjerë se ato të organizatës së përkatshme.
- `RoleMeta`: ruhen sipas `(org_id, role_id)`, indeksi i emrit ndrihet me `(org_id, name)`; përmban `scope`, `allowed_db_id`, shenjat për hyrje dhe krijim bazes/krijim roli/auditim/rezistim, `conn_limit`, `rolvaliduntil`, nënbashkimet SCRAM dhe `timeout_ceiling`. Organizatat e ndryshme mund të kenë secila role me të njëjtin emër, si `app`, `readonly` etj.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: gjatë shkrimit verifikohet se shtresa nënshtruese nuk është më e gjerë se organizata; tejkalimi i kufijve kthen SQLSTATE `42501`, roli me të njëjtin emër në organizatën e njëjtë kthen `42710`; krijimi dhe ndryshimi i emrit e garantojnë unicitetin e indeksit të emrit me përpallje joeksistence, ndërsa fshirja dhe ndryshimi i emrit e mirëmbajnë sinkronisht indeksen e emrit.
- `TableMeta.tier_policy`: politika e ndarjes hot/cold dhe e shkrimit, parazgjedhja është `HOT_ONLY`.
- `DatabaseMeta`: plotësohen `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodimi ka vetëm një format normativ të ngushtë: fushat e fiksura të bazuara, të pasqaruara nga koka opcionale TLV e dialektës. Kolonat e vektorëve ruajnë njëkohësisht dy përfaqësime: `*Array` konkrete dhe `AnyArray + elem_type`, ku `elem_type` ka kalim pa humbje.
- Të gjitha operacionet e shkrimit të përbërë përfundojnë leximin-verifikimin dhe parashkrimin në të njëjtën `start_ts`; `register_table` para shkrimit regjistron nivelin e vjetërsisë së vërejtur, pas dërgimit ripopulon keshën sipas freskirjes.
