# anydb_catalog

Unbegrenzte `u64`-Verzeichnisse, physisches Layout mit einspurigem `phys_table_id` und millisekundengenaue Invalidierung in anydb.

Der vierstufige Namensraum `OrgId -> DatabaseId -> SchemaId -> TableId` ist unbegrenzt. Metadaten werden in reservierten Systemtabellen mit `phys_table_id` im Bereich `1..=1023` gespeichert. Einzelne Objekte werden bei Bedarf punktweise abgefragt; der im Hauptspeicher verbleibende Bestand hängt ausschließlich von der Anzahl der Hot-Tabellen ab.


## Verwendung

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Globale Bezeichner werden einheitlich von `anydb_autoid::SysIdAllocator` zugewiesen; die Verzeichnisebene hält keinen lokalen Allokator mehr.

## Schnittstelle

### Namensraum und Systemtabellen

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: Zeilen für punktweise Abfragen nach `(org, database, schema, table)`.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` für umgekehrte Nachschlüsse; der Bereich `1..=16383` ist fest für eingebaute Bootstrap-Objekte reserviert, Benutzerobjekte beginnen bei `16384`.
- Der CDC-Metadatenbereich ist `[SYS_META_DB, 64)` und umfasst Datenbanken, Schemata, Objekte, umgekehrte OID, Rollentabellen sowie Organisations-Systemtabellen; `meta_stream_range` verwendet ein neunbytes langes Tabellenpräfix als Grenze und deckt dabei sowohl den Zeilenraum `_r` als auch den Indexraum `_i` ab.
- Die Koordinierungstabellen liegen im Bereich `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; die hochfrequentierte `SYS_SSI_EPOCH=72`. Keine davon fließt in den CDC-Metadatenstrom ein.
- Der Nicht-CDC-Systembereich `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` deckt den gesamten Bereich ab. Die Schlüssel-Kodierung und -Dekodierung endet mit `org_id_be || db_id_be || ... || node_id` und ermöglicht sperrfreie Aktualisierungen pro Knoten.
- `SYS_AUTOID`: Wasserstand des inkrementellen Fensters, der Schlüssel lautet `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` definieren den exakten Bereich für die organisationsspezifische Bereinigung.
- `SYS_GC_LEASE`: Lease für den GC-Koordinator je Keyspace. Der Inhaber wird durch eine 128-Bit-prozess-eindeutige Kennung dargestellt; die Ablaufzeit entspricht dem physischen Millisekunden-Zeitstempel von PD TSO; `Catalog::acquire_gc_lease` verwendet denselben `start_ts` für Lesevorgang, Ablaufprüfung und CAS-Schreibung; bei Fehlen wird `Assertion::NotExist` ausgelöst.
- `SYS_NODE_LEASE`: Knoten-Herzschlag, der die Knotennummer, den Lease-Inhaber, die bereits angewendete Schema-Version sowie den `start_ts` des ältesten aktiven Transaktions erfasst.

Alle Systemtabellen folgen dem Muster `b't' || encode_i64(id) || b"_r"` und können direkt TiKV-Transaktionen, Row v2 und CDC nutzen. Die Verzeichnisebene und die Autoid-Ebene teilen denselben Commit-Kernel: In einer einzelnen Region und solange die Schlüsselanzahl die Obergrenze nicht überschreitet, wird ein einphasiger Commit versucht; bei Treffer von `already_committed_ts` erfolgt sofort Erfolg; während ein einphasiger Vorgang noch offen ist, wird der Primärschlüsselstatus per Lesezugriff geprüft; nach Eintritt in die zweite Phase werden für Sekundärschlüssel keine Rollbacks mehr gesendet.

### Physisches Layout mit einspurigem `phys_table_id`

- Physische Tabellen, Schemata, Ansichten, Sequenzen, OID, Zeilennummern, GIN-Dokumentnummern, GC-Aufgabennummern und DDL-Jobnummern werden einheitlich durch das zustandslose monotone Fenster von `anydb_autoid` zugewiesen; alle Rechenknoten teilen sich dieselbe Wasserstandszeile.

### Cache und Invalidierung

