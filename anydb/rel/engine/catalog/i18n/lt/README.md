# anydb_catalog

„anydb" neribotas `u64` katalogas, vieno kelio fizinis išdėstymas `phys_table_id` ir milisekundžių tikslumo galiojimo nutraukimas.

`OrgId -> DatabaseId -> SchemaId -> TableId` keturių lygių erdvėvardžių sistema neribota; metaduomenys saugomi rezervuotose sistemos lentelėse, kurių `phys_table_id` yra `1..=1023`. Atskiri objektai užklaunami tik pagal poreikį, o nuolat atmintyje laikomų objektų skaičius priklauso tik nuo populiariausių lentelių skaičiaus.


## Naudojimas

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Visus pasaulinius identifikatorius skiria `anydb_autoid::SysIdAllocator`, todėl katalogo sluoksnis nebeatlieka vietinio skyrėjo.

## Sąsajos

### Erdvėvardžiai ir sistemos lentelės

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: eilutės organizuojamos pagal `(org, database, schema, table)` ir užklaunamos taškiniu metodu.
- `SYS_META_OID`: atvirkštinė paieška `(org, database, oid) -> obj_key`; intervalas `1..=16383` rezervuotas iš anksto numatytiems pradiniams objektams, o naudotojų objektai prasideda nuo `16384`.
- CDC metaduomenų intervalas yra `[SYS_META_DB, 64)`, apimantis duomenų bazes, schemas, objektus, atvirkštinius OID, vaidmenų lentelę ir organizacijos sistemos lentelę; `meta_stream_range` kaip ribas naudoja devynių baitų lentelės prefiksą ir vienu metu dengia `_r` eilučių erdvę bei `_i` indeksų erdvę.
- Koordinavimo lentelės yra intervale `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; dažnai naudojamas `SYS_SSI_EPOCH=72`. Nė viena iš jų nepatenka į CDC metaduomenų srautą.
- Ne-CDC sistemos sritis `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` apima visą šį intervalą, o raktų kodavimas ir dekodavimas baigiasi `org_id_be || db_id_be || ... || node_id`, leidžiant be užraktų atnaujinti duomenis pagal mazgus.
- `SYS_AUTOID`: didėjančių reikšmių langelio vandens linija, raktas yra `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` nurodo tikslius pagal organizacijas valomo intervalo limitus.
- `SYS_GC_LEASE`: kiekvieno Keyspace GC koordinatoriaus nuoma. Laikytojas yra 128 bitų, unikalus procesui identifikatorius; galiojimo pabaigos laikas imamas iš PD TSO fizinių milisekundžių. `Catalog::acquire_gc_lease`, naudodamas tą patį `start_ts`, atlieka skaitymą, galiojimo pasibaigimo patikrą ir CAS įrašymą; nebuvus raktas, vykdomas `Assertion::NotExist`.
- `SYS_NODE_LEASE`: mazgo pulsas, kuriame fiksuojamas mazgo numeris, nuomos laikytojas, pritaikyta schemos versija ir seniausia aktyvi transakcija `start_ts`.

Visos sistemos lentelės laikosi formato `b't' || encode_i64(id) || b"_r"` ir gali tiesiogiai naudoti TiKV transakcijas, Row v2 bei CDC. Katalogo ir didėjančių reikšmių sluoksniai dalijasi tuo pačiu įrašymo branduoliu: kai operacija vykdoma viename regione ir raktų skaičius neviršija viršutinės ribos, bandoma atlikti vieno etapo įrašymą; aptikus `already_committed_ts`, operacija iš karto sėkmingai baigiama; jei pirmojo etapo rezultatas dar nenustatytas, atliekama tik skaitymo pagrindinio rakto būsenos patikra; pradėjus antrąjį etapą, antriniams raktams atšaukimo užklausos nebesiunčiamos.

### Vieno kelio fizinis išdėstymas `phys_table_id`

- Fizinės lentelės, schemos, vaizdai, seka, OID, eilučių numeriai, GIN dokumentų numeriai, GC užduočių numeriai ir DDL darbų numeriai vieningai skiriami per `anydb_autoid` be būsenos veikiantį monotonišką langelį; visi skaičiavimo mazgai naudoja tą pačią vandens linijos eilutę.

### Talpykla ir galiojimo nutraukimas

- `BoundedLru`: `hio_slab::Slab` lizdai su integruotu abipusiškai susijusiu sąrašu; pataikymai, įterpimai ir pašalinimai atliekami O(1); lizdų lentelė ir indeksas auga pagal poreikį, o atlaisvinant tuščias vietas konteineriai supjaustomi ir atleidžiami.
- `CatalogCache` saugo `Rc<TableMeta>` ir dialekto papildinius; pataikius duomenys perkopijuojami be papildomų veiksmų; `get_cached` tiesiogiai grąžina bendrinamą įrašą.
- `CatalogInvalidation`: tik penkių `u64` dydžio `Copy` pranešimas, kurį galima platinoti tarp branduolių per `hio` tinklą; `table_id == 0` reiškia visos talpyklos išvalymą, kitais atvejais pašalinamas tik tikslinės lentelės įrašas. `apply_invalidation` tik pasiskolina `&self`.
- `MetaStream::invalidation`: devynių baitų metaduomenų intervale esančius CDC įvykius projuoja į galiojimo nutraukimo pranešimus; raktai, kurie nėra metaduomenys, praleidžiami be jokių priskyrimų.

### Metaduomenų modelis

- `ColumnMeta`: `col_id >= 1`; `default_val` palaiko Row v2 stulpelių papildymą be pertvarkymo; `attgenerated` skiria paprastus, saugomus generuotus ir virtualiai generuotus stulpelius.
- `ConstraintMeta`: palaiko PostgreSQL 17+ pilnavertes `NOT NULL` apribojimus (`contype = 'n'`) bei `conenforced`, `conperiod`.
- `IndexMeta`: saugo sekos išraiškos baitus, `nulls_not_distinct`, `INCLUDE` stulpelius ir tiesioginio statymo būseną.
- `OrgMeta`: `timeout_ceiling` yra organizacijos aukščiausio lygio ribojimas, `max_conn` riboja organizacijos ryšių skaičių (`0` – neribota), `require_tls` organizacijos lygmeniu reikalauja TLS.
- `DatabaseMeta`: be duomenų bazės pavadinimo, savininko ir kolacijos informacijos, pridėti `timeout_ceiling` ir `max_conn`; rašant jie negali būti platesni už priklausančią organizaciją.
- `RoleMeta`: saugoma pagal `(org_id, role_id)`, vardų indeksas pagal `(org_id, name)`; apima `scope`, `allowed_db_id`, prisijungimo bei DDB/veiklos kūrimo/audito/replikavimo ženklelius, `conn_limit`, `rolvaliduntil`, SCRAM patikrinimo sub ir `timeout_ceiling`. Skirtingos organizacijos gali turėti tod paties pavadinimo `app`, `readonly` ir kt. rolės.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: rašant patikrinama, kad žemesni lygiai nėra platesni už organizaciją, viršijus ribą grąžinamas SQLSTATE `42501`, toje pačioje organizacijoje tod paties pavadinimo rolė – `42710`; kūrimas ir pervadinimas neegzistavimo teiginiu užtikrina vardų indekso unikalumą, trynimas ir pervadinimas sinchroniškai prižiūri vardų indeksą.
- `TableMeta.tier_policy`: karšto/šalto sluokšniavimas ir rašymo politika, numatytoji – `HOT_ONLY`.
- `DatabaseMeta`: papildoma `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Koduotis turi tik vieną kanoninę kompaktinę formą: fiksuoti pagrindiniai laukai, po kurių – opcionali dialekto TLV uodega. Masyvų stulpeliai vienu metu išsaugo konkretų `*Array` ir `AnyArray + elem_type` du atstovavimus; `elem_type` grįžta be duomenų nuostolių.
- Visos sudėtingos rašymo operacijos skaitymo ir patikrinimo bei preliminaraus rašymo veiksmus atlieka toje pačioje `start_ts`; `register_table` prieš rašymą užrašo pastebėtą neaktyvavimo vandens ženklinį, po patvirtinimo pagal šviežumą grąžina kešę.
