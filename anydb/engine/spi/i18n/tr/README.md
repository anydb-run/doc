# anydb_engine_spi

Çok protokollü motorlar için statik dağıtım SPI sözleşme katmanı (boydan boya `!Send` ve RPITIT; sıfır `dyn` sanal tablo, sıfır iş parçacıkları arası kilit).

## Sözleşme bölümleri

- Kimlik doğrulama ve bağlantı erişimi (`auth`): `EngineLoginReq`, TLS SNI, `org` başlatma parametreleri ile `user@org` bilgilerini birleştirmiş biçimde çıkarır; `EngineAuthSpi` ve doğrusal `ConnLease`, organizasyon/veritabanı/rol olmak üzere üç katmanlı bağlantı kotasını yönetir.
- Oturum yaşam döngüsü ve bağlantı susuz bırakma (`session`): `IdleSessionSpi` ve `EngineSessionSpi`, bağlantı susuz bırakma park etme, yeniden başlatma, dört seviyeli zaman aşımı iptali ile tek çekirdekli `UsageSlice` örneklemini standartlaştırır.
- Paylaşılan değişiklik akışı ve döngü önleme (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` ile `ReplSourceSpi` / `ReplSinkSpi`, dört motorun mantıksal kopyalama giriş ve çıkış sınırlarını birleştirir.
- SaaS ölçüm birleştirme (`metering`): `UsageSinkSpi`, her bir iş çekirdeğinden gönderilen motor bazlı, organizasyon bazlı, veritabanı bazlı ve rol bazlı artımlı fatura dilimlerini toplar.
- Motor kurulumu (`module`): `EngineModuleSpi`, derleme zamanı ilişkili türler aracılığıyla farklı protokol portlarını ve Keyspace görünümlerini çalışma topolojisine statik olarak bağlar.
