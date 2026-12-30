# anydb_runtime

Sameiginlegur klústrakjarni hvers kjarna, óháður samskiptareglum. Framendi fyrir PostgreSQL, MariaDB, Oracle og Valkey deila þessu lagi til að koma í veg fyrir að einn framendi verði óbeint háður samskiptapakkannar annars framenda.

## Hvaða vandamál leysir þetta?

Á hverjum reiknikjarna þarf að greina Keyspace, opna möppur, lesa skipulag og notkun, gerast áskrifandi að breytingum á möppum og færa GC-öryggispunkta áfram. Þessar getur eru óháðar samskiptareglum; væri þær inni í samskiptapakkanum myndi það neyða vélar til að vera háðar hvor annarri.

Þessi crate varðveitir aðeins þann hluta sem er óháður samskiptareglum:

- Greining Keyspace út frá fimm sýnum (`<prefix>_sys` og fjórum `<prefix>_<engine>`)
- Mappur, skipulagslag og samantekt notkunar milli véla
- Raðaðar áskriftir að breytingum á möppum og útbreiðsla ógildingar milli kjarna
- Skráning PD-öryggispunkta og framdrift í GC-röð möppa

## Notkun

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Í raunverulegum klústrum er `CoreClusterRuntime::connect_real` notað í staðinn; önnur viðmót eru óbreytt.

## Eiginleikar

- Ekkert eiginleiki: aðeins raunverulegar TiKV/PD-leiðir
- `mock`: virkjar innri TiKV/PD-hermi, fyrir prófanir og einnótsgagnrýni
- `sql`: fylgir með samskiptaregluhólk SQL-keyrsluferli `SqlRuntimeEnv`, sem SQL-málfræðilegir framendid geta endurnýtt

`mock` kemur ekki fyrir í útgáfubyggðum; `sql` innleiðir aðeins keyrslusamhengi, málfræðilega ágreininga, orðaskiptingu, deilingu og tölu-lykla, en enga samskiptagreini.
