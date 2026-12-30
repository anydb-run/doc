# anydb_catalog

anydb-ren mugagabeko `u64` katalogua, bide bakarreko `phys_table_id` antolaketa fisikoa eta milisegundo-mailako desaktibazioa.

`OrgId -> DatabaseId -> SchemaId -> TableId` lau mailako izen-espazioak ez du goier mugarik; metadatuak `phys_table_id` `1..=1023` izan duten gordetako sistema-taulatan gordetzen dira, objektu bakarra puntu-bilaketaz behar adina irakurrita, memorian iraitea taula beroen kopuruarekin soilik lotuta dago.


## Erabilera

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Identsifiko globalak `anydb_autoid::SysIdAllocator`-rek banatzen ditu; katalogu-mailak ez du banatzaile lokala berrikortzen.

## Interfazeak

### Izen-espazioak eta sistema-taulak

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: `(org, database, schema, table)` arauz antolatutako puntu-bilaketa-lerroak.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` atzerakoiko bilaketa; `1..=16383` finkoan gordeta muntaketa-objektu barnekoentzat, erabiltzaile-objektuak `16384`-tik hasten dira.
- CDC metadatu-tartea `[SYS_META_DB, 64)` da; datu-baseak, eskemak, objektuak, atzerakoiko OIDak, rolen taulak eta antolatzaile sistemaren taulak barne hartzen ditu. `meta_stream_range` bederatzi bytezko taula-aurrean muga gisa erabiltzen du, `_r` lerro-espazioa eta `_i` index-espazioa aldi berean estaltzen ditu.
- Koordinazio-taulak `[64, 71]` tartean daude: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; maiztasun handiko `SYS_SSI_EPOCH=72`. Guztiak CDC metadatu-fluxutik kanpo daude.
- CDC ez duen sistemaren eremua `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` tarte osoa estaltzen du, gak enkodeta `org_id_be || db_id_be || ... || node_id`-n amaitzen du, nodo bakoitzeko blokeo gabeko aztoratzea onartzen du.
- `SYS_AUTOID`: auto-increment leihoaren murriztea, gak `(org, database, seq)` da; `autoid_org_prefix` / `autoid_org_end` antolatzailearen garbiketa zehatzeko tartea ematen dute.
- `SYS_GC_LEASE`: Keyspace bakoitzeko GC koordikatzailearen inprimakia. Jabea 128 bit-eko prozesu-identifikailea da; iraungitze-uneari PD TSO fisikoko milisegundua ematen zaio. `Catalog::acquire_gc_lease` `start_ts` berean irakurketa, iraungitze-ebaluazioa eta CAS idazketa betetzen ditu; huts-lerroek `Assertion::NotExist` bidea jarraitzen dute.
- `SYS_NODE_LEASE`: nodo-bihurmina; nodoaren zenbakia, inprimakiko jabea, aplikatutako eskema bertsioa eta zaharrena den aktibo transakzioaren `start_ts` erregistratzen ditu.

Sistema-taula guztiek `b't' || encode_i64(id) || b"_r"` araua jarraitzen dute; TiKV transakzioak, Row v2 eta CDC zuzenean erabil ditzakete. Katalogu eta auto-increment mailak commit nukle berean partekatzen dute: area bakarra eta gako kopurua mugean ez gora denean fase bakarreko commit saiatzen da; `already_committed_ts` joan bada zuzenean arrakasta lortzen da; fase bakarra desebaldua denean gako nagusiaren egoera irakurketa-bidetik arakatzen da; bigarren fasera igaro eta gero ez da murrizte-erregresiorik bidaltzen bigarren gakoetara.

### Bide bakarreko `phys_table_id` antolaketa fisikoa

- Fisiko-taulak, eskemak, ikuspegiak, sekuentziak, OIDak, lerro-zenbakiak, GIN dokumentu-zenbakiak, GC lan-zenbakiak eta DDL lan-zenbakiak `anydb_autoid`-ren egoera gabeko monotono-leihoak banatzen ditu; kalkulu-nodo guztiek murrizte-lerro berbera partekatzen dute.

### Kateamendua eta desaktibazioa

- `BoundedLru`: `hio_slab::Slab` postuak inbasibiko bikoiz zerrendarekin; joera, sartzea, kateatzea O(1) dira; postu-taulak eta indexak behar adina hazten dira, aske-birujarekin moztu eta kontainera askatzen dute.
- `CatalogCache` `Rc<TableMeta>` eta dialekto-ziurtagiriak gordetzen ditu; joeran kopia gabea, `get_cached` zuzenean banatutako sarrera itzultzen du.
- `CatalogInvalidation`: bost `u64` besterik ez duen `Copy` mezua, `hio` sarean nuklo artean zabaldu daiteke; `table_id == 0` kateamendu osoa garbiketa adierazten du, gainerakoak helburu-taula bakarra irauli. `apply_invalidation` `&self` bakarrik mailegatu egiten du.
- `MetaStream::invalidation`: bederatzi bytezko metadatu-tarteko CDC gertaerak desaktibazio-mezuetara bihurtzen ditu, metadatu ez diren gakoak zeru-alkateaz saltzen dira.

### Metadatu-eredua

- `ColumnMeta`: `col_id >= 1`; `default_val` Row v2 berridatze gabea zutabea osatzeko balor defektua onartzen du, `attgenerated` zutabe arruntena, gordetzen dena eta birtuala sortutakoa bereizten du.
- `ConstraintMeta`: PostgreSQL 17+ren lehen mailako `NOT NULL` murrizketak (`contype = 'n'`) eta `conenforced`, `conperiod` onartzen ditu.
- `IndexMeta`: ordenatze-adierazpenen byteak, `nulls_not_distinct`, `INCLUDE` zutabeak eta lineako egoera gordetzen ditu.
- `OrgMeta`: `timeout_ceiling` erakundeko gailur-mailako agintza da, `max_conn` erakunde-kestu kopurua mugatzen du (`0` = mugagabea), eta `require_tls` erakunde-mailako TLSa beharrezkoa egiten du.
- `DatabaseMeta`: datu-basearen izena, jabea eta ordenatze-informazioaz gain, `timeout_ceiling` eta `max_conn` gehitu dira; idazterakoan ezin dira bere erakundea baino zabalagoak izan.
- `RoleMeta`: `(org_id, role_id)` arabera gordeta, `(org_id, name)` izen-indizea du; `scope`, `allowed_db_id`, saio-hasiera eta datu-basea/rolea sortzeko, auditu eta erreplikatze banderak, `conn_limit`, `rolvaliduntil`, SCRAM egiaztapen-batukak eta `timeout_ceiling` barne ditu. Erakunde desberdinak bakoitzak `app`, `readonly` eta antzeko izeneko roleak izan ditzakete.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: idazterakoan azpi-mailak ez duela erakundea baino zabalagoa balidatzen da, muga gainditzean SQLSTATE `42501` itzultzen du, erakunde berean izen bereko rolean `42710`; sortzean eta berrizendatzean ez-badetza aserzio bidez izen-indizearen bakartasuna bermatzen da, eta ezabatzean eta berrizendatzean izen-indizea sinkronizatuta mantentzen da.
- `TableMeta.tier_policy`: hotz-bero mailakatzea eta idatzi-estrategia, lehenetsia `HOT_ONLY`.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` osatu dira.
- Kodifikazioak formatu kanoniko estu bakarra du: eremu funtse finkoen ondoren aukeragarriko dialekto TLV orria. Arraia zutabeek `*Array` zehatzak eta `AnyArray + elem_type` bi adierazpenak batera gordetzen dituzte, `elem_type` galera gabeko joan-etorrian.
- Idazketa konposu guztiek `start_ts` berean irakurketa-balidazioa eta aurre-idazketa osatzen dituzte; `register_table` idazten baino lehen behatutako baliogabetze-maila erregistratzen du, eta komitean cachea freskeraren arabera betetzen du.
