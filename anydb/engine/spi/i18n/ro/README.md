# anydb_engine_spi

Strat de contract SPI cu dispatch static pentru motoare multiprotocol (în întregime `!Send` și RPITIT, zero vtables `dyn` și lock-uri interfire).

## Segmentarea contractelor

- Autentificare și admitere de conexiuni (`auth`): `EngineLoginReq` extrage uniform SNI-ul TLS, parametrul de pornire `org` și `user@org`; `EngineAuthSpi` și `ConnLease` liniar gestionează cotele de conexiuni pe trei niveluri: organizație / bază de date / rol.
- Ciclul de viață al sesiunii și deshidratarea conexiunilor (`session`): `IdleSessionSpi` și `EngineSessionSpi` standardizează parcarea prin deshidratare, reluarea, abandonul la patru niveluri de timeout și eșantionarea `UsageSlice` pe un singur nucleu.
- Flux comun de modificări și prevenire a buclilor (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` și `ReplSourceSpi` / `ReplSinkSpi` unifică granițele de intrare și ieșire pentru replicarea logică a celor patru motoare.
- Agregare de măsurare SaaS (`metering`): `UsageSinkSpi` primește fragmentele incrementale de facturare emise de fiecare nucleu de lucru, segmentate pe motor, pe organizație, pe bază de date și pe rol.
- Asamblarea motoarelor (`module`): `EngineModuleSpi` asamblează static, prin tipuri asociate la compilare, diversele porturi de protocol și vedutele Keyspace în topologia de rulare.
