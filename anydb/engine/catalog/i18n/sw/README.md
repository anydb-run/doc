# anydb_catalog

Kumbukumbu isiyo na kikomo ya `u64` ya anydb, mpangilio wa kimwili wa njia moja `phys_table_id` na kufutwa kwa kumbukumbu kwa kiwango cha milisecundo.

Nafasi ya majina ya viwango vinne `OrgId -> DatabaseId -> SchemaId -> TableId` haina kikomo; metadeta huhifadhiwa katika majedwali ya mfumo yaliyotengwa yenye `phys_table_id` ya `1..=1023`, vitu binafsi vinatafutwa kadiri inavyohitajika, na kiasi cha kumbukumbu ya kudumu hutegemea tu idadi ya majedwali yanayotumika sana.


## Matumizi

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Vitambulisho vyote vya jumla hutolewa kwa usawa na `anydb_autoid::SysIdAllocator`; tabaka la direktori halishikii tena mgawaji wa ndani.

## Vizio

### Nafasi ya majina na majedwali ya mfumo

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: hupanga mistari ya utafutaji kwa `(org, database, schema, table)`.
- `SYS_META_OID`: utafutaji wa kinyume wa `(org, database, oid) -> obj_key`; `1..=16383` hutengwa kwa ajili ya vitu vya ndani vya kuanzisha, huku vitu vya watumiaji vikiwaanza kwenye `16384`.
- Masafa ya metadeta ya CDC ni `[SYS_META_DB, 64)`, yanayojumuisha hifadhidata, skema, vitu, OID za kinyume, majedwali ya majukumu na majedwali ya mfumo ya mashirika; `meta_stream_range` hutumia kiambatisho cha awali cha jedwali cha baiti tisa kama mipaka, huku ikifunika nafasi ya mistari ya `_r` na nafasi ya fahirisi ya `_i`.
- Majedwali ya uratibu yako kwenye `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` hutumika mara nyingi. Hakuna yaliyomo hayo yanayoingia katika mtiririko wa metadeta wa CDC.
- Eneo la mfumo lisilo la CDC ni `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` hufunika eneo lote, na ufunguo wa uainishaji na uondoaji huhitimishwa kwa `org_id_be || db_id_be || ... || node_id`, huku kuruhusu masasisho yasiyo na kufuli kwa kila kiini.
- `SYS_AUTOID`: kiwango cha upeo cha dirisha la kuongezeka kiotomatiki, ufunguo ukiwa `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` hutoa masafa sahihi ya uondoaji kwa kila shirika.
- `SYS_GC_LEASE`: kibali cha muda cha kila mratibu wa GC wa Keyspace. Mshikiliaji ni utambulisho wa kipekee wa mchakato wa baiti 128, muda wa kuthibitika ukitolewa kutoka kwa milisecundo halisi za PD TSO; `Catalog::acquire_gc_lease` hutumia `start_ts` ileile kukamilisha usomaji, uamuzi wa muda wa kuthibitika na uandishi wa CAS; ikiwa rekodi haipo, `Assertion::NotExist` hutolewa.
- `SYS_NODE_LEASE`: mapigo ya moyo ya kiini, yanayorekodi nambari ya kiini, mshikiliaji wa kibali, toleo la skema ambalo limefanyika na `start_ts` ya muamala wa kale zaidi uliohai.

Majedwali yote ya mfumo yanafuata `b't' || encode_i64(id) || b"_r"`, hivyo yanaweza kutumia moja kwa moja maamuzi ya TiKV, Row v2 na CDC. Tabaka la direktori na la kuongezeka kiotomatiki hushiriki kiini kilekile cha kuwasilisha: katika eneo moja ambalo idadi ya ufunguo haijapita kikomo, jaribu kuwasilisha katika hatua ya kwanza; ikiwa `already_committed_ts` inapatikana, matokeo ni mafanikio moja kwa moja; ikiwa hatua ya kwanza bado haijakamilika, hali ya ufunguo mkuu huchunguzwa kwa usomaji tu; baada ya kuingia katika hatua ya pili, kurudisha hakifanywi tena kwa ufunguo wa pili.

### Mpangilio wa kimwili wa njia moja `phys_table_id`

- Majedwali ya kimwili, skema, maoni, mfuatano, OID, nambari za mistari, nambari za nyaraka za GIN, nambari za kazi za GC na nambari za kazi za DDL vyote hutolewa na dirisha la monotoni lisilo la hali la `anydb_autoid`; viini vyote vya ukokotoaji hushiriki rekodi ileile ya kiwango cha upeo.

