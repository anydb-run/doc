# anydb_catalog

Treoraíocht `u64` gan teorainn, leagan amach fisiciúil aon-rian `phys_table_id` agus neamhghnáthú ar leibhéal milliseicind in `anydb`.

Níl uasteorainn ar an spás ainmneach ceithre leibhéal `OrgId -> DatabaseId -> SchemaId -> TableId`. Stárasáiltear an mheitheolas sna tablaí córais choinníleda a bhfuil `phys_table_id` acu idir `1..=1023`. Déantar cuardach pointe ar réad amháin de réir mar is gá, agus ní bhraitheann an méid atá i gcónaí sa chuimhne ach ar líon na dtablaí teasa.


## Úsáid

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Comhordóitear gach sainaithní domhanda ag `anydb_autoid::SysIdAllocator`, agus ní choinníonn an leibhéal treoraíochta aon fhuascthaí áitiúla a thuilleadh.

## Comhéadan

### Spás ainmneach agus tablaí córais

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: eagraítear oirbhreacha an cuardaigh pointe de réir `(org, database, schema, table)`.
- `SYS_META_OID`: cuardach inbhéartach `(org, database, oid) -> obj_key`; coinnítear `1..=16383` go buan do réada tosaigh ionsuite, agus tosóidh réada úsáideora ag `16384`.
- Is é `[SYS_META_DB, 64)` an raon meitheadata CDC, agus cuimsíonn sé tablaí bunachar sonraí, scéimeanna, réada, OID inbhéartacha, tablaí rólanna agus tablaí córais eagraíochta. Úsáideann `meta_stream_range` réimse roimh ré tábla naoi mbíte mar theorainn, agus clúdaíonn sé spás oirbhreacha `_r` agus spás innéacsaithe `_i` araon.
- Tá na tablaí comhordaithe suite in `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; agus `SYS_SSI_EPOCH=72` ard-achainí. Ní théann aon cheann díobh isteach i sruth meitheadata CDC.
- Raon córais neamh-CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; clúdaíonn `is_system_key` an raon iomlán, agus críochnaíonn códú agus díchódú na gcumhachtan le `org_id_be || db_id_be || ... || node_id`, rud a ligeann d'athrú gan ghlas a bheith déanta de réir nóid.
- `SYS_AUTOID`: leibhéal uisce na fuinneoige uathmhéadaithe, agus is é `(org, database, seq)` an chumhacht; tugann `autoid_org_prefix` / `autoid_org_end` an raon bheacht chun glanadh a dhéanamh de réir eagraíochta.
- `SYS_GC_LEASE`: cíos gach comhordaitheora GC Keyspace. Is sainaithní neamhathraithe próisis 128 bhíte é an sealbhóir, agus glactar leis an am éagtha ó mhilleasoicind fhisiciúil PD TSO; úsáideann `Catalog::acquire_gc_lease` an `start_ts` céanna chun léamh, cinneadh neamhghnáthaithe agus scríbhneoireacht CAS a chur i gcrích, agus má tá sé ar iarraidh, cuirtear `Assertion::NotExist` i bhfeidhm.
- `SYS_NODE_LEASE`: croíthitim nóid, a thaifeadann uimhir an nóid, sealbhóir an chíos, an leagan scéime a cuireadh i bhfeidhm agus `start_ts` an trasdul ghníomhaigh is sine.

Leanann gach tábla córais `b't' || encode_i64(id) || b"_r"`, agus is féidir TiKV transactions, Row v2 agus CDC a úsáid go díreach. Comhroinneann an leibhéal treoraíochta agus an leibhéal uathmhéadaithe an chroí chéanna cur isteach: nuair nach bhfuil ach limistéar amháin i gceist agus nach sáraítear an t-uasteorainn cumhachtan, déantar iarracht cur isteach aonchéime a dhéanamh; má thiteann sé ar `already_committed_ts`, éiríonn sé go díreach; nuair atá an chéad chéim fós ar fionraí, déantar iniúchadh léamh-amháin ar stádas phríomhchumhacht; tar éis dul isteach sa dara céim, ní chuirtear aisfhillte i bhfeidhm ar chumhachtanna fo-thrácht a thuilleadh.

### Leagan amach fisiciúil aon-rian `phys_table_id`

- Comhroinneann na nóid ríomhaireachta uile an líne leibhéal uisce chéanna chun táblaí fisiciúla, scéimeanna, radhairc, seicheamh, OID, uimhreacha oirbhreacha, uimhreacha doiciméad GIN, uimhreacha tascanna GC agus uimhreacha oibreacha DDL a shannadh go monotonach gan staid; déantar iad go léir ag `anydb_autoid`.

### Stóráil i gcuimhne agus neamhghnáthú

- `BoundedLru`: slotaí `hio_slab::Slab` le slabhra dhá-threo ionsáiteach; tá buailte, cur isteach agus díbhaint go léir O(1); fásann an tábla slotaí agus an t-innéacs de réir mar is gá, agus nuair a dhícheanglaítear saoráidí, gearrtar agus scaoiltear na huirlisí.
- `CatalogCache`: stóráiltear `Rc<TableMeta>` agus síneadh dialect; nuair a bhuaileann sé, ní bhíonn aon chóipeáil ann; tugann `get_cached` an t-eintiteas comhroinnte ar ais go díreach.
- `CatalogInvalidation`: teachtaireacht `Copy` nach bhfuil inti ach cúig `u64`, agus is féidir í a scaipeadh trasna chroíthe trí mhaisc `hio`; ciallaíonn `table_id == 0` an stóráil i gcuimhne iomlán a ghlanadh, agus ciallaíonn luachanna eile an tábla spriocdhírithe a dhíbaint. Ní dhéanann `apply_invalidation` ach `&self` a iasacht.
- `MetaStream::invalidation`: tionscraítear teachtaireachtaí neamhghnáthaithe ó tharlaíochtaí CDC laistigh den raon meitheadata naoi mbíte; fágtar cumhachtanna nach meitheadata iad gan aon allocaíon a dhéanamh orthu.

### Samhail meitheadata

- `ColumnMeta`: `col_id >= 1`; tacaíonn `default_val` le colúin a chur leis gan aon athscríobh in Row v2; idirdhealaíonn `attgenerated` idir colúin ghnáth, colúin ghineadh stóráilte agus colúin ghineadh fíorúla.
- `ConstraintMeta`: tacaíonn sé le srianta `NOT NULL` den chéad chineál do PostgreSQL 17+ (`contype = 'n'`) chomh maith le `conenforced` agus `conperiod`.
- `IndexMeta`: áirítear bpleáin slonn ordú, `nulls_not_distinct`, colúin `INCLUDE` agus stádas ar líne.
- `OrgMeta`: is é `timeout_ceiling` an t-ábhar uachtarach ar an gclár eagraíochta, sriónn `max_conn` líon naisc an eagraíochta (`0` ciallaíon gan sriú), agus déanann `require_tls` ceisteacht ar TLS de réir eagraíochta.
- `DatabaseMeta`: os inion dá bhfuil ainm an bhaisiléin, an t-úinéir agus eolas oirdithe ann, cuirtear `timeout_ceiling` agus `max_conn` leis, agus ní mór gurb é an t-eagraíocht atá faoi a bheith níos leathna ag clúdach.
- `RoleMeta`: á stóráil de réir `(org_id, role_id)`, le hínéacs ainmne de réir `(org_id, name)`; áirítear `scope`, `allowed_db_id`, comharthaí logála agus bailiú/bunú ról/aiseacht/atáirgí, `conn_limit`, `rolvaliduntil`, scrúdúchán SCRAM agus `timeout_ceiling`. Is féidir le heagraíochtaí éagsúla a gcuid féin de róilí den áit chéanna a bhaint amach le hainmanna cosúil le `app` nó `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: scrúdáil ag clúdach nach mbeidh an leibhéal mac níos leathna ná an t-eagraíocht; maideal SQLSTATE `42501` nuair a bhaineann sé thar theorainneacha, `42710` do ról den áit chéanna sa chéad eagraíocht; úsáidtear ráta neamhshainiúil chun a bhaint amach go bhfuil an t-ínéacs ainmne uathúil, agus coinnítear an t-ínéacs ainmne ag an am céanna ag scriosadh nó athainmniú.
- `TableMeta.tier_policy`: polasaim leibhéalú teola/fhuara agus clúdach, le `HOT_ONLY` mar réamhrúin.
- `DatabaseMeta`: cuirtear `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` agus `ctype` leis.
- Níl ann ach formáid chaighdeánach dhromnaithe amháin don chódú: réimsí croí thábhachtacha le deireadh éigin TLV aonaid éigin. Coinníonn colúin earráidí an dá léiriú, `*Array` sonrach agus `AnyArray + elem_type`, agus `elem_type` gan ghéilleadh ar an gcúig shuíomh.
- Déanann gach oibríocht clúdaigh chomhphléachtach leictiúint agus léamh scrúdaithe laistigh den `start_ts` céanna; roimh chlogáil, clúdaíonn `register_table` leibhéal neamhéifeachtúil a chloisteáil, agus clogáil an tascachán le deis úir le deis nuachtaithe.
