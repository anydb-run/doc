# anydb

`anydb` — anydb üçün inteqrasiya olunmuş mühərrik crate-idir: proses daxilində «bir Infra/CDC/GC nüvəsi + N SQL iş nüvəsi» qurur, catalog, icraçı və TiKV istemçisinə birbaşa müraciət edir, PostgreSQL Wire kodlaşdırma və dekodlaşdırma mərhələsini keçir.

O, iki növ problemi həll edir:

- Tətbiq və ya test eyni prosesdə real çoxtenantlı SQL mühərriki işlətməli, şəbəkə və protokol artıqlıqlarını daxil etməməlidir;
- `anydbd` arxa plan prosesi yenidən istifadə oluna bilən bir iş vaxtı bazasına ehtiyac duyur: nüvə seçimi, bağlama, nüvələrarası nasazlıq yayımı, hesabatların birləşdirilməsi və səlis söndürmə — bunların hamısı burada cəmlənir.

## Sürətli başlanğıc

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Bir Infra nüvəsi də əlavə edin, cəmi 3 nüvə
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` cari axında yalnız bir instans yuvasına malikdir. Təkrar yaradılma `Error::DuplicateInstance` qaytarır; ilk instans destruksiya edildikdən sonra yenidən yaradıla bilər.

## Əsas tiplər

- `AnyDbInstance`: Infra nüvəsinə və `worker_core_cnt` sayda iş nüvəsinə malikdir; nüvə seçimi, ardıcıl CDC nasazlıq yayımı, hesabat və idarəetmə növbələrindən məsuldur.
- `SessionHandle`: `!Send` olan inteqrasiya olunmuş SQL tutacağı, cari reactor-a bağlanır. Əmrlər `anydb_parser -> anydb_plan -> anydb_exec` ardıcıllığı ilə icra olunur, virtual cədvəllər `anydb_sysview` tərəfindən sintez edilir, `EXPLAIN` isə `anydb_gen` tərəfindən render edilir; çoxcədvəlli JOIN, `WHERE`, aqreqasiya, pəncərə funksiyaları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açıq əməliyyatlar və genişləndirilmiş protokol parametrlərini dəstəkləyir.
- `PgTenantAuth`: `TenantPlane` əsasında giriş analizləri və qoşulma icazəsi; TLS SNI, `tenant` parametri, `user@tenant` və standart tenant ardıcıllığı ilə marşrutlaşdırma aparır, `SYS_CONN_LEASE` vasitəsilə tenant/verilənlər bazası/rol səviyyələrində qoşulma sayı limitlərini tətbiq edir.
- `EmbedSqlSession`: `SqlSessionSpi` interfeysini həyata keçirir və `pg/server`-in PG Wire qoşulması üzərindən birbaşa işləməsinə imkan verir.
- `EmbedReplBackend`: `pg/repl` modulundakı `ReplBackend` interfeysini həyata keçirir; yuvalar və snapshot suvayları optimist Percolator əməliyyatları vasitəsilə atomik compare-and-put ilə idarə olunur, dəyişiklik axını isə eyni keyspace-dən gələn CDC-dən təmin edilir.
- `UsageFlushMsg`: `Copy` hesabatı üçün dilim; `hio::chan` vasitəsilə iş nüvəsindən Infra nüvəsinə göndərilir.

## Xüsusiyyət qapıları

`pg` xüsusiyyəti tam SQL icra zəncirini, Tier-2, tam mətn axtarışını və bölmələndirmə imkanlarını aktivləşdirir, həmçinin `sql/*`, `anydb_fts`, `anydb_partition` kimi asılılıqları çəkir; `mariadb`, `oracle` və `valkey` hazırda yalnız öz `EngineModuleSpi` təsvirçilərini qeydiyyatdan keçirir, SQL yığınını daxil etmir.

Yalnız PostgreSQL-dən fərqli mühərrik lazım olduqda `--no-default-features --features valkey` (və ya `mariadb`, `oracle`) istifadə edilə bilər: inteqrasiya qatı yalnız konfiqurasiya, modul təsvirləri, iş vaxtı metrikaları və hesabat dilimlərini üzə çıxarır; `AnyDbInstance`, `EmbedSqlSession` kimi SQL tipləri kompilyasiyaya daxil edilmir.

## Konfiqurasiya

`AnyDbConfig` keyspace, nüvə seçimi, work_mem, TiKV 9 optimallaşdırmaları, gRPC sıxışdırma, AutoID keşi, TLS, hesabatların yazılması və soyuq qat yer tutucularını əhatə edir. `pd_endpoint_li` boş olduqda proses daxilində deterministik mock klasterdən istifadə olunur; boş olmadıqda PD-yə qoşulur, keyspace-i analiz edir və ya yaradır, store-ları aşkarlayır və real TiKV istemçisi qurur.

`tls_mode_explicit` rejimin operator tərəfindən açıq verilib-verilmədiyini qeyd edir: yalnız avtomatik müəyyən edilmiş rejim sertifikatlar tam olduqda `allow` səviyyəsinə yüksəldilə bilər, açıq şəkildə `disabled` qoyulmuş rejim isə dəyişməz qalır. `auto_create_keyspace` keyspace mövcud olmadıqda onun yaradılıb-yaradılmayacağını idarə edir.

Əsas məhdudiyyətlər:

- `default_tenant_timeout` yalnız `CREATE TENANT` zamanı yaradılma şablonudur; standart `0` limitin olmadığını bildirir, iş vaxtında isə heç bir ümumi sərt zaman aşımı yoxdur.
- Session zaman aşımı tenant, verilənlər bazası, rol və session səviyyələrindən sıfırdan fərqli ən kiçik dəyər götürülür; `SET ... = 0` və ya çox böyük dəyər belə yuxarı səviyyədəki sıfırdan fərqli limiti aşa bilməz.
- `autoid` üçün standart parametrlər: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` standart olaraq `None`-dur.

## Əmrlərin icra semantikasi

- Bir `SimpleQuery` bir neçə əmr ehtiva edə bilər: `execute_simple` parser tərəfindən göstərilən əmr sərhədləri üzrə onları bir-bir icra edir, hər əmrin çıxışını qaytarır və ilk uğursuz əmr üzrə dayanır. Açıq əməliyyat daxilindəki uğursuzluq cari əməliyyatı geri alır və sistemi `Failed` vəziyyətinə keçirir. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` cari əməliyyat daxilində saxlama nöqtələrinin dərinliyini idarə edir; əməliyyat xaricində istifadə edildikdə `25P01` qaytarılır. `BEGIN ISOLATION LEVEL ...` tələb olunan təcrid səviyyəsinə görə əməliyyat açır; serializasiya edilmiş əməliyyatlarda yazma qeyri-bərabərliyi commit zamanı predikat yoxlaması ilə rədd edilir və `40001` qaytarılır.
- Asılı qalan Portal ilk `Execute` zamanı bütün sətirləri materializasiya edib keşdə saxlayır; sonrakı `Execute` yalnız ofset üzrə dilimləmə aparır və DML-ləri yenidən icra etmir. Zaman aşımı bağlanmadan əvvəl yoxlanılır.
- Verilənləri dəyişdirən CTE əvvəlcə `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` hissəsini icra edir, qaytarılan sətirləri `VALUES` münasibətinə materializasiya edir və sonra əsas əmri icra edir; `RETURNING` olmayan dəyişdirici CTE-lər dəstəklənmir. Gizli əməliyyat rejimində bütün əmr eyni əməliyyat daxilində commit edilir.
- SQL kursoru `DECLARE ... CURSOR FOR` vasitəsilə əməliyyat daxilində maddiləşdirilir; `FETCH`/`MOVE` əməliyyatları `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` və `BACKWARD` rejimlərini dəstəkləyir, `CLOSE` isə bir və ya bütün kursorları bağlayır; commit və ya rollback zamanı saxlanılmayan kursorlar bağlanır, `WITH HOLD` isə `0A000` qaytarır.
- `now()`, `current_timestamp` və digər əmr zaman dəyərləri eyni əmrdəki bütün sətirlər və ifadələr arasında sabit qalır.
- `RETURNING` olmayan DML əməliyyatları da faktiki təsir göstərən sətir sayına uyğun olaraq `INSERT 0 N`, `UPDATE N`, `DELETE N` nəticələri yaradır.
- `ON CONFLICT DO UPDATE` ziddiyyətli sətirdən başlayaraq yalnız `SET` sütunlarını əvəz edir; `EXCLUDED` və hədəf cədvəlin sütunları ifadədə eyni anda iştirak edə bilər. `anydb.on_conflict_defer_autoid` aktivləşdirildikdə əvvəlcə birincil açar və unikal indeks ziddiyyətləri yoxlanılır, sonra AutoID təyin edilir; yazma uğursuz olarsa, sonuncu təyinat geri götürülür. Eyni əmr daxilində eyni ziddiyyətli hədəfə ikinci dəfə rast gəlinəndə `21000` qaytarılır; `DO UPDATE`, `DO SELECT` və `MERGE` hər biri PostgreSQL-in orijinal xəbərdarlıq mesajını daşıyır.

## Tier-2 imkanları

`SessionHandle` planlaşdırıcıdan əvvəl bir sıra genişləndirilmiş əmr ifadələrini emal edir:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` və parametrsiz `SELECT func()` ifadələri `anydb_plpgsql` tərəfindən kompilyasiya edilərək icra olunur. Hazırda host yalnız idarəetmə axınını, təyinetmələri, `RAISE` və ifadələri icra edir; funksiya gövdəsində yerləşdirilən SQL `0A000` qaytarır.
- `CREATE TRIGGER` / `DROP TRIGGER` əmrləri `anydb_trigger` təsvirçilərini qeydiyyata alır; `INSERT`/`UPDATE`/`DELETE` əməliyyatlarından əvvəl və sonra hadisəyə uyğun olaraq hər biri üçün bir dəfə əmr səviyyəli `BEFORE`/`AFTER` tetikleyiciləri işə salınır. Sadə sorğular və genişləndirilmiş sorğu protokolunda eyni tetikleyici yolundan keçilir; sətir səviyyəli və keçid cədvəli tetikleyiciləri üçün isə hələ icraçının sətir boru xətti tələb olunur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` əmri `anydb_partition` kataloqu yaradır; `partition_for(table, key)` uyğun fiziki bölməni qaytarır.
- `to_tsvector(...) @@ to_tsquery(...)` birbaşa `anydb_fts` tərəfindən qiymətləndirilir; parametrlər ən yuxarı səviyyədəki vergülə görə bölünür, strun daxilindəki vergüllər isə ayrı hissələrə bölünmür. `LISTEN`/`UNLISTEN`/`NOTIFY` mühərrikin daxilindəki sessiya izləmə cədvəli vasitəsilə paylanır, `take_notification_li()` bildirişləri çıxarıb təhvil verir. `NOTIFY` yalnız əməliyyat commit edildikdə təhvil verilir; rollback və ya əmrin uğursuz olması zamanı müvəqqəti saxlanılan maddələr atılır. `rls_visible(table, cmd, ...)` sətirlərin görünməsini `RlsPolicy`/`RlsPlan` vasitəsilə müəyyənləşdirir.

## Topologiya və söndürmə

`new()` funksiyası `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` vasitəsilə nüvə seçir; `pin_cpu_li` boş deyilsə, `Placement::PinList` istifadə olunur. Məhdudlaşdırılmış konteyner CPU bağlanmasına icazə vermədikdə seçilmiş nüvə saxlanılır və bir dəfə aydın xəbərdarlıq qeydə alınır.

`run_topology()` funksiyası `hio::run_each` vasitəsilə real `N + 1` ədəd bağlanmış axını işə salır: hər axın daxilində `pin_verify` çağırılır, Infra nüvəsi bütün işçi nüvələrin `CoreState` məlumatlarını toplayır, `ChangeWatcher` tərəfindən ayrılan qəbul nöqtələrini müvafiq işçi nüvələrə təhvil verir, hesablama dilimlərini sıxır və real klasterdə GC təhlükəsizlik nöqtələrini irəli aparır. Hər bir işçi nüvə mühərriki yaradır və çağırıcı tərəfindən təqdim olunan iş dövrünü işlədir.

Infra nüvəsi ardıcıllıqlı catalog CDC boru xəttinə, GC koordinasiyasına və hesablama sıxılmasına yeganə çıxışa malikdir; işçi nüvələr arasında yazıla bilən biznes vəziyyəti paylaşılmır. `CdcPipeline` commit edilmiş dəyişiklikləri yığcam `InvalidationKey` şəklində təqdim edir; `ChangeWatcher` dəyişiklikləri commit ardıcıllığına uyğun olaraq hər bir işçi nüvənin catalog, tenant, AutoID və bölmə etibarsızlaşdırma prosessorlarına təhvil verir. İşçi nüvələrin dairəvi növbəsi dolduqda etibarsızlaşdırmalar vahid tam etibarsızlaşdırma şəklində birləşdirilir, bərpadan sonra yenidən təhvil verilir, paketlər səssizcə itirilmir. Inteqrasiya olunmuş birtərəfli quruluş və `run_topology` eyni `ChangeWatcher` nöqtələrindən istifadə edir.

Yeganə nüsxə yuvası proses səviyyəsində atomar nişandır: eyni prosesdə ikinci instans `Error::DuplicateInstance` qaytarır, ilk instans destruktorda bu nişanı sərbəst buraxır. `shutdown()` iş qəbulunu dayandırır və həmin nişanı sərbəst buraxır; qalıq handle yarandırmır.
