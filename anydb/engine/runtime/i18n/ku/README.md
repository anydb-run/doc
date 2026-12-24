# anydb_runtime

Çeka klasterê ya protokolsazî-bêalî ya ku di navbera her navikê de tê parvekirin. Rûyên pêşîn ên PostgreSQL, MariaDB, Oracle û Valkey hemû vê qatê parve dikin, da ku tu rûyê pêşîn bi awayekî berevajî bi pakêteke protokola din ve girêdayî nebe.

## Ew kîjan pirsgirêkê çareser dike?

Her navika hesabkirinê divê ji bo her navikê Keyspace analîz bike, peldankekê veke, rêxistin û bikaranînê bixwîne, guhertinên peldankekê abone bike û xalên ewlehiyê yên GC pêş bixe. Ev kapasîte bi protokola rêxistinê re ne girêdayî ne; heke ew di hundirê pakêta protokolê de bên bicihkirin, dê motoran neçar bikin ku bi hev ve girêdayî bin.

Ev crate tenê beşên protokolsazî-bêalî diparêze:

- Analîza Keyspace ya bi pênc dîmenan (`<prefix>_sys` û çar `<prefix>_<engine>`)
- Peldankek, qata rêxistinê û berhevkirina bikaranîna di navbera motoran de
- Abonebûna rêzkirî ya guhertinên peldankekê û projeksiyona bêbandorkirina di navbera navikan de
- Tomarkirina xalên ewlehiyê yên PD û pêşxistina rêza GC ya peldankekê

## Awayê bikaranînê

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Di klastera rastîn de `CoreClusterRuntime::connect_real` tê bikaranîn; hemû navgînên din heman dimînin.

## Taybetmendî

- Taybetmendiya vala: tenê rêçên rastîn ên TiKV/PD
- `mock`: Simulatoreke TiKV/PD ya di hundirê pêvajoyê de çalak dike, ji bo ceribandin û debugkirina yek-cîhazî
- `sql`: Hawîrdora pêkhatina SQL ya protokolsazî-bêalî `SqlRuntimeEnv` pêşkeş dike, da ku rûyên pêşîn ên dialekên SQL bikar bînin

`mock` di avahiyên belavkirî de nayê bicihkirin; `sql` tenê konteksta pêkhatinê, dialekt, parçekirin, parçebandin û mifteyên tuple tîne, lê tu analîzkerekî protokolê nayê bicihkirin.
