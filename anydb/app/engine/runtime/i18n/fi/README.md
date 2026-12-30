# anydb_runtime

Jokaiselle ytimelle jaettu, protokollasta riippumaton clusterin ajonaikaympäristö. PostgreSQL-, MariaDB-, Oracle- ja Valkey-frontendit käyttävät tätä kerrosta yhteisesti, jotta mikään frontendti ei riippuisi päinvastoin toisen protokollapakista.

## Minkä ongelman se ratkaisee

Jokaisella laskentasolmulla jokaisella ytimellään on tarve purkaa Keyspace, avata hakemisto, lukea organisaatio ja käyttö, tilata hakemistomuutokset sekä edistää GC-turvallispisteet. Nämä kyvyt ovat viivaprotokollasta riippumattomia; niiden sijoittaminen protokollapakkeiden sisälle pakottaisi moottorit riippumaan toisistaan.

Tämä crate sisältää vain protokollasta riippumattomat osat:

- Viiden näkymän Keyspace-purku (`<prefix>_sys` ja neljä `<prefix>_<engine>`-näkymää)
- Hakemisto, organisaatiotaso ja moottorien välisen käytön kooste
- Järjestetyt hakemistomuutosten tilaukset ja ytimien väliset invalidation-projektiot
- PD:n turvallisien pisteiden rekisteröinti ja hakemiston GC-jonon edistäminen

## Käyttö

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Todellisissa clustereissa käytetään `CoreClusterRuntime::connect_real`-metodia; muu rajapinta on sama.

## Ominaisuudet

- Tyhjät ominaisuudet: vain todellinen TiKV/PD-reitti
- `mock`: ottaa käyttöön prosessin sisäisen TiKV/PD-simulaattorin testaukseen ja yksittäiskoneiden vianhakuun
- `sql`: sisältää protokollasta riippumattoman SQL-suoritusympäristön `SqlRuntimeEnv` SQL-dialektien frontendtien uudelleenkäyttöä varten

`mock` ei sisälly julkaisuun; `sql` tuo mukanaan vain suorituskontekstin, dialektit, tokenoinnin, partiointit ja tuple-avaimet, mutta ei mitään protokollan analysoijaa.
