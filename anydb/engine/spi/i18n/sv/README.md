# anydb_engine_spi

SPI-avtalslager med statisk dispatch för multiprotokollemotorer (genomgående `!Send` och RPITIT, noll `dyn`-vtable och lås mellan trådar).

## Avtalsuppdelning

- Identitetssäkring och anslutningsåtkomst (`auth`): `EngineLoginReq` extraherar enhetligt TLS SNI, `org`-startparametrar och `user@org`; `EngineAuthSpi` och linjär `ConnLease` styr anslutningskvoter på tre nivåer: organisation/databas/roll.
- Sessionslivscykel och anslutningshibernering (`session`): `IdleSessionSpi` och `EngineSessionSpi` specificerar parkering av hibernerade anslutningar, återhämtning, fyranivåers tidslimitavbrott och `UsageSlice`-provtagning per kärna.
- Delat ändringsflöde och loopskydd (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` samt `ReplSourceSpi` / `ReplSinkSpi` samordnar in- och utgående gränser för logisk replikering mellan fyra motorer.
- SaaS-mätning och aggregering (`metering`): `UsageSinkSpi` tar emot inkrementella faktureringssegment per motor, organisation, databas och roll från respektive arbetskärna.
- Motorassemblering (`module`): `EngineModuleSpi` monterar statiskt olika protokollportar och Keyspace-vy till körtidstopologin med hjälp av kompilerade associerade typer.
