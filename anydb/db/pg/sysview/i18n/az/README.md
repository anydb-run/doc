# anydb_sysview

PostgreSQL 19-un virtual sistem kataloqu: `pg_catalog` və `information_schema` real vaxt rejimində sintez olunur — diskə yazılmır, kopyalanmır, sinxronizasiya gözlənmir.

Çox kirayə ssenarisində sistem cədvəllərinin şişməsi problemini həll edir: bir milyon cədvəl bir milyon fiziki kataloq sətiri yaratmır; müştəri tərəfindən görünən obyektlər həmişə cari kataloqla uyğun olur.

## Skanlama

`VirtualSysTableScan` sətirləri bloklara görə axınlı şəkildə çıxarır. Siyahıyaalınma zamanı yaddaş həcmi sabit qalır; `oid = X`, `attrelid = X` və ya `(relnamespace, relname)` predikadı bir `SYS_META_OID` nöqtə sorğusuna çevrilir və bütün ad sahəsi gəzilmir.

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

`SessionAuth`-ın `RoleScope` parametri fiziki görünmə sahəsini müəyyən edir: verilənlər bazası səviyyəli rol yalnız cari bazanı oxuyur, kirayəçi administratoru bütün kirayəçini oxuyur, klaster superistifadəçisi isə kirayəçilər arasında keçir. Kirayəçilər arası təcrid SQL-dəki `WHERE`-dən asılı deyil.

Statik lüğətlər kompilyasiya zamanı yaradılır: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` və s.; sorğular yığılmış yaddaş ayrılmasını tələb etmir.

## Kataloq əhatəsi

- Əsas kataloq PG 17/18/19 sütun inkişafını əhatə edir: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (cədvəlin sətir təhlükəsizliyi düyməsini əks etdirir), `pg_attribute.attgenerated`, eləcə də gizli `tableoid` və `xmin`.
- Sevensiyaların, məhdudiyyətlərin, standart dəyərlərin, siyasətlərin və tetikləyicilərin OID-ləri eyni an görüntüsü səviyyəli bölmə cədvəli tərəfindən sabit ardıcıllıqla yaradılır: FNV-1a tohumu və xətti axtarış tətbiq edilir; əvvəlcədən saxlanılmış OID-lər qorunur və bir neçə obyektin nömrəsi heç vaxt təkrarlanmır.
- `pg_roles`, `pg_user`, `pg_authid` və `pg_db_role_setting` kirayəçi rol kataloqundan sintez olunur: əlaqə limiti, etibarlılıq müddəti və icazə nişanları rol metaməlumatlarından götürülür; verilənlər bazası və rol üçün vaxt limiti ayrı-ayrılıqla ayar sətirlərinə proyeksiya olunur; mənbə rol metaməlumatı təqdim etmədikdə sessiyanın öz roluna qayıdış edilir.
- `pg_database.datconnlimit` verilənlər bazasının əlaqə limitini əks etdirir; `0` (miras/məhdudiyyətsiz) `-1`-ə çevrilir.
- İzləmə görünüşləri pgAdmin 4 idarəetmə panelini və obyekt ağacını əhatə edir: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` və s. `rolbypassrls` rolun real `BYPASSRLS` xüsusiyyətini əks etdirir; superistifadəçilər üçün `true`-a qayıdır.
- `information_schema`-ın tam dəsti: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` və s.
- `pg_trigger` xarici açarlardan daxili tetikləyici sətirləri yaradır; `pg_policy`/`pg_policies` siyasət əmrlərini, yumşaq və ya məhdud rejimi və rol siyahısını proyeksiya edir; `pg_policies.schemaname` cədvəlin aid olduğu şemadan təhlil olunur; `information_schema.triggers` və `information_schema.sequences` cədvəl və sevensiya kataloqlarından real vaxt rejimində sintez olunur.

## Hesabat görünüşləri

`pg_stat_tenant_usage` (9001)-dən `pg_billing_current` (9005)-ə qədər olanlar yalnız oxunan virtual görünüşlərdirlər və hər kirayəçi üçün yaddaş sərfi sıfırdır.

`storage_byte_sec` `u128` və gecikdirilmiş köçürmədən istifadə edir: boş baza boş vedrə yazmır, oxunma zamanı isə cari məntiqi ölçü keçən saniyə sayına vurulur. `pg_stat_tenant_usage` eyni kirayəçidə bütün görünən verilənlər bazalarını bir sətirdə birləşdirir; `pg_billing_current`-ın `storage_gb_month` və `storage_gib_month` göstəriciləri də köçürülmüş bayt-saniyə əsasında hesablanır.

## Sistem funksiyaları

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` funksiyalarını, həmçinin icazə və təsvir funksiyalarını qiymətləndirir. Tetikləyicilər, qaydalar və bölmə təsvirciləri `MetaSource`-un ikhtiyari metodları vasitəsilə OID ilə sorğulanır; indeks və məhdudiyyət axtarışları sessiyanın görünən əhatə dairəsini əhatə edir (kirayəçi administratoru və klaster superistifadəçisi verilənlər bazaları arasında keçid edə bilər), məlumat tapılmadıqda "tapılmadı" xətası qaytarılır. `pg_get_viewdef` həmçinin görünüş OID-sini qəbul edir; `pg_database_size` cari görünən verilənlər bazasında axtarış aparır və indeks baytlarını da hesaba qatır. `set_config` ilə edilən dəyişikliklər eyni sessiya daxilində görünür.
