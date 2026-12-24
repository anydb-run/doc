# anydb_engine_spi

Moniprotokollamoottoreille suunnattu staattisen jakelun SPI-sopimuskerros (kaikki `!Send` ja RPITIT, nolla `dyn`-virtuaalitaulukkoa ja poikkitread-lukkoja).

## Sopimusten jako

- Henkilöllisyyden vahvistus ja yhteyksen hyväksyntä (`auth`): `EngineLoginReq` poimii yhtenäisesti TLS SNI:n, `org`-käynnistysparametrin ja `user@org`-tunnuksen; `EngineAuthSpi` ja lineaarinen `ConnLease` hallitsevat organisaation, tietokannan ja roolin kolmitasoista yhteyskiintiötä.
- Istunnon elinkaari ja yhteyden kuivaus (`session`): `IdleSessionSpi` ja `EngineSessionSpi` määrittävät yhteyden kuivauspysäköinnin, palautuksen, neljän tason aikakatkaisun ja yhden ytimen `UsageSlice`-otannan.
- Jaettu muutosvirta ja takaisinkytkennän estäminen (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` sekä `ReplSourceSpi` / `ReplSinkSpi` yhdistävät neljän moottorin logiikkakopioinnin sisääntulo- ja ulostulorajat.
- SaaS-mittausten yhdistäminen (`metering`): `UsageSinkSpi` vastaanottaa eri työydinien lähettämät moottorikohtaiset, organisaatiokohtaiset, tietokantakohtaiset ja roolikohtaiset lisälaskutusviipaleet.
- Moottorin kokoaminen (`module`): `EngineModuleSpi` käännösajan yhdistettyjen tyyppien avulla koostaa eri protokollaportit ja Keyspace-näkymät staattisesti ajonaikaiseen topologiaan.
