# anydb_engine_spi

Ko'p protokoll dvigatellari uchun statik jo'natish SPI shartnomasi qatlami (butunlay `!Send` va RPITIT, nol `dyn` virtual jadval va traddlararo qulflar).

## Shartnoma bo'limlari

- Avtodastlash va ulanishga kirish (`auth`): `EngineLoginReq` TLS SNI, `org` ishga tushirish parametrini va `user@org` ni birlashtirib olib keladi; `EngineAuthSpi` va chiziqli `ConnLease` tashkilot/ma'lumotlar bazasi/rol uch qatlamli ulanish kvotalarini boshqaradi.
- Sessiya hayot sikli va ulanish dehidratsiyasi (`session`): `IdleSessionSpi` va `EngineSessionSpi` ulanish dehidratsiya holatida to'xtatish, qayta tiklash, to'rt bosqichli vaqt o'tishi bekor qilish va yadro `UsageSlice` namunalashni standartlashtiradi.
- Ummumiy o'zgarish oqimi va halqa chiqishdan himoya (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` va `ReplSourceSpi` / `ReplSinkSpi` to'rt dvigatel logik nusxalanish kirish va chiqish chegaralarini birlashtiradi.
- SaaS hisob-kitob va oqim birlashtirish (`metering`): `UsageSinkSpi` har bir ish yadrosi tomonidan yuborilgan dvigatel, tashkilot, ma'lumotlar bazasi va rol bo'yicha inkremental hisob qismlarini qabul qiladi.
- Dvigatel yig'ish (`module`): `EngineModuleSpi` kompilyatsiya davridagi bog'liq turlar orqali turli protokol portlari va Keyspace ko'rinishlarini statik ravishda ishchi topologiyaga yig'adi.
