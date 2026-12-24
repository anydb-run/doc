# anydb_runtime

Muinako bakoitzarentzat partekatutako protokoloarekiko independentea den klusterreko exekuzio-denbora. PostgreSQL, MariaDB, Oracle eta Valkey frontalek geruza hau partekatzen dute, aurrealde batek besteren protokolo-pakete bati atzerako mendekotasunik ez izan dezan.

## Zer arazo konpontzen du?

Kalkulu-nodo bakoitzak, muinako bakoitzean, Keyspace analisatu, direktorioak ireki, antolamendua eta erabilera irakurri, direktorio-aldaketen harpidetzak egin eta GC segurtasun-puntuak aurrera eraman behar ditu. Gaitasun horiek ez dira lineako protokoloaren mendekoeak; protokolo-paketearen barruan jarriz gero, motorrak elkarrekiko mendekotasunera behartuko lirateke.

Crate honek protokoloarekiko independentea den zatia baino ez du gordetzen:

- Bost ikuspegiko Keyspace analisia (`<prefix>_sys` eta lau `<prefix>_<engine>`)
- Direktorioa, antolamendu-planoa eta motorren arteko erabilera-agregatua
- Ordenatutako direktorio-aldaketen harpidetza eta muinen arteko balioraezin-proiekzioa
- PD segurtasun-puntuen erregistroa eta direktorioaren GC ilararen aurrerapena

## Erabilera-modua

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Benetako klusterrek `CoreClusterRuntime::connect_real` erabiltzen dute; gainerako interfazeak berdinak dira.

## Ezaugarriak

- Ezaugarri hutsa: soilik benetako TiKV/PD bideak
- `mock`: prozesu barruko TiKV/PD simulagailua aktibatzen du, testetarako eta makina bakarreko arazketarako
- `sql`: protokoloarekiko independentea den SQL exekuzio-ingurunea (`SqlRuntimeEnv`) dakar, SQL dialektoetako aurrealdeek berrerabil dezaten

`mock` ez da argitalpeneko berreraikuntzetan sartuko; `sql`-ek exekuzio-testuingurua, dialektoak, tokenizazioa, partizioak eta tupla-klabeak baino ez ditu sartzen, eta ez du inolako protokolo-analizatzailerik sartzen.
