# anydb_catalog

anydb bezgalīgais `u64` direktorijs, vienas sliedes fiziskais izkārtojums `phys_table_id` un milisekunžu līmeņa derīguma termiņa beigas.

Četru līmeņu nosaukumu telpa `OrgId -> DatabaseId -> SchemaId -> TableId` nav ar augšējo robežu; metadati tiek glabāti rezervētajās sistēmas tabulās ar `phys_table_id` no `1..=1023`. Atsevišķus objektus var meklēt pēc pieprasījuma, un pastāvīgā atmiņa ir atkarīga tikai no populāro tabulu skaita.


## Izmantošana

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Visus globālos identifikatorus vienoti piešķir `anydb_autoid::SysIdAllocator`; direktor

## Interfeiss

### Nosaukumu telpas un sistēmas tabulas

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: punktmeklēšanas rindas, organizētas pēc `(org, database, schema, table)`.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` apgriezta meklēšana; `1..=16383` fiksēti rezervēti iebūvētajām sāknēšanas objektām, lietotāja objekti sākas no `16384`.
- CDC metadatu diapazons ir `[SYS_META_DB, 64)`, ietver datu bāzes, shēmas, objektus, apgrieztos OID, lomu tabulas un organizācijas sistēmas tabulas; `meta_stream_range` izmanto devīnu baišu tabulas prefiksu kā robežu, vienlaikus segot `_r` rindu telpu un `_i` indeksu telpu.
- Saskaņošanas tabulas atrodas diapazonā `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; augstas frekvences `SYS_SSI_EPOCH=72`. Tās visas neiekļaujas CDC metadatu plūsmā.
- Ne-CDC sistēmas zona `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` sega visu diapazonu, atslēgu kodējums beidzas ar `org_id_be || db_id_be || ... || node_id`, atbalstot bezslēdzenes atjaunināšanu pēc mezcla.
- `SYS_AUTOID`: automātiskās inkrementēšanas loga ūdenszīme, atslēga ir `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` nosaka precīzu diapazonu tīrīšanai pēc organizācijas.
- `SYS_GC_LEASE`: GC koordinētāja līza katram Keyspace. Turētājs ir 128 bitu unikāls procesa identifikators, derīguma beigu laiks ņemts no PD TSO fiziskajām milisekundēm; `Catalog::acquire_gc_lease` ar to pašu `start_ts` pabeidz lasīšanu, derīguma pārbaudi un CAS rakstīšanu, trūkstošās rindas tiek apstrādātas ar `Assertion::NotExist`.
- `SYS_NODE_LEASE`: mezcla sirdssitiens, reģistrē mezcla numuru, līzas turētāju, piemēto shēmas versiju un vecāko aktīvās transakcijas `start_ts`.

Visas sistēmas tabulas atbilst `b't' || encode_i64(id) || b"_r"`, tieši izmantojot TiKV transakcijas, Row v2 un CDC. Kataloga un automātiskās inkrementēšanas slāņi koplieto to pašu apstiprināšanas kodolu: ja viena zona un atslēgu skaits neaizsniedz limitu, mēģina vienfāzes apstiprināšanu; saskaroties ar `already_committed_ts` tiek tieši apstiprināts; vienfāzes nenoteiktības gadījumā tiek izpētīta tikai primārās atslēgas statuss; ieejot otrajā fāzē, sekundārajām atslēgām vairs nesūta atpakaļgriešanu.

### Vienas sliedes fiziskais izkārtojums `phys_table_id`

- Fiziskās tabulas, shēmas, skati, secības, OID, rindu numuri, GIN dokumenta numuri, GC uzdevuma numuri un DDL darba numuri tiek vienoti piešķirti ar `anydb_autoid` bezstāvokļa monotonu logu, visi aprēķina mezgli koplieto to pašu ūdenszīmes rindu.

### Kešatmiņa un nevalidēšana

