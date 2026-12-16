# anydb_cli

`anydb`, anydb için birleşik komut satırı giriş noktasıdır: hem PostgreSQL v3 için saf Rust tabanlı etkileşimli bir istemci hem de kuruluşlar, veritabanları, roller, replikasyon ve faturalandırma için tek noktadan operasyon aracıdır. İkili dosya `anydb` olarak adlandırılmış, kargo paketi `anydb_cli` olarak adlandırılmıştır ve gömülü motorla paralel derlenebilmesi için kasıtlı olarak `app/embed`'e bağımlı olmamaya özen gösterir.

Protokol katmanı, çerçeveleme ve TLS aktarımını doğrudan [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) bileşeninden; başlangıç paketlerini, SCRAM-SHA-256'yı, `RowDescription` ve `DataRow` kodlama/çözme işlemlerini ise [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) bileşeninden yeniden kullanır. Anahtar uzayı ve sağlık kontrolü komutlarına PD HTTP API v2 üzerinden erişilir ve TiKV istemci çalışma zamanının başlatılmasını gerektirmez.

## Özellikler

- Tek çekirdekli bir `hio` çalışma zamanında bağlantılar, TLS ve PD HTTP isteklerinin tümü mevcut çekirdekte işlenir ve iş parçacıkları arasında paylaşılan bir durum bulunmaz.
- `clap_args`, komut satırı ayrıştırma işlemini yönetir ve otomatik `--version` / `--help` desteği sunar; her alt komutun kendine özgü bir yardım sayfası vardır.
- `serde_nt`, NestedText yapılandırmasını okur; öncelik sırası komut satırı > ortam değişkenleri > `.nt` > varsayılanlar olarak sabittir.
- Kimlik doğrulama, düz metin, MD5 ve SCRAM-SHA-256'yı (RFC 5802 / 7677) destekler.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ve `--no-tls` aktarım güvenliğini kontrol eder; `--no-tls` en yüksek önceliğe sahiptir.
- Sonuçlar tutarlı bir şekilde hizalanmış tablo, CSV veya JSON biçiminde çıktı olarak verilir; JSON'da tamsayılar, kayan noktalı sayılar ve boole değerleri yerel türlerini korurken, diğer tüm değerler dize olarak yazdırılır.
- Sunucu tarafından `42501` döndürüldüğünde, işlem sıfırdan farklı bir kodla sonlandırılır ve uygulanabilir bir HINT yazdırılır.

## Derleme ve Çalıştırma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ayrıca doğrudan şu şekilde de çalıştırabilirsiniz:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Global Seçenekler

| Seçenek | Açıklama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresi, varsayılan `127.0.0.1` |
| `--port <PORT>` | Port, varsayılan `5432` |
| `--user <USER>` | Giriş rolü, `role@org` biçiminde yazılabilir |
| `--password <PASSWORD>` | Şifre; sağlanmazsa `PGPASSWORD` değişkeninden okunur |
| `--database <DATABASE>` | Hedef veritabanı |
| `--org <ORG>` | Oturum kuruluşu; `role@org` içindeki kuruluşun önüne geçer |
| `--keyspace-prefix <PREFIX>` | API v2 anahtar uzayı ön eki, varsayılan `anydb` |
| `--pd <PD>` | PD HTTP adresi, varsayılan `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` ayarını yoksayarak açık metni zorunlu kılar |
| `--format <FORMAT>` | `table`, `json`, `csv`; varsayılan `table` |
| `--config <PATH>` | Bir `.nt` yapılandırma dosyası okur |

Açıkça sağlanan bir `--keyspace-prefix` değeri, anydbd'ye `keyspace` başlangıç parametresi olarak gönderilir ve aynı zamanda `keyspace` / `doctor` alt komutları tarafından PD API v2'ye erişmek için kullanılır.

Oturum açma yönlendirmesi `pg/server` ile uyumludur:

1. `--org`, `org` başlangıç parametresi ve `options=-c org=...` yoluyla iletilir.
2. `--user role@org`, bileşik rol adını çözümleme için doğrudan sunucuya iletir.
3. TLS SNI, `--host` parametresini kullanır; bir sertifika `<org>.domain` kuralını geçersiz kıldığında, sunucu org adını en soldaki etiketten çözer.

## Yapılandırma Dosyaları

NestedText yapılandırma örneği:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout`, yalnızca `org create` / `org set-timeout` komutlarında açıkça zaman aşımı parametreleri belirtilmediğinde `statement_timeout` için yedek olarak işlev görür. CLI herhangi bir genel üst sınır getirmez; etkin sınır, org, veritabanı, rol ve oturum katmanlarındaki en küçük sıfır olmayan değerdir.

## Alt Komutlar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` tekrarlanabilir. Etkileşimli modda ifadeler `;` ile sonlanır; `\q`, `quit` veya `exit` oturumu sonlandırır. `RowDescription` ve `DataRow`, protokol katmanı tarafından doğrudan ayrıştırılır; tablo modu sütun genişliklerini hesaplamak için satırları toplar; CSV / JSON formatları da desteklenir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`, varsayılan olarak yalnızca yükleme işlemi gerçekleştirir; keyspace mevcut değilse, `POST /pd/api/v2/keyspaces` isteği göndermek için `--auto-create` ekleyin. `state`, durum `ENABLED` olmadığında sıfır olmayan bir çıkış kodu döndürür.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`, mevcut oturumda `SET anydb.org` ifadesini yürütür ve süreç sonlandıktan sonra kalıcı değildir; sonraki komutlar `--org acme` parametresini açıkça belirtmelidir.

