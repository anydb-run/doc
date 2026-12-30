# anydb_autoid

anydb:n adaptiivinen itsestään kasvavan ID:n allokointi ja rajattu muistiaukko.

Jokaiselle sekvenssille pidetään muistissa jo luovutettu ID-alue, jolloin tavalliset rivien lisäykset eivät enää käy TiKViä. Seuraava alue haetaan yhdellä ehdollisella päivityksellä vasta, kun aukko on tyhjentynyt. Askel alkaa arvosta 8, ja jos se tyhjenee minuutin sisällä, se kaksinkertaistetaan. Joutilaan aikakatkaisun jälkeen se pienennetään käytetyn määrän mukaan, niin että erälisäykset pysyvät vähä-RPC:isina ja uudelleenkäynnistyksen tai karkottamisen jälkeiset aukot pysyvät hyvin pieninä.

Aukot säilytetään kiinteäkokoisessa LRU-rakenteessa, jossa yhdellä ytimellä voi olla enintään `65536` sekvenssiä vakituisesti, jolloin organisaatioiden määrän kasvu ei nosta heap-muistin käyttöä.

## Käyttö

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Konfliktin jälkeisessä uudelleenyrityksessä käyttämätön viimeinen ID kierrätetään paikan päällä aukkoja jättämättä.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Usean rivin INSERT hakee kerralla yhtenäisen ID-alueen.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` syötetään kutsujalta, joten testeissä TTL:n rajat voidaan määrittää tarkasti; tuotantoympäristössä käytetään monotonista millisekuntikelloa.

## Rajapinnat

### Aukot ja askel

- `AutoIdKey`: Luodaan funktioilla `AutoIdKey::system(kind, org_id, db_id)` tai `AutoIdKey::column(org_id, db_id, table_id, col_id)`. Sarakesarjoissa 31-bittinen taulunumero ja 32-bittinen sarakkeennumero koodataan kenttään `seq_id`, ja järjestelmäidentifikaatioalueen erottamiseen käytetään korkeinta bittiä. `from_raw(org_id, db_id, seq_id)` rekonstruoi saman avaimen kentästä `SYS_AUTOID` purettavasta kolmikosta.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` vastaavat SQL-sarjoja; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` vastaavat klusterin globaaleja identifikaatioalueita.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Kylmäkäynnistyksessä `step = 8`; jos ikkuna tyhjenee TTL:n aikana, `step = (step * 2).min(max_step)`.
- Kun TTL on vanhentunut mutta ikkuna ei ole tyhjentynyt, jäljellä olevat ID:t hylätään: jos ikkuna on ollut käyttämätön tai tyhjillään yli kahden TTL:n ajan, vaihepituus palautetaan arvoon 8; jos yli puoli on kulutettu, vaihepituus säilytetään, jotta kynnysarvon läheisyydessä ei synny värähtelyä; muussa tapauksessa vaihetta pienennetään yhdellä tasolla laskemalla `used.next_power_of_two()`.
- Jokaisessa hankinnassa määrää rajataan lausekkeella `type_max - current`, jotta se ei koskaan ylitä sarakkeen tyypin yläraja. Kun ID:t todella loppuvat, palautetaan `AutoIdErr::Overflow` ja SQLSTATE-arvoksi asetetaan `22003`.

### Rajattu välimuisti

- `BoundedAutoIdCache`: käyttää `hio_slab::Slab`-sijaimia, sisäänrakennettua `u32`-kaksisuuntaista linkitettua listaa ja `ihash::HashMap`-indeksiä; osumat, lisäykset ja syrjäytykset ovat kaikki O(1).
- Rekisteröidään `hio::try_register_reclaim`, joka leikkaa välimuistin puoleen kapasiteetistaan muistipaineen vallitessa; `reclaim(target_cnt)` mahdollistaa proaktiivisen leikkauksen.
- `sweep_expired(now_ms)` siivoaa tyhjillään olevat ikkunat; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` käytetään DROP-komentoihin ja etä-DDL-operaatioihin liittyvään vanhentamiseen, ja `clear()` tyhjentää koko välimuistin.
- Saman kuuman avaimen rinnakkaiset allokoinnit yhdistetään paikallisen `SingleFlight`-mekanismin avulla yhdeksi tallennusrapuksi; odottajat jakavat uuden ikkunan.

### Erätyöt ja elinkaari

- `alloc_batch(key, kind, count, now_ms)`: jos välimuistissa on riittävästi jäljellä, jaetaan suoraan; jos ei, haetaan kerralla `step.max(count.next_power_of_two()).max(count)` ID:tä, jotta palautettu alue on yhtenäinen ja aidosti kasvava. Jos tyypin jäljellä oleva määrä ei riitä, palautetaan `Overflow`, ja välimuistiin jäävät ID:t säilytetään yksittäisten rivien allokointia varten.
- `try_rollback_last(key, allocated_id)`: `next` palautetaan vain, jos kyseinen ID on edelleen paikallisen ikkunan viimeinen toimitettu arvo. Toimintoa käytetään `ON CONFLICT`-yritysten uudelleenajossa.
- `rebase(key, kind, min_next_val, now_ms)`: etenee tallennuskorkeutta monotonisesti ja synkronoi paikallisen ikkunan palautetulla korkeudella; eksplisiittiset `INSERT`-, `setval`- ja `RESTART`-operaatiot eivät aiheuta törmäyksiä. Paikallisen ikkunan yläreunaa nostetaan synkronisesti tallennuskorkeuteen, ja kun tyypin yläraja saavutetaan, ei enää lähetetä turhia tallennuspyyntöjä.

### Tallennus

- Avain on `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: lukee ja kirjoittaa kenttään `SYS_AUTOID` samalla `start_ts`-arvolla; puuttuville riveille käytetään `Assertion::NotExist`:ää ja olemassa oleville riveille `Assertion::Exist`iä. Ristiriidan jälkeen yritetään uudelleen 1–16 millisekunnin rajatulla jitterillä enintään 16 kertaa, ja kun yritykset loppuvat, palautetaan `40001`.
- `AutoIdStore::fetch_add_budget`: välittää kutsujan lauseen `TimeoutBudget`-arvon luku-, esikirjoitus- ja committ-vaiheisiin; tarkistaa määräajan ennen jokaista kierrosta ja palauttaa virheen `57014`, jos aika loppuu.
- `MemAutoIdStore`: yksisäikeinen muistitoteutus testaukseen ja yksikoneajoon; `pause_next_fetch()` on vain muistitoteutuksen tarjoama deterministinen testahk.
- `SysIdAllocator`: tarjoaa taulujen, skeemien, näkymien, sarjojen, OID:iden, rivinumerojen, GIN-dokumenttinumeroiden, GC-tehtävänumeroiden ja DDL-tehtäviöiden allokoinnin saman adaptiivisen ikkunavälimuistin päällä; kaikki tilattomat solmut jakavat saman korkeusrivin.
