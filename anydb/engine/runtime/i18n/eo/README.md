# anydb_runtime

Protokolo-sendependa klustra rultempo komune uzata de ĉiu kerno. La antaŭflankoj de PostgreSQL, MariaDB, Oracle kaj Valkey kune uzas ĉi tiun tavolon, evitante, ke iu ajn antaŭflanke reverse dependu de alia protokola pakaĵo.

## Kiun problemon ĝi solvas

Ĉiu komputa nodo por ĉiu kerno bezonas analizi Keyspace, malfermi direktoriojn, legi organizadon kaj uzadon, aboni direktoriajn ŝanĝojn kaj antaŭenigi GC-sekurecajn punktojn. Ĉi tiuj kapabloj estas sendependaj de la linia protokolo; meti ilin interne de protokola pakaĵo devigus la motorojn reciproke dependi unu de la alia.

Ĉi tiu crate konservas nur la protokolo-sendependajn partojn:

- Kvinrigta analizo de Keyspace (`<prefix>_sys` kaj kvar `<prefix>_<engine>`)
- Direktorioj, organiza tavolo kaj intermotoraj uzadaj resumoj
- Ordigitaj abonoj al direktoriaj ŝanĝoj kaj interkernaj malvalidigaj projekcioj
- Registriĝo de PD-sekurecaj punktoj kaj antaŭenigo de la direktoria GC-vico

## Uzmaniero

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Vera klustro uzas `CoreClusterRuntime::connect_real`; la ceteraj interfacoj restas samaj.

## Trajtoj

- Nulaj trajtoj: nur la realaj TiKV/PD-vojoj
- `mock`: ebligas en-procezan TiKV/PD-simulilon, por testado kaj unumaŝina deĉifrado
- `sql`: alportas protokolo-sendependan SQL-rultempan medion `SqlRuntimeEnv`, por reuzo de SQL-dialektaj antaŭflankoj

`mock` ne estos inkluzivita en publikigitaj konstruoj; `sql` alportas nur la ekzekutan kontekston, dialektojn, vortumadon, partigojn kaj tuplo-ŝlosilojn, sen ajna protokola analizilo.