- `BoundedLru`: `hio_slab::Slab`-Slots kombiniert mit einer invasiven doppelt verketteten Liste; Treffer, Einfügung und Verdrängung laufen jeweils in O(1) ab. Die Slot-Tabelle und der Index wachsen bei Bedarf; bei der Freigabe leerer Slots werden die Container zugeschnitten und freigegeben.
- `CatalogCache` speichert `Rc<TableMeta>` sowie dialektspezifische Erweiterungen; bei einem Treffer erfolgt eine Null-Kopie-Lieferung. `get_cached` gibt den gemeinsam genutzten Eintrag direkt zurück.
- `CatalogInvalidation`: Eine `Copy`-Nachricht, die lediglich fünf `u64` enthält und über das `hio`-Mesh kernübergreifend verbreitet werden kann. `table_id == 0` bewirkt die Leerräumung des gesamten Caches; andernfalls wird nur die Zielinvalidierungstabelle verdrängt. `apply_invalidation` leiht sich lediglich `&self`.
- `MetaStream::invalidation`: Projektion von CDC-Ereignissen innerhalb des neunbytes langen Metadatenbereichs auf Invalidierungsnachrichten; Schlüssel außerhalb der Metadaten werden ohne Allokation übersprungen.

### Metadatenmodell

- `ColumnMeta`: `col_id >= 1`; `default_val` unterstützt das Nachtragen von Spalten ohne Neuenschreibung mit Row v2; `attgenerated` unterscheidet zwischen normalen, gespeichernd generierten und virtuell generierten Spalten.
- `ConstraintMeta`: Unterstützt erstklassige `NOT NULL`-Constraints in PostgreSQL 17+ (`contype = 'n'`) sowie `conenforced` und `conperiod`.
- `IndexMeta`: Speichert Ordinalausdruck-Bytes, `nulls_not_distinct`, `INCLUDE`-Spalten und den Online-Status.
- `OrgMeta`: `timeout_ceiling` ist die oberste organisatorische Autorität, `max_conn` begrenzt die Verbindungsanzahl der Organisation (`0` = unbegrenzt), `require_tls` erzwingt TLS auf Organisationsebene.
- `DatabaseMeta`: Neben DB-Name, Eigentümer und Sortierinformationen wurden `timeout_ceiling` und `max_conn` hinzugefügt; bei Schreibvorgängen dürfen diese nicht breiter sein als die zugehörige Organisation.
- `RoleMeta`: Speicherung nach `(org_id, role_id)`, Nameindex auf `(org_id, name)`; enthält `scope`, `allowed_db_id`, Login- sowie DB-Erstellungs-, Rollen-Erstellungs-, Audit- und Replikationsflags, `conn_limit`, `rolvaliduntil`, SCRAM-Verifier und `timeout_ceiling`. Unterschiedliche Organisationen können jeweils eigene Rollen mit gleichem Namen wie `app`, `readonly` besitzen.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Bei Schreibvorgängen wird geprüft, dass die untergeordnete Ebene nicht breiter als die Organisation ist; Grenzüberschreitungen geben SQLSTATE `42501` zurück, eine gleichnamige Rolle innerhalb derselben Organisation gibt `42710` zurück; Erstellung und Umbenennung nutzen Nichtexistenzassertionen zur Gewährleistung der Eindeutigkeit des Nameindex, Löschung und Umbenennung pflegen den Nameindex synchron.
- `TableMeta.tier_policy`: Kalt-/Heißschichtung und Schreibstrategie, Standardwert `HOT_ONLY`.
- `DatabaseMeta`: Ergänzung von `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Die Kodierung weist genau ein kanonisches kompaktes Format auf: feste Kernfelder, gefolgt von einem optionalen Dialekt-TLV-Endabschnitt. Arrayspalten behalten sowohl die konkrete `*Array`- als auch die `AnyArray + elem_type`-Darstellung bei; `elem_type` ermöglicht einen verlustfreien Rundlauf.
- Alle zusammengesetzten Schreiboperationen führen Lesevalidierung und Vorauschreibungsverarbeitung innerhalb desselben `start_ts` aus; `register_table` protokolliert vor dem Schreiben den beobachteten Invaliationswasserstand und füllt nach dem Commit den Cache nach Aktualität auf.
