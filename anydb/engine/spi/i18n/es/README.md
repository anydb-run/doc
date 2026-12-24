# anydb_engine_spi

Capa de contrato SPI de despacho estático para motores multiprotocolo (con `!Send` y RPITIT en todo el recorrido, sin tablas virtuales `dyn` ni bloqueos entre hilos).

## División de contratos

- Autenticación y admisión de conexiones (`auth`): `EngineLoginReq` extrae de forma unificada el TLS SNI, el parámetro de arranque `org` y `user@org`; `EngineAuthSpi` junto con la `ConnLease` lineal controlan los cupos de conexión en tres niveles: organización / base de datos / rol.
- Ciclo de vida de sesiones y deshidratación de conexiones (`session`): `IdleSessionSpi` y `EngineSessionSpi` definen las normas para el estacionamiento por deshidratación de conexiones, su recuperación, la interrupción por expiración en cuatro niveles y la toma de muestras de `UsageSlice` de un solo núcleo.
- Flujo de cambios compartidos y prevención de bucles (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` y `ReplSourceSpi` / `ReplSinkSpi` unifican las fronteras de entrada y salida de la replicación lógica de los cuatro motores.
- Agregación de medición SaaS (`metering`): `UsageSinkSpi` recibe las porciones incrementales de facturación desglosadas por motor, por organización, por base de datos y por rol, emitidas por cada núcleo de trabajo.
- Ensamblaje de motores (`module`): `EngineModuleSpi` ensambla estáticamente, mediante tipos asociados en tiempo de compilación, los distintos puertos de protocolo y las vistas de Keyspace en la topología de ejecución.
