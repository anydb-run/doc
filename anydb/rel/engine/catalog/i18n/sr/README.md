# anydb_catalog

Неограничени `u64` директоријуми, једноколосечни физички распоред `phys_table_id` и неважење на нивоу милисекунди у anydb-у.

Четироструки простор имена `OrgId -> DatabaseId -> SchemaId -> TableId` нема горњу границу; метподаци се чувају у резервисаним системским табелама чији је `phys_table_id` у опсегу `1..=1023`. Појединачни објекти преписују се по потреби, а подаци стално у меморији зависе искључиво од броја врућих табела.


## Коришћење

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Глобалне ознаке уједињено додељује `anydb_autoid::SysIdAllocator`, па слој директоријума више не држи локални додељивач.

## Интерфејс

### Простор имена и системске табеле

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: редови за појединачно преписивање, организовани по `(org, database, schema, table)`.
- `SYS_META_OID`: обрнута трага `(org, database, oid) -> obj_key`; опсег `1..=16383` фиксно је резервисан за уграђене покретне објекте, док кориснички објекти почињу од `16384`.
- Опсег CDC метподатака је `[SYS_META_DB, 64)` и обухвата базе, шеме, објекте, обрнуте OID-ове, табеле улога и системске табеле организација; `meta_stream_range` користи деветбајтни префикс табеле као границу и истовремено покрива простор редова `_r` и простор индекса `_i`.
- Координационе табеле налазе се у `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; често коришћен је `SYS_SSI_EPOCH=72`. Ниједна од њих не улази у CDC ток метподатака.
- Системски део ван CDC-а је `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` покрива цео опсег, а кодирање и декодирање кључева завршава се са `org_id_be || db_id_be || ... || node_id`, што омогућава ажурирање по чвору без закључавања.
- `SYS_AUTOID`: ниво воде прозора за аутоматско повећавање, са кључем `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` задају прецизан опсег за чишћење по организацији.
- `SYS_GC_LEASE`: закуп сваког координатора GC-а за сваки Keyspace. Носилац је јединствена 128-битна ознака процеса, а време истека узима се из физичких милисекунди PD TSO-а; `Catalog::acquire_gc_lease` користи исти `start_ts` за читање, процену истека и CAS упис; при одсуству редова покреће се `Assertion::NotExist`.
- `SYS_NODE_LEASE`: хеартбит чвора, који бележи број чвора, носиоца закупа, примењену верзију шеме и `start_ts` најстарије активне трансакције.

Све системске табеле прате образац `b't' || encode_i64(id) || b"_r"` и могу непосредно користити TiKV трансакције, Row v2 и CDC. Слој директоријума и слој аутоматског повећавања деле исто језгро достављања: када је распоред у једној области и број кључева не прелази горњу границу, покушава се једнофазно достављање; погодак `already_committed_ts` одмах успева; док је једнофазно достављање нерешено, чита се само стање примарног кључа; након уласка у другу фазу више се не шаљу повлачења за споредне кључеве.

### Једноколосечни физички распоред `phys_table_id`

- Физичке табеле, шеме, прикази, секвенце, OID-ови, бројеви редова, GIN бројеви докумената, бројеви GC задатака и бројеви DDL послова уједињено се додељују помоћу безстања монотоног прозора из `anydb_autoid`; сви рачунарски чворови деле исти ред нивоа воде.

### Кеш и неважење

- `BoundedLru`: слотови `hio_slab::Slab` уз инвазивну двоструко повезану листу; погодак, уметање и избацивање имају сложеност O(1); табела слотова и индекси расту по потреби, а при враћању слободног простора урезују се и ослобађају контејнери.
- `CatalogCache` чува `Rc<TableMeta>` и проширења дијалекта; погодак не захтева копирање; `get_cached` директно враћа заједничку ставку.
- `CatalogInvalidation`: порука типа `Copy` која садржи само пет `u64` вредности, може се ширити преко `hio` мреже међу језгрима; `table_id == 0` означава чишћење целокупног кеша, док остале вредности избацивају само циљну табелу. `apply_invalidation` само позајмљује `&self`.
- `MetaStream::invalidation`: пројектује CDC догађаје из деветбајтног опсега метподатака у поруке о неважењу; кључеве који нису метподаци прескаче без алокације.

### Модел метподатака

- `ColumnMeta`: `col_id >= 1`; `default_val` подржава нулто преписивање додатака колона у Row v2, док `attgenerated` разликује обичне, чуване генерисане и виртуелне генерисане колоне.
- `ConstraintMeta`: podržava prvoklasna `NOT NULL` ograničenja u PostgreSQL 17+ (`contype = 'n'`) kao i `conenforced` i `conperiod`.
- `IndexMeta`: čuva bajtovski zapis izraza redosleda, `nulls_not_distinct`, kolone `INCLUDE` i online status.
- `OrgMeta`: `timeout_ceiling` predstavlja vrhovni limit na nivou organizacije, `max_conn` ograničava broj konekcija organizacije (`0` = neograničeno), `require_tls` nameće TLS na nivou organizacije.
- `DatabaseMeta`: pored naziva baze, vlasnika i informacija o poretku, dodaju se `timeout_ceiling` i `max_conn`; pri pisanju ne sme biti opušteniji od organizaciji kojoj pripada.
- `RoleMeta`: čuva se po ključu `(org_id, role_id)`, indeks naziva se gradi po `(org_id, name)`; uključuje `scope`, `allowed_db_id`, oznake za prijavu i kreiranje baze/role/auditing/replikaciju, `conn_limit`, `rolvaliduntil`, SCRAM verifikator i `timeout_ceiling`. Različite organizacije mogu posedovati role sa istim imenima (`app`, `readonly` itd.).
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: pri pisanju proveri se da podnivo ne bude opušteniji od organizacije; prekoračenje vraća SQLSTATE `42501`, uloga sa istim imenom u istoj organizaciji vraća `42710`; kreiranje i preimenovanje garantuju jedinstvenost indeksa naziva pretpostavkom ne-postojanja, brisanje i preimenovanje sinhrono održavaju indeks naziva.
- `TableMeta.tier_policy`: politika hladnog i toplog sloja i strategija pisanja, podrazumevano `HOT_ONLY`.
- `DatabaseMeta`: dopunjeni su `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodiranje poseduje samo jedan normativni kompaktan format: fiksna jezgra polja za kojom sledi opcioni dijalekatski TLV rep. Kolone polja zadržavaju istovremeno i konkretnu `*Array` i `AnyArray + elem_type` reprezentaciju, pri čemu `elem_type` prolazi bezgubitno kodiranje i dekodiranje.
- Sve kompozitne operacije pisanja završavaju čitanje, proveri i predpisanje unutar istog `start_ts`; `register_table` pre pisanja beleži posmatrani nivo nevaženja, a posle commit-a nadopunjuje keš prema svežini.
