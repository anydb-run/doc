# anydb_catalog

Catalog `u64` anfeidreddol anydb, trefliad ffisegol un trac `phys_table_id` a diddymu ar lefel milieid.

Nid oes uchaf swyddogol ar system enwi pedwar lefel `OrgId -> DatabaseId -> SchemaId -> TableId`; cadir metadeg mewn tablau system gadwraidd lle mae `phys_table_id` rhwng `1..=1023`, ceisir gwrthryc unigol wrth anghen, ac mae cefndal mewn cefnfor yn dibynnu ar nifer y tablau poeth yn unig.


## Defnydd

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Pennir adnabodydd cyffredinol yn unffurf drwy `anydb_autoid::SysIdAllocator`, nid yw haen y catalog yn dal prydwr lleol eto.

## Rhyngwyneb

### System enwi a thrablau system

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: trefnu rhesi holi pwynt yn ôl `(org, database, schema, table)`.
- `SYS_META_OID`: chwiliad gwrthgwyllt `(org, database, oid) -> obj_key`; gadewyd `1..=16383` yn sefydlog i wrthrychion camdan mewnol, mae gwrthrychion defnyddwr yn dechrau o `16384`.
- Ystafell metadeg CDC yw `[SYS_META_DB, 64)`, gan gynnwys databasau, moddau, gwrthrychion, gwrth-OID, tablau ról a thrablau system sefydliad; mae `meta_stream_range` yn defnyddio blaenoriau tabl nawch degun o letrau fel ffin, gan gorchwynn _r_ gofod rhesi a `_i` gofod arweinydd.
- Tablau cydlynu mewn `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` cyfradd uchel. Nid yw rhannu ohonynt yn mynd i mewn i llif metadeg CDC.
- Rhanbarth system heb CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` yn gorchwynn y parth gyfan, mae codio/godi allwedd yn gorffen gyda `org_id_be || db_id_be || ... || node_id`, gan gefnogaud diweddaru heb glo i bob crae.
- `SYS_AUTOID`: marc dŵr ffenestr gynnyddol, mae'r allwedd yn `(org, database, seq)`; mae `autoid_org_prefix` / `autoid_org_end` yn rhoi parth glanhau uniongyrchol ar gyfer pob sefydliad.
- `SYS_GC_LEASE`: pryd cyddalydd GC pob Byd Allwedd. Mae'r prydwr yn adnabod proses unigol 128-bit, mae amser gwannu yn cymryd milieid ffisegol PD TSO; mae `Catalog::acquire_gc_lease` yn dilyn yr un `start_ts` i gorffen darllen, penderfyniad gwannu a gysylltu CAS, mae rhes absennol yn mynd trwy `Assertion::NotExist`.
- `SYS_NODE_LEASE`: pic crae, yn cofnodi rhif y crae, prydwr y pryd, fersiwn modd a ddefnyddir ac `start_ts` yr hynodd diweddaraf.

Mae pob tabl system yn dilyn `b't' || encode_i64(id) || b"_r"`, ac fe ellir defnyddio transactionau TiKV, Row v2 a CDC yn uniongyrchol. Mae'r catalog a haen gynnyddu yn rhannu'r un crae cyflwyno: pan fo un rhanbarth a nifer yr allweddau ar neu is na'r swyddogol, ceisiaf gyflwyno un cam; pryd `already_committed_ts` cyrraedd, llwyddiant uniongyrchol; pan fo'r cam cyntaf heb benderfynu, ymchwilio statws yr allwedd bennaf yn darllen yn unig; ar ddechrau'r ail gam, nid yw atgynhesu yn cael ei anfon at allweddau ail.

### Trefliad ffisegol un trac `phys_table_id`

- Tablau ffisegol, moddau, golygfae, dilyniann, OID, rhifau rhesi, rhifau dogfen GIN, rhifau tasg GC a rhifau gwaith DDL wedi'u pennu yn unffurf gan ffenestr gynyddol heb statws `anydb_autoid`, mae pob crae cyfrifiadu'n rhannu'r un rhes marc dŵr.

### Cysg a diddymu

- `BoundedLru`: safle `hio_slab::Slab` gyda rhestr ddwy-wthreol ynghrwn, llwyddiant, mewnosod a gollwng i gyd O(1); mae'r tabl safleoedd a'r arweinydd yn tyfu yn ôl anghen, pryd adferu gwag, tanniad a rhyddhau'r cyflenwi.
- `CatalogCache` yn cadw `Rc<TableMeta>` a chynnydd iaith, llwyddiant copi sero; `get_cached` yn dychwelyd eitem rhannol yn uniongyrchol.
- `CatalogInvalidation`: neges `Copy` sy'n cynnwys pum `u64` yn unig, gellir ei gwasgannu rhwng crae drwy rhwyd `hio`; `table_id == 0` yn golygu clirio'r cysg gyfan, mae'r gorwg yn gollwng y tabl targed yn unig. Mae `apply_invalidation` yn brynu `&self` yn unig.
- `MetaStream::invalidation`: taflun digwyddiadau CDC yn y parth metadeg nawch degun o letrau i negeseun diddymu, mae allweddau heb metadeg yn cael eu heidio heb allokeiddio.

### Model metadeg

- `ColumnMeta`: `col_id >= 1`, mae `default_val` yn cefnogi colofn cwcio Row v2 copi sero, mae `attgenerated` yn gwahaniaethu colofnau arferol, gennu cadw a gennu rhith.
- `ConstraintMeta`：yn cefnogi cyfyngiadau `NOT NULL` o'r radd cyntaf ar gyfer PostgreSQL 17+（`contype = 'n'`）a `conenforced`、`conperiod`。
- `IndexMeta`：yn cadw bythrau mynegion trefn、`nulls_not_distinct`、colofnau `INCLUDE` a sefyllfa ar-lein。
- `OrgMeta`：`timeout_ceiling` yw'r awdurdod ar lefel uchaf y sefydliad，`max_conn` yn cyfyngu nifer cysylltiadau'r sefydliad（`0` am ddim cyfyngiadau），`require_tls` yn gorfodi TLS yn ôl y sefydliad。
- `DatabaseMeta`：yn ogystal ag enw'r bwsdata、y perchenno a gwybodaeth trefnu，mae `timeout_ceiling` a `max_conn` wedi eu hychwanegu，ni all fod yn lled na'r sefydliad rhiant ar ysgrifennu。
- `RoleMeta`：yn cael ei storio yn ôl `(org_id, role_id)`、myfiad enw ar `(org_id, name)`；mae'n cynnwys `scope`、`allowed_db_id`、flagiau mewngofnodi a chreu bwsdata / creu rol / hysbysebu / atgynhyrchu、`conn_limit`、`rolvaliduntil`、rhannydd dilysu SCRAM a `timeout_ceiling`。Gall sefydliadau gwahanol feddwn ar eu `app`、`readonly` a rhollau eraill â'r un enw。
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：ar ysgrifennu，yn dilysu nad yw'r lefel is na'r sefydliad yn lled；adychwediad y tu allan i'r ffiniau yn dychwelyd SQLSTATE `42501`，rol yr un enw yn yr un sefydliad yn dychwelyd `42710`；creu a ail-enwi drwy ddatguddiad nad yw'n bodoli i sicrhau unigrwydd myfiad enw，dileu a ail-enwi yn cadw myfiad enw'n gyson。
- `TableMeta.tier_policy`：haenau poeth oer a stratega ysgrifennu，rhagosod `HOT_ONLY`。
- `DatabaseMeta`：yn cwblhau `db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`。
- Mae un ffurf gyfannol compact i'r godi yn unig：meysiau craidd sefydlog yn dilyn gan gynffon TLV amryliw delfinol。Mae colofnau araebed yn cadw'r ddau gynrychiolaeth `*Array` benodol a `AnyArray + elem_type`，mae `elem_type` yn gylchddro heb golli。
- Mae pob gweithrediad ysgrifennu cyfunol yn cwblhau dilysu darllen a chyn-ysgrifennu yn y `start_ts` cyfryw；mae `register_table` yn gofnodi'r dŵr-lefel annilysu a welwyd cyn ysgrifennu，yn llenwi'r cylechyn yn ôl fresrwydd ar ôl cymeradwyo。
