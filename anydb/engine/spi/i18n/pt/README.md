# anydb_engine_spi

Camada de contrato SPI de despacho estático para motores multiprotocolo (integralmente `!Send` e RPITIT, zero tabelas virtuais `dyn` e bloqueios entre threads).

## Divisão do contrato

- Autenticação e admissão de conexão (`auth`): `EngineLoginReq` extrai de forma unificada o SNI do TLS, os parâmetros de inicialização `org` e `user@org`; `EngineAuthSpi` e o `ConnLease` linear controlam as cotas de conexão em três níveis: organização, banco de dados e função.
- Ciclo de vida da sessão e desidratação de conexão (`session`): `IdleSessionSpi` e `EngineSessionSpi` especificam a parada e a retomada da desidratação de conexão, a interrupção por tempo limite em quatro níveis e a amostragem de `UsageSlice` em um único núcleo.
- Fluxo de alterações compartilhado e prevenção de loops (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` e `ReplSourceSpi` / `ReplSinkSpi` unificam as fronteiras de entrada e saída da replicação lógica entre os quatro motores.
- Agregação de medição SaaS (`metering`): `UsageSinkSpi` recebe as fatias de faturamento incremental, por motor, organização, banco de dados e função, emitidas por cada núcleo de trabalho.
- Montagem do motor (`module`): `EngineModuleSpi` monta estáticamente na topologia de execução diferentes portas de protocolo e visões de Keyspace por meio de tipos associados em tempo de compilação.
