# anydb_runtime

Ein pro Kern geteilter, protokollunabhängiger Cluster-Runtime. Die PostgreSQL-, MariaDB-, Oracle- und Valkey-Frontends teilen sich diese Schicht, damit kein Frontend eine umgekehrte Abhängigkeit zu einem anderen Protokollpaket aufweist.

## Was löst es?

Jeder Kern eines Compute-Knotens muss Keyspaces auflösen, Kataloge öffnen, Organisation und Nutzung lesen, sich für Katalogänderungen abonnieren und GC-Sicherheitspunkte vorantreiben. Diese Funktionen sind protokollunabhängig; würden sie innerhalb eines Protokollpakets platziert, würden sie gegenseitige Abhängigkeiten zwischen den Engines erzwingen.

Dieses Crate behält nur die protokollunabhängigen Teile bei:

- Keyspace-Auflösung in fünf Ansichten (`<prefix>_sys` und vier `<prefix>_<engine>`-Einträge)
- Kataloge, Organisations-Ebene und nutzungskonsolidierte Übersicht über alle Engines
- Katalogänderungs-Abonnements mit Reihenfolgeerhaltung und Invalidierungs-Projektion über Kerne hinweg
- PD-Sicherheitspunkt-Registrierung und Vorantreiben der Katalog-GC-Warteschlange

## Verwendung

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Für echte Cluster wird stattdessen `CoreClusterRuntime::connect_real` verwendet; die übrigen Schnittstellen bleiben unverändert.

## Features

- Keine Features: nur der echte TiKV/PD-Pfad
- `mock`: Aktiviert einen in-Prozess-TiKV/PD-Simulator für Tests und Single-Node-Debugging
- `sql`: Stellt die protokollunabhängige SQL-Laufzeitumgebung `SqlRuntimeEnv` bereit, die von SQL-Dialekt-Frontends wiederverwendet werden kann

`mock` wird nicht in Release-Builds einbezogen; `sql` führt nur Ausführungscontext, Dialekt, Tokenisierung, Partitionierung und Tuple-Keys ein, aber keinen Protokoll-Parser.
