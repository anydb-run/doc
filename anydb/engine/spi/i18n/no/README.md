# anydb_engine_spi

SPI-kontraktslag med statisk distribusjon for flerprotokollmotorer (gjennomgående `!Send` og RPITIT, null `dyn`-vtabeller og null kryss-tråd-låser).

## Kontraktinndeling

- Autentisering og tilkoblingsgodkjennelse (`auth`): `EngineLoginReq` ekstraparerer samlet TLS SNI, `org`-startparameter og `user@org`; `EngineAuthSpi` og lineær `ConnLease` styrer tre-lags tilkoblingskvoter for organisasjon/database/rolle.
- Sesjonlivssyklus og tilkoblingsdehydrering (`session`): `IdleSessionSpi` og `EngineSessionSpi` standardiserer dehydreringsparkering, gjenopptak, firetrinnstidsavbrudd og enkeltkjernes `UsageSlice`-prøving.
- Felles endringsstrømmer og loopforhindre (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` og `ReplSourceSpi` / `ReplSinkSpi` standardiserer inngående og utgående grenser for fire-motors logisk replikering.
- SaaS-målingssamling (`metering`): `UsageSinkSpi` mottar inkrementelle faktureringsskiver per motor, per organisasjon, per database og per rolle fra hver arbeidskjern.
- Motormontering (`module`): `EngineModuleSpi` monterer statisk ulike protokollporter og Keyspace-visninger inn i kjørings-topologien via kompileringssteds assosierte typer.
