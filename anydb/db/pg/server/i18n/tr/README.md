# anydb_pg_server

anydb'nin PostgreSQL 19 oturum durum makinesi: kimlik doğrulama ile giriş, SQL ve replikasyon protokolü yönlendirmesi, beş tür zaman aşımı, boşta bağlantıların duraklatılması.

## Hangi sorunu çözüyor

`pg/net` yalnızca bayt gönderip almaktan ve TLS el sıkışmasından sorumludur; motor yalnızca SQL ve replikasyon arayüzlerini dışa açar. İkisi arasında hâlâ bir protokol durum makinesi katmanı eksiktir. Bu crate bu katmanı tamamlar: `StartupMessage` mesajını oturum açma isteği olarak ayrıştırır, organizasyon yönlendirmesi üzerinden SCRAM-SHA-256 kimlik doğrulamasını gerçekleştirir ve ardından gelen mesajları sözdizimine göre `SqlSessionSpi` ya da `ReplHandlerSpi`'ye yönlendirir.

Oturumlar her zaman bağlantıyı kabul eden `hio` çekirdeğinde kalır. Çalışma zamanında çekirdekler arası kilit, atomik sayım veya paylaşılan oturum durumu bulunmaz; boşta bekleyen bağlantılar için görev veya zamanlayıcı bile tutulmaz.

## Mimarisi

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> organizasyon, veritabanı, rol meta verileri
      |
      +-- SqlSessionSpi      basit sorgular, genişletilmiş sorgular, yürütme ve geri alma
      +-- ReplHandlerSpi     replication=database komutları ve CopyBoth akışları
```

`Server<S, R, A>`, üç SPI için jeneriktir: `S` SQL'i yürütür, `R` replikasyonu işler, `A` ise giriş meta verilerini ayrıştırır ve bağlantı kotasını doğrular. Ayrıca `SessionOpenSpi`, kimlik doğrulaması başarılı olduktan sonra `S` ve `R` örneklerini oluşturur.

`Server::stat()`, bu çekirdeğe ait `ServerStat` nesnesini döndürür; burada `active()` kayıtlı oturum sayısını, `idle()` ise duraklatılmış bağlantı sayısını belirtir. Her ikisi de `Cell` sayımıdır ve aynı reaktör üzerindeki yönetim bileşenleri tarafından doğrudan okunabilir.

## Zarif durdurma

`stop` tetiklendiğinde kabul görevi sonlandırılır ve `Server::run` sırayla şunları yapar:

1. Boşta bağlantı tablosundaki her bağlantıyı alır, `FATAL 57P01` (`terminating connection due to administrator command`) mesajını gönderdikten sonra bağlantıyı kapatır ve yuvayı serbest bırakır;
2. `ServerCfg::shutdown_grace` (varsayılan 30 saniye) süresi boyunca aktif oturumların işlemlerini tamamlamasını bekler;
3. Zaman aşımından sonra hâlâ kayıtlı olan oturumlar için `CancelRegistry::abort_all` çağırılarak yürütücülerin geri alma yapması sağlanır;
4. Oturumlar iki kare arasında beklerken de iptal belirteçlerini dinler; bu nedenle durdurma veya iptal, okuma işlemini uyandırıp önce geri alma yapılmasını sağlar. Hâlâ bloklayan oturumlar görev işleyicisi tarafından iptal edilerek durdurma işleminin sonsuza kadar beklememesi garanti edilir.

## Kullanım

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Her çekirdek için bir kez oluşturulur; CancelCfg isteğe bağlıdır ve çekirdekler arası CancelRequest için kullanılır.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener, çağıran taraf tarafından net yapılandırmasıyla bağlanır; örnekler ve entegrasyon testlerine bakınız.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg`, `Disabled` durumunu "sertifikasız, `SSLRequest`'e `N` yanıtı" olarak dönüştürür; `Require` durumundaki reddi başlangıç paketi aşamasına erteler. Böylece istemciye doğrudan bağlantıyı kesmek yerine `28000` hatası döndürülebilir.

## Başlatma ve giriş

`StartupMessage`, `user`, `database`, `options`, `org` ve `replication=database` parametrelerini destekler.

Ana sürüm 3 olmalıdır; alt sürüm 3.2'den yüksekse 3.2'ye düşürülür ve önce `NegotiateProtocolVersion` gönderilir. `_pq_.` ile başlayan bilinmeyen başlatma parametreleri de aynı mesaj aracılığıyla bildirilir; istemci bu sayede hangi protokol uzantılarının kabul edilmediğini belirleyebilir.

Organizasyon kaynağı öncelik sırasına göre ayrıştırılır:

1. TLS SNI'deki `<org>.domain`;
2. `options -c org=...` veya `-c anydb.org=...`;
3. Bileşik rol adı `<role>@<org>`;
4. Tek organizasyon ya da gömülü dağıtımdaki varsayılan organizasyon.

