# anydb_engine_spi

Stātiski izslēgts SPI līguma slānis daudzprotokolu drijvielām (visā darbā `!Send` un RPITIT, nulle `dyn` virtuālo tabulu un starptrāda slēdņu).

## Līguma sadalījums

- Identitātes autentifikācija un savienojuma piekļuve (`auth`): `EngineLoginReq` vienotā veidā izvelk TLS SNI, `org` palaišanas parametrus un `user@org`; `EngineAuthSpi` ar lineāru `ConnLease` pārvalda organizācijas/bāzes/lomas trīs līmeņu savienojuma kvotas.
- Sesijas dzīves cikls un savienojuma dehidratācija (`session`): `IdleSessionSpi` un `EngineSessionSpi` definē savienojuma dehidratācijas apstāšanos, atjaunošanu, četru līmeņu laika limita pārtraukšanu un `UsageSlice` paraugu ņemšanu kodolā.
- Kopīgās izmaiņu plūsmas un aploka novēršana (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` un `ReplSourceSpi` / `ReplSinkSpi` vienoti nosaka četru drijvielu loģiskās replikācijas ienākošo un izejošo robežu.
- SaaS mērīšanas konsolidācija (`metering`): `UsageSinkSpi` saņem no katra darba koda izsūtītos inkrementālos rēķinu fragmentus pēc drijviena, organizācijas, bāzes un lomas.
- Drijviena montāža (`module`): `EngineModuleSpi` ar kompilācijas laika asociētajiem tipiem stātiski savāc dažādu protokolu portus un Keyspace skatus darbības topoloģijā.
