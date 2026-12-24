# anydb_engine_spi

Sraith chonartha SPI le haghaidh dáileadh statach do innil il-protacail (`!Send` agus RPITIT ar fad, gan aon thábla fíochta `dyn` ná glas tras-snáithín).

## Rannú Conartha

- Fíordheimhniú aithentúcháin agus glacadh ceangail (`auth`): baineann `EngineLoginReq` as go haonfhoirmeach SNI TLS, paraiméadair tosuithe `org` agus `user@org`; rialaíonn `EngineAuthSpi` agus `ConnLease` líneach ceadanna ceangail ar thrí leibhéal: eagraíocht/stór/ról.
- Saolré seisiúin agus díhiodráitiú ceangail (`session`): sainíonn `IdleSessionSpi` agus `EngineSessionSpi` párcáil díhiodráitithe ceangail, athchuma, scurriú lochtanna ceithre leibhéil agus sampláil `UsageSlice` aon-choire.
- Sruth athrúcháin chomhroinnte agus cosaint ar lúbaí athchóipeála (`cdc`): aonraíonn `CdcOrigin`, `LogicalMutation`, `LogicalBatch` agus `ReplSourceSpi` / `ReplSinkSpi` teorainneacha isteach agus amach chóipeála loighciúil na gceithre innil.
- Comhtháthú tomhais SaaS (`metering`): glacthaíonn `UsageSinkSpi` le sleamhnáin mhéadaitheacha billíochta de réir innile, eagraíochta, stóir agus róle a sheolann gach croí oibre.
- Comhtháthú innile (`module`): comhtháthaíonn `EngineModuleSpi` go statach poirt prótacail agus radhairc Keyspace éagsúla sa topailacht rith ama trí chineálacha a nascadh ag am comhchlárúcháin.
