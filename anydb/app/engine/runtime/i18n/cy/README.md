# anydb_runtime

Amgylchedd gweithrediadol cluster anibynnol ar brotocol, wedi'i rhannu fesul craidd. Mae blaensyrau PostgreSQL, MariaDB, Oracle a Valkey yn rhannu'r haen hon, gan roi'r gorau i unrhyw flaensyrt rhag dibynnu'n gwrthdro ar bhecyn protocol arall.

## Beth mae'n ei ddatrys

Mae angen pob craidd mewn noder cyfrifiadol ddadansoddi Keyspace, agor catalog, darllen sefydliadau a defnydd, dilysnewid newidiadau catalog, a chynnal pwyntiau diogelwch GC. Mae'r galluon hyn yn annibynnol ar brotocol llinell; eu gosod o fewn phecynnau protocol fyddai'n gorfoda i'r peiriannau ddibynnu ar ei gilydd.

Mae'r crate hwn yn cadw dim ond yr rhan anibynnol ar brotocol:

- Dadansoddi pum-golygfa Keyspace (`<prefix>_sys` a phedwar `<prefix>_<engine>`)
- Catalog, haen sefydliadol a chymheiriad defnydd croes-engine
- Dilysnewid newidiadau catalog wedi'u trefnu a phroesiad annilysu croes-craidd
- Cofrestru pwyntiau diogelwch PD a chynnal ciw GC catalog

## Sut i'w ddefnyddio

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Mewn cluster gwrthion, defnyddiwch `CoreClusterRuntime::connect_real`; mae'r rhyngwynebau eraill yn gyson.

## Nodweddion

- Dim nodweddion: llwybr TiKV/PD gwrthion yn unig
- `mock`: galluogi modelu TiKV/PD tu mewn i broses, ar gyfer prawf a datblygu un-mechin
- `sql`: amgylchedd gweithrediadol SQL anibynnol ar brotocol `SqlRuntimeEnv`, ar gyfer blaensyrau dialect SQL i'w ddefnyddio

`mock` ni fydd yn ymddangos mewn adeiladau cyhoeddi; `sql` yn dyrru dim ond cyd-destun gweithrediad, dialectau, gwahanu gair, rhannau a cheuflun tŵple, heb unrhyw ddadansoddwr protocol.
