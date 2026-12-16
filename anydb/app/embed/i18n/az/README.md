# anydb

`anydb` anydb üçün daxili (embedded) motor crate'idir: eyni proses daxilində "1 Infra/CDC/GC yadrosu + N SQL işçi yadrosu" kompozisiyasını qurur, kataloqu, icracıyı və TiKV müştərisini birbaşa çağıraraq PostgreSQL Wire kodlaşdırma/dekodlaşdırmasından qaçırır.

O, iki problem kategoriyasına cavab verir:

- Tətbiqlər və ya testlər eyni prosesdə real multi-orqan SQL motorunu şəbəkə və protokol xərcləri olmadan işlətməlidir;
- `anydbd` daemonu üçün yenidən istifadə oluna bilən runtime substratı tələb olunur: yadro seçimi, bağlanması, yadrolar arası etibarlılıq broadcasti, hesabat agregasiyası və qayğılı söndürmə – bütün bunlar burada mərkərləşdirilmişdir.

## Sürətli başlanğıc

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra yadrosu əlavə olunur, cəmi 3 yadro
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hər işlen üçün tək instans yeri daxildir. Dublikat yaradılması `Error::DuplicateInstance` qaytarır; instans ilk instans buraxıldıqdan sonra yenidən yaradıla bilər.

## Yadro tipləri

- `AnyDbInstance`: Infra yadrosuna və `worker_core_cnt` işçi yadrolarına mənsubdur; yadro seçimi, ardıcıl CDC etibarlılıq broadcasti, hesabat və idarəetmə növbələri üçün məsuliyyət daşıyır.
- `SessionHandle`: cari reaktora bağlı `!Send` daxili SQL işarəsidir. İfadələr `anydb_parser -> anydb_plan -> anydb_exec` vasitəsilə icra olunur; virtual cədvəllər `anydb_sysview` tərəfində sintez olunur və `EXPLAIN` `anydb_gen` tərəfində render olunur. Çox cədvəlli JOIN, `WHERE`, aqreqasiya, pəncərə funksiyaları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açıq tranzaksiyalar və genişləndirilmiş protokol parametrlərini dəstəkləyir.
- `PgOrgAuth`: `OrgPlane` əsaslı giriş həllü və bağlantı qəbulu; routinq TLS SNI, `org` parametri, `user@org` və defolt orqan ardıcıllığında həyata keçirilir; bağlantı limitləri `SYS_CONN_LEASE` vasitəsilə orqan/verilənxovuzu/rol səviyyələrində tətbiq olunur.
- `EmbedSqlSession`: `SqlSessionSpi`-ni təyin edir, `pg/server`-in onu birbaşa PG Wire bağlantıları üzərində idarə etməsinə imkan verir.
- `EmbedReplBackend`: `pg/repl`-dən `ReplBackend`-i təyin edir; slotlar və snapshot su xətləri atomik compare-and-put üçün optimist Percolator tranzaksiyalarından istifadə edir, dəyişiklik axını isə eyni keyspace-in CDC-sindən götürülür.
- `UsageFlushMsg`: işçi yadrolardan Infra yadrosuna `hio::chan` vasitəsilə ötürülən `Copy` hesabat parçasıdır.

## Xüsusiyyət qapıları

`pg` xüsusiyyəti tam SQL icra zəncirini, 2-ci səviyyəni, tam mətn axtarışını və bölmələndirmə imkanlarını aktivləşdirərək `sql/*`, `anydb_fts` və `anydb_partition` kimi asılılıqları da sistemə daxil edir; `mariadb`, `oracle` və `valkey` isə hazırda SQL yığınını daxil etmədən yalnız öz `EngineModuleSpi` təsvirçilərini qeydiyyata alır.

Yalnız PostgreSQL-dən fərqli mühərrik tələb olunduqda `--no-default-features --features valkey` (və ya `mariadb`, `oracle`) istifadə edin: bu halda inteqrasiya olunmuş qat yalnız konfiqurasiya, modul təsvirçiləri, iş vaxtı metrikaları və hesabatlama seqmentlərini təqdim edir, `AnyDbInstance` və `EmbedSqlSession` kimi SQL tipləri isə kompilyasiyaya daxil edilmir.

## Konfiqurasiya

