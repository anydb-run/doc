# anydb_sysview

PostgreSQL 19 sanal sistem kataloğu: `pg_catalog` ve `information_schema` gerçek zamanlı olarak sentezlenir; diske yazılmaz, kopyalanmaz, senkronizasyon beklenmez.

Çok kiracılı senaryolarda sistem tablolarının şişmesi sorununu çözer: Bir milyon tablo bir milyon fiziksel katalog satırı üretmez; istemcinin gördüğü nesneler her zaman mevcut katalogla tutarlı kalır.

## Tarama

`VirtualSysTableScan`, satırları blok bazında akış olarak çıktırır. Dizinleme sırasında bellek sabittir; `oid = X`, `attrelid = X` veya `(relnamespace, relname)` gibi yargılar, tüm ad alanını tarmak yerine tek bir `SYS_META_OID` nokta sorgusu olarak ayrıştırılır.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` içindeki `RoleScope`, fiziksel görünürlük alanını belirler: Veritabanı düzeyindeki roller yalnızca mevcut veritabanını okuyabilir, kiracı yöneticileri tüm kiracıyı okuyabilir, küme süper kullanıcıları kiracılar arası erişir. Kiracılar arası izolasyon SQL `WHERE`'ye bağlı değildir.

Statik sözlükler derleme zamanında üretilir: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` vb.; sorgular yığın bellek tahsis etmez.

## Katalog Kapsamı

- Çekirdek kataloglar, PG 17/18/19 sütun evrimlerini içerir: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (tablonun satır güvenlik anahtarını yansıtır), `pg_attribute.attgenerated` ile örtük `tableoid` ve `xmin`.
- Serilerin, kısıtlamaların, varsayılan değerlerin, politikaların ve tetikleyicilerin OID'leri, aynı anlık görüntü düzeyindeki tahsis tablosu tarafından sabit bir sırayla üretilir: FNV-1a tohumu ve doğrusal arama kullanılır; önceden saklanmış OID'ler korunur, birden çok nesne asla aynı OID'yi almaz.
- `pg_roles`, `pg_user`, `pg_authid` ve `pg_db_role_setting`, kiracı rol kataloğundan sentezlenir: Bağlantı üst sınırı, geçerlilik süresi ve izin bayrakları rol meta verilerinden alınır; veritabanı ve rol zaman aşımı üst sınırları ayrı ayrı ayar satırlarına yansıtılır; kaynak rol meta verisi sağlamadığında oturumun kendi rolüne geri dönülür.
- `pg_database.datconnlimit`, veritabanı bağlantı üst sınırını yansıtır; `0` (devral/sınırsız) değeri `-1` olarak eşlenir.
- İzleme görünümleri pgAdmin 4 gösterge panelini ve nesne ağacını kapsar: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` vb. `rolbypassrls`, rolün gerçek `BYPASSRLS` öznitelğini yansıtır; süper kullanıcılar için `true` olarak geri döner.
- Tam `information_schema` seti: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` vb.
- `pg_trigger`, dış anahtarlar tarafından oluşturulan dahili tetikleyici satırlarını içerir; `pg_policy`/`pg_policies`, politika komutlarını, gevşek veya kısıtlı modu ve rol listesini yansıtır; `pg_policies.schemaname`, tablonun ait olduğu şemadan çözülür; `information_schema.triggers` ve `information_schema.sequences`, tablo ve seri kataloglarından gerçek zamanlı olarak sentezlenir.

## Faturalandırma Görünümleri

`pg_stat_tenant_usage` (9001) ile `pg_billing_current` (9005) arası görünümler salt okunur sanal görünümlerdir; kiracı başına sıfır depolama alanı kullanılır.

`storage_byte_sec`, `u128` ve gecikmeli aktarım kullanır: Boş veritabanları boş yığın blokları yazmaz; okuma sırasında mevcut mantıksal boyut, geçen saniye sayısıyla çarpılır. `pg_stat_tenant_usage`, aynı kiracıya ait tüm görünen veritabanlarını tek satırda birleştirir; `pg_billing_current` içindeki `storage_gb_month` ve `storage_gib_month` değerleri de aktarılan bayt-saniye değerlerine dayanarak hesaplanır.

## Sistem Fonksiyonları

`SysFuncEval`; `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, izin ve açıklama fonksiyonlarını değerlendirir. Tetikleyici, kural ve bölüm tanımlayıcıları, `MetaSource`'un isteğe bağlı yöntemleri aracılığıyla OID bazında sorgulanır; indeks ve kısıtlama aramaları oturumun görünürlük kapsamını (kiracı yöneticileri ve küme süper kullanıcıları veritabanları arası erişebilir) kapsar, veri bulunamadığında "bulunamadı" hatası döndürülür. `pg_get_viewdef` aynı zamanda bir görünüm OID'sini de kabul eder; `pg_database_size` mevcut görünen veritabanında arar ve indeks baytlarını da dahil eder. `set_config` ile yapılan değişiklikler aynı oturum içinde görünür olur.
