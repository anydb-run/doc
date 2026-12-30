# anydb_fts

Die drei sekundären Fähigkeiten von anydb: Volltextsuche, zeilenbasierte Sicherheit und Cluster-Ereignisbenachrichtigungen.

Die drei Subsysteme sind voneinander unabhängig und werden alle nach dem Single-Core-Ownership-Prinzip konzipiert: Sitzungen, Plan-Caches und Speicher-Handles werden nicht über Threads hinweg geteilt; über Kerngrenzen hinweg werden Nachrichten ausschließlich über `hio_mesh` übermittelt.

## Volltextsuche

`TsVector` speichert nach Wörterbuchreihenfolge sortierte Token sowie deren Positionen und Gewichte; `TsQuery` unterstützt `&`, `|`, `!` und Positionsphrasen mit `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Die englische Konfiguration verwirft Stoppwörter, zählt die Positionen jedoch weiter; dadurch entspricht der Abstand zwischen über Stoppwörter hinweg liegenden Phrasen dem von PostgreSQL. Die Tokenisierung beschränkt sich auf die Kleinumwandlung von ASCII-Zeichen; mehrbyteige Zeichen bleiben in ihren ursprünglichen Bytes erhalten.

Im invertierten Index wird nicht die gesamte Posting List in einem einzigen Schlüssel gespeichert. Alle Zeilen teilen sich das Präfix `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` ermöglicht es Nicht-SQL-Engines, stattdessen das logische Präfix `v{org}{db}V{ver}` zu verwenden:

- `\x00 || Token || \x01 || u48-Shard`: komprimierter Shard; der Wert ist ein `roaring::RoaringBitmap`, wobei jeder Shard höchstens `2^16` Dokument-Offsets enthalten kann.
- `\x02 || doc_id`: kompakte Zeile von der Dokument-ID zum Handle; `\x03 || Typ || Handle`: vom Handle zur Dokument-ID.
- `\x04 || Token || \x01 || doc_id`: bei Online-Schreibvorgängen erfasste Inkremente von `+1` bzw. `-1`.
- `\x06 || doc_id`: vollständiger `tsvector`, der nur bei Phrasen oder zur exakten Überprüfung der Sortierung gelesen wird.
- `\x07 || doc_id`: BM25-Statistikzeile, die die Dokumentlänge und die Termfrequenz jedes Tokens kodiert; für die Sortierung muss der vollständige Vektor nicht erneut gelesen werden.

Die Dokument-IDs werden von der `GinDoc`-Sequenz von `anydb_autoid` zugewiesen; bei Neustarts, Löschungen oder Komprimierungen erfolgt keine Zurücksetzung.

Bei der booleschen Auswertung wird die Abfrage zunächst in ein Postfix-Programm kompiliert und anschließend iterativ ausgeführt, ohne für jeden Knoten ein boxed Future zu erzeugen. `Not` scannt die Dokumentzeilen mittels eines streambasierten Komplements und materialisiert nicht mehr sämtliche Dokumente; negative Terme bei `And` werden direkt von den Ergebnissen der vorangehenden Terme abgezogen. Die Negation von Phrasen und gewichteten Termen erfordert weiterhin eine exakte Überprüfung anhand Position oder Gewicht; daher werden alle Kandidaten beibehalten und durch eine Rücktabellen-Verifikation eingeengt. Die Rücktabellen-Verifikation liest Vektoren und Handles seitenweise gemäß `SCAN_PAGE`, sodass bei breiten Abfragen nicht sämtliche Vektoren gleichzeitig im Speicher verbleiben.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

In der Produktionsumgebung bindet `TiKvGinStore` den `GinStore` an den aktuellen `SqlTxn`. Jede Lese- oder Schreibmethode prüft und wendet zunächst das `TimeoutBudget` des Aufrufers an; ein abgelaufenes Budget führt vor dem Absenden der Stapelanfrage zu `Error::Timeout`. Die übrige `GinStore`-Implementierung kann für Einbettungen und Tests verwendet werden.

## Zeilenbasierte Sicherheit

`RlsPolicy` entspricht einer Zeile in `pg_policy`. `RlsPlanner::compile` kompiliert eine `RlsRequest` zu `using`, `check`, einer Sicherheitsbarriere und einem Plan-Cache-Schlüssel.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Die Kombinationsregeln sind mit PostgreSQL konsistent: `PERMISSIVE`-Richtlinien werden zunächst per `OR` kombiniert, `RESTRICTIVE`-Richtlinien anschließend per `AND`; zwischen den beiden Gruppen gilt ebenfalls `AND`. Liegt keine anwendbare permissive Richtlinie vor, wird standardmäßig abgelehnt. Ein leeres `role_li` einer Richtlinie steht für `PUBLIC`.

`WITH CHECK` gilt für `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` und `COPY FROM`. Wird bei einer Aktualisierungsanweisung kein `WITH CHECK` angegeben, wird stattdessen `USING` verwendet. Ein Fehlschlag der Überprüfung führt zu `Error::RlsViolation` mit dem SQLSTATE `42501`; die Fehlermeldung benennt die erste Richtlinie, die tatsächlich einen `WITH CHECK`-Ausdruck beigetragen hat, nicht jedoch eine Richtlinie, die nur an `USING` beteiligt war oder ausschließlich für `SELECT` verwendet wurde.

Die `LEAKPROOF`-Barriere teilt das Richtlinienprädikat in zwei Teile auf:

- `barrier.pushdown` enthält ausschließlich leakproof-Ausdrücke und kann sicher in die Speicherung oder den Index verschoben werden;
- `barrier.local` enthält die übrigen Ausdrücke und muss oberhalb der Barriere ausgewertet werden.

Vom Benutzer bereitgestellte nicht-leakproof-Bedingungen werden niemals vor dem Richtlinienprädikat ausgeführt; bei `1 / (secret - 10)` sind die durch die Richtlinie verbergten Zeilen nicht sichtbar. `AND` wird termweise aufgeteilt; sobald ein Zweig innerhalb von `OR` nicht leakproof ist, verbleibt der gesamte `OR`-Ausdruck lokal.


Der Plan-Cache-Schlüssel `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` enthält die nach der Auflösung des Sicherheitskontexts der Ansicht ermittelte gültige Rolle sowie den in das Prädikat festgeschriebenen Bereich von Schema A. Bei Ansichten mit `SECURITY DEFINER` werden Richtlinien anhand der Rolle des Besitzers abgeglichen; über `SecurityMode::definer` werden explizit die Flags `bypass_rls` und `is_owner` des Besitzers mitgeführt. Dadurch können Aufrufer mit `BYPASSRLS` oder als Tabellenbesitzer die Berechtigungen dieser Funktion nicht erhöhen; bei `SECURITY INVOKER` werden die eigenen Flags des Aufrufers verwendet.

Eine Anweisung wie `INSERT ... ON CONFLICT DO UPDATE` oder `MERGE` kann mehrere Ausführungszweige durchlaufen. `RlsPlan::branch_check_li` und `branch_using_li` bewahren für jede Aktion separate Prädikate; `enforce_branch` und `visible_branch` überprüfen nur den tatsächlich ausgeführten Zweig, während `enforce` den konservativen `AND`-Zusammenhang aller Zweige beibehält.

`FilterPlan::barrier` gibt an, ob nach der Zusammenführung des Richtlinienprädikats mit den Benutzerbedingungen weiterhin eine Barriere erforderlich ist. Selbst wenn die Richtlinie vollständig leakproof ist, bleibt dieses Flag wahr, sofern die Benutzerbedingung nicht leakproof ist.

## Cluster-Benachrichtigungen

`NotifyBuffer` speichert `NOTIFY`-Nachrichten vorübergehend innerhalb einer Transaktion:

- Die Nutzlast ist auf 8000 Bytes, der Kanalname auf 63 Bytes begrenzt;
- Innerhalb derselben Transaktion werden `(Kanal, Nutzlast)`-Paare dedupliziert;
- `SAVEPOINT` zeichnet die Verschachtelungstiefe auf; `RELEASE` führt die Benachrichtigungen der inneren Ebene mit denen der übergeordneten Ebene zusammen, während `ROLLBACK TO` nur die inneren Benachrichtigungen verwirft;
- Nur wenn der Aufrufer `COMMIT` ausführt, schreibt `commit_buffer` die Überlebensbenachrichtigung in den `MutationOverlay` derselben Transaktion.

Der Schlüssel von `SYS_NOTIFY_LOG` lautet:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alle Scans und GC-Vorgänge beginnen mit dem Präfix `(org_id, database_id)` und sind organisationsübergreifend nicht sichtbar. Die Zeitintervalle werden nach TSO-physikalischen Millisekunden in 60-Sekunden-Schritten aufgeteilt. Der GC löscht nur vollständige Intervalle und berührt das aktuelle Intervall nicht.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` erhält bei der Konstruktion den Startwert `now_tso` und abonniert ab diesem Zeitstempel; frühere historische Daten werden nicht erneut verarbeitet. `poll` scannt jedes Mal ab diesem Wasserstand neu und dedupliziert anhand der persistierten Schlüssel: Die Schlüssel sind nach `start_ts` sortiert, doch Transaktionen werden in der Reihenfolge ihrer Commit-Operation sichtbar. Würde man die Schlüsselreihenfolge als Wasserstand verwenden, würden spät committete, lang laufende Transaktionen dauerhaft übersprungen. Die Deduplizierungsmenge ist der Preis für diese Korrektheit; `advance_since_ts` hebt den Wasserstand auf die vom GC sichere Commit-Grenze an und bereinigt alle Schlüssel unterhalb dieser Grenze, sodass die Menge bei langfristigen Abonnements begrenzt bleibt.

