# anydb_pg_repl

Standart PostgreSQL 19 ilə TiKV arasında iki istiqamətli məntiqi replikasiya.

Çıxış istiqamətində TiKV CDC `pgoutput` v1–v4 formatına çevrilir; dəyişdirilməmiş PostgreSQL 19 alt nüsxəsi birbaşa `anydb` üzərində `CREATE SUBSCRIPTION` icra edə bilər.

Giriş istiqamətində standart əsas nüsxədən məlumatlar istehlak olunur, dəyişməmiş TOAST sütunları qorunur və hər yazılışa nişan qoyulur ki, çıxış CDC si yazılışları yenidən əsas nüsxəyə qaytarmasın.

## Çıxış

`LsnTsoCodec` TiKV-in bir commit zaman damgasını üç PostgreSQL mövqeyinə xəritələyir:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Bu xəritələmə TSO-nun aşağı 59 bitində tam ardıcıllıq yaradır. Başlanğıcda `assert_commit_ts` pəncərədən kənar zaman damğalarını rədd edir.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` qiymətini aşmır; ürək döyüntüləri hələ alt nüsxəyə çatmamış əməliyyatları təsdiqləmir.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` və `START_REPLICATION ... LOGICAL` əmrlərini emal edir. `systemid` üçün `hash64(pd_cluster_id, keyspace_id)` götürülür və PD identifikatoru açıq şəkildə göstərilmir.

`START_REPLICATION` əmrinin `streaming`, `two_phase` və `messages` seçimləri dəyişdirilmədən `StreamSetup`-a ötürülür və yayım axınında işlədilir. `streaming` üçün `proto_version` ən azı 2, `two_phase` üçün isə ən azı 3 olmalı və slot yaradılarkən `two_phase` aktivləşdirilməlidir; əks halda protokol xətası qaytarılır.

Slotun vəziyyəti `SYS_REPL_SLOT`-a yazılır, icarə epoch-u isə monoton şəkildə artır. Əldəetmə, təsdiqləmə və azadetmə əməliyyatlarının hamısı artıq oxunmuş sətirlər üzərində compare-and-put yazmağı həyata keçirir; iki worker eyni epoch-u eyni vaxtda qazana bilməz. Köhnə worker `LeaseFenced` alır və artıq təsdiqlənmiş mövqeni əvəz etmir. Hər `StandbyStatusUpdate` zamanı `confirmed_commit_ts - 1` ilə PD-nin `SetGCBarrier` əmri çağırılaraq GC Barrier quraşdırılır; bu, keyspace prefiksi ilə `anydb_ks{id}_slot_{id}` şəklində identifikasiya olunur.

`SYS_REPL_SNAPSHOT` klaster səviyyəsində `SNAPSHOT 'export' | 'use' | 'nothing'` qeydlərini saxlayır; istənilən nüvədəki `tablesync` worker-i eyni `snapshot_ts`-i oxuya bilər. Snaşot ixrac edilərkən PD xidmətinin təhlükəsizlik nöqtəsi də qeydiyyata alınır ki, ilkin `COPY` tamamlanana qədər məlumatlar GC tərəfindən təmizlənməsin.

## Çərçivələr

`ResolvedHeap` məlumat axınlarını `SYS_META_OBJ` / `SYS_DDL_JOB` hadisələri ilə `(commit_ts, start_ts)` əsasında birləşdirərək vahid ardıcıllıq yaradır.

