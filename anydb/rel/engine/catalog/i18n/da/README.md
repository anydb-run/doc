# anydb_catalog

anydb's ugrænsede `u64`-katalog, enkeltspors fysiske layout `phys_table_id` og invalidering på millisekunds niveau.

`OrgId -> DatabaseId -> SchemaId -> TableId` – fire-niveaus navnerum uden øverste grænse. Metadata opbevares i reservede systemtabeller, hvor `phys_table_id` er `1..=1023`. Punktvis forespørgsel af enkelt objekter efter behov; fast hukommelse afhænger udelukkende af antallet af hot-tilgængelige tabeller.


## Brug

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale identifikatorer tildeles enhedligt via `anydb_autoid::SysIdAllocator`; kataloglaget beholder ikke længere en lokal tildeler.

## Grænseflade

### Navnerum og systemtabeller

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organiseret som punktvis forespørgsel efter `(org, database, schema, table)`.
- `SYS_META_OID`: omvendt opslag `(org, database, oid) -> obj_key`; `1..=16383` er fast reserveret til indbyggede bootstrap-objekter, brugerobjekter starter fra `16384`.
- CDC-metadataintervallet er `[SYS_META_DB, 64)`, og omfatter databaser, schemata, objekter, omvendt OID, roll-tabeller og organisationsystemtabeller; `meta_stream_range` bruger en ni-byte tabelforrad som grænse og dækker både `_r`-rums og `_i`-indeksrums.
- Koordineringstabellerne ligger i `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; højfrekvente `SYS_SSI_EPOCH=72`. De indgår alle ikke i CDC-metadatastrømmen.
- Ikke-CDC systemområde `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` dækker hele intervallet, nøgle-encode/decode slutter med `org_id_be || db_id_be || ... || node_id`, og understøtter låsfri node-baseret opdatering.
- `SYS_AUTOID`: auto-increment vinduesvandmærke, nøgle er `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` angiver det præcise interval til oprydning pr. organisation.
- `SYS_GC_LEASE`: lease for hver Keyspace GC-koordinator. Holderen er en 128-bit proces-unik identifikator, udløbstid hentes fra PD TSO fysisk millisekunder; `Catalog::acquire_gc_lease` udfører læsning, udløbsbedømmelse og CAS-skrivning med samme `start_ts`, manglende rækker håndteres via `Assertion::NotExist`.
- `SYS_NODE_LEASE`: node-hjerteslag, registrerer node-nummer, lease-holder, anvendt skemaversion og ældste aktive transaktion `start_ts`.

Alle systemtabeller følger `b't' || encode_i64(id) || b"_r"` og kan direkte anvende TiKV-transaktioner, Row v2 og CDC. Katalog- og auto-increment-lag deler samme commit-kern: ved én region og nøgletal under grænsen forsøges én-fase-commit; ved `already_committed_ts` returneres direkte succes; ved uafklaret én-fase-tilstand foretages kun læse-sondering af primærnøglestatus; i anden fase udsendes ingen rollback til sekundærnøgler.

### Enkeltspors fysiske layout `phys_table_id`

- Fysiske tabeller, schemata, visninger, sekvenser, OID, rækkenumre, GIN-dokumentnumre, GC-opgavenumre og DDL-jobnumre tildeles alle via `anydb_autoid`s tilstandslose monotone vinduer, alle beregningsnoder deler samme vandmærkerække.

### Cache og invalidering

- `BoundedLru`: `hio_slab::Slab`-slotte med invasiv to-vejs-lænket liste; hit, indsats og udmelding er alle O(1); slottetabel og indeks vokser efter behov, ved oprydning af tomme pladser klippes og frigives containere.
- `CatalogCache` opbevarer `Rc<TableMeta>` og dialektudvidelser; hit giver nul kopiering, `get_cached` returnerer direkte den delte post.
- `CatalogInvalidation`: `Copy`-budskab med kun fem `u64`, kan udsendes tværgående via `hio`-mesh; `table_id == 0` betyder tøm hele cache, ellers fjernes kun mål-tabellen. `apply_invalidation` bruger kun `&self`.
- `MetaStream::invalidation`: projicerer CDC-hændelser inden for ni-byte metadatainterval til invalideringsbudskaber; ikke-metadata-nøgler hoppes med nul allokering.

### Metadatamodel

- `ColumnMeta`: `col_id >= 1`, `default_val` understøtter Row v2 nul-omskrivning for kolonne-tilføjelse, `attgenerated` skelner mellem almindelige, gemte genererede og virtuelle genererede kolonner.
- `ConstraintMeta`: understøtter PostgreSQL 17+-niveaus `NOT NULL`-betingelser (`contype = 'n'`) samt `conenforced` og `conperiod`.
- `IndexMeta`: gemmer bytes for indeksordningsudtryk, `nulls_not_distinct`, `INCLUDE`-kolonner og online-status.
- `OrgMeta`: `timeout_ceiling` er organisationens øverste autoritet, `max_conn` begrænser antallet af organisationstilslutninger (`0` betyder ubegrænset), og `require_tls` tvinger TLS på organisationsniveau.
- `DatabaseMeta`: ud over databasenavn, ejer og sorteringsoplysninger tilføjes `timeout_ceiling` og `max_conn`; ved skrivning må værdierne ikke være mere lempelige end i den tilhørende organisation.
- `RoleMeta`: gemmes som `(org_id, role_id)` og opretter et navnindeks som `(org_id, name)`; indeholder `scope`, `allowed_db_id`, login- samt flag for database-/rolleoprettelse, audit og replikering, `conn_limit`, `rolvaliduntil`, SCRAM-valideringsdel og `timeout_ceiling`. Forskellige organisationer kan hver især have roller med samme navn, f.eks. `app` og `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: ved skrivning kontrolleres det, at underliggende lag ikke er mere lempelige end organisationen; overskridelser returnerer SQLSTATE `42501`, mens roller med samme navn i samme organisation returnerer `42710`; oprettelse og omdøbning garanterer navnindeksens entydighed gennem en assertion om, at navnet ikke findes, mens sletning og omdøbning opdaterer navnindekset synkront.
- `TableMeta.tier_policy`: policy for hot/cold-lagdeling og skrivning; standardværdien er `HOT_ONLY`.
- `DatabaseMeta`: suppleres med `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` og `ctype`.
- Der findes kun én standardiseret kompakt formatrepræsentation: faste kernefelter efterfulgt af valgfrie TLV-afslutninger for specifikke dialekter. Arraykolonner bevarer både den konkrete `*Array`-repræsentation og `AnyArray + elem_type`; `elem_type` kan tabfrit konverteres frem og tilbage.
- Alle sammensatte skrivningsoperationer gennemfører læsekontrol og forudskrivning inden for samme `start_ts`; `register_table` registrerer det observerede udløbsniveau før skrivning og udfylder cachen med den aktuelle friskhed efter commit.
