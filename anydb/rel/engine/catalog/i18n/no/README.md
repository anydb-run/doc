# anydb_catalog

Ubegrenset `u64`-katalog, fysisk layout med én bane `phys_table_id` og feilaktivering på millisekundnivå i anydb.

Det firenivåede navnerommet `OrgId -> DatabaseId -> SchemaId -> TableId` har ingen øvre grense. Metadataene lagres i reserverte systemtabeller der `phys_table_id` ligger i `1..=1023`. Enkelte objekter hentes ved behov, og mengden som holdes i minnet avhenger bare av antallet populære tabeller.


## Bruk

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale identifikatorer tildeles enhetlig av `anydb_autoid::SysIdAllocator`. Kataloglaget beholder ikke lenger en lokal allokerer.

## Grensesnitt

### Navnerom og systemtabeller

- `SYS_META_DB`, `SYS_META_SCHEMA` og `SYS_META_OBJ`: Organisert som rader for punktoppslag etter `(org, database, schema, table)`.
- `SYS_META_OID`: Omvendt oppslag som `(org, database, oid) -> obj_key`. `1..=16383` er reservert for innebygde oppstartsobjekter, mens brukerobjekter begynner ved `16384`.
- CDC-metadataintervallet er `[SYS_META_DB, 64)` og omfatter databaser, skemaer, objekter, omvendt OID, rolletabeller og organisasjonssystemtabeller. `meta_stream_range` bruker et tabellprefiks på ni byte som grense og dekker både `_r`-radrommet og `_i`-indeksrommet.
- Koordineringstabellene ligger i `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`. Den hyppig brukte `SYS_SSI_EPOCH=72` inngår ikke i CDC-metadatastrømmen.
- Det ikke-CDC-relaterte systemområdet er `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`. `is_system_key` dekker hele området, og nøkkelen kodes og dekodes slik at den avsluttes med `org_id_be || db_id_be || ... || node_id`, noe som tillater låsefrie oppdateringer per node.
- `SYS_AUTOID`: Vannstandsnivået for selvøkingsvinduer, med nøkkelen `(org, database, seq)`. `autoid_org_prefix` / `autoid_org_end` angir det nøyaktige intervallet for opprydding per organisasjon.
- `SYS_GC_LEASE`: Leien til koordinatoren for GC i hver Keyspace. Innehaveren er en 128-biters unik prosessidentifikator, og utløpstiden hentes fra PD TSO i fysiske millisekunder. `Catalog::acquire_gc_lease` bruker samme `start_ts` til å utføre lesing, utløpsvurdering og CAS-skriving. Manglende oppføring utløser `Assertion::NotExist`.
- `SYS_NODE_LEASE`: Nodehjerteslag som registrerer nodenummer, leieinnehaver, den anvendte skemaversjonen og den eldste aktive transaksjonens `start_ts`.

Alle systemtabeller følger formatet `b't' || encode_i64(id) || b"_r"` og kan bruke TiKV-transaksjoner, Row v2 og CDC direkte. Katalog- og selvøkingslagene deler samme innsendingskjerne: Når transaksjonen begrenses til ett område og antall nøkler ikke overskrider grensen, forsøkes innsending i ett trinn. Treff på `already_committed_ts` gir umiddelbar suksess. Hvis det første trinnet fortsatt er uavklart, undersøkes hovednøkkelen med en bare-les-operasjon. Etter at det andre trinnet er innledet, sendes det ikke lenger tilbakerullinger for sekundærnøkler.

### Fysisk layout med én bane `phys_table_id`

- Fysiske tabeller, skemaer, visninger, sekvenser, OID-er, radnumre, GIN-dokumentnumre, GC-oppgavenumre og DDL-jobbnumre tildeles enhetlig av det tilstands- og monotone vinduet i `anydb_autoid`. Alle beregningsnodene deler samme vannstandsrad.

### Caching og feilaktivering

- `BoundedLru`: Kombinerer `hio_slab::Slab`-spor med en invasiv dobbeltlenket liste. Treff, innsetting og utskifting utføres alle på O(1). Sportabellen og indeksen vokser ved behov, og ved gjeninnhenting av ledig plass beskjæres og frigjøres beholderne.
- `CatalogCache` lagrer `Rc<TableMeta>` og dialektutvidelser. Treff medfører nullkopiering, og `get_cached` returnerer direkte en delt oppføring.
- `CatalogInvalidation`: En `Copy`-melding som bare inneholder fem `u64`-verdier og kan kringkastes mellom kjerner via `hio`-meshen. `table_id == 0` betyr at hele cachen tømmes, ellers fjernes bare oppføringene for den angitte tabellen. `apply_invalidation` låner bare `&self`.
- `MetaStream::invalidation`: Projiserer CDC-hendelser innenfor metadataintervallet på ni byte til feilaktiveringsmeldinger. Nøkler som ikke tilhører metadata, hoppes over uten allokeringskostnad.

### Metadatamodell

- `ColumnMeta`: `col_id >= 1`. `default_val` støtter null-overskriving og utfylling av kolonner med Row v2, mens `attgenerated` skiller mellom vanlige, lagret genererte og virtuelt genererte kolonner.
- `ConstraintMeta`: Støtter førsteklasses `NOT NULL`-begrensninger i PostgreSQL 17+ (`contype = 'n'`) samt `conenforced` og `conperiod`.
- `IndexMeta`: Lagrer bytes i indeksuttrykk, `nulls_not_distinct`, `INCLUDE`-kolonner og online-status.
- `OrgMeta`: `timeout_ceiling` er organisasjonens øverste grense, `max_conn` begrenser antall tilkoblinger for organisasjonen (`0` betyr ubegrenset), og `require_tls` pålegger TLS på organisasjonsnivå.
- `DatabaseMeta`: I tillegg til databasenavn, eier og sorteringsinformasjon er `timeout_ceiling` og `max_conn` lagt til. Ved skriving må verdiene ikke være bredere enn de for den tilhørende organisasjonen.
- `RoleMeta`: Lagres på `(org_id, role_id)`, med navnindeks på `(org_id, name)`. Omfatter `scope`, `allowed_db_id`, flagg for innlogging og opprettelse av database/rolle/audit/replikasering, `conn_limit`, `rolvaliduntil`, SCRAM-verifiseringsdel og `timeout_ceiling`. Ulike organisasjoner kan hver ha roller med samme navn, f.eks. `app` og `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Ved skriving kontrolleres det at underliggende nivåer ikke er bredere enn organisasjonen. Overskridelser returnerer SQLSTATE `42501`, mens roller med samme navn i samme organisasjon returnerer `42710`. Opprettelse og omdøping sikrer unikkheten i navnindeksen ved en ikke-eksistens-assertjon. Sletting og omdøping vedlikeholder navnindeksen synkront.
- `TableMeta.tier_policy`: Lagdeling for varme og kalde data samt skrivestrategi, standard `HOT_ONLY`.
- `DatabaseMeta`: Fullstender `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` og `ctype`.
- Kodning har kun ett standardisert kompakt format: faste kjernefelt fulgt av valgfrie TLV-gener for dialekter. Tabellkolonner beholder både den spesifikke `*Array`-representasjonen og `AnyArray + elem_type`. `elem_type` rundtraverseres uten tap.
- Alle sammensatte skriveoperasjoner fullfører lesing, validering og forhåndsskriving innenfor samme `start_ts`. `register_table` registrerer det observerte utdateringsnivået før skriving og fyller deretter hurtigbufferen etter ferskhet post-commit.
