# anydb_catalog

Kataloga bêdawî ya `u64` ya anydb, avahiya fizîkî ya yek-rêz `phys_table_id` û bêkarxistina di asta mîlîçirkeyan de.

Navbera çar-astî ya `OrgId -> DatabaseId -> SchemaId -> TableId` sînorê jorîn nîne; metadan di tabloyên pergalê yên veqetandî de têne hilanîn ku `phys_table_id`-ya wan `1..=1023` e. Objeyekê yekane li gorî daxwazê tê lêpirsîn, û bîra her dem-çalak tenê bi hejmara tabloyên germ ve girêdayî ye.


## Bikaranîn

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Nasnameyên global bi awayekî yekgirtî ji aliyê `anydb_autoid::SysIdAllocator` ve tên veqetandin; qata katalogê êdî veqetînerekî herêmî nahewîne.

## Navgîn

### Navber û tabloyên pergalê

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`: rêzên lêpirsîna yekane li gorî `(org, database, schema, table)` tên rêxistinkirin.
- `SYS_META_OID`: lêpirsîna berevajî ya `(org, database, oid) -> obj_key`; `1..=16383` bi sabît ji bo objeyên pêşeng ên hundirîn tên veqetandin, objeyên bikarhêneran ji `16384` dest pê dikin.
- Navbera metadana CDC `[SYS_META_DB, 64)` e, û database, schema, obje, OID-ya berevajî, tabloya rolan û tabloyên pergalê yên organîzasyonê dihewîne; `meta_stream_range` pêşgirê tabloyê ya neh-byteî wekî sînor bi kar tîne û hem valahiya rêzên `_r` û hem jî valahiya indeksên `_i` digire nav xwe.
- Tabloyên hevahengkirinê di `[64, 71]` de ne: `SYS_SCHEMA_VER=64`、`SYS_SCHEMA_DIFF=65`、`SYS_NODE_LEASE=66`、`SYS_DDL_LEASE=67`、`SYS_ADVISORY_LOCK=68`、`SYS_SUB_LEASE=69`、`SYS_CANCEL_SIGNAL=70`、`SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` jî bi frekansa bilind tê bikaranîn. Tu yek ji wan naeve herikîna metadana CDC.
- Qada pergalê ya ne-CDC `[128, 1024)`: `SYS_STATS=132`、`SYS_AUTOID=133`、`SYS_GC_TASK=134`、`SYS_HNSW_INTENT=135`、`SYS_USAGE_RAW_HOURLY=198`、`SYS_USAGE_DB_SUMMARY=201`、`SYS_USAGE_META_LEDGER=202`、`SYS_USAGE_USER_SUMMARY=203`、`SYS_USAGE_ORG_SUMMARY=204`、`SYS_USAGE_TABLE_END=205`; `is_system_key` tevahiya vê navberê digire nav xwe, kodkirin-vekodkirina mifteyan bi `org_id_be || db_id_be || ... || node_id` bi dawî dibe, û nûvekirina bêqeflê li gorî nodeyan piştgirî dike.
- `SYS_AUTOID`: asta avê ya pencereya xweberzêdekirinê ye; mifteya wê `(org, database, seq)` e; `autoid_org_prefix` / `autoid_org_end` navbera rast a paqijkirinê li gorî organîzasyonê diyar dikin.
- `SYS_GC_LEASE`: kirêya her hevahengkarê GC-ê yê Keyspace-ê ye. Xwediyê wê nasnameyeke bêhempa ya pêvajoyê ya 128-bitî ye, dema derbasbûnê jî bi mîlîçirkeyên fizîkî yên PD TSO tê girtin; `Catalog::acquire_gc_lease` bi heman `start_ts` xwendin, diyarkirina derbasbûnê û nivîsandina CAS pêk tîne; dema rêzek tune be, `Assertion::NotExist` tê xebitandin.
- `SYS_NODE_LEASE`: lêdana dilê nodeyê ye, hejmara nodeyê, xwediyê kirêyê, guhertoya schema ya sepandî û `start_ts`-ya kevnartirîn transaksiyona çalak tomar dike.

Hemû tabloyên pergalê şêwaza `b't' || encode_i64(id) || b"_r"` dişopînin û dikarin rasterast transaksiyonên TiKV, Row v2 û CDC bi kar bînin. Katalog û qata xweberzêdekirinê heman navenda şandinê parve dikin: dema tenê yek herêm hebe û hejmara mifteyan ji sînorê jorîn derbas nebe, şandina yek-qonaxî tê ceribandin; heke `already_committed_ts` were têkiliya bi wê, encam rasterast serkeftî ye; dema qonaxa yekem hîn neqediyaye, tenê rewşa mifteya sereke ji bo lêpirsîna ten-xwendinê tê kontrolkirin; piştî ketina qonaxa duyem, êdî ji bo mifteyên alî veqetandin nayê şandin.

### Avahiya fizîkî ya yek-rêz `phys_table_id`

- Tabloyên fizîkî, schema, dîtin, rêze, OID, hejmara rêzê, hejmara belgeyên GIN, hejmara peywirên GC û hejmara karên DDL hemû bi pencereya bêrewş û yekalî ya `anydb_autoid` ve tên veqetandin; hemû nodeyên hesabkirinê heman rêza asta avê parve dikin.

### Cache û bêkarxistin

- `BoundedLru`: şûnên `hio_slab::Slab` bi zincîreke du-alî ya navxweyî re têne girêdan; lêdana cacheê, zêdekirin û derxistin hemû O(1) in; tabloya şûnan û indeks li gorî daxwazê mezin dibin, û dema valahî tên vegerandin, konteyner tên kurtkirin û berdan.
- `CatalogCache` `Rc<TableMeta>` û berfirehkirinên dialektê hilberîne; di lêdana cacheê de tu kopîkirin nîne; `get_cached` rasterast ketina parvekirî vedigere.
- `CatalogInvalidation`: tenê peyameke `Copy` ya pênc `u64`-an dihewîne û dikare bi rêya tora `hio` di navbera navendan de bê belavkirin; `table_id == 0` bêkarxistina tevahiya cacheê diyar dike, yên din tenê tabloya hedefê ji cacheê derdixin. `apply_invalidation` tenê `&self` deyn dike.
- `MetaStream::invalidation`: bûyerên CDC yên di navbera metadana neh-byteî de wekî peyamên bêkarxistînê projeyî dike; mifteyên ku ne metadan in bêyî veqetandina çavkaniyan tên derbaskirin.

### Modela metadanê

- `ColumnMeta`: `col_id >= 1` e; `default_val` stûnên di Row v2 de bêyî nûnivîsandin tên temamkirin piştgirî dike, `attgenerated` jî stûnên asayî, stûnên hilberandî yên depokirî û stûnên hilberandî yên virtual ji hev cuda dike.
- `ConstraintMeta`: پشتگیری `NOT NULL`-ên li astê yekem di PostgreSQL 17+ de (`contype = 'n'`) û `conenforced` û `conperiod`.
- `IndexMeta`: byte'ên îfadeya rêzê, `nulls_not_distinct`, stûnên `INCLUDE` û rewşa serhêl diparêze.
- `OrgMeta`: `timeout_ceiling` destûra sereke ya rêxistinê li asta jorîn e, `max_conn` hejmara girêdanên rêxistinê sînordar dike (`0` bê sînor e), `require_tls` li gorî rêxistinê TLS'ê pêlî dike.
- `DatabaseMeta`: ji nav navê databasê, xwedî û agahiyên rêzkirinê, `timeout_ceiling` û `max_conn` zêdekirin; dema dinivîse nebe firejtir ji rêxistina xwe ya sereke.
- `RoleMeta`: bi `(org_id, role_id)` ve tê parastin, li ser `(org_id, name)` îndeksa navê tê avakirin; `scope`, `allowed_db_id`, nîşanên loginkirinê û danîna databas/rol/çavkanîn/replication, `conn_limit`, `rolvaliduntil`, vérifîkatûra SCRAM û `timeout_ceiling` dihewîne. Rêxistinên cuda dikarin rolek heman nav wek `app`, `readonly` hebûn.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: dema dinivîse kontrol dike ku asta jêrîn firejtir ji rêxistinê nabe, derketina ji sînorê ve SQLSTATE `42501` vedigere, rolek heman nav di heman rêxistinê de `42710` vedigere; çêkirin û navguherîn bi dîsartîya ne-hebûnê yektaîya îndeksa navê garantî dike, rakirin û navguherîn wekhev îndeksa navê diparêzin.
- `TableMeta.tier_policy`: rêxistina germ/sar û polîsîka nivîsînê, bingehîn `HOT_ONLY` e.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` temam dike.
- Kodkirin tenê formateke kompa ya normînek heye: piştî qadên navendî yên sabît, diheva TLV ya dialektê ya ne-pêwîst. Stûnên array hem nûneretiya `*Array` a taybet û hem jî `AnyArray + elem_type` diparêzin, `elem_type` bê windahî serê digere.
- Hemû operasyonên nivîsînê yên tevlihev di heman `start_ts` de kontrola xwendinê û pê-nivîsînê temam dike; `register_table` berî nivîsînê asta ne-çalakiyê ya dîtî tomar dike, piştî commitê bi tazeyî cache'ê dûv-digihîne.
