# anydb_catalog

Den endause `u64`-katalogen i anydb, eitt-spors fysisk layout `phys_table_id` og utgjeving på millisekundnivå.

Det fire nivåa i namnerommet `OrgId -> DatabaseId -> SchemaId -> TableId` er ubegrensa. Metadata lagrast i reserverte systemtabellar der `phys_table_id` er `1..=1023`; enkeltobjekt slår ein opp ved behov, og den permanente minnebruken heng berre saman med talet på hettar tabellar.


## Bruk

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale identifikatorar allokerer sams av `anydb_autoid::SysIdAllocator`; kataloglaget har ikkje lenger ein lokal allokator.

## Grensesnitt

### Namnerom og systemtabellar

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: punktvis søkjande rader organiserte etter `(org, database, schema, table)`.
- `SYS_META_OID`: omvendt oppslag `(org, database, oid) -> obj_key`; `1..=16383` er fast reserve for innebygde startobjekt, brukarobjekt startar frå `16384`.
- CDC-metadatasområdet er `[SYS_META_DB, 64)`, som dekkjer databasar, skjemar, objekt, omvendt OID, rolltabellar og organisasjonens systemtabellar; `meta_stream_range` bruker eit ni-byte langt tabellprefiks som grense og dekkjer både `_r`-raderom og `_i`-indeksrom.
- Samordningstabellar ligg i `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; høgfrekvens `SYS_SSI_EPOCH=72`. Inga av dei kjem inn i CDC-metadataloggen.
- Ikke-CDC-systemområdet `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` dekkjer heile området, nøkkelskodekode endar med `org_id_be || db_id_be || ... || node_id`, og støttar låsfri oppdatering per node.
- `SYS_AUTOID`: vassmerke for aukevindaue, nøkkelen er `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` gjev nøyaktig intervall for organisasjonsbasert rydding.
- `SYS_GC_LEASE`: leie for kvar Keyspace-GC-samordnar. Haldaren er ein 128-bitars prosesseintydig identifikator, utgangstid er PD TSO-fysisk millisekund; `Catalog::acquire_gc_lease` brukar same `start_ts` for å fullføre lesing, utgangsvurdering og CAS-skriving, manglande rad går via `Assertion::NotExist`.
- `SYS_NODE_LEASE`: hjarteklang for noden, registrerer nodenummer, leiehaldar, påført skemaversjon og eldste aktive transaksjon `start_ts`.

Alle systemtabellar følgjer `b't' || encode_i64(id) || b"_r"` og kan direkte brukast med TiKV-transaksjonar, Row v2 og CDC. Katalog- og auke-laget deler same kjerne for innlevering: ved éin region og nøkkeltal innanfor grensa prøver ein éinfasedes kast; treff på `already_committed_ts` gir direkte suksess; ved uløyste éinfasede tilfelle les ein berre tilstanden til primærnøkkelen; etter å ha gått i fase to sender ein ikkje lenger rollback for sekundærnøkklar.

### Eitt-spors fysisk layout `phys_table_id`

- Fysiske tabellar, skjemar, visar, seriar, OID, radenummer, GIN-dokumentnummer, GC-oppdragstal og DDL-oppdragstal allokeres sams av det tilstandslause monotone vindaue i `anydb_autoid`; alle utrekning-nodar deler same vassmerkerad.

### Cache og utgjeving

- `BoundedLru`: `hio_slab::Slab`-slott med invasiv todelt liste; treff, innsetting og utgjeving er alle O(1). Slotttabell og indeks vek på krevje; ved ledig gjenvinning klippast og freeast containeren.
- `CatalogCache` lagrar `Rc<TableMeta>` og dialektutvidingar, treff med null-kopiering; `get_cached` returnerer direkte delte opptak.
- `CatalogInvalidation`: `Copy`-melding med berre fem `u64`, kan broadcastast via `hio`-mesh mellom kjernar; `table_id == 0` tyder å klargjere heile cachen, resten fjernar berre måltabellen. `apply_invalidation` låner berre `&self`.
- `MetaStream::invalidation`: projektar CDC-hendingar i ni-bytes metadatasområdet til utgjevingstekst; ikkje-metadatanøkklar hoppast over utan allokering.

### Metadatamodell

- `ColumnMeta`: `col_id >= 1`, `default_val` støttar Row v2-null-skriving for å komplettere kolonnar, `attgenerated` skil vanlege, lagre genererte og virtuelle genererte kolonnar.
- `ConstraintMeta`：Støttar førsteklasse `NOT NULL`-konstråttar i PostgreSQL 17+ (`contype = 'n'`) samt `conenforced` og `conperiod`.
- `IndexMeta`：Lagrar byte-teikn for indeksuttrykk, `nulls_not_distinct`, `INCLUDE`-kolonnar og onlinestatus.
- `OrgMeta`：`timeout_ceiling` er det øvste auktoritative nivået for organisasjonen, `max_conn` avgrensar organisasjonens tilkopplingar (`0` = ikkje avgrensa), `require_tls` pålegg TLS per organisasjon.
- `DatabaseMeta`：Bortsetje frå databasenamn, eigar og sortering, er no `timeout_ceiling` og `max_conn` tilføyd; ved skriving må desse ikkje vere breiare enn den overordna organisasjonen.
- `RoleMeta`：Lagring etter `(org_id, role_id)`, namneindeks etter `(org_id, name)`; inneheld `scope`, `allowed_db_id`, innloggings- og databaseopprettings-/rollsopprettings-/audit-/kopieringsflagg, `conn_limit`, `rolvaliduntil`, SCRAM-verifiseringssubobjekt og `timeout_ceiling`. Kvart organisasjon kan ha rollar med same namn, til dømes `app` og `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：Ved skriving validerer ein at undernivå ikkje er breiare enn organisasjonen; grenseoverskridingar gjev SQLSTATE `42501`, same organisasjon med same rollenamn gjev `42710`; oppretting og omdøyping bruker ikkje-eksisterande-assertion for å halde namneindeksen unik, sletting og omdøyping vedhalder namneindeksen samstundes.
- `TableMeta.tier_policy`：Kalde/hotte lagdeling og skrivestrategi, standard `HOT_ONLY`.
- `DatabaseMeta`：Fullførte med `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodinga har éin standard kompakt format: faste kjernefelt følgde av valfritt dialekt-TLV-ende. Array-kolonner held både konkrete `*Array` og `AnyArray + elem_type` representasjonar, der `elem_type` er tapfritt fram og attende.
- Alle komposittskriv-operasjonar fullfør lesing, validering og føreskriving innan same `start_ts`; `register_table` noterer det observerte inaktivitetsvattnivået før skriving, og etter commit fyller buktarsjel på basert på ferskskap.
