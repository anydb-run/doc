# anydb_catalog

anydb:n rajattomat `u64`-hakemistot, yksiraiteinen fyysinen rakenne `phys_table_id` ja millisekuntitason vanhentuminen.

`OrgId -> DatabaseId -> SchemaId -> TableId` -nimellistila on nelitasonen eikä sillä ole ylärajaa. Metatiedot tallennetaan varatuille järjestelmätauluille, joiden `phys_table_id` on `1..=1023`. Yksittäisiä kohteita haetaan tarpeen mukaan, ja pysyvästi muistissa olevien tietojen määrä riippuu vain aktiivisten taulujen lukumäärästä.


## Käyttö

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globaalit tunnisteet allokoitaa yhtenäisesti `anydb_autoid::SysIdAllocator`, eikä hakemistokerros enää pidä yllä paikallista allokaattoria.

## Käyttöliittymät

### Nimellistilat ja järjestelmätaulut

- `SYS_META_DB`, `SYS_META_SCHEMA` ja `SYS_META_OBJ`: järjestävät rivit `(org, database, schema, table)`-avainten mukaan ja tukevat yksittäisten rivien hakua.
- `SYS_META_OID`: tukee käänteistä hakua muodossa `(org, database, oid) -> obj_key`; `1..=16383` on varattu sisäänrakennetuille käynnistyskohteille, ja käyttäjäkohteet alkavat arvosta `16384`.
- CDC-metatietojen alue on `[SYS_META_DB, 64)`, ja siihen kuuluvat tietokannat, schemat, kohteet, käänteiset OID:t, roolitaulut sekä organisaation järjestelmätaulut. `meta_stream_range` käyttää rajoina yhdeksän tavun tauluprefiksejä ja kattaa samalla sekä `_r`-rivitilan että `_i`-indeksitilan.
- Koordinaatiotaulut sijaitsevat välillä `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70` ja `SYS_CONN_LEASE=71`; usein käytetty `SYS_SSI_EPOCH=72`. Mikään niistä ei sisälly CDC-metatietovirtaan.
- Epä-CDC-järjestelmäalue on `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`. `is_system_key` kattaa koko alueen, ja avainten koodaus sekä dekoodaus päättyvät muotoon `org_id_be || db_id_be || ... || node_id`, mikä tukee lukituksettomia päivityksiä solmun mukaan.
- `SYS_AUTOID`: tallentaa automaattisesti kasvavan ikkunan vedenkorkeuden, ja sen avain on `(org, database, seq)`. `autoid_org_prefix` / `autoid_org_end` määrittävät organisaatiokohtaisen poistamisen tarkan alueen.
- `SYS_GC_LEASE`: tallentaa kunkin Keyspace-GC-koordinaattorin leasingajan. Omistaja on 128-bittinen prosessin yksilöllinen tunniste, ja vanhenemisaika otetaan PD:n TSO:n fyysisistä millisekunneista. `Catalog::acquire_gc_lease` suorittaa lukemisen, vanhenemisen tarkistamisen ja CAS-kirjoituksen samalla `start_ts`-arvolla; puuttuessaan se heittää `Assertion::NotExist`-poikkeuksen.
- `SYS_NODE_LEASE`: tallentaa solmun sydämentykytyksen sekä solmunumeron, leasingajan omistajan, jo sovelletun scheman version ja vanhimman aktiivisen transaktion `start_ts`-arvon.

Kaikki järjestelmätaulut noudattavat muotoa `b't' || encode_i64(id) || b"_r"` ja voivat käyttää suoraan TiKV:n transaktioita, Row v2 -rivitystä ja CDC:tä. Hakemisto- ja automaattisesti kasvavat kerrokset käyttävät samaa lähetysydintä: jos data sijaitsee yhdellä alueella eikä avainten määrä ylitä rajaa, lähetys yritetään suorittaa yksivaiheisesti. Jos `already_committed_ts` löytyy, operaatio onnistuu välittömästi. Jos yksivaiheinen lähetys on vielä kesken, pääavainten tila tarkistetaan vain-lukemalla. Toiseen vaiheeseen siirryttyä sivuavaimille ei enää lähetetä peruutusviestejä.

### Yksiraiteinen fyysinen rakenne `phys_table_id`

- Fyysisten taulujen, schemoiden, näkymien, sekvenssien, OID:iden, rivinumeroiden, GIN-dokumenttien, GC-tehtävien ja DDL-operaatioiden numerot allokoitaa yhtenäisesti `anydb_autoid`-moduulin tilattomalla monotonisella ikkunalla, ja kaikki laskentasolut jakavat saman vedenkorkeusrivin.