`AnyDbConfig` açar fəzası, nüvə seçimi, work_mem, TiKV 9 optimallaşdırması, gRPC sıxışdırılması, AutoID keşi, TLS, hesabatlama boşaltması və soyuq səviyyə yer tutucularını əhatə edir. `pd_endpoint_li` boş olduqda proses daxilində deterministik mock klasterdən istifadə olunur; boş olmadıqda isə PD-yə qoşulur, açar fəzasını müəyyənləşdirir və ya yaradır, anbarları aşkar edir və real TiKV müştərisi yaradır.

`tls_mode_explicit` rejimin operator tərəfindən açıq şəkildə təyin edilib-edilmədiyini qeyd edir: sertifikatlar mövcud olduqda yalnız avtomatik müəyyənləşdirilmiş rejim `allow` statusuna yüksəldilir, açıq şəkildə təyin olunmuş `disabled` isə dəyişməz qalır. `auto_create_keyspace` açar fəzası olmadıqda onun yaradılıb-yaradılmayacağını idarə edir.

Açar məhdudiyyətlər:

- `default_org_timeout` yalnız `CREATE ORG` zamanı istifadə olunan yaradılma şablonudur; standart `0` heç bir məhdudiyyət olmadığını bildirir. İş vaxtında qlobal sərt zaman həddi mövcud deyil.
- Oturumun zaman həddi org, verilənlər bazası, rol və oturum səviyyələrindəki sıfırdan fərqli qiymətlərin minimumu əsasında müəyyənləşdirilir; `SET ... = 0` və ya həddindən artıq böyük qiymət daha yuxarı səviyyədəki sıfırdan fərqli məhdudiyyəti əvəz edə bilməz.
- `autoid` standartları: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` standart olaraq `None` qiymətini alır.

## Bəyanatların icra semantikasi

- `SimpleQuery` bir neçə ifadə ehtiva edə bilər: `execute_simple` onları parser tərəfindən təmin olunan sərhədlərdə ardıcıl icra edir, hər bir ifadənin çıxışını qaytarır və ilk uğursuzluqda dayanır. Açıq transaksiya daxilində baş verən uğursuzluq cari transaksiyanı geri qaytarır və `Failed` vəziyyətinə keçir. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` cari transaktya daxilində savepoint dərinliyini saxlayır; onları transaksiya xaricində istifadə etmək `25P01` qaytarır. `BEGIN ISOLATION LEVEL ...` tələb olunan izolyasiya səviyyəsində transaktya başlayır; serializə olunan transaktyalarda write-skew kommit zamanı predikat validasiyası ilə rədd edilir və `40001` qaytarır.
- Gözləmədə olan Portal ilk `Execute` zamanı bütün sətirləri materializə edir və keşləyir; sonrakı `Execute` çağırışları yalnız ofsetə görə bölmə aparır və DML-i yenidən icra etmir. Vaxt limitləri bağlanmadan əvvəl yoxlanılır.
- Məlumatları dəyişdirən CTE-lər əvvəlcə `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ifadəsini icra edir, qaytarılan sətirləri `VALUES` münasibətinə materializə edir və sonra əsas ifadəni icra edir; `RETURNING`-sız dəyişdirən CTE-lər dəstəklənmir. Gizli transaktyalar altında bütün ifadə eyni transaktya daxilində kommit edilir.
- SQL kursorları `DECLARE ... CURSOR FOR` vasitəsilə transaktya daxilində materializə edilir. `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` və `BACKWARD`-ı dəstəkləyir. `CLOSE` tək bir kursoru və ya bütün kursorları bağlayır. Saxlanmayan kursorlar kommit və ya rollback zamanı bağlanır. `WITH HOLD` `0A000` qaytarır.
- `now()` və `current_timestamp` kimi ifadə zaman damğaları eyni ifadə daxilində bütün sətirlər və ifadələr arasında uyğun qalır.
- `RETURNING`-sız DML hələ də faktiki təsiri olan sətir sayına əsasən `INSERT 0 N`, `UPDATE N` və `DELETE N` yaradır.
- `ON CONFLICT DO UPDATE` yalnız ziddiyyətli sətirdən `SET` sütunlarını əvəz edir. Həm `EXCLUDED`, həm də hədəf cədvəl sütunları ifadələrdə iştirak edə bilər. `anydb.on_conflict_defer_autoid` aktiv olduğu zaman, AutoID təyin edilməzdən əvvəl birincil açar və unikal indeks ziddiyyətləri əvvələn aşkarlanır. Yazma uğursuzluğu son AutoID təyinatını geri qaytarır. Eyni komanda daxilində eyni ziddiyyət hədəfinə ikinci dəfə düşmə `21000` qaytarır. `DO UPDATE`, `DO SELECT` və `MERGE` hər biri öz PostgreSQL-ə xas xəta mesajını daşıyır.

## Tier-2 imkanları

`SessionHandle` planlaşdırıcıdan əvvəl bir qrup uzantı ifadəsini emal edir:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` və parametrsiz `SELECT func()` `anydb_plpgsql` tərəfindən kompilyasiya olunur və icra edilir. Cari host yalnız idarəetmə axını, təyinlər, `RAISE` və ifadələri icra edir. Funksiya gövdəsində yerləşdirilən SQL `0A000` qaytarır.
- `CREATE TRIGGER`/`DROP TRIGGER` `anydb_trigger` üçün təsvirləri qeydiyyata alır. `INSERT`/`UPDATE`/`DELETE` əməliyyatlarından əvvəl və sonra bəyanat səviyyəsindəki `BEFORE`/`AFTER` triggerləri hər hadisə üçün bir dəfə işə düşür. Sadə və genişləndirilmiş sorğu protokolları eyni trigger yolunu paylaşır. Sətirlər səviyyəsindəki və keçid cədvəli triggerləri hələ də icraçının sətir boru xəttinə ehtiyac duyur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` qovluğunu yaradır. `partition_for(table, key)` uyğun fiziki partizyonu qaytarır.
- `to_tsvector(...) @@ to_tsquery(...)` ifadəsi birbaşa `anydb_fts` tərəfindən qiymətləndirilir. Parametrlər üst səviyyədəki vergüllərə görə bölünür. Mətn daxilindəki vergüllər bölünmür. `LISTEN`/`UNLISTEN`/`NOTIFY` əmrləri mühərrikin sessiya dinləmə cədvəli vasitəsilə yönləndirilir. `take_notification_li()` bildirişləri əldə edir və çatdırır. `NOTIFY` yalnız əməliyyatın təsdiqlənməsi zamanı çatdırılır. Gözləyən maddələr geri çəkilmə və ya ifadə uğursuzluğu zamanı imha olunur. `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` istifadə edərək sətir görünəbilərliliyini müəyyən edir.

## Topologiya və söndürmə

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` vasitəsilə bir nüvə seçir. `pin_cpu_li` boş olmadıqda, `Placement::PinList` istifadə olunur. Əgər məhdudlaşdırılmış konteynerdə CPU bağlanması rədd edildisə, seçilmiş nüvə saxlanılır və tək bir açıq xəbərdarlıq qeydə alınır.

