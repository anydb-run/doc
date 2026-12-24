# anydb_catalog

anydb lõpmatu `u64` kataloog, üherööpmeline füüsiline paigutus `phys_table_id` ja millisekunditasemeline kehtetuks muutmine.

`OrgId -> DatabaseId -> SchemaId -> TableId` neljatase nimeruum ilma ülempiirita; metaandmed asuvad `phys_table_id` väärtusega `1..=1023` reservsüsteemtabelites, vajadusel otsitakse üksikut objektit otse; residentne mälukasutus sõltub ainult kuumade tabelite arvust.


## Kasutamine

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globaalsed identifikaatorid jagab ühtlasi `anydb_autoid::SysIdAllocator`; kataloogikiht ei hoia enam kohalikku jagajat.

## Liides

### Nimeruum ja süsteemtabelid

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: otsingupunktiridade organiseerimine `(org, database, schema, table)` järgi.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` pöördotsing; `1..=16383` on fikseeritud sisseehitatud algobjektidele, kasutaja objektid algavad `16384`-st.
- CDC metaandmevahemik on `[SYS_META_DB, 64)`, hõlmab andmebaase, skeeme, objekte, pöörd-OID-e, rollitabeleid ja organisatsioonisüsteemtabeleid; `meta_stream_range` kasutab üheksa baidi taulueesliena piirina, katab samaaegselt nii `_r` rearuumi kui ka `_i` indeksiruumi.
- Koordinatsioonitabelid asuvad vahemikus `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; kõrge sagedusega `SYS_SSI_EPOCH=72`. Need ei satu CDC metaandmevoogu.
- Mitte-CDC süsteemne vahemik `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` katv tervet vahemikku, võtme kodeerimine lõpeb kujul `org_id_be || db_id_be || ... || node_id`, toetab lukuta sõlme järgi uuendamist.
- `SYS_AUTOID`: autoinkrementaalse akna tase, võti on `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` määratlevad täpse vahemiku organisatsiooni puhastamiseks.
- `SYS_GC_LEASE`: iga Keyspace GC koordinaatori leasing. Omanik on 128-bitine protsessi unikaalne identifikaator, aegumisaeg võetakse PD TSO füüsilisest millisekundist; `Catalog::acquire_gc_lease` kasutab sama `start_ts` lugemise, aegumise kontrollimise ja CAS kirjutuse läbiviimiseks; puuduval ridal käib `Assertion::NotExist` kaudu.
- `SYS_NODE_LEASE`: sõlme südame löögisündmus; registreerib sõlme numbri, leasingu omaniku, rakendatud skeemiversiooni ja vanima aktiivse transaktsiooni `start_ts`.

Kõik süsteemtabelid järgivad mustrit `b't' || encode_i64(id) || b"_r"`; saab otse kasutada TiKV transaktsioone, Row v2 ja CDC-d. Kataloog ja autoinkrementi kiht jagavad sama esitamistuumt: ühes piirkonnas ja võtmete arv piiriparaamil proovitakse ühefaasilist esitamist; `already_committed_ts` olemasolul edukas; ühefaasilise lahendamata olekul loetakse ainult peavõtme oleku; teise faasi sisenemisel ei saadeta enam sekundäärsetele võtmetele tagasivõtmist.

### Üherööpmeline füüsiline paigutus `phys_table_id`

- Füüsilised tabelid, skeemid, vaated, jadad, OID-id, ridanumbrid, GIN dokunumbrid, GC ülesandenumbrid ja DDL töönumbrid jagatakse ühtlasi `anydb_autoid` staatse monotoonse akna kaudu; kõik arvutussõlmed jagavad sama taset.

### Salvestusmälu ja kehtetuks muutmine

- `BoundedLru`: `hio_slab::Slab` paigad koos invasiivse kahekordselt seotud lisandiga; õnnestumine, sisestamine ja vabanemine on kõik O(1); paigutabel ja indeks kasvavad vajadusel, vaba mälupuhastamisel lõikatakse ja vabastatakse konteiner.
- `CatalogCache` säilitab `Rc<TableMeta>` ja dialektilaiendused; õnnestumine on nullikopeerimine; `get_cached` tagastab otse jagatud kande.
- `CatalogInvalidation`: sisaldab ainult viit `u64`-i väärtusega `Copy` sõnum; saab levitada tuumade vahel `hio` võrgustiku kaudu; `table_id == 0` tähendab kogu salvestusmälu tühjendust, muud juhul vabastatakse ainult sihttabel. `apply_invalidation` kasutab ainult `&self`.
- `MetaStream::invalidation`: proovib üheksa baidi metaandmevahemiku CDC sündmused kehtetustekuulutusteks; mittemetaandmevõtmed vahele jäetakse nulli allokamiseta.

### Metaandme mudel

- `ColumnMeta`: `col_id >= 1`, `default_val` toetab Row v2 nulli kirjutusega veeruliste täiendamist, `attgenerated` eristab tavalisi, salvestatud genereeritud ja virtuaalset genereeritud veergu.
- `ConstraintMeta`: toetab PostgreSQL 17+ esiklassi `NOT NULL` piirangut (`contype = 'n'`) ning `conenforced` ja `conperiod`.
- `IndexMeta`: salvestab indeksi avalduse baidid, `nulls_not_distinct`, `INCLUDE` veerud ja online oleku.
- `OrgMeta`: `timeout_ceiling` on organisatsiooni tipptasandi autoriteet, `max_conn` piirab organisatsiooni ühenduste arvu (`0` tähendab piiramatut), `require_tls` nõuab TLS-i organisatsiooni tasandil.
- `DatabaseMeta`: lisaks andmebaasi nimele, omanikule ja sortimisinformatsioonile on lisatud `timeout_ceiling` ja `max_conn`; kirjutamisel ei tohi olla laiem kui ülemorganisatsioon.
- `RoleMeta`: salvestatakse `(org_id, role_id)` järgi, nimeindeks moodustatakse `(org_id, name)` järgi; hõlmab `scope`, `allowed_db_id`, sisselogimise ja andmebaasi/roliloome/audiitingu/repliceerimise lippusid, `conn_limit`, `rolvaliduntil`, SCRAM valideerimissaadet ja `timeout_ceiling`. Erinevad organisatsioonid saavad omada sama nimega rolisid, nt `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: kirjutamisel valideeritakse, et alamtaseme ei ole laiem kui organisatsioon; piiriületusel tagastatakse SQLSTATE `42501`, sama nimega roll sama organisatsioonis tagastab `42710`; loomine ja ümbernimetamine tagavad nimeindeksi unikaalsuse olematusvõimalduse abil, kustutamine ja ümbernimetamine hoitakse nimeindeksit sünkroonis.
- `TableMeta.tier_policy`: kuum-külm kihtimine ja kirjutamisstrateegia, vaikimisi `HOT_ONLY`.
- `DatabaseMeta`: täiendatud väljadega `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodeerimisel on ainult üks normaalskeemne kompaktne formaat: fikseeritud põlväljade järel võib olla valikuline dialekti TLV-lõpp. Massiividused hoiavad korraga nii konkreetset `*Array` kui ka `AnyArray + elem_type` esitust, `elem_type` on kahjutu ringteekond.
- Kõik komposiitskirjutamiste operatsioonid lõpustavad lugemise valideerimise ja eelkirjutamise sama `start_ts` piires; `register_table` registreerib kirjutamise eelvaadeldud kehtetuksjäämise taseme ja täidab vahemälu värskeuse järgi commiti järel.
