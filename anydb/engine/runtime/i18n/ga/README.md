# anydb_runtime

Rithtíom clúise seachas comhrá, roinnte ar gach núicléas. Úsáideann ceannlíonacha PostgreSQL, MariaDB, Oracle agus Valkey an sraith seo in aonaid, ionas nach gclonfear ascaireacht an cheannlíonach ar phacáiste chomhrá eile.

## Cad an fhadhb a réiteaíonn sé

Teastaíonn ó gach núicléas ar nós comhpháirte ríomhaireachta Keyspace a phársáil, comhaid a oscailt, eagraíocht agus úsáid a léamh, foinsí ar athruithe comhaid a ghlacadh, agus pointí sábháilte GC a chur chun cinn. Níl na cumaisc seo baineamh le comhrá líne, agus bhífeadh iad laistigh de phacáiste chomhrá, bheadh sé i gceist go gclonfadh na hinnealacha ar a chéile.

Ní choinníonn an crate seo ach na codanna atá seachas comhrá:

- Pársáil Keyspace cúig-shúil (`<prefix>_sys` agus ceithre `<prefix>_<engine>`)
- Comhaid, sraith eagraíochta, agus comhdhálú úsáide idir-innealacha
- Foinsí eagraithe ar athruithe comhaid agus taiscéalacht neamhghníomhactaithe idir-núicléas
- Cládach pointí sábháilte PD agus cur chun cinn ciuine GC comhaid

## Conas a úsáidtear é

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Úsáid `CoreClusterRuntime::connect_real` do chluise fíora; tá na comhpháirteanna eile mar an gcéanna.

## Feidhmeanna

- Gan feidhmeanna: slí fhíor TiKV/PD amháin
- `mock`: cheadaítear cóimhímí TiKV/PD in-inne, do thástáil agus do dhífhabhrúchán ar nós amháin
- `sql`: áirítear timpeallacht riththeachta SQL seachas comhrá `SqlRuntimeEnv` leis, le húsáid arís ag ceannlíonacha dialeacta SQL

Ní bheidh `mock` sa tógáil shcaoilte; ní chuirfidh `sql` isteach ach comhthéacs riththeachta, dialeacta, scagadh, roinnt agus eochracha tairbhinne, ní chuirfidh sé aon pháirseach comhrá isteach.
