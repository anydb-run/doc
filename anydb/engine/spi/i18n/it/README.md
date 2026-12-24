# anydb_engine_spi

Strato di contratto SPI a dispatch statico per motori multi-protocollo (intero percorso con `!Send` e RPITIT, zero tabelle di virtualità `dyn` e lock inter-thread).

## Partizione dei contratti

- Autenticazione e ammissione delle connessioni (`auth`): `EngineLoginReq` estrae in modo unificato il TLS SNI, i parametri di avvio `org` e `user@org`; `EngineAuthSpi` e il lineare `ConnLease` gestiscono le quote di connessione a tre livelli: organizzazione/database/ruolo.
- Ciclo di vita della sessione e disidratazione delle connessioni (`session`): `IdleSessionSpi` e `EngineSessionSpi` specificano lo stazionamento per disidratazione, il ripristino, l'annullamento per timeout a quattro livelli e il campionamento `UsageSlice` su singolo core.
- Flusso di modifiche condiviso e prevenzione del loopback (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` e `ReplSourceSpi` / `ReplSinkSpi` unificano i confini in ingresso e in uscita della replica logica dei quattro motori.
- Aggregazione delle metriche SaaS (`metering`): `UsageSinkSpi` riceve i frammenti incrementali di fatturazione per motore, organizzazione, database e ruolo emessi dai singoli core di lavoro.
- Assemblaggio dei motori (`module`): `EngineModuleSpi` assembla staticamente nella topologia di esecuzione porte di protocollo diverse e viste di Keyspace tramite tipi associati a tempo di compilazione.