`EngineAuthSpi`, `(org_id, name)` anahtarına göre organizasyona yalıtılmış rolleri, veritabanlarını ve zaman aşımı üst sınırlarını döndürür; ardından `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` değerini doğrular ve sınırı aşan isteklere `53300` hatası döndürür.

Kimlik doğrulama her zaman SCRAM-SHA-256 ile yapılır; doğrulama alt verisi rolün `OrgRole.credential` alanından alınır. Rolün `rolvaliduntil` değeri (`OrgRole.valid_until_us`) süresi dolmuşsa yine `28P01` ile reddedilir; istemci bu hatadan şifre hatası ile kimlik bilgisi süresinin dolması arasındaki farkı anlayamaz. Başarılı doğrulamanın ardından PG 19 sırasına göre `server_version=19.0`, `server_version_num=190000`, kodlama, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ve `is_superuser` bilgileri gönderilir; ardından `BackendKeyData` ve ilk `ReadyForQuery` iletilir.

`SessionIdentity`, kimlik doğrulaması sırasında bir kez yazılır ve aktif ile duraklatılmış oturumlar arasında `Rc<SessionIdentity>` olarak paylaşılır; içindeki veritabanı adı, dizindeki `pg_database.datname` ile eşleşen yalın bir addır.

## Sorgu protokolü

Basit sorgular, üst düzeydeki noktalı virgüllere göre ayrılır. Ayrıştırma işlemi `anydb_parser`'ın sözcüksel ayrıştırıcısını kullandığından tırnak içindeki, dolar referanslı, yorum içindeki veya kaçış karakterli dizelerdeki noktalı virgüller yanlışlıkla ayrıştırılmaz. Tek bir ifadenin hata vermesi, sonraki ifadelerin yürütülmesini durdurur.

Genişletilmiş sorgular `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ve `Sync` işlemlerini destekler. Hata oluştuğunda `Sync`'e kadar gelen paketler göz ardı edilir; `Execute` işlemi `max_row` sınırına ulaştığında `PortalSuspended` yanıtı verilir.

`SET TRANSACTION SNAPSHOT '<id>'` komutu, bir işlem bloğu dışında `25001` hatası döndürür; işlem bloğu içindeyse tüm küme anlık görüntüsünü ilişkilendirmesi için yürütücüye iletilir.

## Replikasyon yönlendirmesi

`replication=database` bağlantısı bütün olarak replikasyon katmanına devredilmez. Her basit sorgu parçası önce replikasyon komutu olup olmadığına göre değerlendirilir: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` gibi komutlar `ReplHandlerSpi`'ye yönlendirilir, geri kalanlar hâlâ SQL olarak işlenir. Aynı bağlantı sırayla `BEGIN`, `COPY ... TO STDOUT` ve `START_REPLICATION` yürütebilir; bu, PG 19'daki `CreateSubscription` ve tablesync ile uyumludur.

`START_REPLICATION` tarafından döndürülen akış `CopyBothResponse`, `CopyData`, `CopyDone` ve `CommandComplete` olarak kodlanır; aynı anda abonelik tarafından gönderilen `StandbyStatusUpdate` okunur.

## Zaman aşımı

Beş GUC ayarı da `EffectiveTimeout::resolve(session, org, database, role)` tarafından hesaplanır; her katmanda en küçük sıfır olmayan değer alınır. `0` yalnızca o katmanda bir ayar yapılmadığını belirtir ve üst katmandaki sınırı devre dışı bırakamaz; çalışma zamanında küresel bir katı üst sınır yoktur.

| GUC | SQLSTATE | Seviye |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, yalnızca fiili kilit bekleme süresince zamanlanır; statement ile aynı anda süre dolarsa öncelikli olarak değerlendirilir |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Zaman aşımı, iptal ve bağlantı kopması durumlarının her biri önce `AbortToken`'ı tetikler, ardından `abort_and_rollback()` çağrılarak pesimistik kilitler ve onaylanmamış işlemler serbest bırakılır.

Organizasyon, veritabanı ve rol üst sınırları oturum açma anında değiştirilemez `SessionIdentity` nesnesine yazılır; her `SET` işleminden sonra bu sınırlara göre yeniden çözülür. Kimliği doğrulanmış bir bağlantının sonradan düşürülen meta veri üst sınırlarından haberdar olması için yeniden oturum açması gerekir.

Oturum ayrıca `anydb.on_conflict_defer_autoid` (varsayılan `on`) ayarını da sunar; bu ayar `SET`, `SHOW` ve `RESET` komutlarıyla doğrudan yanıtlanır.

## Boşta bağlantılar

