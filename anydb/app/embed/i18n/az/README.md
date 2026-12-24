# anydb

`anydb` — anydb üçün inteqrasiya olunmuş mühərrik crate-dır: o, proses daxilində "bir Infra/CDC/GC nüvəsi + N SQL iş nüvəsi" qurur, kataloqu, icraçını və TiKV istemçisini birbaşa çağıraraq PostgreSQL Wire-ın kodlaşdırma/kodun açılması mərhələlərini atlayır.

O, iki problem kategoriyasına cavab verir:

- Tətbiq və ya test eyni prosesdə real çoxtenantlı SQL mühərriki işlətməli, eyni zamanda şəbəkə və ya protokol yükünü daşımamalıdır;
- `anydbd` daemon prosesi yenidən istifadə oluna bilən bir çalışma bazasına ehtiyac duyur: nüvə seçimi, bağlama, nüvələr arası etkinsizləşdirmə yayımı, hesablama aqreqasiyası və səlis söndürmə prosesləri burada cəmlənir.

## Sürətli başlanğıc

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra nüvəsi əlavə edin, cəmi 3 nüvə
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` üçün hər tredda yalnız bir instans slotu mövcuddur. Təkrar yaradılma `Error::DuplicateInstance` qaytaracaq; ilk instans buraxıldıqdan sonra onu yenidən yaratmaq mümkündür.

## Yadro tipləri

- `AnyDbInstance`: Infra nüvəsinə və `worker_core_cnt` sayda iş nüvəsinə malikdir; nüvə seçimi, ardıcıl CDC etkinsizləşdirmə yayımı, hesablama və idarəetmə növbələrindən məsuldur.
- `SessionHandle`: cari Reactor-a bağlanmış `!Send` inteqrasiya olunmuş SQL tutucusudur. Sorğular `anydb_parser -> anydb_plan -> anydb_exec` ardıcıllığı ilə icra olunur; virtual cədvəllər `anydb_sysview` tərəfindən sintez edilir, `EXPLAIN` isə `anydb_gen` tərəfindən render olunur. Çoxcədvəlli JOIN, `WHERE`, aqreqasiya, pəncərə funksiyaları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açıq əməliyyatlar və genişləndirilmiş protokol parametrləri dəstəklənir.
- `PgOrgAuth`: `OrgPlane` əsasında giriş analizini və qoşulma icazəsini həyata keçirir; TLS SNI, `org` parametri, `user@org` və default tenant ardıcıllığı ilə marşrutlaşdırma aparır, həmçinin `SYS_CONN_LEASE` vasitəsilə tenant/verilənlər bazası/rol səviyyələrində qoşulma məhdudiyyətlərini icbari şəkildə tətbiq edir.
- `EmbedSqlSession`: `SqlSessionSpi` interfeysini həyata keçirərək `pg/server`-in PG Wire vasitəsilə birbaşa qoşulmanı sürməsinə imkan verir.
- `EmbedReplBackend`: `pg/repl` daxilindəki `ReplBackend` interfeysini həyata keçirir; slotlar və snapshot suvayları optimist Percolator əməliyyatları vasitəsilə atomik müqayisəli qoyuluş (CAS) təmin edir, dəyişiklik axını isə eyni açar fəzasından gələn CDC-dən formalaşır.
- `UsageFlushMsg`: iş nüvələri tərəfindən `hio::chan` vasitəsilə Infra nüvəsinə göndərilən `Copy` hesablama dilimləridir.

## Funksiya açarları

`pg` funksiyası tam SQL icra zəncirini, Tier-2, tam mətn axtarışını və bölmələndirmə funksiyalarını aktivləşdirir, həmçinin `sql/*`, `anydb_fts` və `anydb_partition` kimi asılılıqları əlavə edir; `mariadb`, `oracle` və `valkey` isə hazırda yalnız öz `EngineModuleSpi` təsvirçilərini qeydiyyatdan keçirir və SQL yığınını əlavə etmir.

Yalnız PostgreSQL-dən kənar mühərrik lazım olduqda `--no-default-features --features valkey` (və ya `mariadb`, `oracle`) istifadə edin: bu halda inteqrasiya olunmuş qat yalnız konfiqurasiya, modul təsvirçiləri, çalışma metrikaları və hesablama dilimlərini üzə çıxarır; `AnyDbInstance` və `EmbedSqlSession` kimi SQL tipləri isə kompilyasiya edilmir.

## Konfiqurasiya

`AnyDbConfig` açar fəzası, nüvə seçimi, iş yaddaşı, TiKV 9 optimallaşdırması, gRPC sıxışdırılması, AutoID keşi, TLS, hesablama yazılması və soyuq yaddaş tutucularını əhatə edir. `pd_endpoint_li` boş olduqda proses daxilində deterministik simulyasiya klasteri istifadə olunur; boş olmadıqda isə PD-yə qoşulur, açar fəzasını təhlil edir və ya yaradır, yaddaş düyünlərini aşkar edir və real TiKV istemçisi qurur.

`tls_mode_explicit` bu rejimin operator tərəfindən açıq şəkildə təyin edilib-edilmədiyini qeyd edir: sertifikat mövcud olduqda yalnız çıxarılabilən rejim `allow` səviyyəsinə yüksəldilir, açıq şəkildə təyin edilmiş `disabled` isə dəyişməz qalır. `auto_create_keyspace` açar fəzası olmadıqda onun avtomatik yaradılıb-yaradılmayacağını idarə edir.

Açar məhdudiyyətləri:

- `default_org_timeout` yalnız `CREATE ORG` ilə yaradılma zamanı şablon kimi istifadə olunur; default `0` məhdudiyyətin olmadığını bildirir. Çalışma zamanı qlobal sərt zaman aşımı limiti mövcud deyil.
- Oturumun zaman aşımı tenant, verilənlər bazası, rol və oturum səviyyələrindəki sıfırdan fərqli qiymətlərdən ən kiçiyi ilə müəyyən edilir; `SET ... = 0` və ya həddindən artıq böyük qiymətlər sıfırdan fərqli yuxarı səviyyə limitlərini əvəz edə bilmir.
- `autoid` default qiymətləri: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` default olaraq `None`-dur.

## Bəyanatların icra semantikasi

- `SimpleQuery` bir neçə sorğunu ehtiva edə bilər: `execute_simple` bu sorğuları parser tərəfindən təmin olunan sərhədlər üzrə bir-bir icra edir, hər sorğunun çıxışını qaytarır və ilk uğursuzluqda dayandırır. Açıq əməliyyat daxilindəki uğursuzluq cari əməliyyatı geri qaytarır və sistemi `Failed` vəziyyətinə keçirir. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` cari əməliyyat daxilində saxlama nöqtələrinin dərinliyini idarə edir; bunların əməliyyat xaricində istifadəsi `25P01` qaytarır. `BEGIN ISOLATION LEVEL ...` tələb olunan təcrid səviyyəsi ilə əməliyyatı başlayır; serializolana bilən əməliyyatlardakı yazma sapmaları commit zamanı predikat yoxlaması vasitəsilə rədd edilir və `40001` qaytarılır.
- İcra gözləyən Portal ilk `Execute` zamanı bütün sətirləri materiallaşdırır və keşdə saxlayır; sonrakı `Execute` çağırışları nəticəni yalnız ofsetə uyğun kəsir və DML-ləri təkrar icra etmir. Zaman aşımı bağlanmadan əvvəl yoxlanılır.
- Verilənləri dəyişdirən CTE əvvəlcə `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` hissəsini icra edir, qaytarılan sətirləri `VALUES` münasibəti kimi materiallaşdırır, sonra əsas sorğunu icra edir; `RETURNING`-i olmayan dəyişdirici CTE-lər dəstəklənmir. Gizli əməliyyatda bütün sorğu eyni əməliyyat daxilində commit edilir.
- SQL kursorları `DECLARE ... CURSOR FOR` vasitəsilə tranzaksiya daxilində materializasiya olunur. `FETCH`/`MOVE` əmrləri `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` və `BACKWARD` variantlarını dəstəkləyir. `CLOSE` tək bir və ya bütün kursorları bağlayır. Saxlanmayan (non-hold) kursorlar commit və ya rollback zamanı bağlanır. `WITH HOLD` `0A000` qaytarır.
- İfadə zaman damğaları (məs. `now()` və `current_timestamp`) eyni ifadə daxilində bütün sətirlər və ifadələr arasında eyni qalır.
- `RETURNING` olmayan DML əməliyyatları da faktiki təsirlənən sətir sayına görə `INSERT 0 N`, `UPDATE N` və `DELETE N` nəticələrini yaradır.
- `ON CONFLICT DO UPDATE` yalnız `SET` hissəsindəki sütunları ziddiyyətə səbəb olan sətirin dəyərləri ilə əvəz edir. `EXCLUDED` və hədəf cədvəlin sütunları ifadələrin hesablanmasında iştirak edə bilər. `anydb.on_conflict_defer_autoid` aktivləşdirildikdə əvvəlcə birincil açar və unikal indeks ziddiyyətləri yoxlanılır, sonra isə AutoID təyin edilir. Yazma uğursuz olarsa, son AutoID təyini geri çəkilir. Eyni əmr daxilində eyni ziddiyyətli hədəfə ikinci dəfə rast gəlinməsi `21000` qaytarır. `DO UPDATE`, `DO SELECT` və `MERGE` hər biri PostgreSQL-in yerli xəta mesajını daşıyır.

## İkinci səviyyə imkanları

`SessionHandle` planlaşdırıcıdan əvvəl bir qrup genişləndirilmiş əmrləri emal edir:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` və parametrsiz `SELECT func()` əmrləri `anydb_plpgsql` tərəfindən kompilyasiya olunub icra edilir. Hazırda ev sahib yalnız idarəetmə axını, təyinetmələri, `RAISE` və ifadələri icra edir. Funksiya gövdəsinə daxil edilmiş SQL `0A000` qaytarır.
- `CREATE TRIGGER`/`DROP TRIGGER` əmrləri `anydb_trigger` üçün təsvirçiləri qeydiyyatdan keçirir. `INSERT`/`UPDATE`/`DELETE` əməliyyatlarından əvvəl və sonra ifadə səviyyəli `BEFORE`/`AFTER` triggerləri hər hadisə zamanı bir dəfə işə düşür. Sadə sorğu protokolu ilə genişləndirilmiş sorğu protokolu eyni trigger yolundan istifadə edir. Sətir səviyyəli triggerlər və keçid cədvəli triggerləri hələ də icraçının sətir boru xətti dəstəyinə ehtiyac duyur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` əmri `anydb_partition` kataloqu yaradır. `partition_for(table, key)` uyğun fiziki bölməni qaytarır.
- `to_tsvector(...) @@ to_tsquery(...)` birbaşa `anydb_fts` tərəfindən qiymətləndirilir. Parametrlər yuxarı səviyyəli vergülə görə ayrılır, simvol sıraları daxilindəki vergüllər isə ayırmaya tabe tutulmur. `LISTEN`/`UNLISTEN`/`NOTIFY` mühərrikin sessiya izləmə cədvəli vasitəsilə paylanır. `take_notification_li()` bildirişləri əldə edib çatdırır. `NOTIFY` yalnız tranzaksiya commit edildikdə çatdırılır. Rollback və ya ifadə uğursuz olarsa, gözləyən maddələr atılır. `rls_visible(table, cmd, ...)` sətir görünürlüyünü müəyyənləşdirmək üçün `RlsPolicy`/`RlsPlan` istifadə edir.

## Topologiya və bağlanma

`new()` funksiyası `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` vasitəsilə nüvə seçir. `pin_cpu_li` boş deyilsə, `Placement::PinList` istifadə olunur. Məhdud konteynerdə CPU bağlanması rədd edilərsə, seçilmiş nüvə saxlanılır və aydın xəbərdarlıq qeydi yazılır.

`run_topology()` funksiyası `hio::run_each` vasitəsilə faktiki `N + 1` ədəd bağlanmış axını işə salır. Hər axın daxilində `pin_verify` çağırılır. İnfra nüvəsi bütün işçi nüvələrdən `CoreState` toplayır, `ChangeWatcher` tərəfindən ayrılan qəbul nöqtələrini müvafiq işçi nüvələrə təhvil verir, hesablama dilimlərini tamamlayır və real klasterdə GC təhlükəsizlik nöqtələrini irəli aparır. Hər işçi nüvə öz mühərrikini qurur və çağırıcı tərəfindən təqdim olunan iş dövrünü işlədir.

İnfra nüvəsi ardıcıl kataloq CDC boru xəttinə, GC koordinasiyasına və hesablaşmaya yeganə çıxışa malikdir. İşçi nüvələr arasında yazıla bilən biznes vəziyyəti paylaşılmır. `CdcPipeline` commit edilmiş dəyişiklikləri yığcam `InvalidationKey` maddələrinə çevirir. `ChangeWatcher` bu maddələri commit ardıcıllığına uyğun olaraq işçi nüvələrin kataloq, təşkilat, AutoID və bölmə etibarsızlaşdırma prosessorlarına paylayır. Hansısa işçi nüvənin dairəvi növbəsi dolduqda yeniləmələr vahid tam etibarsızlaşdırma bildirişinə birləşdirilir və bərpadan sonra çatdırılır; heç bir məlumat səssizcə itmir. Daxil edilmiş birtərəfli assembly ilə `run_topology` eyni `ChangeWatcher` nöqtələrini paylaşır.

Tək nümunə yuvası proses səviyyəli atomar bayraqdır. Eyni prosesdə ikinci instans yaradıldıqda `Error::DuplicateInstance` qaytarılır. İlk instans sərbəst buraxıldıqda bu bayraq da ləğv edilir. `shutdown()` tapşırıqların qəbulunu dayandırır və bu bayrağı sərbəst buraxır; heç bir qalıq handle yaratmır.
