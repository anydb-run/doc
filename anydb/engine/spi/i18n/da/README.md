# anydb_engine_spi

SPI-kontraktlag med statisk dispejring til flerprotokolmotorer (gennemgående `!Send` og RPITIT, nul `dyn`-virtuelle tabeller og intertrådslåse).

## Kontraktopdeling

- Autentificering og forbindelsesadgang (`auth`): `EngineLoginReq` udtager uniformt TLS SNI, `org`-startparameter og `user@org`; `EngineAuthSpi` og lineær `ConnLease` styrer forbindelsekvoter i tre niveauer: organisation/database/rolle.
- Sessionlivscyklus og forbindelsesdehydrering (`session`): `IdleSessionSpi` og `EngineSessionSpi` specificerer dehydreringsparkering, genopretning, firetrins timeout-afslutning og single-kern `UsageSlice`-prøveudtagning.
- Delt ændringsstrøm og loopforebyggelse (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` samt `ReplSourceSpi` / `ReplSinkSpi` standardiserer indgående og udgående grænser for logisk replikation tværs over fire motorer.
- SaaS-måling og konsolidering (`metering`): `UsageSinkSpi` modtager inkrementelle faktureringsstumper opdelt på motor, organisation, database og rolle fra hver arbejdskerne.
- Motoropsamling (`module`): `EngineModuleSpi` samler statisk forskellige protokolporte og Keyspace-udsigter ind i kørselstopologien ved hjælp af associerede typer på kompileringstidspunktet.