- A rejimindəki `TRUNCATE` öz commit zaman damgasında `Truncate ('T')` hadisəsini göndərir; əmrin `CASCADE` və `RESTART IDENTITY` seçim bitləri də bu hadisədə qeyd olunur. Bundan əlavə, xidmətdən çıxarılan köhnə scope qeydiyyata alınır və `old_scope_id` ilə bağlı gecikdirilmiş silmə açarları bloklanır.
- Genişləndirilmiş tiplər (`i8..u128`, `vector`) onlara istinad edən ilk `Relation ('R')` hadisəsindən əvvəl `Type ('Y')` hadisəsini göndərir.
- `Relation` yalnız `0x01` əsas açar bayrağını qurur; `NOT NULL` və default dəyərlər alt nüsxə kataloqu tərəfindən təmin edilir.
- Soyuq cache-də yox olan `OldValue` `commit_ts - 1` üzrə yenidən axtarılır; hələ də tapılmadıqda xəta qaytarılır və yeniləmə heç vaxt əlavəetmə kimi qəbul edilmir.
- v4 ləğv qeydləri 24 baytlıq `abort_lsn` / `abort_time` daşıyır.
- Əməliyyatlar sətir-sətir hasil edilir; hər sətir arasında göndərmə növbəsi boşaldılır və bir axında ən çox 64 MiB (`ReplConfig::max_buffer_len`) buferlənə bilər.

## Giriş

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` və `verify-full` dəyərlərini qəbul edir.

`PgReplSubscriber` ardıcıllıqla `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ilkin `COPY` və `START_REPLICATION ... (origin 'none', proto_version '4')` əmrlərini icra edir. `applied_lsn` diskiyə son yazılmış commit mövqeyini göstərir; çağırıcı bunu davamlı şəkildə saxlaya və yenidən qoşulduqdan sonra `resume_from` vasitəsilə ötürə bilər.

`InboundState` alınan mesajları `InboundSink`-ə tətbiq edir. `Origin` ən son yuxarı axın mənbəyi mövqeyini qeydə alır və istehlak edir; `Message` istehlak olunur, lakin vəziyyəti dəyişmir; `BeginPrepare` iki mərhələli əməliyyatı başlayır, `Prepare` isə məlumatı `InboundSink::prepare`-a ötürür. `'u'` sütunu ilə qarşılaşılanda əvvəlcə TiKV-dəki cari sətir oxunur, sonra ilkin dəyər yenidən yazılır; heç vaxt `NULL` yazılmır.

Diskə yazma hook-u eyni zamanda `session_replication_role = replica` alanda mühərrik hər əməliyyata `REPL_INBOUND_SOURCE = 1` nişanı qoyur; bu, çıxış `filter_loop` ilə birlikdə iki istiqamətdə sıfır dövrə yaradır.

## Arxa plan sərhədləri

`ReplBackend` yeganə yaddaş müqaviləsidir. Yerləşdirmə qatı onu keyspace istemçisi, kataloq keşi və PD istemçisi vasitəsilə həyata keçirir; `pg/repl` isə `pg/server` altında yerləşir və yalnız `pg/spi`-dən asılıdır.

`PgReplService` `ReplHandlerSpi`-ni həyata keçirir; bağlantı yenə də server tərəfindən saxlanılır və server PostgreSQL 19 `tablesync` tələblərinə uyğun olaraq SQL əmrləri ilə replikasiya göstərişlərini qarışıq şəkildə yönləndirir.

## Məhdudiyyətlər

- Fiziki replikasiya əmrlərini rədd edin (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `REPLICA IDENTITY NOTHING` cədvəllərində `DELETE` əmri rədd edilir: `pgoutput` açar demetini təqdim edə bilmir.
- `prefer` əvvəlcə TLS-dən istifadə edir, yalnız server yeniləşdirməni rədd etdikdə açıq mətnə keçir; `allow` əvvəlcə açıq mətn istifadə edir, server açıq mətni rədd etdikdə TLS ilə yenidən cəhd edir. Kimiyyət yoxlaması uğursuz olduqda təkrar cəhd edilmir.
- Mühərrik arxa plan sistemindən ayrıldıb; TiKV adapteri ilə PostgreSQL 19 konteynerinin ucdan-uca sınaqları yerləşdirmə və inteqrasiya təbəqəsinə aiddir.
