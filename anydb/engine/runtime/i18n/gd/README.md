# anydb_runtime

Rùnadh clùstair neo-eisimeileach bho phròtacal, air a roinn gach cridhe. Tha na sreathan aghaidh airson PostgreSQL, MariaDB, Oracle agus Valkey a' co-roinn an t-sreath seo, gus casg a chur air sreath aghaidh sam bith bho bhith an urra gu cùl ri pasgan pròtacal eile.

## Dè an duilgheadas a dh'fhuasglas e?

Feumaidh gach cridhe aig nòd coimpiutaireachd Keyspace a mhìneachadh, an clàr-fhaidhle fhosgladh, an structar agus an cleachdadh a leughadh, atharrachaidhean air a' chlàr-fhaidhle a leantainn, agus puingean sàbhailteachd GC a chur air adhart. Chan eil na comasan seo ceangailte ri pròtacal-lainn; nan cuireadh iad taobh a-staigh pasgan pròtacail, bhiodh sin a' toirt air innealan a bhith an urra ri chèile.

Chan eil an crate seo a' gleidheadh ach na pàirtean neo-eisimeileach bho phròtacal:

- Mìneachadh Keyspace ann an còig seallaidhean (`<prefix>_sys` agus ceithir `<prefix>_<engine>`)
- Clàr-fhaidhle, rèiteachadh structair agus cruinneachadh cleachdaidh thar innealan
- Leantainn atharrachaidhean clàr-fhaidhle ann an òrdugh agus sgaoileadh neo-dhligheachd thar chridheachan
- Clàradh puingean sàbhailteachd PD agus cur air adhart còrd GC a' chlàr-fhaidhle

## Mar a chleachdar e

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Ann an clùstair fìor, cleachd `CoreClusterRuntime::connect_real`; tha na h-eadar-aghaidhean eile mar an ceudna.

## Feartan

- Gun fheartan: dìreach slighean fìor TiKV/PD
- `mock`: Cuir air bhog emuladairean TiKV/PD taobh a-staigh a' phròiseis, airson deuchainnean agus debug aon-nòid
- `sql`: Cuir an àrainneachd rùn SQL neo-eisimeileach bho phròtacal `SqlRuntimeEnv` ris, airson a' chleachdadh a-rithist le sreathan aghaidh diofar chànanan SQL

Chan eil `mock` a' dol a-steach do thogail foillseachaidh; chan eil `sql` a' toirt a-steach ach co-theacsa rùn, diofar chànanan, sgoltadh facal, roinneadh agus iuchraichean-tuiple, gun phròiseasaiche pròtacal sam bith.
