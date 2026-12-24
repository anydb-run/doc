# anydb_runtime

Protokolloavhengig klustrukjøring delt per kjerne. Frontendene til PostgreSQL, MariaDB, Oracle og Valkey deler dette laget, slik at ingen frontend får en omvendt avhengighet av en annen protokollpakke.

## Hvilket problem løser dette?

Kvar kjerne på en beregningsnode må analysere Keyspace, åpne kataloger, lese organisering og forbruk, abonnere på katalogendringer og drive GC-sikkerhetspunktene fremover. Disse evnene er uavhengige av trådsprotokollen, og om de ble plassert inne i protokollpakken, ville det tvinge motorene til å bli gjensidig avhengige av hverandre.

Denne crate-en beholder kun den protokolloavhengige delen:

- Keyspace-analyse med fem visninger (`<prefix>_sys` og fire `<prefix>_<engine>`)
- Kataloger, organisasjonsplan og forbrukssammenstilling på tvers av motorer
- Ordnet abonnement på katalogendringer og kjerneoverskridende ugyldiggjøringsprosjeksjon
- Registrering av PD-sikkerhetspunkt og fremdrift i katalogens GC-kø

## Bruk

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

For et reelt kluster brukes `CoreClusterRuntime::connect_real`; øvrige grensesnitt er uendret.

## Funksjoner

- Tom funksjon: kun reelle TiKV/PD-stier
- `mock`: aktiverer en prosessintern TiKV/PD-emulator for testing og feilsøking på én maskin
- `sql`: inkluderer et protokolloavhengig SQL-kjøremiljø, `SqlRuntimeEnv`, som kan gjenbrukes av SQL-dialektfrontender

`mock` tas ikke med i publiseringsbygg; `sql` introduserer kun eksekveringskontekst, dialekter, tokenisering, partisjonering og tuppelnøkler, og ingen protokollanalysatorer.
