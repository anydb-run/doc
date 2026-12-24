# anydb_cli

`anydb`, anydb'nin birleşik komut satırı giriş noktasıdır: Hem PostgreSQL v3 için saf Rust tabanlı etkileşimli bir istemci hem de organizasyon, veritabanı, rol, replikasyon ve faturalandırma için kapsamlı bir operasyonel araçtır. Bu ikili dosya `anydb` olarak adlandırılır, crate `anydb_cli` olarak adlandırılır ve gömülü motorla paralel derlenebilmesi için `app/embed` bağımlılığından kasıtlı olarak kaçınılır.

Protokol katmanı, [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) içindeki çerçeve formatını ve TLS aktarımını; ayrıca [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) içindeki başlatma paketlerini, SCRAM-SHA-256'yı, `RowDescription` ve `DataRow` kodlama/çözme işlemlerini doğrudan yeniden kullanır. Anahtar uzayı ve sağlık kontrolü komutları, TiKV istemci çalışma zamanını başlatmadan PD HTTP API v2 üzerinden erişilir.

## Özellikler

- Tek çekirdekli `hio` çalışma zamanında bağlantılar, TLS ve PD HTTP istekleri mevcut çekirdek üzerinde işlenir; iş parçacıkları arasında durum paylaşılmaz.
- `clap_args` komut satırı ayrıştırmasından sorumludur ve `--version` / `--help` seçeneklerini otomatik olarak sunar; her alt komutun bağımsız bir yardım sayfası vardır.
- `serde_nt`, NestedText yapılandırmalarını okumak için kullanılır; öncelik sırası sabittir: komut satırı > ortam değişkenleri > `.nt` dosyası > varsayılan değerler.
- Kimlik doğrulama, düz metin, MD5 ve SCRAM-SHA-256'yı (RFC 5802 / 7677) destekler.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ve `--no-tls` aktarım güvenliğini kontrol etmek için kullanılır; `--no-tls` en yüksek önceliğe sahiptir.
- Sonuçlar tutarlı biçimde hizalı tablo, CSV veya JSON formatında çıktılır; JSON'da tamsayılar, kayan noktalı sayılar ve mantıksal değerler yerel türlerini korur, geri kalan tüm değerler dize olarak çıktılır.
- Sunucu `42501` döndürdüğünde süreç sıfır olmayan bir çıkış koduyla sonlanır ve uygulanabilir bir HINT uyarısı yazdırılır.

## Derleme ve Çalıştırma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Doğrudan şunu çalıştırabilirsiniz:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Global Seçenekler

| Seçenek | Açıklama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresi, varsayılan `127.0.0.1` |
| `--port <PORT>` | Port, varsayılan `5432` |
| `--user <USER>` | Giriş rolü; `role@org` biçiminde yazılabilir |
| `--password <PASSWORD>` | Şifre; sağlanmazsa `PGPASSWORD` okunur |
| `--database <DATABASE>` | Hedef veritabanı |
| `--org <ORG>` | Oturum organizasyonu; `role@org` içindeki organizasyondan daha yüksek önceliğe sahiptir |
| `--keyspace-prefix <PREFIX>` | API v2 anahtar uzayı ön eki, varsayılan `anydb` |
| `--pd <PD>` | PD HTTP adresi, varsayılan `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | TLS'yi devre dışı bırakarak düz metin aktarımı kullanır, `sslmode`'u yok sayar |
| `--format <FORMAT>` | `table`, `json`, `csv`; varsayılan `table` |
| `--config <PATH>` | Bir `.nt` yapılandırma dosyası okur |

Açıkça sağlanan `--keyspace-prefix`, `keyspace` başlatma parametresi olarak anydbd'ye iletilir ve aynı zamanda `keyspace` / `doctor` alt komutları tarafından PD API v2'ye erişmek için kullanılır.

Giriş yönlendirmesi `pg/server` ile tutarlıdır:

1. `--org`, `org` başlatma parametresi ve `options=-c org=...` üzerinden iletilir.
2. `--user role@org`, bileşik rol adını ayrıştırılması için doğrudan sunucuya iletir.
3. TLS SNI, `--host` kullanır; sertifika `<org>.domain` sözleşmesini kapsıyorsa sunucu org'u en soldaki etiketten çözer.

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

`default_org_timeout` yalnızca `org create` / `org set-timeout` içinde zaman aşımı parametresi açıkça belirtilmediğinde `statement_timeout` için yedek değer olarak kullanılır. CLI küresel sert bir üst sınır belirlemez; fiilen geçerli olan kısıtlama, org, veritabanı, rol ve oturum katmanları arasındaki en küçük sıfır dışı değerdir.

## Alt Komutlar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` tekrarlanabilir. Etkileşimli modda ifadeler `;` ile biter; `\q`, `quit` veya `exit` oturumu sonlandırabilir. `RowDescription` ve `DataRow` protokol katmanı tarafından doğrudan ayrıştırılır; tablo modu sütun genişliklerini hesaplamak için satırları toplar; CSV / JSON biçimleri de desteklenir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` varsayılan olarak yalnızca yükleme işlemini gerçekleştirir; keyspace mevcut değilse `--auto-create` eklenerek `POST /pd/api/v2/keyspaces` isteği gönderilebilir. Durum `ENABLED` olmadığında `state` sıfır olmayan bir çıkış kodu döndürür.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`, mevcut oturumda `SET anydb.org` yürütür, ancak bu ayar süreç sonlandığında korunmaz; sonraki komutlar `--org acme` parametresini açıkça iletmelidir.

