# anydb_runtime

Wakati wa uendeshaji wa kundi usio tegemea protokoli, unaoshirikiwa na kila kiini. Sehemu za mbele za PostgreSQL, MariaDB, Oracle na Valkey hushiriki tabaka hili, ili kuzuia sehemu yoyote ya mbele kutegemea kwa kinyume kifurushi kingine cha protokoli.

## Tatizo gani inatatua?

Kila kiini cha ukokotoaji kwenye nodi huchanganua Keyspace, kufungua direktori, kusoma muundo na matumizi, kujiunga na mabadiliko ya direktori, na kusukuma mbele pointi salama za GC. Uwezo huu hautegemei protokoli; kuweka ndani ya kifurushi cha protokoli kungeilazimisha injini kutegemeana.

Crate hii inahifadhi tu sehemu zisizotegemea protokoli:

- Uchanganuzi wa maoni matano ya Keyspace (`<prefix>_sys` na `<prefix>_<engine>` nne)
- Direktori, tabaka la muundo na jumlisho la matumizi kati ya injini
- Ujiunga na mabadiliko ya direktori kwa mpangilio pamoja na uwasilishaji wa ukandamizaji kati ya viini
- Usajili wa pointi salama za PD na kusukuma mbele foleni ya GC ya direktori

## Jinsi ya kutumia

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Katika kundi halisi, tumia `CoreClusterRuntime::connect_real`; viungo vingine vya API hubaki sawa.

## Sifa

- Sifa tupu: njia halisi za TiKV/PD pekee
- `mock`: Huweka kifaa cha uigizaji cha TiKV/PD ndani ya mchakato, kwa ajili ya majaribio na utatuzi wa matatizo kwenye kifaa kimoja
- `sql`: Hujaza mazingira ya uendeshaji ya SQL yasiyotegemea protokoli, `SqlRuntimeEnv`, ili sehemu za mbele za midadako ya SQL ziweze kuyatumia tena

`mock` haiwekwi katika ujenzi wa utoaji; `sql` huingiza tu muktadha wa utekelezaji, midadako, ugawaji wa maneno, ugawaji wa sehemu na ufunguo wa tupu, bila kuingiza chaguzi yoyote ya uchanganuzi wa protokoli.
