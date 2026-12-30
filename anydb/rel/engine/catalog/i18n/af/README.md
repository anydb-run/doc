# anydb_catalog

anydb se onbeperkte `u64`-gids, enkelspoor-`phys_table_id`-uitleg en millisekonde-ongeldigstelling.

Die vierstappige naamruimte `OrgId -> DatabaseId -> SchemaId -> TableId` het geen boonste limiet nie; metadata word in die gereserveerde sistematabelle met `phys_table_id` van `1..=1023` gestoor; afsonderlike objekte word na behoefte opgesoek, en die permanente geheuegebruik hang slegs af van die aantal gewilde tabelle.


## Gebruik

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale identifikasies word eenvormig deur `anydb_autoid::SysIdAllocator` toegewys; die kataloguslaag hou nie langer plaaslike toewysers nie.

## Koppelvlak

### Naamruimtes en stelseltesels

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: puntsoek-lyne georganiseer volgens `(org, database, schema, table)`.
- `SYS_META_OID`: omgekeerde soek `(org, database, oid) -> obj_key`; `1..=16383` is vas gereserveer vir ingeboude stuurobjecte, gebruikerobjecte begin by `16384`.
- Die CDC-metadabereik is `[SYS_META_DB, 64)`, insluitend databasisse, skemas, objecte, omgekeerde OID, roltesels en organisasie-stelseltesels; `meta_stream_range` gebruik 'n nege-bite-tafelvoorvoeël as grens en dek beide die `_r`-ryruimte en die `_i`-indeksruimte.
- Koordinasietesels is in `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; hoog-vlak `SYS_SSI_EPOCH=72`. Hulle gaan almal nie in die CDC-metadatastroom nie.
- Nie-CDC-stelselgebied `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` bedek die hele segment, sleutel-kode-ontkoding eindig met `org_id_be || db_id_be || ... || node_id`, ondersteun slotvrye per-knooppunt-opdaterings.
- `SYS_AUTOID`: outogroei-vensterwatervlak, sleutel is `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` gee die presiese interval vir per-organisasie-skoonmaak.
- `SYS_GC_LEASE`: huurlaie vir elke Keyspace-GC-koördineerder. Die houder is 'n 128-bite-prosessie-unieke identifikasie, vervaltyd gebruik PD TSO-fisiese millisekondes; `Catalog::acquire_gc_lease` voltooi lees, vervalbeoordeling en CAS-skryf met dieselfde `start_ts`, ontbrekende lyne volg `Assertion::NotExist`.
- `SYS_NODE_LEASE`: knooppunthartklop, registreer knooppuntnommer, huurlaie-houder, toegepasde skemaweergawe en oudste aktiewe transaksie se `start_ts`.

Alle stelseltesels volg `b't' || encode_i64(id) || b"_r"`, kan TiKV-transaksies, Row v2 en CDC direk gebruik. Die katalogus- en outogroei-laag deel dieselfde ooreenkoms-kern: 'n enkelgebied met sleutels onder die boonste grens probeer eenfasie-ooreenkoms; `already_committed_ts`-treffer slaag direk; eenfasie onbepaald, leesalleen-ondersoek na primêre sleutelstatus; na die tweede fase word terool vir sub-sleutels nie meer gestuur nie.

### Enkelspoor-`phys_table_id`-uitleg

- Fisiese tesels, skemas, aansigte, reekse, OID's, rynommers, GIN-dokumentnommers, GC-taknommers en DDL-werksnommers word eenvormig deur `anydb_autoid` se staatlose monotoonvenster toegewys; alle berekening-knooppunte deel dieselfde watervlak-ry.

### Gedenk en ongeldigword

- `BoundedLru`: `hio_slab::Slab`-steekplekke met 'n invasiewe dubbel-verbonden lys, tref, invoeg en afsondering is O(1); steekplek-tafel en indeks groei op eis, vrye herwinnings knip en stel die houer vry.
- `CatalogCache` stoor `Rc<TableMeta>` en dialekt-uitbreidings, tref is nul-kopie; `get_cached` keer die gedeelde item direk terug.
- `CatalogInvalidation`: slegs vyf `u64`-waardes bevattende `Copy`-boodskap, kan oor die `hio`-mesh oor kerne geweersig word; `table_id == 0` beteken die hele gedenk leegmaak, die res skakel slegs die teël-tabel uit. `apply_invalidation` onleen slegs `&self`.
- `MetaStream::invalidation`: projekteer CDC-gebeurtenisse binne die nege-bite-metadabereik as ongeldigheidsboodskappe, nie-metasleutels word met nul-toewysing oorgeslaan.

### Metadatablyk

- `ColumnMeta`: `col_id >= 1`, `default_val` ondersteun Row v2 nul-herkragting vir kolom-aanvulling, `attgenerated` onderskei gewone, gestoorde gegenereerde en virtuele gegenereerde kolomme.
- `ConstraintMeta`: Ondersteun gelykwaardige `NOT NULL`-beperkings in PostgreSQL 17+ (`contype = 'n'`), asook `conenforced` en `conperiod`.
- `IndexMeta`: Bewaar die byte-reeks van die volgorde-uitdrukking, `nulls_not_distinct`, `INCLUDE`-kolomme en aanlynstatus.
- `OrgMeta`: `timeout_ceiling` is die owerhede waarde op die organisasie se hoogste vlak, `max_conn` beperk die aantal verbindings vir die organisasie (`0` beteken onbeperk), en `require_tls` dwing TLS toe per organisasie.
- `DatabaseMeta`: Benewens die databasenaam, eienaar en sorteerinligting word `timeout_ceiling` en `max_conn` bygevoeg; tydens skryf mag dit nie wyer as die moeder-organisasie wees nie.
- `RoleMeta`: Gestoor volgens `(org_id, role_id)`, naamindeks op `(org_id, name)`; bevat `scope`, `allowed_db_id`, aanmelding- en databasis/rol/oudit/replikasie-flags, `conn_limit`, `rolvaliduntil`, SCRAM-verifikasie en `timeout_ceiling`. Verskillende organisasies kan elk rolle met dieselfde naam soos `app` en `readonly` hê.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Tydens skryf word geverifieer dat die subvlak nie wyer as die organisasie is nie; oorskryding lewer SQLSTATE `42501` terug, en 'n rol met dieselfde naam in dieselfde organisasie lewer `42710` terug; skepping en hernoeming verseker naamindeks-uniekheid deur nie-present-bewer, en verwydering en hernoeming onderhou die naamindeks sinchronies.
- `TableMeta.tier_policy`: Koue-warm laagverdeling en skryfstrategie; verstek is `HOT_ONLY`.
- `DatabaseMeta`: Vul `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` en `ctype` aan.
- Kodering het slegs een gestandaardiseerde kompakte formaat: vaste kernvelde, gevolg deur 'n opsionele dialek-TLV-stert. Arraykolomme behou sowel die spesifieke `*Array`- as die `AnyArray + elem_type`-voorstelling, en `elem_type` trek sonder verlies heen en weer.
- Alle saamgestelde skryfoperasies voltooi leesverifikasie en voorafskryf binne dieselfde `start_ts`; `register_table` teken die waargenome ongeldigheidsmerkie voor skryf aan, en vul die kas volgens varsheid na indiening terug.