Oturum, `ReadyForQuery('I')` durumunda ve hem okuma hem yazma arabellekleri boş olduğunda susuzlaştırılır:

- Soket ve kompakt `PgIdleSession` yapısı birlikte `anydb_net::IdleConnPool`'a park edilir; bu yapı en fazla 112 bayt boyutundadır, kimlik bilgileri `Rc<SessionIdentity>` üzerinden paylaşılır, kimlik kopyalanmaz;
- Park edilen bağlantılar yürütücü görevleri, zamanlayıcılar veya aktif iptal kayıtları tutmaz; yalnızca `IdleCancel` içinde iptal kaynağını ve sabit uzunluklu anahtarı saklar;
- `GucDelta` ve `PrepTable` yapıları ihtiyaca göre `Box` ile tutulur; derin uyku modunda `DehydratedOverlay` olarak serileştirilir, geri yüklenirken yeniden kodlanır;
- Her saniye bir kez yapılan kaba taramada `idle_session_timeout` uygulanır; eşleşme bulunursa bağlantı geri alınır ve `FATAL 57P05` gönderilir;
- Bağlantı tekrar okunabilir hale geldiğinde boşta olanlar kümesinden geri alınır, yürütücü yeniden açılır, GUC ayarları ve adlandırılmış hazırlanmış ifadeler geri yüklenir, ardından mesaj işleme devam edilir. Geri alma ve kapatma yolları dinleyicinin `StreamCfg` yapılarını kullanır, artık varsayılan yapılandırmaya dönülmez.

Yerel soketler için park yolu bulunmadığından `ServerCfg.idle_park` bu tür bağlantılar için otomatik olarak devre dışı bırakılır ve oturum aktif kalır.

## İptal

Aktif bağlantılar `CancelRegistry` içinde anahtarın sabit uzunluklu MAC'ini saklar. Protokol 3.0 4 baytlık anahtar kullanırken protokol 3.2 türetilmiş 16 baytlık anahtar kullanır; tüm doğrulamalar sabit süreli olarak gerçekleştirilir.

Boşta bağlantılar `CancelRegistry` girdisi tutmaz; yalnızca iptal kaynağını ve sabit uzunluklu anahtarı içeren bir park girdisi saklanır: `CancelRequest` ulaştığında `pid`, `conn_epoch` ve protokol sürümüne göre anahtar yeniden türetilir ve karşılaştırılır. İptal isteği `CancelHub` aracılığıyla bağlantının ait olduğu çekirdeğe iletilir ve bekleyen ifade uyandırılır; park edilen bağlantılar bir sonraki taramada `57014` alarak kapatılır.

## Aktarım güvenliği

- `Disabled`: Sertifika yoktur, `SSLRequest` isteğine `N` yanıtı verilir ve şifresiz veri kabul edilir.
- `Allow`: Aynı dinleyici hem şifresiz hem de TLS bağlantılarını kabul eder; PG 17'nin doğrudan TLS desteğindeki `0x16` başlangıcını ve çekirdek düzeyinde TLS yükünü boşaltma özelliğini destekler.
- `Require`: Şifresiz başlatma `28000` hatası döndürür; organizasyonun `require_tls` ayarı da `28000` hatası döndürür.

SNI, aktarım katmanını entegre eden tarafça `serve_conn` sırasında iletilir. `pg/net`'in mevcut dinleyicisi SNI'yi dışa açmaz; üretim giriş noktaları varsayılan organizasyonu ya da `options`/bileşik rol adını kullanarak yönlendirmeyi tamamlar; testlerde SNI doğrudan geçirilerek öncelik sırası geçersiz kılınır.

## Testler

Entegrasyon testleri gerçek döngüsel TCP ve TLS bağlantıları kullanır ve üç SPI için simüle edilmiş yürütücüler uygular:

- Başlatma, ani parametre değişiklikleri, `user@org`, `options`, SNI, SCRAM ve `28P01`;
- Çoklu ifadelerde hata durumunda durma, tam `ErrorResponse` alanları, genişletilmiş sorgu `'E'` durumu ve `Sync` ile kurtarma, `PortalSuspended`;
- `replication=database` altında aynı bağlantıda SQL ve replikasyon komutlarının karışık kullanımı;
- Beş zaman aşımı, organizasyon üst sınırları ve sıfır değerinden kaçınma, FATAL ile kapatma;
- `CancelRequest` için aktif ve park yolları, hatalı anahtarlar, 3.0 ve 3.2 protokolleri;
- `IdleTcpSet` park/geri alma, GUC ve hazırlanmış ifadelerin geri yüklenmesi, derin uyku modu sayfası serileştirmesi;
- TLS yükseltmesi, doğrudan TLS ve `Disabled` durumunda `N` yanıtı.

Çalıştırma:

```text
cargo nextest run -p anydb_pg_server
```
