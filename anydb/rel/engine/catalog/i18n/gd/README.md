# anydb_catalog

Bù-ìre `u64` gun chrìoch aig anydb, suidheachadh corporra aon-shlighe `phys_table_id` is dì-cheadachadh ann am mìle-dhiog.

Chan eil crìoch aig an raon-ainmichaidh ceithir-ìre `OrgId -> DatabaseId -> SchemaId -> TableId`; tha am meata-dàta anns na clàran-siostam glèidhte far a bheil `phys_table_id` = `1..=1023`, lorgaichte fa-leth a rèir feum, agus chan eil an t-stòras-còmhnaidh ann an cuimhne an urra ach ri àireamh nan clàran teth.


## Cleachdadh

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Tha gach comharra-shaoghal air a shònrachadh gu h-aon-ghnèitheach le `anydb_autoid::SysIdAllocator`, agus chan eil an t-sreath-stiùiridh a' cumail luchd-sònrachaidh-ionadail tuilleadh.

## Eadar-aghaidh

### Raon-ainmichaidh agus clàran-siostam

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: thathar a' cur nan loidhnichean-lorg fa-leth an òrdugh a rèir `(org, database, schema, table)`.
- `SYS_META_OID`: lorg-air-ais `(org, database, oid) -> obj_key`; tha `1..=16383` air a ghleidheadh gu seasmhach do nith-èirigh togte, agus bidh nith-èireach-luchd-cleachdaidh a' tòiseachadh aig `16384`.
- Tha raon-meata-dàta CDC ann an `[SYS_META_DB, 64)`, a' gabhail a-steach clàran, sgeamaidhean, nithichean, OID air ais, clàran-phàrtaidhean is clàran-siostam-eagrachaidh; cleachdaidh `meta_stream_range` ro-làimh-chlàir naoi-bhìodach mar chrìochan, agus còmhdaichidh e an dà chuid raon-loidhnichean `_r` is raon-clàraichean `_i`.
- Tha na clàran-co-chòrdaidh ann an `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; agus `SYS_SSI_EPOCH=72` a thathar a' cleachdadh gu tric. Chan eil gin dhiubh a' dol a-steach do shruth-meata-dàta CDC.
- Raon-siostam nach eil an urra ri CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; tha `is_system_key` a' còmhdach an raon gu lèir, agus crìochnaichidh de-chòdachadh is còdachadh nan iuchraichean le `org_id_be || db_id_be || ... || node_id`, a' toirt taic do ùrachaidhean gun ghlas a rèir nòid.
- `SYS_AUTOID`: ìre-uisge uinneig-àrdachaidh fèin, le iuchair `(org, database, seq)`; bheir `autoid_org_prefix` / `autoid_org_end` seachad an raon mionaideach airson glanadh a rèir eagrachaidh.
- `SYS_GC_LEASE`: cùmhnant-fàsta airson co-òrdanaiche GC gach Keyspace. Is e comharra-shaoghal-proiseis 128-bit a th' anns an neach-cumail, agus thèid an t-àm-expireachaidh a ghabhail à mìle-dhiog fiosaigeach PD TSO; cleachdaidh `Catalog::acquire_gc_lease` an aon `start_ts` airson leughadh, dearbhadh-expireachaidh is sgrìobhadh-CAS a choileanadh, agus ma tha nì a dhìth, thèid `Assertion::NotExist` a chur air bhog.
- `SYS_NODE_LEASE`: cridhe-nòid, a chlàras àireamh an nòid, neach-cumail a' chùmhnaint-fàsta, an tionndadh-sgeama a chaidh a chur an gnìomh is `start_ts` gnìomhachais-làn as sine.

Tha gach clàr-siostam a' leantainn `b't' || encode_i64(id) || b"_r"`, agus faodar gnìomhan TiKV, Row v2 is CDC a chleachdadh gu dìreach. Tha an stiùireadh is an t-sreath-àrdachaidh fèin a' co-roinn an aon chridhe-cùirte: nuair a tha aon roinn ann agus nach eil àireamh nan iuchraichean a' dol thairis air a' chrìoch, feuchaidh e ri cùirt aon-ìre; ma nochdas `already_committed_ts`, soirbhichidh e sa bhad; ma tha an aon-ìre fhathast fosgailte, thèid staid a' phrìomh-iuchair a sgrùdadh le leughadh-sgrùdaidh a-mhàin; às dèidh ruighinn an dàrna ìre, cha tèid ath-ghleusadh a chur a-mach do na fo-iuchraichean tuilleadh.

### Suidheachadh corporra aon-shlighe `phys_table_id`

- Tha clàran corporra, sgeamaidhean, seallaidhean, sreathan, OID, àireamhan-loidhne, àireamhan-sgrìobhainn GIN, àireamhan-gnìomh GC is àireamhan-obra DDL air an sònrachadh gu h-aon-ghnèitheach le uinneag-mhonotonaigeach gun staid `anydb_autoid`; co-roinneas a h-uile nòid-coimpiutair an aon loidhne-ìre-uisge.

### Stòras-còmhnaidh is dì-cheadachadh

- `BoundedLru`: slotaichean `hio_slab::Slab` còmhla ri lìonraidh-dùbailte-ionnsaigheach; buillean, cur-a-steach is cur-a-mach uile O(1); fàsaidh clàr-slotaichean is clàraiche a rèir feum, agus nuair a thèid a ghlanadh nuair a tha e falamh, sàraichidh e is leighe e an comharra ma sgaoil.
- A' gleidheadh `Rc<TableMeta>` is leudachaidhean-canonais `CatalogCache`, gun aon chòip nuair a bhios buil ann; bheir `get_cached` an nì-co-roinnte dhìreach.
- `CatalogInvalidation`: teachdaireachd-`Copy` aig a bheil dìreach còig `u64`, a ghabhas a sgaoileadh thar chridheachan tro mesh-`hio`; ma tha `table_id == 0`, glanaidh e an stòras-còmhnaidh gu lèir; air neo, cuiridh e a-mhàin am clàr-targaid a-mach. Chan eil `apply_invalidation` ach a' gabhail `&self` mar iasaid.
- `MetaStream::invalidation`: tarraingidh e tachartasan-CDC taobh a-staigh raon-meata-dàta naoi-bhìodach gu teachdaireachdan-dì-cheadachaidh, le iuchraichean-nach-eil-meata-dàta gan leigeil seachad gun chosgais.

### Modal-meata-dàta

- `ColumnMeta`: `col_id >= 1`, tha `default_val` a' toirt taic do cholbhan-ùra gun ath-sgrìobhadh ann an Row v2, agus bidh `attgenerated` a' dèanamh eadar-dhealachadh eadar colbhan-àbhaisteach, colbhan-stòraichte-a-chaidh-a-ghineadh is colbhan-fìor-ghineach.
- `ConstraintMeta`: Taic airson còmhlan `NOT NULL` ciad-chlasaich aig PostgreSQL 17+ (`contype = 'n'`) is `conenforced`, `conperiod`.
- `IndexMeta`: A' stòradh bhiotaan an abairt-àireimh, `nulls_not_distinct`, columan `INCLUDE` is inbhe an loidhne.
- `OrgMeta`: 'S e `timeout_ceiling` an cumhachd as àirde aig ìre na buidhne; `max_conn` a' cur crìoch air àireamh ceanglachan na buidhne (`0` = gun chrìoch); `require_tls` a' cur an gnìomh TLS a-rèir na buidhne.
- `DatabaseMeta`: A bharrachd air ainm na bùidhneag, sealbhair is fiosrachadh òrdachaidh, chaidh `timeout_ceiling` is `max_conn` a chur ris; chan fhaodar an sgrìobhadh a bhreacanadh nas fhaide na am buidhne a bha e a' buntainn ris.
- `RoleMeta`: A' stòradh a-rèir `(org_id, role_id)`, le inns-ainm air `(org_id, name)`; a' gabhail a-steach `scope`, `allowed_db_id`, comharran log-a-steach is cruthachadh bùidhneag/rola/anailseachd/ciùbair, `conn_limit`, `rolvaliduntil`, fo-thìr SCRAM is `timeout_ceiling`. Faodaidh buidhnean eile bhith a' cumail rolan nan ainmean `app`, `readonly` msaa.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: A' dearbhadh gun tig an ìre-shìos fo ùmha na buidhne; a' tilgeil SQLSTATE `42501` air briseadh crìochan, `42710` air aon rud ainm aig rol san aon bhuidhne; a' gabhail dhi a dh'fhaighinn gun robh an t-ainm ann mu thràth gus an t-inns-ainm aonach a dhearbhadh, a' cumail an t-inns-ainm co-ionann ri toirt air falbh is ath-ainmeachadh.
- `TableMeta.tier_policy`: Poileas cinn-làmh teth/fochail is sgrìobhaidh, àbhaist `HOT_ONLY`.
- `DatabaseMeta`: A' cur ris `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Tha aon fhoirm ghoirid ann airson codadh: raointean cridhe sgiatha le crìoch TLV tagaichean. A' cumail an dà shuidheachadh `*Array` sòlasaich is `AnyArray + elem_type` air columan arraigeach, `elem_type` gun chall anns an turas-fanais.
- A' crìochadh gach gnìomh-sgrìobhaidh iomlan anns an aon `start_ts`: leughadh-dearbhadh is ro-shgrìobhadh; `register_table` a' toirt sgrìobhadh a bha an ìre-fanais a chaidh a bhith a' faicinn mus do sgrìobh, a' cur air ais an t-seusan a rèir ùrachd an dèidh tasgadh.