- `BoundedLru`: `hio_slab::Slab` slotiņi ar intruzīvu divkāršo saistīto sarakstu, trāpījums, ievietošana, izslēgšana – visi O(1); slotiņu tabula un indekss aug pēc prasmes, brīvās atpala laikā tiek samazināts un atbrīvots konteiners.
- `CatalogCache` saglabā `Rc<TableMeta>` un dialekta paplašinājumus, trāpījums bez kopēšanas; `get_cached` tieši atgriež kopīgo ierakstu.
- `CatalogInvalidation`: satur tikai piecus `u64` `Copy` ziņu, izplatāma starp kodoliem caur `hio` tīklu; `table_id == 0` nozīmē iztīrīt visu kešatmiņu, pārējie izslēdz tikai mērķa tabulu. `apply_invalidation` aizlielo tikai `&self`.
- `MetaStream::invalidation`: projekto devīnu baišu metadatu diapazona CDC notikumus par nevalidācijas ziņām, ne-metadatu atslēgas tiek izlaistas bez piešķiršanas.

### Metadatu modelis

- `ColumnMeta`: `col_id >= 1`, `default_val` atbalsta Row v2 nulles pārrakstīšanas kolonnu pievienošanu, `attgenerated` atšķir parasto, glabāto ģenerēto un virtuālo ģenerēto kolonnu.
- `ConstraintMeta`: atbalsta pirmā līmeņa `NOT NULL` ierobežojumus PostgreSQL 17+ (`contype = 'n'`) kā arī `conenforced` un `conperiod`.
- `IndexMeta`: saglabā indensa izteiksmes bajtus, `nulls_not_distinct`, `INCLUDE` kolonnas un tiešsaistes statusu.
- `OrgMeta`: `timeout_ceiling` ir organizācijas augšlīmeņa autoritāte, `max_conn` ierobežo organizācijas savienojumu skaitu (`0` nav ierobežojuma), `require_tls` piespiedu kārtā lieto TLS pēc organizācijas.
- `DatabaseMeta`: papildus datubāzes nosaukumam, īpašniekam un kārtošanas informācijai pievienoti `timeout_ceiling` un `max_conn`; rakstot tiem nedrīkst būt plašākiem par pārokošo organizāciju.
- `RoleMeta`: glabāts pēc `(org_id, role_id)`, vārda indekss izveidots pēc `(org_id, name)`; ietver `scope`, `allowed_db_id`, pieteikšanās un datubāzes/roles/audita/replikācijas veidošanas karoga, `conn_limit`, `rolvaliduntil`, SCRAM verifikators un `timeout_ceiling`. Atšķirīgas organizācijas var katrā no savām piederēt `app`, `readonly` un citām vienāda nosaukuma lomām.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: rakstot pārbauda, ka apakšslānis nav plašāks par organizāciju, pārsniegšanas gadījumā atgriež SQLSTATE `42501`, tā pašā organizācijā vienāda nosaukuma lomai atgriež `42710`; izveide un pārsaukšana ar neeksistences apgalvojumu garantē vārda indeksa unikālumu, dzēšana un pārsaukšana sinhroni uztur vārda indeksu.
- `TableMeta.tier_policy`: karstā/aukstā slāņošana un rakstīšanas stratēģija, noklusējuma `HOT_ONLY`.
- `DatabaseMeta`: papildināti `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodējumam ir tikai viens kanoniskais kompaktais formāts: fiksēti kodol-laiki, kam seko opcionāla dialekta TLV aste. Masīva kolonnā vienlaikus saglabā konkrētais `*Array` un `AnyArray + elem_type` divi reprezentes; `elem_type` apstrādāts bez zudumiem abpusēji.
- Visi saliktie rakstīšanas darījumi pārraksta validāciju un priekšrakstīšanu pabeidz vienā `start_ts` ietvarā; `register_table` pirms rakstīšanas reģistrē novēroto derīguma līmeni, pēc apstiprināšanas atjauno kešu saskaņā ar svaigumu.