Zaman aşımı parametreleri `ms`, `s`, `m`, `h` ve `d` soneklerini destekler ve `CREATE ORG ... WITH (...)` veya `ALTER ORG ... SET (...)` komutları oluşturur.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` komutu mevcut org sınırını aştığında veya org içi bir sınırı `0` olarak ayarladığında sunucu `42501` hatası döndürür; CLI bu hatayı olduğu gibi görüntüler ve değeri düşürmeyi veya `OrgAdmin` ile iletişime geçmeyi önerir. `RESET` komutu alt katmanın org sınırını yeniden devralmasını sağlar.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller `SYS_META_ROLE` (fiziksel tablo 14) içinde saklanır ve org bazında izole edilir; aynı ada sahip bir rol diğer org'larda görünmezdir. `--conn-limit` ve zaman aşımı sınırları da org tavanı tarafından kısıtlanır.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`, `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) üzerinden anahtar kümesi sayfalama gerçekleştirir ve satır satır akış olarak 256-bit deterministik bir XOF karma değeri (`ihash`) hesaplar; bu işlem O(1) bellek kullanır. Her blok, satır sayısını ve karma değerini karşılaştırır; ilk tutarsızlıkta doğrulanan satır sayısını görüntüler ve sıfır olmayan bir çıkış kodu döndürür. `--sslmode` / `--no-tls` ayarları her iki uca da aynı anda uygulanır.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ve `pg_billing_usage_daily` tablolarına yönelik salt okunur sorgular. Genel format `table` olduğunda `export` otomatik olarak CSV'ye döner; JSON olarak dışa aktarmak için `--format json` kullanın.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD sürümünü, API v2 anahtar uzayı durumunu, Bölge sayısını, Mağaza listesini (PD tarafından sağlanırsa `slow_score` dahil) ve düz metin bağlantısının yanı sıra PostgreSQL portundaki `SSLRequest` yanıtını sırayla kontrol eder. PD, TiKV (Bölge sayısı veya Mağaza durumu) veya PostgreSQL sorguları başarısız olduğunda, bir anahtar uzayı eksik veya devre dışı olduğunda, bir Mağaza çevrimdışı veya mezarlık durumunda olduğunda ya da `slow_score` değeri 1'i aştığında sıfır olmayan bir çıkış kodu döndürülür; ancak tam teşhis çıktısı yine de üretilir.

## TLS notları

- `disable`: Yalnızca düz metin bir `StartupMessage` gönderir.
- `allow`: Önce düz metin bir `StartupMessage` gönderir; sunucu bunu reddederse (örneğin `28000`), yeniden bağlanır ve `SSLRequest` aracılığıyla TLS'ye yükseltir. libpq ile tutarlıdır.
- `prefer`: Önce `SSLRequest` gönderir; sunucu kabul ederse TLS'ye yükseltir, reddederse veya el sıkışma başarısız olursa düz metne geri döner.
- `require`: TLS yükseltmesi zorunludur, ancak sertifika doğrulanmaz (libpq semantiği ile tutarlıdır).
- `verify-ca`: Sertifika zincirini doğrular ancak ana makine adını doğrulamaz; `verify-full`: hem zinciri hem de ana makine adını doğrular. Kök sertifika önce `SSL_CERT_FILE`'den okunur; aksi takdirde yaygın sistem paketleri (Debian, RHEL, Alpine ve diğer yollar) sırayla denenir ve son çare olarak `SSL_CERT_DIR` dizini kullanılır.

## Bilinen sınırlamalar

- `repl slot-status`, `pg_replication_slots`'dan ham LSN'yi çıktı olarak verir; `pgoutput` ve TiKV `ResolvedTs` için uçtan uca gecikme, bu CLI'nın kurmadığı TiKV/CDC çalışma zamanına doğrudan bir bağlantı gerektirir.
- `doctor`, PD, anahtar uzayı, toplam Bölge sayısı, Mağaza sağlığı (PD tarafından sunulan `slow_score` dahil) ve PG portu erişilebilirliğini raporlar; tablo bazlı Bölge dağılımı ve sıcak nokta tespiti ek PD istatistik arayüzleri gerektirir.

## Testler

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test kapsamı:

- `clap_args` ayrıştırma, `serde_nt` yapılandırma önceliği, `--sslmode` / `--no-tls` ve `role@org` hedef biçimlendirmesi.
- SQL oluşturma, süre ayrıştırma, JSON/CSV biçimlendirme ve hash parçalama mantığı.
- `pg/net` dinleyicisi üzerine inşa edilmiş hafif bir sahte PG Wire yanıtlayıcısı: düz metin ve SCRAM-SHA-256 kimlik doğrulaması, `shell -c`, `billing current`, `org create` DDL geçiş doğrulaması ve `42501` geçişi.
- `sslmode=allow`, düz metin `28000` ile reddedildikten sonra yeniden bağlanır ve TLS'ye yükseltir; bir `hash_page` hatasından sonra bağlantı yeniden kullanılabilir kalır.
- Simüle, `doctor` komutunun bir Store çevrimdışı veya aşırı yüklendiğinde, Bölge sayısı eksik olduğunda veya gerekli TLS reddedildiğinde sıfırdan farklı bir çıkış kodu döndürdüğünü doğrulamak için PD ve PG uç noktalarını simüle eder.
