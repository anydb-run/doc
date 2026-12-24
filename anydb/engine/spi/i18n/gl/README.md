# anydb_engine_spi

Capa de contratos SPI de despachamento estático para motores multiprotocolo (senpre `!Send` e RPITIT, sen táboas virtuais de `dyn` nin bloqueos entre fíos).

## División dos contratos

- Autenticación e admisión de conexións (`auth`): `EngineLoginReq` extrae dun xeito unificado o SNI de TLS, o parámetro de arranque `org` e `user@org`; `EngineAuthSpi` e o liñal `ConnLease` xestionan as cotas de conexións nas tres capas: organización, base de datos e papel.
- Ciclo de vida das sesións e deshidratación de conexións (`session`): `IdleSessionSpi` e `EngineSessionSpi` establecen as normas para o estacionamento e a recuperación por deshidratación de conexións, a cancelación por tempo agardado en catro niveis e o mestreo de `UsageSlice` nun só núcleo.
- Fluxo compartido de cambios e prevención de bucles (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` e `ReplSourceSpi` / `ReplSinkSpi` unifican os límites de entrada e saída da replicación lóxica dos catro motores.
- Confluencia de medición SaaS (`metering`): `UsageSinkSpi` recibe os fragmentos de facturación incremental emitidos por cada núcleo de traballo, desglosados por motor, organización, base de datos e papel.
- Ensamblaxe de motores (`module`): `EngineModuleSpi` emprega tipos asociados en tempo de compilación para ensamblar estáticamente na topoloxía de execución os portos de distintos protocolos e as vistas de Keyspace.