`run_topology()` `hio::run_each` vasitəsilə əsl `N + 1` bağlı iplikləri işə salır. Hər bir iplik daxili olaraq `pin_verify` çağırır. İnfraquruluş nüvəsi bütün işçi nüvələrdən `CoreState` toplayır, `ChangeWatcher`-dan bölünən qəbuledici ucları müvafiq işçi nüvələrə ötürür, hesablaşma dilimlərini sonlandırır və real klasterdə GC təhlükəsiz nöqtələrini irəli aparır. Hər bir işçi nüvə öz mühərrikini qurur və çağırıcının təmin etdiyi iş dövrünü icra edir.

İnfra nüvəsi sifarişli kataloq CDC boru kəmərinə, GC koordinasiyasına və ödənişlərin yekunlaşdırılmasına müstəsna şəkildə sahibdir. İşçi nüvələr yazıla bilən biznes vəziyyətini paylaşmır. `CdcPipeline` təsdiqlənmiş dəyişiklikləri kompakt `InvalidationKey` qeydlərinə proyeksiya edir. `ChangeWatcher` onları commit sırasına uyğun olaraq hər bir işçi nüvənin kataloq, təşkilat, AutoID və bölmə etibarsızlaşdırma idarəçilərinə çatdırır. İşçi nüvənin halqa növbəsi dolduqda, yeniləmələr birləşdirilərək vahid tam etibarsızlaşdırmaya çevrilir və bərpadan sonra, heç bir səssiz itki olmadan təqdim edilir. Daxil edilmiş tək-reqimli yığma və `run_topology` eyni `ChangeWatcher` uclarını paylaşır.

Singleton yuvası proses səviyyəsində atomik bayraqdır. Eyni prosesdə ikinci nüsxə `Error::DuplicateInstance` qaytarır. Bayraq ilk nüsxə ləğv edildikdən sonra sərbəst buraxılır. `shutdown()` iş qəbulunu dayandırır və bayrağı sərbəst buraxır. Qalıq tutacaqlar yaranmır.
