# anydb_runtime

Koha e ekzekutimit të klasterit, e pavarur nga protokollin, e ndarë nga çdo bërthamë. Frontendet e PostgreSQL, MariaDB, Oracle dhe Valkey përdorin të njëjtën shtresë, duke shmangur që ndonjë frontend të ketë varësi të kundërt nga paketa e protokollit të një frontendi tjetër.

## Çfarë problemi zgjidh

Çdo bërthamë e një nyje llogaritëse duhet të analizojë Keyspace-in, të hapë direktorin, të lexojë organizimin dhe përdorimin, të abonojë ndryshimet e direktorit dhe të përparojë pikat e sigurisë të GC-së. Këto aftësi janë të pavarura nga protokollin e rrjetit; vendosja e tyre brenda paketës së protokollit do t'i detyronte motorët të kishin varësi të ndërsjella.

Ky crate mban vetëm pjesët e pavarura nga protokollin:

- Analiza e Keyspace-it në pesë pamje (`<prefix>_sys` dhe katër `<prefix>_<engine>`)
- Direktori, shtresa e organizimit dhe përmbledhja e përdorimit ndërmjet motorëve
- Abonimi i renditur ndaj ndryshimeve të direktorit dhe projektimi i pavlefshmërisë ndërbërthamore
- Regjistrimi i pikave të sigurisë së PD-së dhe përparimi i radhës së GC-së së direktorit

## Mënyra e përdorimit

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Në klasteret reale përdoret `CoreClusterRuntime::connect_real`; ndërfaqet e tjera mbeten të njëjta.

## Karakteristikat

- Karakteristikë bosh: vetëm rrugët reale të TiKV/PD-së
- `mock`: aktivizon emuluesin TiKV/PD brenda procesit, për testim dhe debugim në makinë të vetme
- `sql`: përfshin mjedisin e ekzekutimit SQL, të pavarur nga protokollin `SqlRuntimeEnv`, për ripërdorim nga frontendet e dialekteve SQL

`mock` nuk përfshihet në ndërtimet e publikuara; `sql` sjell vetëm kontekstin e ekzekutimit, dialektin, ndarjen në fjalë, ndarjen në pjesë dhe çelësat e tupleve, pa sjellë asnjë analizues protokoll.
