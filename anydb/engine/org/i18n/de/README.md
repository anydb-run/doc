# AnyDB-Organisationsverzeichnis

Organisationen werden engine-übergreifend geteilt. Das Systemverzeichnis bildet vertrauenswürdige Quellen und die darin enthaltenen Bindungsnummern auf Organisationsnummern ab. Verschiedene Quellen können dieselbe Bindungsnummer verwenden. Geschäftssysteme behalten ihre eigenen Mitglieder, Projekte und Zahlungsbeziehungen bei.

## Organisationsstatus

`TiKvOrgStore::set_org_suspended` aktualisiert nur den Hauptdatensatz der Organisation. Für Anmeldung, Zugangskontrolle, Benutzerbindung und Datenbanköffnung wird `OrgMeta::check_engine` wiederverwendet; zuerst wird die Verfügbarkeit der Organisation geprüft, anschließend die Engine-Berechtigungen. Bei der Wiederherstellung einer Organisation bleiben separat deaktivierte Engines und Anmeldungen erhalten. Ein erneuter Versuch, eine Organisation zu erstellen, setzt den Status nicht zurück.

Die Deaktivierung einer Organisation schreibt nur einen Datensatz; wiederholte Aufrufe führen zu keinem weiteren Schreibvorgang. Nachdem der Arbeitskern ein Deaktivierungsereignis erhalten hat, trennt er alte Verbindungen anhand der Organisationsnummer und des Zeitstempels des ersten Zugriffs. Beim Aufwachen schlafender Verbindungen wird derselbe Zeitstempel weiterverwendet. Deaktivierung und Wiederherstellung werden auch innerhalb derselben Benachrichtigungspackung separat verarbeitet; verspätete Deaktivierungsbenachrichtigungen dürfen keine nach der Wiederherstellung erneut authentifizierten Verbindungen trennen. Normale Abfragen müssen hierfür das Organisationsverzeichnis nicht erneut abfragen.

Bei der Rückgabe von Verwaltungsbefehlen ist der Organisationsstatus bereits committet. Verbindungsabbrüche zwischen Knoten hängen weiterhin von der Zustellung der Benachrichtigungen ab. Richtlinien und Nutzungsdaten für eigenständige Bereitstellungen müssen separat für das Lesekonto widerrufen werden.

## Datenbank erstellen

`TiKvOrgStore::create_db` führt eine Deduplizierung nach Quelle, Organisation, Namespace und Ticketnummer durch. Der Anzeigename ist innerhalb von Organisation, Raum und Engine eindeutig. Die Engine installiert Ressourcen über `DbEngine` idempotent; das Systemverzeichnis veröffentlicht zuletzt den dedizierten Benutzer und die Anmeldung. Nach einer Verbindungsunterbrechung werden dieselben Parameter und Prüfzeichen wiederverwendet. Ein erneutes Abspielen setzt weder das Passwort zurück, noch stellt es bereits widerrufene Berechtigungen wieder her.

Für den physischen Datenbanknamen und den Standard-Anmeldnamen wird `db_<Datenbanknummer>` verwendet. Die logische Datenbanknummer von Valkey beeinflusst nur den Schlüsselbereich dieser Datenbank; ein Wechsel der logischen Datenbank ändert weder die Organisation, die Datenbanknummer noch den abrechnungspflichtigen Benutzer. Normale Geschäftsabfragen analysieren Ressourcen nicht anhand des Anzeigennamens.

## Zwei Anmeldungen demselben Benutzer zuweisen

Das Verwaltungsprogramm führt zunächst eine Authentifizierung durch und stellt sicher, dass beide Anmeldungen zur aktuellen Organisation gehören. Im folgenden Beispiel wird die Valkey-Anmeldung vor dem Öffnen der Verbindung mit einer bereits vorhandenen PostgreSQL-Anmeldung verknüpft. Ein vollständiges Beispiel finden Sie unter `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Wird `None` übergeben, erhält die nicht gebundene Anmeldung eine neue Benutzernummer. Wird eine Anmeldung aus einer Quelle übergeben, muss diese Quelle bereits gebunden sein. Beide Anmeldungen müssen für die Anmeldung zugelassen sein. Eine doppelte Bindung gibt die ursprüngliche Nummer zurück; ein Wechsel zu einem anderen Benutzer schlägt fehl.
- Für die Verwaltungsdatenbank werden die Organisationsnummer und `owner.get()` übergeben. Die Rollennummer ist nur innerhalb der Engine gültig; ein gleicher Name oder eine gleiche Nummer beweist nicht, dass es sich um denselben Benutzer handelt. Solange eine alte Anmeldung nicht gebunden ist, wird nur die Standardgruppe verwendet.
- `TiKvOrgStore::bind_user` gibt die Benutzernummer und einen optionalen Commit-Zeitstempel zurück. Bei Schreibvorgängen muss der Anmeldecache ungültig gemacht werden. Bei Operationen über `EngineCtx::bind_user` des PostgreSQL-Hosters werden die registrierten Anmeldecaches benachrichtigt. Bereits angemeldete Sitzungen müssen sich erneut authentifizieren, um die neue Identität zu erhalten.
- Die Benutzernummer wird zusammen mit den Anmeldedaten in TiKV gespeichert. Derzeit muss die Bindung über die Rust-Schnittstelle aufgerufen werden. Richtlinien und Nutzungsdaten können über `hivk` oder `valkey-cli` abgerufen werden.
