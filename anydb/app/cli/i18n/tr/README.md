# anydb_cli

`anydb`, anydb için birleşik komut satırı giriş noktasıdır: hem tamamen Rust ile yazılmış PostgreSQL v3 etkileşimli istemcisi hem de kiracı, veritabanı, rol, replikasyon ve faturalandırma için tek duraklı bir işletim aracıdır. İkili dosya adı `anydb`, crate adı ise `anydb_cli`'dir. Kasıtlı olarak `app/embed` bağımlılığı taşımaz, bu nedenle gömülü motorla paralel olarak derlenebilir.

Protokol katmanı, çerçeveleme ve TLS iletimini doğrudan [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) modülünden; başlatma paketlerini, SCRAM-SHA-256'yı, `RowDescription` ve `DataRow` kodlama/çözme işlemlerini ise [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) modülünden yeniden kullanır. Anahtar uzayı ve denetim komutları, TiKV istemci çalışma zamanını başlatmaya gerek kalmadan PD HTTP API v2 aracılığıyla erişilir.

## Özellikler

- Tek çekirdekli `hio` çalışma zamanında bağlantılar, TLS ve PD HTTP isteklerinin tümü mevcut çekirdek içinde tamamlanır; iş parçacıkları arası paylaşılan durum bulunmaz.
- `clap_args`, komut satırı ayrıştırmasından sorumludur ve otomatik `--version` / `--help` desteği sunar; her alt komutun ayrı bir yardım sayfası vardır.
- `serde_nt`, NestedText yapılandırmalarını okur; öncelik sırası sabittir: komut satırı > ortam değişkenleri > `.nt` > varsayılan değerler.
- Kimlik doğrulama, cleartext, MD5 ve SCRAM-SHA-256'yı (RFC 5802 / 7677) destekler.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ve `--no-tls` iletim güvenliğini kontrol eder; `--no-tls` en yüksek önceliğe sahiptir.
- Sonuçlar standart olarak hizalanmış tablo, CSV veya JSON formatında çıktı olarak verilir; JSON'da tamsayılar, kayan noktalı sayılar ve boolean değerler orijinal türlerini korur, geri kalanlar ise dize olarak çıktı verilir.
- `42501` sunucu tarafından döndürüldüğünde, süreç sıfır olmayan bir kodla sonlanır ve uygulanabilir bir HINT yazdırılır.

## Derleme ve Çalıştırma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ayrıca doğrudan şu şekilde çalıştırılabilir:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Genel Seçenekler

| Seçenek | Açıklama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresi, varsayılan `127.0.0.1` |
| `--port <PORT>` | Port, varsayılan `5432` |
| `--user <USER>` | Giriş rolü, `role@tenant` şeklinde yazılabilir |
| `--password <PASSWORD>` | Şifre; belirtilmezse `PGPASSWORD` okunur |
| `--database <DATABASE>` | Hedef veritabanı |
| `--tenant <TENANT>` | Oturum kiracısı; `role@tenant` içindeki kiracıdan önceliklidir |
| `--keyspace-prefix <PREFIX>` | API v2 anahtar uzayı ön eki, varsayılan `anydb` |
| `--pd <PD>` | PD HTTP adresi, varsayılan `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Zorunlu olarak şifreli olmayan bağlantı kullanır, `sslmode` ayarını yoksayar |
| `--format <FORMAT>` | `table`, `json`, `csv`, varsayılan `table` |
| `--config <PATH>` | `.nt` yapılandırma dosyasını okur |

Açıkça belirtilen `--keyspace-prefix`, başlatma parametresi `keyspace` olarak anydbd'ye gönderilir ve aynı zamanda `keyspace` / `doctor` alt komutlarının PD API v2'ye erişimi için kullanılır.

Giriş yönlendirmesi `pg/server` ile uyumludur:

1. `--tenant`, başlatma parametresi `tenant` ve `options=-c tenant=...` aracılığıyla iletilir.
2. `--user role@tenant`, birleşik rol adını doğrudan sunucunun ayrıştırması için iletir.
3. TLS SNI, `--host` kullanılır; sertifikalar `<tenant>.domain` kuralına göre geçersiz kılındığında, sunucu en soldaki etiketten kiracıyı belirler.

## Yapılandırma Dosyaları

NestedText yapılandırma örneği:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout`, yalnızca `tenant create` / `tenant set-timeout` komutlarında açıkça bir zaman aşımı parametresi belirtilmediğinde `statement_timeout` için son çare olarak kullanılır. CLI herhangi bir genel katı üst sınır uygulamaz; nihai kısıtlama, kiracı, veritabanı, rol ve oturum olmak üzere dört katmandaki sıfır olmayan en küçük değer alınarak belirlenir.

## Alt Komutlar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` tekrarlanabilir. Etkileşimli modda ifadeler `;` ile sonlandırılır; `\q`, `quit` veya `exit` ile çıkılır. `RowDescription` ve `DataRow` doğrudan protokol katmanı tarafından ayrıştırılır; tablo modu sütun genişliklerini hesaplamak için satırları toplar; CSV / JSON da desteklenir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` varsayılan olarak yalnızca yükler; eksikse `--auto-create` eklenerek `POST /pd/api/v2/keyspaces` çağrılır. `state`, durum `ENABLED` değilse sıfır olmayan bir çıkış kodu döndürür.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use`, mevcut oturumda `SET anydb.tenant` komutunu çalıştırır ve süreç sonlandığında ayar korunmaz; sonraki komutlar için `--tenant acme` açıkça belirtilmelidir.