### Välimuisti ja vanhentuminen

- `BoundedLru`: käyttää `hio_slab::Slab`-sletteja sekä sisäänrakennettua kaksisuuntaista linkitettyä listaa. Osumat, lisäykset ja poistot ovat kaikki O(1). Slettitaulukko ja indeksit kasvavat tarpeen mukaan, ja vapautettaessa ne leikataan ja niiden säiliöt vapautetaan.
- `CatalogCache` sisältää `Rc<TableMeta>`-viittauksia ja dialektilaajennuksia, ja osumilla ei synny kopioita. `get_cached` palauttaa suoraan jaetun merkinnän.
- `CatalogInvalidation`: sisältää vain viisi `u64`-arvoa ja on `Copy`-tyyppinen viesti, joka voidaan lähettää `hio`-verkon kautta ydinrajat ylittäen. Jos `table_id == 0`, koko välimuisti tyhjennetään; muussa tapauksessa poistetaan vain kohdetaulun merkinnät. `apply_invalidation` käyttää vain viittausta `&self`.
- `MetaStream::invalidation`: kääntää yhdeksän tavun metatietojen alueen CDC-tapahtumat vanhentumisviesteiksi ja ohittaa kaikki muut kuin metatietoihin liittyvät avaimet ilman allokointia.

### Metatietomalli

- `ColumnMeta`: sisältää `col_id >= 1` -sarakkeen. `default_val` tukee Row v2:n nollakirjoitusta sarakkeiden lisäämisen yhteydessä, ja `attgenerated` erottaa tavallisista sarakkeista tallennetusti generoidut sekä virtuaalisesti generoidut sarakkeet.
- `ConstraintMeta`: tukee PostgreSQL 17+:n ykkösluokan `NOT NULL`-rajoituksia (`contype = 'n'`) sekä `conenforced`- ja `conperiod`-kentät.
- `IndexMeta`: tallentaa järjestyslauselman bittikoodauksen, `nulls_not_distinct`-asetuksen, `INCLUDE`-sarakkeet ja online-tilan.
- `OrgMeta`: `timeout_ceiling` on organisaation ylimmän tason auktoriteetti, `max_conn` rajoittaa organisaation yhteyksien määrää (`0` = rajaton) ja `require_tls` pakottaa TLS:n organisaatiokohtaisesti.
- `DatabaseMeta`: tietokannan nimen, omistajan ja järjestelytietojen lisäksi sisältää nyt `timeout_ceiling`- ja `max_conn`-kentät; kirjoitettaessa arvo ei saa olla laajempi kuin sen organisaation rajaama.
- `RoleMeta`: tallennetaan avaimella `(org_id, role_id)` ja nimihakemikon avaimena `(org_id, name)`; sisältää `scope`, `allowed_db_id`, kirjautumis- sekä tietokannan/roolin/auditoinnin/replikoinnin lujat, `conn_limit`, `rolvaliduntil`, SCRAM-varmenne ja `timeout_ceiling`. Eri organisaatioilla voi olla omat saman nimiset roolit, kuten `app` ja `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: kirjoitettaessa tarkistetaan, että alimman tason arvo ei ole laajempi kuin organisaation rajaama; ylityksestä palautetaan SQLSTATE `42501` ja saman organisaation saman nimisestä roolista `42710`. Luonnissa ja nimenmuutoksessa nimen olemattomuuden väite varmistaa nimihakemikon ainutlaatuisuuden, ja poistossa sekä nimenmuutoksessa nimihakemikkoa ylläpidetään samanaikaisesti.
- `TableMeta.tier_policy`: määrittää lämpimän ja kylmän tason jakautumisen sekä kirjoitusstrategian; oletusarvo on `HOT_ONLY`.
- `DatabaseMeta`: täydennetty kentillä `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` ja `ctype`.
- Koodauksella on vain yksi standardi kompaktimuoto: kiinteät ydinkentät, joiden jälkeen seuraa valinnainen dialektin TLV-loppuosa. Taulukkosarakkeelle säilytetään sekä konkreettinen `*Array`-esitys että `AnyArray + elem_type`-esitys, ja `elem_type` on häviötön edestakaisia siirtoja varten.
- Kaikki monimutkaiset kirjoitustoimet suorittavat lukutarkistuksen ja esikirjoituksen saman `start_ts`-aikaleiman sisällä; `register_table` tallentaa ennen kirjoitusta havaitun vanhentumisrajan ja täyttää välimuistia uudelleen toimituksen jälkeen tuoreuden perusteella.
