# anydb_catalog

Beskonačni `u64` direktorij u anydb-u, jednotračni fizički raspored `phys_table_id` i nevaženje u milisekundama.

Četkategorijanski prostorni imenovnik `OrgId -> DatabaseId -> SchemaId -> TableId` nema gornje granice; metapodaci su pohranjeni u rezervirane sustavne tablice čiji je `phys_table_id` u rasponu `1..=1023`, pojedinačni se objekti izvlače na upit, a količina trajno zadržanih podataka u memoriji ovisi isključivo o broju vrućih tablica.


## Korištenje

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globalne identifikatore ujednačeno dodjeljuje `anydb_autoid::SysIdAllocator`, pa sloj direktorija više ne održava lokalni dodjeljivač.

## Sučelja

### Prostorni imenovnici i sustavne tablice

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: retci za izvlačenje organizirani prema `(org, database, schema, table)`.
- `SYS_META_OID`: obrnuto pretraživanje `(org, database, oid) -> obj_key`; raspon `1..=16383` trajno je rezerviran za ugrađene pokretačke objekte, korisnički objekti počinju od `16384`.
- Raspon CDC metapodataka je `[SYS_META_DB, 64)` i obuhvaća baze podataka, sheme, objekte, obrnute OID-ove, tablice uloga i sustavne tablice organizacija; `meta_stream_range` koristi devetobajtni prefiks tablice kao granicu te istodobno pokriva prostor retaka `_r` i prostor indeksa `_i`.
- Koordinacijske tablice nalaze se u rasponu `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; visokofrekventna je `SYS_SSI_EPOCH=72`. Nijedna od njih ne ulazi u CDC metapodatački tok.
- Sustavni dio izvan CDC-a je `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` pokriva cijeli raspon, a kodiranje i dekodiranje ključeva završavaju s `org_id_be || db_id_be || ... || node_id`, što omogućuje ažuriranje po čvoru bez zaključavanja.
- `SYS_AUTOID`: vodeni nivo prozora automatskog povećanja, ključ je `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` zadaju točan raspon za čišćenje po organizaciji.
- `SYS_GC_LEASE`: zakup koordinatora GC-a za svaki Keyspace. Nositelj je jedinstveni 128-bitni identifikator procesa, a vrijeme isteka uzima se kao fizički milisekundni TSO sustava PD; `Catalog::acquire_gc_lease` koristi isti `start_ts` za čitanje, provjeru isteka i CAS zapis; ako zapis nedostaje, baca se `Assertion::NotExist`.
- `SYS_NODE_LEASE`: otkucaji srca čvora, bilježe broj čvora, nosioca zakupa, primijenjenu verziju sheme i najstariji aktivan `start_ts` transakcije.

Sve sustavne tablice slijede obrazac `b't' || encode_i64(id) || b"_r"` i mogu izravno koristiti transakcije TiKV-a, Row v2 i CDC. Sloj direktorija i sloj automatskog povećanja dijele isto jezgro predaje: u jednoj regiji i uz broj ključeva unutar granice pokušava se jednofazna predaja; ako se pronađe `already_committed_ts`, rad odmah uspijeva; dok je jednofazna predaja nedovršena, samo-za-čitanje se provjerava stanje primarnog ključa; nakon ulaska u drugu fazu više se ne šalju povratni zahtjevi za sekundarne ključeve.

### Jednotračni fizički raspored `phys_table_id`

- Fizičke tablice, sheme, prikazi, sekvence, OID-ovi, brojevi retaka, GIN brojevi dokumenata, brojevi GC zadataka i brojevi DDL poslova ujednačeno se dodjeljuju pomoću bezstanjskog monotonog prozora `anydb_autoid`, a svi računalni čvorovi dijele isti vodeni nivo.

### Predmemorija i nevaženje

- `BoundedLru`: utori `hio_slab::Slab` uz intruzivnu dvostruko povezanu listu; pogoci, umetanja i izbacivanja imaju složenost O(1); tablica utora i indeksi rastu prema potrebi, a pri oslobađanju praznog prostora sadržaj se skraćuje i otpušta.
- `CatalogCache` pohranjuje `Rc<TableMeta>` i proširenja specifična za dijalekt; pogoci ne zahtijevaju kopiranje, `get_cached` izravno vraća dijeljenu stavku.
- `CatalogInvalidation`: poruka tipa `Copy` koja sadrži samo pet vrijednosti `u64`, može se širokopojasno poslati između jezgri putem `hio` mreže; `table_id == 0` označava praznjenje cijele predmemorije, u ostalim slučajevima izbacuje se samo ciljana tablica. `apply_invalidation` posuđuje samo `&self`.
- `MetaStream::invalidation`: projicira CDC događaje unutar devetobajtnog raspona metapodataka u poruke nevaženja, ključevi koji nisu metapodaci preskaču se bez dodatne alokacije.

### Model metapodataka

- `ColumnMeta`: `col_id >= 1`; `default_val` podržava dopunu novih stupaca bez ponovnog pisanja u Row v2, a `attgenerated` razlikuje obične, pohranjene generirane i virtualne generirane stupce.
- `ConstraintMeta`: podržava ograničenja `NOT NULL` prve razine za PostgreSQL 17+ (`contype = 'n'`) te `conenforced` i `conperiod`.
- `IndexMeta`: pohranjuje bajtove izraza indeksa, `nulls_not_distinct`, stupce `INCLUDE` i status online.
- `OrgMeta`: `timeout_ceiling` je vrhovni autoritet na razini organizacije, `max_conn` ograničava broj veza organizacije (`0` = bez ograničenja), `require_tls` obvezuje TLS na razini organizacije.
- `DatabaseMeta`: osim naziva baze, vlasnika i informacija o slaganju, novi su `timeout_ceiling` i `max_conn`; pri zapisu ne smiju biti širi od organizacije kojoj pripadaju.
- `RoleMeta`: pohranjuje se po `(org_id, role_id)`, indeks naziva gradi se po `(org_id, name)`; sadrži `scope`, `allowed_db_id`, zastavice za prijavu te izradu baze/uloge/reviziju/repliciranje, `conn_limit`, `rolvaliduntil`, SCRAM provjeru i `timeout_ceiling`. Različite organizacije mogu zasebno imati uloge istog naziva poput `app` i `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: pri zapisu provjerava se da podrazina nije šira od organizacije; prekoračenje vraća SQLSTATE `42501`, uloga istog naziva u istoj organizaciji vraća `42710`; izrada i preimenovanje osiguravaju jedinstvenost indeksa naziva tvrdnjom nepostojanja, brisanje i preimenovanje sinhronizirano održavaju indeks naziva.
- `TableMeta.tier_policy`: strategija vrućih i hladnih slojeva te strategija zapisivanja, zadano `HOT_ONLY`.
- `DatabaseMeta`: dopunjeni su `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` i `ctype`.
- Postoji samo jedan normativni kompaktni format kodiranja: nakon fiksiranih središnjih polja slijedi neobavezni rep u formatu TLV za dijalekt. Stupac tipa niza zadržava i konkretan `*Array` i `AnyArray + elem_type`; `elem_type` omogućuje bezgubitnu povratnu transformaciju.
- Sve složene operacije zapisivanja dovršavaju čitanje, provjeru i predzapisivanje unutar istog `start_ts`; `register_table` prije zapisivanja bilježi uočenu razinu nevaljanosti, a nakon potvrde popunjava predmemoriju prema svježini.
