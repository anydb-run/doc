# anydb_sysview

PostgreSQL 19 sanal sistem kataloğu: `pg_catalog` ve `information_schema` gerçek zamanlı olarak sentezlenir; diske yazılmaz, kopyalanmaz, senkronizasyon beklenmez.

Çoklu organizasyon senaryolarında sistem tablolarının şişmesi sorununu çözer: bir milyon tablo, bir milyon satırlık fiziksel bir dizin üretmez; istemcinin gördüğü nesneler her zaman mevcut dizinle tutarlıdır.

## Tarama

`VirtualSysTableScan`, satırları blok bazında akış olarak çıktırır. Dizinleme sırasında bellek sabittir; `oid = X`, `attrelid = X` veya `(relnamespace, relname)` gibi yargılar, tüm ad alanını tarmak yerine tek bir `SYS_META_OID` nokta sorgusu olarak ayrıştırılır.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`SessionAuth`'un `RoleScope` özelliği fiziksel görünürlük alanını belirler: veritabanı düzeyindeki roller yalnızca kendi veritabanlarını okuyabilir, organizasyon yöneticileri tüm organizasyonu okuyabilir, küme süper kullanıcıları ise organizasyonlar arası erişim sağlar. Organizasyonlar arası izolasyon SQL `WHERE`'ye bağlı değildir.

Statik sözlükler derleme zamanında üretilir: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` vb.; sorgular yığın bellek tahsis etmez.

## Katalog Kapsamı

- Çekirdek kataloglar, PG 17/18/19 sütun evrimlerini içerir: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (tablonun satır güvenlik anahtarını yansıtır), `pg_attribute.attgenerated` ile örtük `tableoid` ve `xmin`.
- Serilerin, kısıtlamaların, varsayılan değerlerin, politikaların ve tetikleyicilerin OID'leri, aynı anlık görüntü düzeyindeki tahsis tablosu tarafından sabit bir sırayla üretilir: FNV-1a tohumu ve doğrusal arama kullanılır; önceden saklanmış OID'ler korunur, birden çok nesne asla aynı OID'yi almaz.
- `pg_roles`, `pg_user`, `pg_authid` ve `pg_db_role_setting` tabloları, organizasyon rol dizinlerinden sentezlenir: bağlantı üst sınırı, geçerlilik süresi ve izin bayrakları rol meta verilerinden alınır; veritabanı ve rol zaman aşımı üst sınırları ayrı ayrı ayar satırlarına yansıtılır. Kaynak rol meta verisi sağlamadığında oturumun kendi rolüne geri dönülür.
- `pg_database.datconnlimit`, veritabanı bağlantı üst sınırını yansıtır; `0` (devral/sınırsız) değeri `-1` olarak eşlenir.
- İzleme görünümleri pgAdmin 4 gösterge panelini ve nesne ağacını kapsar: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` vb. `rolbypassrls`, rolün gerçek `BYPASSRLS` öznitelğini yansıtır; süper kullanıcılar için `true` olarak geri döner.
- Tam `information_schema` seti: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` vb.
- `pg_trigger`, dış anahtarlar tarafından oluşturulan dahili tetikleyici satırlarını içerir; `pg_policy`/`pg_policies`, politika komutlarını, gevşek veya kısıtlı modu ve rol listesini yansıtır; `pg_policies.schemaname`, tablonun ait olduğu şemadan çözülür; `information_schema.triggers` ve `information_schema.sequences`, tablo ve seri kataloglarından gerçek zamanlı olarak sentezlenir.

## Faturalandırma Görünümleri

`pg_stat_org_usage` (9001) ile `pg_billing_current` (9005) salt okunur sanal görünümlerdir; her organizasyon için sıfır depolama alanı kullanılır.

`storage_byte_sec`, `u128` ve gecikmeli aktarım kullanır: boşta duran veritabanları boş bir depolama kovasına yazım yapmaz; okuma sırasında mevcut mantıksal boyut, geçen saniye sayısıyla çarpılır. `pg_stat_org_usage`, aynı organizasyondaki tüm görünebilir veritabanlarını tek bir satırda toplar; `pg_billing_current`'in `storage_gb_month` ve `storage_gib_month` alanları da benzer şekilde aktarımdan sonraki bayt-saniye değerine dayanarak hesaplanır.

## Sistem Fonksiyonları

`SysFuncEval`, `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` gibi işlevleri ve izin ile açıklama işlevlerini değerlendirir. Tetikleyiciler, kurallar ve bölüm tanımlayıcıları, `MetaSource`'un isteğe bağlı yöntemleri aracılığıyla OID'ye göre sorgulanır; dizin ve kısıtlama aramaları, oturumun görünürlük kapsamını (organizasyon yöneticileri ve küme süper kullanıcıları veritabanları arası erişebilir) kapsar; bulunamaması durumunda "bulunamadı" hatası döndürülür. `pg_get_viewdef` aynı zamanda bir görünüm OID'sini de kabul eder; `pg_database_size` mevcut görünebilir veritabanında arama yapar ve dizin baytlarını da dahil eder. `set_config` ile yapılan değişiklikler aynı oturum içinde görünürdür.