Zaman aşımı parametresi `ms`, `s`, `m`, `h` ve `d` soneklerini destekler; `CREATE ORG ... WITH (...)` veya `ALTER ORG ... SET (...)` üretir.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`, mevcut organizasyon sınırını aştığında veya organizasyon iç sınırı `0` olarak ayarlandığında sunucu `42501` döndürür; CLI bu hatayı olduğu gibi gösterir ve değeri düşürmeyi veya `OrgAdmin` ile iletişime geçmeyi önerir. `RESET`, alt katmanların organizasyon sınırını yeniden devralmasını sağlar.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller `SYS_META_ROLE` (fiziksel tablo 14) içinde saklanır ve organizasyona göre izole edilir; aynı adlı roller diğer organizasyonlarda görünmez. `--conn-limit` ve zaman aşımı sınırları da organizasyon sınırıyla kısıtlanır.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`, `ORDER BY <pk>` (yani `WHERE (pk...) > (last_pk...)`) ile anahtar kümesi sayfalama yapar ve O(1) bellek ile satır bazında akış olarak 256 bitlik deterministik XOF özetini (`ihash`) hesaplar. Her blokta satır sayısı ve özet değeri karşılaştırılır; ilk farklılık tespit edildiğinde doğrulanmış satır sayısı yazdırılır ve sıfır olmayan çıkış kodu döndürülür. `--sslmode` / `--no-tls` her iki uca da uygulanır.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Salt okunur sorgular `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ve `pg_billing_usage_daily` için. Global biçim `table` olduğunda `export` otomatik olarak CSV'ye geri döner; `--format json` ile JSON olarak dışa aktarılır.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sırasıyla PD sürümünü, API v2 anahtar uzayı durumunu, Bölge sayısını, Store listesini (PD `slow_score` sağlıyorsa bunu da dahil eder) ve PostgreSQL portundaki düz metin bağlantıyı ile `SSLRequest` yanıtını kontrol eder. PD, TiKV (Bölge sayısı veya Store durumu) ya da PostgreSQL keşfi başarısız olursa, anahtar uzayı eksik/devre dışıysa, Store çevrimdışı/mezar durumundaysa veya `slow_score` 1'i aşıyorsa program sıfır olmayan bir çıkış kodu döndürür; ancak tam teşhis çıktısı yine de üretilir.

## TLS ile ilgili açıklamalar

- `disable`: Yalnızca düz metin `StartupMessage` gönderir.
- `allow`: Önce düz metin `StartupMessage` gönderir; sunucu reddederse (ör. `28000` döndürürse) yeniden bağlanıp `SSLRequest` ile TLS'ye yükseltir. libpq davranışıyla tutarlıdır.
- `prefer`: Önce `SSLRequest` gönderir; sunucu kabul ederse TLS'ye yükseltir, reddederse veya el sıkışma başarısız olursa düz metin bağlantıya geri döner.
- `require`: TLS'ye yükseltme zorunludur, ancak sertifika doğrulanmaz (libpq semantiğiyle tutarlıdır).
- `verify-ca`: Sertifika zincirini doğrular, ancak ana makine adını doğrulamaz; `verify-full`: Hem sertifika zincirini hem de ana makine adını doğrular. Önce `SSL_CERT_FILE` üzerinden kök sertifikayı okur; bulunamazsa sırasıyla yaygın sistem sertifika paketlerini (Debian, RHEL, Alpine ve diğer yollar) dener, son olarak `SSL_CERT_DIR` dizinine geri döner.

## Bilinen sınırlamalar

- `repl slot-status`, `pg_replication_slots` içindeki ham LSN değerini görüntüler; `pgoutput` ve TiKV `ResolvedTs` uçtan uca gecikmesinin ölçümü TiKV/CDC çalışma zamanına doğrudan bağlantı gerektirir, bu CLI ise bu tür bir bağlantı kurmaz.
- `doctor`, PD, anahtar uzayı, toplam Bölge sayısı, Store sağlık durumu (PD tarafından sağlanan `slow_score` dahil) ve PG portu erişilebilirliği hakkında rapor verir; tablo düzeyinde Bölge dağılımı ve sıcak nokta tespiti için ek PD istatistik arayüzleri gerekir.

## Testler

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test kapsamı:

- `clap_args` ayrıştırma, `serde_nt` yapılandırma önceliği, `--sslmode` / `--no-tls` ve `role@org` hedef biçimi.
- SQL üretim, süre ayrıştırma, JSON/CSV biçimlendirme ve hash parçalama mantığı.
- `pg/net` dinleyicisi üzerine kurulu hafif bir PG Wire simülasyon yanıtlayıcısı: düz metin ve SCRAM-SHA-256 kimlik doğrulamasını, `shell -c`, `billing current`, `org create` DDL geçiş doğrulamasını ve `42501` geçişini destekler.
- `sslmode=allow` ile düz metin bağlantı `28000` hatası nedeniyle reddedildikten sonra yeniden bağlanıp TLS'ye yükseltilir; `hash_page` hatası oluşsa bile bağlantı yeniden kullanılabilir.
- Store'un çevrimdışı veya aşırı yüklü olduğu, Bölge sayısının eksik veya gerekli TLS'nin reddedildiği durumlarda `doctor`'ın sıfır olmayan bir çıkış kodu döndürüp döndürmediğini doğrulamak için PD ve PG uç noktaları simüle edilir.
