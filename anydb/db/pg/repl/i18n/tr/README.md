# anydb_pg_repl

Standart PostgreSQL 19 ile TiKV arasında çift yönlü mantıksal replikasyon.

Çıkış yönünde TiKV CDC, `pgoutput` v1–v4'e dönüştürülür; değiştirilmemiş PostgreSQL 19 ikincil sunucusu `anydb` üzerinde doğrudan `CREATE SUBSCRIPTION` çalıştırabilir.

Giriş yönünde standart birincil sunucudan veri tüketilir, değişmemiş TOAST sütunları korunur ve her yazma işlemine bir etiket eklenerek çıkış CDC'sinin yazmayı birincil sunucuya geri yansıtması engellenir.

## Çıkış

`LsnTsoCodec`, bir TiKV onaylama zaman damgasını üç PostgreSQL konumuna eşler:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Bu eşleme, TSO'nun en düşük 59 biti üzerinde tam bir sıralama oluşturur. Başlatma sırasında `assert_commit_ts` ile pencere dışındaki zaman damgaları reddedilir.

`PrimaryKeepalive.wal_end`, `(min_unflushed_commit_ts - 1) << 1` değerini geçmez; kalp atışları, ikincil sunucuya henüz ulaştırılmamış işlemleri onaylamaz.

`ReplHandlerSpi`, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ve `START_REPLICATION ... LOGICAL` işlemlerini yönetir. `systemid` değeri `hash64(pd_cluster_id, keyspace_id)` olarak alınır ve PD tanımlayıcısı dışarıya açılmaz.

`START_REPLICATION` komutundaki `streaming`, `two_phase` ve `messages` seçenekleri olduğu gibi `StreamSetup` yapısına ve yayın akışına aktarılır. `streaming` için `proto_version` en az 2, `two_phase` için ise en az 3 olmalı ve slot oluşturulurken `two_phase` etkinleştirilmiş olmalıdır; aksi takdirde bir protokol hatası döndürülür.

Slot durumu `SYS_REPL_SLOT` içine yazılır ve kira epoch değeri monoton olarak artar. Alma, onaylama ve serbest bırakma işlemlerinin tümü, okunmuş satırlar üzerinde compare-and-put yazma işlemleridir; iki worker aynı epoch'u aynı anda kazanamaz. Eski worker `LeaseFenced` alır ve onaylanmış konumu geçersiz kılmaz. Her `StandbyStatusUpdate` işlemi, `confirmed_commit_ts - 1` değeriyle PD'nin `SetGCBarrier` metodunu çağırarak bir GC Bariyeri oluşturur; bu bariyer, keyspace önekli `anydb_ks{id}_slot_{id}` biçiminde tanımlanır.

`SYS_REPL_SNAPSHOT`, küme düzeyinde `SNAPSHOT 'export' | 'use' | 'nothing'` kayıtlarını saklar; herhangi bir çekirdekteki `tablesync` worker'ı aynı `snapshot_ts` değerini okuyabilir. Anlık görüntü dışa aktarılırken ayrıca bir PD hizmeti güvenlik noktası kaydedilir, böylece ilk `COPY` işlemi tamamlanmadan önce veriler GC tarafından temizlenmez.

## Kareler

`ResolvedHeap`, veri akışını ve `SYS_META_OBJ` / `SYS_DDL_JOB` olaylarını `(commit_ts, start_ts)` temelinde tek bir sıralı akışta birleştirir.

- A modundaki bir `TRUNCATE` işlemi, kendi onaylama zaman damgasıyla `Truncate ('T')` gönderir; ifadenin `CASCADE` ve `RESTART IDENTITY` seçenek bitlerini taşır, emekliye ayrılan eski etki alanını kaydeder ve `old_scope_id`'nin gecikmeli silme anahtarını engeller.
- Uzantı türleri (`i8..u128`, `vector`), onlara referans veren ilk `Relation ('R')` mesajından önce `Type ('Y')` gönderilir.
- `Relation`, yalnızca `0x01` birincil anahtar bayrağını ayarlar; `NOT NULL` ve varsayılan değerler ikincil sunucu dizini tarafından sağlanır.
- Soğuk eksiklik durumunda `OldValue`, `commit_ts - 1` zaman damgasıyla geri sorgulanır; hâlâ bulunamıyorsa hata döndürülür ve bir güncelleme asla ekleme olarak işlenmez.
- v4 iptal kayıtları, 24 baytlık `abort_lsn` / `abort_time` bilgilerini taşır.
- İşlemler satır satır üretilir; her satır arasında gönderme kuyruğu temizlenir ve tek bir akış en fazla 64 MiB (`ReplConfig::max_buffer_len`) tamponlayabilir.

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

`SslMode`, `disable`, `allow`, `prefer`, `require`, `verify-ca` ve `verify-full` değerlerini kabul eder.

`PgReplSubscriber`, sırasıyla `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, başlangıç `COPY` işlemi ve `START_REPLICATION ... (origin 'none', proto_version '4')` komutlarını çalıştırır. `applied_lsn`, diske son yazılan onaylama konumunu verir; çağırıcı bu değeri kalıcı olarak saklayabilir ve yeniden bağlanma sırasında `resume_from` aracılığıyla iletebilir.

`InboundState`, alınan mesajları `InboundSink` yapısına uygular. `Origin`, en son gelen üst akış konumunu kaydeder ve tüketir; `Message` tüketilir ancak durumu değiştirmez; `BeginPrepare` iki aşamalı işlemi başlatır ve `Prepare` ardından `InboundSink::prepare` metoduna iletilir. `'u'` sütunuyla karşılaşıldığında önce TiKV'deki mevcut satır okunur, ardından orijinal değer geri yazılır; asla `NULL` yazılmaz.

Disk yazma kancası aynı anda `session_replication_role = replica` sinyalini alır; motor her işleme `REPL_INBOUND_SOURCE = 1` etiketini ekler ve bu, çıkış yönündeki `filter_loop` ile birlikte çift yönlü sıfır döngü oluşturur.

## Arka uç sınırı

`ReplBackend`, tek depolama arayüzüdür. Dağıtım katmanı bunu keyspace istemcisi, dizin önbelleği ve PD istemcisi ile uygular; `pg/repl` ise `pg/server` altında yer alır ve yalnızca `pg/spi`'ye bağımlıdır.

`PgReplService`, `ReplHandlerSpi` arayüzünü uygular; bağlantıyı sunucu tarafı elinde tutar ve PostgreSQL 19 `tablesync` gereksinimlerine göre SQL ile replikasyon komutlarını karışık olarak yönlendirir.

## Sınırlamalar

- Fiziksel replikasyon komutlarını (`BASE_BACKUP`, `UPLOAD_MANIFEST`) reddedin.
- `REPLICA IDENTITY NOTHING` ayarına sahip tablolardaki `DELETE` işlemleri reddedilir: `pgoutput` anahtar demetini sağlayamaz.
- `prefer` önce TLS dener, yalnızca sunucu yükseltmeyi reddederse düz metne düşer; `allow` önce düz metni dener, sunucu düz metni reddederse TLS ile yeniden dener. Kimlik doğrulama başarısızlığında yeniden deneme yapılmaz.
- Motor, arka uçtan ayrıştırılmıştır; TiKV adaptörü ile PostgreSQL 19 konteyneri arasındaki uçtan uca testler dağıtım ve entegrasyon katmanına aittir.