Zaman aşımı parametreleri `ms`, `s`, `m`, `h`, `d` soneklerini destekler ve `CREATE TENANT ... WITH (...)` veya `ALTER TENANT ... SET (...)` komutlarını oluşturur.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` komutu mevcut kiracı üst sınırını aştığında veya kiracı içi üst sınırı `0` olarak ayarladığında, sunucu `42501` döndürür; CLI bunu olduğu gibi görüntüler ve değeri düşürme veya `TenantAdmin` ile iletişime geçme uyarısı gösterir. `RESET`, alt katmanların kiracı üst sınırını yeniden devralmasını sağlar.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller `SYS_META_ROLE` (fiziksel tablo 14) içinde saklanır ve kiracı bazında izole edilir; aynı ada sahip roller diğer kiracılarda görünmez. `--conn-limit` ve zaman aşımı üst sınırları da kiracı tavanı kısıtlamalarına tabidir.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`, `ORDER BY <pk>` temelinde keyset sayfalama yapar (`WHERE (pk...) > (last_pk...)`), satır satır akışlı olarak 256 bit deterministik XOF hash'ini (`ihash`) hesaplar ve bellek kullanımı O(1) seviyesindedir. Her blokta satır sayısı ve hash karşılaştırılır; ilk farkta doğrulanan satır sayısı görüntülenir ve sıfır dışı bir çıkış kodu döndürülür. `--sslmode` / `--no-tls` her iki uç için de aynı anda geçerlidir.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Yalnızca okunabilir `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ve `pg_billing_usage_daily` sorguları. `export`, genel format `table` olduğunda otomatik olarak CSV'ye geçer; JSON olarak dışa aktarmak için `--format json` kullanılabilir.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sırasıyla PD sürümü, API v2 keyspace durumu, Bölge sayısı, Store listesi (PD tarafından sağlanıyorsa `slow_score` dahil) ile PostgreSQL portunun düz metin bağlantısı ve `SSLRequest` yanıtı kontrol edilir. PD, TiKV (Bölge sayısı veya Store durumu) veya PostgreSQL denetimleri başarısız olursa ya da keyspace eksik, etkinleştirilmemiş, Store çevrimdışı, tombstone durumunda veya `slow_score` 1'den yüksekse sıfır dışı bir çıkış kodu döndürülür; ancak teşhis sonuçları yine de eksiksiz olarak görüntülenir.

## TLS açıklaması

- `disable`: Yalnızca düz metin `StartupMessage` gönderir.
- `allow`: Önce düz metin `StartupMessage` gönderir; sunucu reddederse (örneğin `28000`), yeniden bağlanır ve `SSLRequest` ile TLS'ye yükseltir. libpq ile uyumludur.
- `prefer`: Önce `SSLRequest` gönderir; sunucu kabul ederse TLS'ye yükseltir, reddederse veya el sıkışma başarısız olursa düz metne geri döner.
- `require`: TLS'ye yükseltme zorunludur, ancak sertifika doğrulaması yapılmaz (libpq ile aynı anlama sahiptir).
- `verify-ca`: Sertifika zinciri doğrulanır ancak ana makine adı doğrulanmaz; `verify-full`: Hem sertifika zinciri hem de ana makine adı doğrulanır. Kök sertifika için öncelikle `SSL_CERT_FILE` okunur; bulunamazsa Debian, RHEL, Alpine vb. yollarındaki yaygın sistem bundle'ları sırayla denetlenir ve son olarak `SSL_CERT_DIR` dizinine başvurulur.

## Bilinen sınırlamalar

- `repl slot-status`, `pg_replication_slots` içindeki ham LSN'i görüntüler; `pgoutput` uçtan uca gecikmesi ile TiKV `ResolvedTs` değerleri, TiKV/CDC çalışma zamanına doğrudan bağlantı gerektirir ve bu CLI bu bağlantıyı kurmaz.
- `doctor`, PD, keyspace, toplam Bölge sayısı, Store sağlığı (PD tarafından sunulan `slow_score` dahil) ve PG portu erişilebilirliği hakkında bilgi verir; tablo bazlı Bölge dağılımı ve sıcak noktalar için ek PD istatistik arayüzleri gerekir.

## Testler

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test kapsamı:

- `clap_args` ayrıştırma, `serde_nt` yapılandırma öncelikleri, `--sslmode` / `--no-tls` ile `role@tenant` hedef formatlaması.
- SQL oluşturma, süre ayrıştırma, JSON/CSV formatlama ve hash blok oluşturma mantığı.
- `pg/net` dinleyicisiyle kurulan hafif bir mock PG Wire yanıtlayıcısı: düz metin ve SCRAM-SHA-256 kimlik doğrulaması, `shell -c`, `billing current`, `tenant create` DDL'lerinin olduğu gibi doğrulanması ve `42501` geçişi.
- `sslmode=allow`, düz metin `28000` ile reddedildikten sonra yeniden bağlanarak TLS'ye yükseltir; `hash_page` hatasından sonra bağlantı yeniden kullanılabilir kalır.
- PD ve PG uç noktaları simüle edilerek çevrimdışı veya yüksek yük altındaki Store'lar, eksik Bölge sayısı, zorunlu TLS'nin reddedilmesi durumlarında `doctor` komutunun sıfır dışı çıkış kodu döndürdüğü doğrulanır.
