# anydb_engine_spi

Sreath chontainn SPI le sgiobhadh staitigeach airson einnnean ioma-phròtacail (tro gach slighe `!Send` is RPITIT; neo-dhò vtable `dyn` na glèidheadh eadar-sreang).

## Sònrachadh nan conntainn

- Aithne is cead ceangail (`auth`): bidh `EngineLoginReq` a' toirt a-mach SNI TLS, paramadair tòisich `org` is `user@org` aig a chèile; bidh `EngineAuthSpi` is `ConnLease` sreutha a' riaghladh cuotaichean ceangail ann an trì ìre: eagraichean/stòran-faraid/rolaichean.
- Cùrsaidh seisean is dioram ceangail (`session`): bidh `IdleSessionSpi` is `EngineSessionSpi` a' sònrachadh dioram-sàbhaladh ceangail, an àirde, stailleadh ceathair-ìre de thàirge-ùine, is sampaladh `UsageSlice` air aon chridhe.
- Sruth dàta-atharrachaidh cho-roinnte is dìon-roth (`cdc`): bidh `CdcOrigin`, `LogicalMutation`, `LogicalBatch` is `ReplSourceSpi` / `ReplSinkSpi` a' aonachadh chrìochan a-steach is a-mach dearbhaidh loidsigeach ceithir einnnean.
- Cruinneachadh tomhais SaaS (`metering`): bidh `UsageSinkSpi` a' gabhail nan tairbhean cunnta àireamhach aig gach cridhe-obrach, ro einnne, ro eagraichean, ro stòran-faraid, is ro rolaichean.
- Cur air dòcha einnne (`module`): bidh `EngineModuleSpi` a' cur air dòcha gu sgrìobh staitigeach puirt phròtacail eadar-dhealaichte is seallaidhean Keyspace don tìr-chruth ruith, le seòrsaichean co-cheangailte aig ùine-chompìl.
