# anydb_engine_spi

Statisch dispatchender SPI-Vertragslayer für Multi-Protocol-Engines (durchgehend `!Send` und RPITIT, ohne `dyn`-Vtabellen oder Cross-Thread-Locks).

## Vertragsaufteilung

- Identitätsprüfung und Verbindungszulassung (`auth`): `EngineLoginReq` extrahiert einheitlich TLS-SNI, den `org`-Startparameter und `user@org`; `EngineAuthSpi` und das lineare `ConnLease` steuern die Verbindungsquoten auf drei Ebenen (Organisation/Datenbank/Rolle).
- Sitzungslebenszyklus und Verbindungs-Dehydratation (`session`): `IdleSessionSpi` und `EngineSessionSpi` regeln das Einparken bei Dehydratation, die Wiederaufnahme, den Abbruch durch Zeitüberschreitung auf vier Stufen sowie das `UsageSlice`-Sampling auf einem Kern.
- Geteilte Änderungsströme und Loop-Vermeidung (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` sowie `ReplSourceSpi` / `ReplSinkSpi` vereinheitlichen die eingehenden und ausgehenden Grenzen der logischen Replikation über vier Engines.
- SaaS-Messwert-Aggregation (`metering`): `UsageSinkSpi` empfängt die inkrementellen Rechnungs-Slices, die von den Arbeitskernen nach Engine, Organisation, Datenbank und Rolle aufgeschlüsselt werden.
- Engine-Assembly (`module`): `EngineModuleSpi` bindet unterschiedliche Protokollports und Keyspace-Ansichten per kompilierzeitbezogener assoziierter Typen statisch in die Laufzeit-Topologie ein.