`poll` fügt den Frame `'A'` in die Warteschlange der Zielsitzung ein und weckt über `CoreWakeGate` von `WakeMatrix` den entsprechenden Worker Core. Ein laufender Core erzeugt keinen Systemaufruf; erst der Übergang aus dem Schlafzustand führt zu einer tatsächlichen Aufweckung. `drain_core_frame_li` übergibt alle ausstehenden Frames eines Cores an den Infra Core, der sie über das Mesh sendet. Schließlich wird `SessionNotifyQueue` vom Worker Core selbst gehalten und mit `ready_for_query` freigegeben.

Die Frames jeder Sitzung werden nur an der Grenze von `ReadyForQuery('I')` gesendet. Grenzen `T` oder `E` bleiben zwischengespeichert, sodass Benachrichtigungen nicht mitten in mehrere `DataRow`-Zeilen eingefügt werden.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Nutzungsbedingungen

- Ein Index und eine Channel-Abonnementmenge werden von einem einzigen Core besessen; Schreiber teilen keinen Speicher, sondern übermitteln Daten über `hio_mesh` zwischen Cores.
- Dokumentpositionen verwenden `u16`; ein einzelnes Dokument kann damit 16383 Token-Positionen darstellen.
- Die Tokenisierung konvertiert nur ASCII-Groß- und Kleinschreibung; der Tokenizer führt keine Stemming durch, und die Konfiguration `english` filtert lediglich Stoppwörter.
- Die Operanden von Positionsphrasen müssen Token oder Token-Ketten sein; bei der Einbeziehung boolescher Teilausdrücke in `<->` können keine Positionsintervalle angegeben werden.
- `NotifyHub` abonniert auf Hub-Ebene anhand des Wasserstands und stellt durch Schlüssel-Deduplizierung sicher, dass spät committete Transaktionen nicht verloren gehen; das persistente Log selbst ist keine Warteschlange für die Commit-Reihenfolge.
- `drain_core_frame_li` ist der Übergabepunkt zwischen Cores: Die Frames verlassen die Hub-Mapping-Struktur und gelangen über das Mesh zu dem Worker, der die jeweilige Sitzung besitzt.
- Der GC arbeitet in Einheiten vollständiger Zeitintervalle; das aktuelle Intervall wird nicht vorzeitig bereinigt.

