# anydb_engine_spi

Çoxprotokollu mühərriklər üçün statik təyinat SPI müqavilə təbəqəsi (tam `!Send` və RPITIT, sıfır `dyn` virtual cədvəl və cross-thread qabanı).

## Müqavilə bölünməsi

- İstifadəçi kimliyinin təsdiqlənməsi və bağlantı icazəsi (`auth`): `EngineLoginReq` TLS SNI, `org` başlanğıc parametrləri və `user@org`-nun birləşdirilmiş şəkildə əldə edilməsini təmin edir; `EngineAuthSpi` və xətti `ConnLease` orqan / verilənlər bəzası / rol üçün üçmərtəbəli bağlantı kvotalarını idarə edir.
- Sesiya ömür dövrü və bağlantının susuzlaşdırılması (`session`): `IdleSessionSpi` və `EngineSessionSpi` bağlantının susuzlaşdırılma saxlanması, bərpası, dördmərtəbəli zaman aşımı dayandırılması və tək çekirdekli `UsageSlice` nümunə götürməsini müəyyən edir.
- Ortaq dəyişiklik axını və dövr qarşısının alınması (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` və `ReplSourceSpi` / `ReplSinkSpi` dörd mühərrikin loji replikasiya girişi və çıxış sərhədlərini birləşdirir.
- SaaS ölçmə birliyi (`metering`): `UsageSinkSpi` hər işləyən çekirdekdən gələn mühərrik, orqan, verilənlər bəzası və rol üzrə artım faturası dilimlərini qəbul edir.
- Mühərrik quraşdırılması (`module`): `EngineModuleSpi` kompilyasiya dövründəki assosiasiya olunmuş tiplərlə fərqli protokol portlarını və Keyspace görünüşlərini statik şəkildə işləmə topologiyasına quraşdırır.
