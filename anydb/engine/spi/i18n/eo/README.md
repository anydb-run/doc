# anydb_engine_spi

Stataka SPI-kontrakta tavolo por multoprotokolaj motoroj (tra la tuta fluo `!Send` kaj RPITIT, nula `dyn`-vartabulo kaj interĝisa ŝlosilo).

## Kontrakta divido

- Aŭtentigo kaj konekta aliro (`auth`): `EngineLoginReq` unueforme eltiras TLS SNI, la startparametron `org` kaj `user@org`; `EngineAuthSpi` kaj lineara `ConnLease` regas la tri-nivelajn konektajn kvotojn laŭ organizaĵo/biblioteko/rolo.
- Vivociklo de sesioj kaj konekta senhidrigo (`session`): `IdleSessionSpi` kaj `EngineSessionSpi` normigas la senhidrigan starigon, restarigon, kvar-nivelan tempolimitan interrompon kaj unukeran `UsageSlice`-specimenadon.
- Kunhava ŝanĝofluo kaj kontraŭ-cirkuligo (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` kaj `ReplSourceSpi` / `ReplSinkSpi` unueformas la enirajn kaj elirajn limojn de logika kopiado inter kvar motoroj.
- SaaS-mezura kunfluo (`metering`): `UsageSinkSpi` akceptas la kreskajn fakturajn pecojn, senditajn de ĉiu labora kerno, dividitajn laŭ motoro, organizaĵo, biblioteko kaj rolo.
- Motoropa kunmeto (`module`): `EngineModuleSpi` per kompiltempaj rilataj tipoj statike kunmetas diversajn protokolajn havenojn kaj Keyspace-vidojn al la funkciiga topologio.