## Tests

`engine/fts/tests/` deckt Folgendes ab:

- Schnittmengen häufiger Wörter über Shards hinweg sowie komprimierte Zusammenführungen. Der Test beginnt mit der Vergabe von Dokumentnummern vor den Shard-Grenzen und prüft die automatische Zusammenführung, inkrementelle Bereinigungen auf manuelle Anforderung sowie die Übereinstimmung der Treffer-Mengen vor und nach der Zusammenführung;
- Phrasen `<->` und Abstände `<N>`, Tombstones sowie Rekonstruktionen;
- Kombinationen von RLS-Modi „locker"/„streng", Standardablehnung, `42501` bei `WITH CHECK`, Verzweigungsprüfungen für ON CONFLICT/`MERGE`, `LEAKPROOF`-Barrieren, den Wirkungsbereich von Schema A sowie die Cache-Schlüssel für Pläne;
- Benachrichtigungsdeduplizierung, Rollbacks von `SAVEPOINT`, Schreiben von Commit-/Rollback-Protokollen, Isolation von Organisationen und Datenbanken, kein erneutes Abspielen des Startverlaufs, spät committete Transaktionen, Frame-Übergaben zwischen Cores, Aufwecken schlafender Cores sowie die Frame-Grenze von `ReadyForQuery('I')`.
