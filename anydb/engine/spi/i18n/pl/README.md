# anydb_engine_spi

Warstwa kontraktu SPI statycznego przydziału dla silnika wieloprotokołowego (całkowicie `!Send` i RPITIT, zero tabel wirtualnych `dyn` i blokad międzywątkowych).

## Podział kontraktów

- Uwierzytelnianie i autoryzacja połączeń (`auth`): `EngineLoginReq` ujednolica pobieranie TLS SNI, parametrów startowych `org` oraz `user@org`; `EngineAuthSpi` oraz liniowy `ConnLease` zarządzają trzypoziomowymi limitami połączeń dla organizacji/bazy danych/roli.
- Cykl życia sesji i dezhydratacja połączeń (`session`): `IdleSessionSpi` i `EngineSessionSpi` standaryzują zatrzymywanie i przywracanie dezhydratowanych połączeń, anulowanie po czterech poziomach przekroczenia czasu oraz próbkowanie `UsageSlice` na pojedynczym rdzeniu.
- Współdzielony strumień zmian i zapobieganie pętlom (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` oraz `ReplSourceSpi` / `ReplSinkSpi` ujednolicają granice przychodzące i wychodzące logicznej replikacji dla czterech silników.
- Zbieżne rozliczenia SaaS (`metering`): `UsageSinkSpi` przyjmuje wydawane przez poszczególne rdzenie robocze przyrostowe wycinki rachunków z podziałem na silnik, organizację, bazę danych i rolę.
- Montaż silnika (`module`): `EngineModuleSpi` za pomocą powiązanych w czasie kompilacji typów statycznie montuje różne porty protokołów i widoki Keyspace w topologii uruchomieniowej.
