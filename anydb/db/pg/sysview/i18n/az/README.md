# anydb_sysview

PostgreSQL 19-un virtual sistem kataloqu: `pg_catalog` və `information_schema` real vaxt rejimində sintez olunur — diskə yazılmır, kopyalanmır, sinxronizasiya gözlənmir.

O, çoxtəşkilatlı ssenarilərdə sistem cədvəllərinin şişməsi problemini həll edir: bir milyon cədvəl bir milyon fiziki kataloq sətiri yaratmır, müştəri tərəfindən görünən obyektlər həmişə cari kataloqla uyğun olur.

## Skanlama

`VirtualSysTableScan` sətirləri bloklara görə axınlı şəkildə çıxarır. Siyahıyaalınma zamanı yaddaş həcmi sabit qalır; `oid = X`, `attrelid = X` və ya `(relnamespace, relname)` predikadı bir `SYS_META_OID` nöqtə sorğusuna çevrilir və bütün ad sahəsi gəzilmir.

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

`SessionAuth`-in `RoleScope` xüsusiyyəti fiziki görünmə sahəsini müəyyən edir: verilənlər bazası səviyyəli rollar yalnız cari verilənlər bazasını oxuyur, təşkilat administratorları bütün təşkilatı oxuyur, klaster superistifadəçiləri isə təşkilatlar arasında fəaliyyət göstərir. Təşkilatlararası təcrid SQL `WHERE`-dən asılı deyil.

Statik lüğətlər kompilyasiya zamanı yaradılır: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` və s.; sorğular yığılmış yaddaş ayrılmasını tələb etmir.

## Kataloq əhatəsi

- Əsas kataloq PG 17/18/19 sütun inkişafını əhatə edir: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (cədvəlin sətir təhlükəsizliyi düyməsini əks etdirir), `pg_attribute.attgenerated`, eləcə də gizli `tableoid` və `xmin`.
- Sevensiyaların, məhdudiyyətlərin, standart dəyərlərin, siyasətlərin və tetikləyicilərin OID-ləri eyni an görüntüsü səviyyəli bölmə cədvəli tərəfindən sabit ardıcıllıqla yaradılır: FNV-1a tohumu və xətti axtarış tətbiq edilir; əvvəlcədən saxlanılmış OID-lər qorunur və bir neçə obyektin nömrəsi heç vaxt təkrarlanmır.
- `pg_roles`, `pg_user`, `pg_authid` və `pg_db_role_setting` cədvəlləri təşkilat rol kataloqundan sintez olunur: əlaqə limiti, etibarlılıq müddəti və icazə nişanları rol metaməlumatlarından götürülür; verilənlər bazası və rol üçün vaxt aşımı limitləri müvafiq ayar sətirlərinə proyeksiya olunur; mənbə rol metaməlumatı təqdim etmədikdə sessiyanın öz roluna keçid edilir.
- `pg_database.datconnlimit` verilənlər bazasının əlaqə limitini əks etdirir; `0` (miras/məhdudiyyətsiz) `-1`-ə çevrilir.
- İzləmə görünüşləri pgAdmin 4 idarəetmə panelini və obyekt ağacını əhatə edir: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` və s. `rolbypassrls` rolun real `BYPASSRLS` xüsusiyyətini əks etdirir; superistifadəçilər üçün `true`-a qayıdır.
- `information_schema`-ın tam dəsti: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` və s.
- `pg_trigger` xarici açarlardan daxili tetikləyici sətirləri yaradır; `pg_policy`/`pg_policies` siyasət əmrlərini, yumşaq və ya məhdud rejimi və rol siyahısını proyeksiya edir; `pg_policies.schemaname` cədvəlin aid olduğu şemadan təhlil olunur; `information_schema.triggers` və `information_schema.sequences` cədvəl və sevensiya kataloqlarından real vaxt rejimində sintez olunur.

## Hesabat görünüşləri

`pg_stat_org_usage` (9001) ilə `pg_billing_current` (9005) yalnız oxuna bilən virtual görünüşlərdir, hər təşkilat üçün sıfır yaddaş tutur.

`storage_byte_sec` `u128` və gecikmiş köçürmədən istifadə edir: boş verilənlər bazaları boş qutulara yazmır, oxuma zamanı isə cari məntiqi ölçü keçən saniyə sayına vurulur. `pg_stat_org_usage` eyni təşkilata aid bütün görünən verilənlər bazalarını bir sətrdə birləşdirir; `pg_billing_current`-in `storage_gb_month` və `storage_gib_month` göstəriciləri də köçürülmüş bayt-saniyə əsasında hesablanır.

## Sistem funksiyaları

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` funksiyalarını, eləcə də icazə və təsvir funksiyalarını qiymətləndirir. Tetikleyicilər, qaydalar və bölmə təsvirçiləri `MetaSource`-un seçili metodları vasitəsilə OID əsasında sorğulanır; indeks və məhdudiyyətlərin axtarışı sessiyanın görünən əhatə dairəsini əhatə edir (təşkilat administratorları və klaster superistifadəçiləri verilənlər bazaları arasında keçid edə bilər), məlumat çatışmadıqda "tapılmadı" xətası qaytarılır. `pg_get_viewdef` həm görünüş OID-sini də qəbul edir; `pg_database_size` cari görünən verilənlər bazasında axtarış aparır və indeks baytlarını da hesaba qatır. `set_config` ilə edilən dəyişikliklər eyni sessiya daxilində görünür.
