# anydb_pg_repl

Standard na bidirectional logical replication sa pagitan ng PostgreSQL 19 at TiKV.

Sa outbound, pinipili ang TiKV CDC upang maging `pgoutput` v1–v4; ang walang pagbabagang PostgreSQL 19 replica ay maaaring direktang magpataas ng `CREATE SUBSCRIPTION` laban sa `anydb`.

Sa inbound, tinatanggap ang standard na primary, nilalagay ang hindi nabagong TOAST columns, at tinataxahan ang bawat write upang maiwasan na pabalik ng outbound CDC ang write sa primary.

## Outbound

Ang `LsnTsoCodec` ay naka-mapping ng isang TiKV commit timestamp sa tatlong PostgreSQL position:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ang mapping na ito ay bumubuo ng total order sa lower 59 bits ng TSO. Sa pag-startup, tinatanggi ng `assert_commit_ts` ang timestamp na lampas sa window.

Ang `PrimaryKeepalive.wal_end` ay hindi lampas sa `(min_unflushed_commit_ts - 1) << 1`; hindi kinukumpirma ng heartbeat ang transaksyon na hindi pa lumabas sa replica.

Ang `ReplHandlerSpi` ay nagpaproseso ng `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, at `START_REPLICATION ... LOGICAL`. Ang `systemid` ay kinukuha mula sa `hash64(pd_cluster_id, keyspace_id)`, hindi nagpapahiwatig ng PD identity.

Ang `streaming`, `two_phase`, at `messages` options ng `START_REPLICATION` ay pumasok bilang-kaibigan sa `StreamSetup` at publish stream. Ang `streaming` ay nangangailangan ng `proto_version` na kahit 2; ang `two_phase` ay kahit 3 at dapat naka-enable ang `two_phase` sa paggawa ng slot, kung hindi, may protocol error na ibabalik.

Ang slot state ay naka-record sa `SYS_REPL_SLOT`; ang lease epoch ay monotonic na nag-aakyat. Ang acquire, acknowledge, at release ay lahat compare-and-put write sa na-read na row; hindi maaaring magsimultaneong manalo dalawang worker sa parehong epoch; ang stale worker ay may `LeaseFenced` at hindi o-overwrite ang confirmed position. Bawat `StandbyStatusUpdate` ay nag-a-alam ng PD `SetGCBarrier` gamit ang `confirmed_commit_ts - 1` upang i-install ang GC Barrier, na may key para sa keyspace-prefixed na `anydb_ks{id}_slot_{id}`.

Ang `SYS_REPL_SNAPSHOT` ay nag-iipon ng cluster-level na record ng `SNAPSHOT 'export' | 'use' | 'nothing'`; sinuman sa `tablesync` worker sa anumang core ay makakabasa ng parehong `snapshot_ts`. Kapag na-export ang snapshot, may PD service safe point din na narehistro upang maiwasan na ma-GC bago matapos ang initial `COPY`.

## Frame

Ang `ResolvedHeap` ay pagsasama-samang ang data stream at `SYS_META_OBJ` / `SYS_DDL_JOB` events sa isang order ayon sa `(commit_ts, start_ts)`.

- Ang Mode A `TRUNCATE` ay nagpapadala ng `Truncate ('T')` sa sarili niyang commit timestamp, na may `CASCADE` at `RESTART IDENTITY` option bits ng statement, nagre-rehistro ng retired na old scope, at bumubulong ng delayed delete keys para sa `old_scope_id`.
- Ang extended types (`i8..u128`, `vector`) ay nagpapadala ng `Type ('Y')` bago ang unang `Relation ('R')` na nag-refer sa kanila.
- Ang `Relation` ay nagse-set lang ng `0x01` primary key flag; ang `NOT NULL` at defaults ay tinataguyod ng replica catalog.
- Ang cold-miss na `OldValue` ay ina-retrieve sa `commit_ts - 1`; kung wala pa rin, may error — hindi nilalagay ang update bilang insert.
- Ang v4 abort records ay may 24 bytes ng `abort_lsn` / `abort_time`.
- Ang transaksyon ay isinasama row-bag-row; pinapaubos ang send queue sa pagitan ng bawat row; isang stream ay maximum 64 MiB na buffer (`ReplConfig::max_buffer_len`).

## Inbound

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

Ang `SslMode` ay tumatanggap ng `disable`, `allow`, `prefer`, `require`, `verify-ca`, at `verify-full`.

Ang `PgReplSubscriber` ay sunod-sunod na nagpapatupad ng `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, initial `COPY`, at `START_REPLICATION ... (origin 'none', proto_version '4')`. Ang `applied_lsn` ay nagbibigay ng huling persisted commit position; maaaring iperisistis ng caller at ipasa sa `resume_from` pagkatapos ng reconnect.

Ang `InboundState` ay nag-a-apply ng tinanggap na mga message sa `InboundSink`. Ang `Origin` ay nagre-record ng pinakabagong upstream source position at inusad; ang `Message` ay inusad nang hindi nagpapasaka ng state; ang `BeginPrepare` ay nagsisimula ng two-phase transaction; ang `Prepare` ay ipinasa sa `InboundSink::prepare`. Kapag nakita ang `'u'` column, binabasa muna ang kasalukuyang TiKV row bago i-write back ang orihinal na halaga — hindi isisulat na `NULL`.

Ang flush hook ay sabay na natatanggap ng `session_replication_role = replica`; ang engine ay nagta-tag ng `REPL_INBOUND_SOURCE = 1` sa bawat transaksyon, na kasama ang outbound `filter_loop` upang magkaroon ng bidirectional zero-loop.

## Backend Boundary

Ang `ReplBackend` ay tanging storage contract. Ang deployment layer ay naka-implement gamit ang keyspace client, catalog cache, at PD client; ang `pg/repl` ay nasa ilalim ng `pg/server` at naka-depend sa `pg/spi` lamang.

Ang `PgReplService` ay naka-implement ng `ReplHandlerSpi`; ang connection ay nanatiling hawak ng server, na nag-multiplex ng routing ng SQL at replication commands ayon sa mga kinakailangan ng PostgreSQL 19 `tablesync`.

## Limitasyon

- Itinatanggi ang mga utos sa pisikal na replication (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Itinatanggi ang `DELETE` sa mga table na may `REPLICA IDENTITY NOTHING`: hindi kayang magbigay ng key tuple ang `pgoutput`.
- Ang `prefer` ay unang gagamitin ang TLS, at babalik lamang sa plaintext kapag tinanggihan ng server ang upgrade; ang `allow` ay unang gagamitin ang plaintext, at kung tinanggihan ng server ang plaintext, gagamitan ang TLS para sa retry. Ang pagkabigo sa authentication ay hindi maaaring ulitin.
- Hiwalay ang engine sa backend; ang end-to-end test ng TiKV adapter at PostgreSQL 19 container ay kabilang sa deployment at integration layer.
