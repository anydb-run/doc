# anydb_catalog

Neomejen `u64` katalog anydb, enotirni fizikalni razpored `phys_table_id` in neveljavnjevanje v milisekundah.

Štiriravenjski imenski prostor `OrgId -> DatabaseId -> SchemaId -> TableId` nima zgornje meje, metapodatki so shranjeni v rezerviranih sistemskih tabelah s `phys_table_id` v območju `1..=1023`, točkovni poizvedbe za posamezne predmete se izvajajo po potrebi, stalna pomnilniška uporaba je odvisna le od števila toplih tabel.


## Uporaba

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globalni identifikatorji se povsem dodeljujejo prek `anydb_autoid::SysIdAllocator`, katalogski sloj ne drži več lokalnega dodeljevalnika.

## Vmesnik

### Imenski prostor in sistemske tabele

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: vrstice za točkovne poizvedbe, organizirane po `(org, database, schema, table)`.
- `SYS_META_OID`: obratna iskanja `(org, database, oid) -> obj_key`; `1..=16383` je fiksno pridržan vgrajenim samostartnim predmetom, uporabniški predmeti se začnejo pri `16384`.
- CDC območje metapodatkov je `[SYS_META_DB, 64)`, vključno s podatkovnimi bazami, shemami, predmeti, obratnimi OID, tabelo vlog in organizacijskimi sistemskimi tabelami; `meta_stream_range` uporablja devetbajtni tabelni predpona kot mejo in obsega tako vrstični prostor `_r` kot indeksni prostor `_i`.
- Usklajevalne tabele so v območju `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; pogosto uporabljana `SYS_SSI_EPOCH=72`. Nobena od njih ne vstopa v CDC tok metapodatkov.
- Necdc sistemsko območje `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` pokriva celo območje, kodiranje ključev se konča s `org_id_be || db_id_be || ... || node_id`, podpira posodabljanje brez zaklepa po vozlu.
- `SYS_AUTOID`: vodna gladina okna samodejnega pripoštevanja, ključ je `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` določita natančno območje za čiščenje po organizaciji.
- `SYS_GC_LEASE`: najem za vsakega koordinatorja GC prostora ključev. Držalec je enojni procesni identifikator v 128 bitih, potek je podan v fizikalnih milisekundah PD TSO; `Catalog::acquire_gc_lease` z istim `start_ts` opravi branje, preverjanje poteka in CAS pisanje, manjkajoča vrstica gre skozi `Assertion::NotExist`.
- `SYS_NODE_LEASE`: utrip vozla, beleži številko vozla, držatelja najema, uporabljeno različico sheme in `start_ts` najstarejše aktivne transakcije.

Vse sistemske tabele sledijo obliki `b't' || encode_i64(id) || b"_r"` in lahko neposredno uporabljajo TiKV transakcije, Row v2 in CDC. Katalog in sloj samodejnega pripoštevanja delita isto jedro oddaje: za eno samo regijo in število ključev v omejitvi se poskusi enofazna oddaja; zadetek na `already_committed_ts` pomeni neposredno uspeh; v enofaznem neodločenem stanju se le v načinu branja preveri stanje glavnega ključa; po vstopu v drugo fazo se stranskim ključem ne pošilja več razveljavitev.

### Enotirni fizikalni razpored `phys_table_id`

- Fizikalne tabele, sheme, pogledi, zaporedja, OID-ji, vrstične številke, dokumentne številke GIN, številke nalog GC in številke nalog DDL se povsem dodeljujejo s stanju neodvisnim monotoničnim oknom sistema `anydb_autoid`, vsa izračunavska vozla delijo isto vrstico vodne gladine.

### Predpomnilnik in neveljavnjevanje

- `BoundedLru`: sloti `hio_slab::Slab` skupaj z invazijsko dvosmerno verigo, zadetek, vstavljanje in izrinjanje so O(1); tablica slotov in indeks rastejo po potrebi, pri sprostitvi prostora se območje seže in sprostijo vsebnik.
- `CatalogCache` hrani `Rc<TableMeta>` in razširitve narečja, zadetek pomeni ničelno kopiranje; `get_cached` neposredno vrne skupni vnos.
- `CatalogInvalidation`: `Copy` sporočilo, ki vsebuje le pet `u64`, lahko prek mreže `hio` oddaja na vsa jedra; `table_id == 0` pomeni izpraznitev celotnega predpomnilnika, ostali vrednosti le izrinjejo ciljno tabelo. `apply_invalidation` posoja samo `&self`.
- `MetaStream::invalidation`: projekcijo CDC dogodkov v devetbajtnem metapodatkem območju v sporočila o neveljavnjevanju, ključi, ki niso metapodatki, se preskočijo z ničelno alokacijo.

### Model metapodatkov

- `ColumnMeta`: `col_id >= 1`, `default_val` podpira dodajanje stolpcev brez ponovnega pisanja v Row v2, `attgenerated` loči navadne, shranjeno generirane in virtualno generirane stolpce.
- `ConstraintMeta`: podpira prve-razredne omejitve `NOT NULL` (PostgreSQL 17+, `contype = 'n'`) ter `conenforced` in `conperiod`.
- `IndexMeta`: shranjuje bajte izraza za zaporedno številko, `nulls_not_distinct`, stolpce `INCLUDE` in stanje spletne indeksacije.
- `OrgMeta`: `timeout_ceiling` je vrhovni avtoritativni prag organizacije, `max_conn` omeji število povezav organizacije (`0` pomeni neomejeno), `require_tls` pa po organizaciji naloži uporabo TLS.
- `DatabaseMeta`: poleg imena baze, lastnika in podatkov o razvrščanju so dodana polja `timeout_ceiling` in `max_conn`; pri zapisu ne smeta biti širše od vrednosti v matični organizaciji.
- `RoleMeta`: shranjuje se po `(org_id, role_id)`, indeks imen pa po `(org_id, name)`; vsebuje `scope`, `allowed_db_id`, oznake za prijavo ter ustvarjanje baz, vlog, revizijo in kopiranje, `conn_limit`, `rolvaliduntil`, SCRAM-ov salt in `timeout_ceiling`. Različne organizacije lahko imajo vloge z enakim imenom, npr. `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: pri zapisu se preveri, da podnivo ni širši od organizacije; prekoračitev vrne SQLSTATE `42501`, vloga z enakim imenom v isti organizaciji pa `42710`; ustvarjanje in preimenovanje z trditvijo o neobstojnosti zagotovita enoličnost indeksa imen, brisanje in preimenovanje pa sinhrono vzdržujeta indeks imen.
- `TableMeta.tier_policy`: politika razvrstitve vroči/hladni podatki in politika zapisov; privzeto `HOT_ONLY`.
- `DatabaseMeta`: dopolnjene so polja `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` in `ctype`.
- Za kodiranje obstaja le en standardni kompakten format: po fiksnih jedrnih poljih sledi neobvezni TLV rep dialektov. Stolpci tipa niz hkrati ohranijo konkretno predstavitev `*Array` in `AnyArray + elem_type`, pri čemer `elem_type` omogoča brezizgubno pretvorbo v obe smeri.
- Vse sestavljene operacije zapisu v istem `start_ts` izvedejo branje, preverjanje in predhodni zapis; `register_table` pred zapisom zabeleži opaženo raven neveljavnosti, po potrditvi pa predpomnilnik dopolni glede na svežino podatkov.
