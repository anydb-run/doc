# anydb_runtime

Magonként megosztott, protokollfüggetlen klaszter-futtatókörnyezet. A PostgreSQL, MariaDB, Oracle és Valkey front-endek közösen használják ezt a réteget, így egyik front-end sem épít fordított függőséget a másik protokollcsomagára.

## Milyen problémát old meg?

Egy számítási csomópont minden magján szükséges a Keyspace elemzése, a katalógus megnyitása, a szervezeti és használati adatok beolvasása, a katalógus-változásokra való előfizetés és a GC biztonságos pontok előretolása. Ezek a képességek függetlenek a hálózati protokkoltól; ha a protokollcsomagokba helyeznénk őket, a motorok közötti kölcsönös függést kényszerítenénk ki.

Ez a crate csak a protokollfüggetlen részeket tartalmazza:

- Ötnézetes Keyspace-elemzés (`<prefix>_sys` és négy `<prefix>_<engine>`)
- Katalógus, szervezeti sík és motorok közötti használati adatok összesítése
- Sorfrendezett katalógus-változási előfizetés és magok közötti érvénytelenítési vetület
- PD biztonságos pont regisztrálása és a katalógus GC-sorának előretolása

## Használat

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Valódi klaszter esetén a `CoreClusterRuntime::connect_real` hívandó, a többi interfész változatlan.

## Jellemzők

- Üres jellemzőkészlet: kizárólag valódi TiKV/PD útvonal
- `mock`: folyamaton belüli TiKV/PD szimulátor engedélyezése teszteléshez és egygépes hibakereshetéshez
- `sql`: protokollfüggetlen SQL futtatókörnyezet (`SqlRuntimeEnv`) csatolása SQL-dialektusú front-endek újrahasznosításához

A `mock` nem kerül be a kiadási buildbe; a `sql` csak a végrehajtási kontextust, a dialektust, a tokenizálást, a particiónálást és a tömbkulcsot emeli be, semmilyen protokoll-elemző nélkül.
