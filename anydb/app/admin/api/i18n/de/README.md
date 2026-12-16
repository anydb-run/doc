# Schnittstelle zur Organisationsverwaltung von AnyDB

Verbindung zu den Verwaltungs- und Abrechnungsdatenbanken über [hivk](https://docs.rs/hivk/). Die Plattform konfiguriert Compute-Gruppen; Organisationsadministratoren weisen Datenbankanwender Gruppen zu, und Finanzprogramme lesen ausschließlich den Verbrauch ihrer eigenen Organisation.

Für die Verbindungskonfiguration `hivk::Conf` direkt verwenden. `io_uring` ist auf Linux standardmäßig aktiviert. Damit die Anwendung das Backend auswählen kann, die Standard-Feature dieser Bibliothek deaktivieren und das benötigte [hio](https://docs.rs/hio/)-Backend in der Anwendung aktivieren.

Die Organisationsnummer stammt hier aus der aktuellen AnyDB-Quelle. Nachgelagerte Standorte des Softwareanbieters können lokale Organisationsnummern unabhängig zuweisen; das Backend muss beide gegen die Aktivierungsquittung abgleichen. Anwender eines Standorts können mehreren Organisationen beitreten; Projekte gehören zu Organisationen, und Datenbanken gehören zu Projekten. Projektmitglieder fragen autorisierte Projekte über base0 ab und besitzen keine organisationsweiten Zugangsdaten.

## Verbrauch jeder Datenbank in dieser Organisation anzeigen

Lesezugriff nach UTC-Kalendermonat. Das folgende Beispiel überreicht ein nur-lesbares Kennwort über eine Umgebungsvariable und listet die registrierten Datenbanken der Organisation 42 für Dezember 2026 auf.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` startet bei Cursor 0 und liefert den nächsten Cursor zusammen mit der aktuellen Datenseite. Felder sind Engine und Datenbank-ID, z. B. `pg:1` und `valkey:1`. Felder können sich während der Iteration wiederholen; doppelte Felder entfernen und paginierte Ergebnisse niemals direkt für die Abrechnung summieren.
- Engine und Datenbanknummer mit `let query = scope.query("pg", 1);` festlegen. `org.usage(query).await?` aufrufen, um eine einzelne Datenbank abzufragen. `Scope.user` auf `Some(7)` setzen, um die veröffentlichten Details zu Anwender 7 anzuzeigen. Wenn die Datenbank nicht registriert ist, wird `None` zurückgegeben; ist sie registriert, aber die Synchronisation steht noch aus, ist der zurückgegebene Wert von `Database.usage` gleich `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` führt eine Batch-Punktabfrage durch; es kann auch ein Iterator übergeben werden, der Abfragen liefert. Der Reader verteilt Anfragen in `BATCH`-Gruppen. Die Ergebnisse werden in der Eingabereihenfolge zurückgegeben, wobei Duplikate und leere Plätze für nicht registrierte Datenbanken erhalten bleiben.
- `as_of_ms` ist der Datenstichtag, `cpu_ns` die kumulierten Rechen-Nanosekunden des laufenden Monats, `storage_byte` die aktuellen logischen Bytes und `storage_byte_sec` die kumulierten Byte-Sekunden des laufenden Monats. Der Speicher wird basierend auf der tatsächlichen Nutzung über die Zeit angesammelt; die aktuelle Kapazität dient nur der Anzeige. Bei der CPU wird ausschließlich die Ausführungszeit akzeptiert; die Ende-zu-Ende-Latenz inklusive Netzwerkwartzeit ist nicht als CPU-Zeit zu werten.

## Plattform veröffentlicht Snapshots

Das Backend verbindet sich mit `usage::Publisher` über ein dediziertes Konto, das in der Abrechnungsdatenbank auf `usage:*`-Schlüssel beschränkt ist. Erforderliche Befehle sind `HGET`, `HSET`, `HSETNX`, `EVAL` und `EVALSHA`. Berechtigungen zur Kontokonfiguration werden dem Betriebsprogramm separat erteilt.

`publisher.publish(42, scope.query("pg", 1), &row).await?` akzeptiert einen kumulierten Wert für eine einzelne Datenbank. `Database { name, usage: None }` registriert lediglich eine fehlende Datenbank und überschreibt keine bereits vorhandene Nutzung. Anschließend ist `Some(Usage { ... })` zu übergeben, um den gemessenen Wert zu veröffentlichen.

Für dasselbe Feld wird nur ein neuerer Stichtagszeitstempel akzeptiert; veraltete Snapshots und Wiederholungsversuche mit identischem Inhalt liefern `false`, und Inhaltskonflikte zum selben Zeitstempel lösen einen Fehler aus. Die Veröffentlichung wird abgelehnt, wenn die kumulierte CPU-Zeit oder Byte-Sekunden sinken oder ein vorhandener Snapshot nicht dekodiert werden kann. Die aktuelle Kapazität kann durch Löschvorgänge abnehmen. Die Übersicht und die Benutzeraufschlüsselung stellen zwei Abfrageperspektiven dar und werden nicht doppelt berechnet.

Das Backend validiert Ganzzahlen in Rust und verwendet Lua, um den Rohinhalt atomar zu vergleichen und zu ersetzen, wodurch Präzisionsverluste bei großen Ganzzahlen vermieden werden. Dieser Prozess läuft ausschließlich im Backend. Kundenbeziehungen und Preisgestaltung werden vom Site-Service in [base0](https://atomgit.com/net3/base0) gehandhabt; geschäftliche Abfragen greifen nicht auf die Abrechnungsdatenbank zu.

## Dienste lesen Zeitgrenzen der Gruppe

Die Plattform konfiguriert ein dediziertes schreibgeschütztes Konto über `Admin::set_policy_password`. Dienste verwenden `PolicyReader::local`, um sich über einen lokalen Socket zu verbinden; andere Programme können die Verbindungskonfiguration an `PolicyReader::connect` übergeben.

`cpu_ms(Some((42, 7)))` verwendet ein einziges schreibgeschütztes Skript, um die Schnittmenge der Autorisierungen von Organisation 42 und der Auswahl von Benutzer 7 zu berechnen, und gibt den höchsten einzelnen CPU-Millisekundenwert daraus zurück. Ist die Schnittmenge leer oder wird `cpu_ms(None)` aufgerufen, wird die kostenlose Stufe verwendet. Fehlende Konfiguration, ungültige Zeitlimits und Verbindungsfehler führen jeweils zu Fehlern. Dieses Konto kann weder Gruppierungen ändern noch Nutzungsdaten lesen.

## Administratorgruppen

- Verwenden Sie `Admin::connect`, um sich mit der Administrator-Datenbank zu verbinden. `init` füllt die anfänglichen Gruppen; `set_group` passt das Millisekundenbudget pro Anfrage an. `grant_group` und `revoke_group` aktivieren oder deaktivieren die Gruppen, die einer Organisation zugewiesen werden können.
- `set_org_password` konfiguriert das Gruppenkonto in der Administrator-Datenbank; `set_reader_password` konfiguriert das schreibgeschützte Konto in der Abrechnungsdatenbank. Geben Sie für jede Verbindung jeweils ein `hivk::Conf`-Objekt und ein nicht leeres Passwort an. Bei Remote-Verbindungen sollte `Conf::tls` konfiguriert werden. Bereitstellungen, die Zugriffssteuerungsdateien verwenden, müssen Berechtigungen nach jeder Kontenänderung dauerhaft speichern.
- `Org::connect` verbindet sich mit der Administrator-Datenbank. `group_li` listet zuweisbare Gruppen; `add_user_group` und `remove_user_group` ändern die Auswahl. `user_group_li` gibt die Schnittmenge aus Auswahl und Genehmigungen zurück. `user_cpu_ms` ermittelt den Maximalwert über alle aktiven Gruppen und greift auf die kostenlose Gruppe zurück, wenn keine aktiv ist. Abfragen Sie dies nur beim Anmelden oder bei einer Richtlinienerneuerung.
- Aufrufende Stellen müssen zunächst die Identifikatoren der Organisation, des Benutzers und der Datenbank validieren. Administratorkonten dürfen niemals regulären Anmeldenden zugänglich gemacht werden, und nachgelagerte Kunden dürfen das organisationenweite schreibgeschützte Passwort des Anbieters nicht besitzen.