### Kumbukumbu na kufutwa

- `BoundedLru`: hufanya kazi na nafasi za `hio_slab::Slab` pamoja na mfululuo wa viungo ya pande mbili iliyoingizwa ndani; kupata, kuingiza na kufuta vyote hufanywa kwa O(1); jedwali la nafasi na fahirisi huongezeka kadiri inavyohitajika, na wakati wa kurejesha nafasi zisizotumiwa, huvunjwa na kurejeshwa.
- `CatalogCache` huhifadhi `Rc<TableMeta>` na upanuzi wa dialect; wakati wa kupata, hakuna nakili inayofanywa; `get_cached` hurudisha moja kwa moja rekodi inayoshirikiwa.
- `CatalogInvalidation`: ni ujumbe wa `Copy` wenye `u64` tano tu, unao weza kutangazwa kati ya viini kupitia mtandao wa `hio`; `table_id == 0` humaanisha kufuta kumbukumbu yote, huku thamani nyingine zikifuta tu jedwali lililolengwa. `apply_invalidation` hutumia tu `&self`.
- `MetaStream::invalidation`: hupanga matukio ya CDC katika masafa ya metadeta ya baiti tisa kuwa ujumbe wa kufuta; ufunguo usio katika metadeta hupitishwa bila kughairi rasilimali yoyote.

### Muundo wa metadeta

- `ColumnMeta`: `col_id >= 1`; `default_val` inaunga mkono kuziba safu zisizokuwepo bila kuandika upya kwa Row v2, na `attgenerated` hutofautisha kati ya safu za kawaida, zilizoandaliwa zilizohifadhiwa na zilizoandaliwa zisizohifadhiwa.
- `ConstraintMeta`: inasaidia kikinzani cha daraja la kwanza cha `NOT NULL` kwa PostgreSQL 17+ (`contype = 'n'`) pamoja na `conenforced` na `conperiod`.
- `IndexMeta`: inahifadhi baeti za taarifa ya mpangilio, `nulls_not_distinct`, nguzo za `INCLUDE` na hali ya mtandaoni.
- `OrgMeta`: `timeout_ceiling` ni mamlaka ya kiwango cha juu cha shirika, `max_conn` inakizinga idadi ya viunganishi vya shirika (`0` ni isiyo na kikomo), `require_tls` inakitinga TLS kwa shirika.
- `DatabaseMeta`: zaidi ya jina la hifadhidata, mwamilifu na taarifa za mpangilio, yaongezwa `timeout_ceiling` na `max_conn`; wakati wa kuandika, isikae isiyo na kikomo zaidi kuliko shirika linaloifadhili.
- `RoleMeta`: huhifadhiwa kwa `(org_id, role_id)`, kiashiria cha jina kwa `(org_id, name)`; kinajumuisha `scope`, `allowed_db_id`, alama za kuingia na kuunda-hifadhidata/kuunda-mlamko/uchunguzi/kupindulia, `conn_limit`, `rolvaliduntil`, sehemu ya uthibitisho wa SCRAM na `timeout_ceiling`. Shirika tofauti zinaweza kila moja kuwa na mlamko zilizohusishwa kama `app`, `readonly`, n.k.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: wakati wa kuandika, kuthibitisha kuwa kiwango cha chini kisikae isiyo na kikomo zaidi kuliko shirika, kutoka nje ya mipaka hurudi SQLSTATE `42501`, mlamko wa jina liliohusishwa shirika moja hurudi `42710`; uundaji na ubadilishaji wa jina hutumia dhamana ya kutokuwepo kuhakikisha kikamilifu cha kiashiria cha jina, kufuta na ubadilishaji wa jina husimamia kiashiria cha jina kwa muda mmoja.
- `TableMeta.tier_policy`: tabaka la joto na baridi na mradi wa kuandika, chaguo-msingi `HOT_ONLY`.
- `DatabaseMeta`: kukamilisha `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Ufumbuzi una muundo mmoja tu wa kawaida wa kufunga: baada ya sehemu za msingi zilizofungwa, kugawa TLV cha ukurasa wa chaguozi. Nguzo za array hukusanya namna mbili za kielelezo: `*Array` maalum na `AnyArray + elem_type`, `elem_type` harudusha bila upotevu.
- Kazi zote za kuandika za mchanganyiko hukamilisha uthibitisho wa kusoma na kuandika mapema ndani ya `start_ts` moja; `register_table` inarekodi kipimo cha kuharibika kilichotajwa kabla ya kuandika, baada ya kutuma, inarekebisha kumbukumbu kwa usasa.
