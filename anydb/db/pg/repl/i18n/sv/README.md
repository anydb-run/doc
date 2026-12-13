# anydb_pg_repl

Standard tvåvägs logisk replikering mellan PostgreSQL 19 och TiKV.

I utgående riktning omvandlas TiKV CDC till `pgoutput` v1–v4, och en oförändrad PostgreSQL 19-replik kan direkt köra `CREATE SUBSCRIPTION` mot `anydb`.

I inkommande riktning konsumeras standardhuvudkällan, oförändrade TOAST-kolumner bevaras och varje insättning märks för att förhindra att utgående CDC skickar tillbaka insättningen till huvudkällan.

## Utgående

`LsnTsoCodec` mappar en TiKV-committetidsstämpel till tre PostgreSQL-positioner:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Mappingen skapar en totalordning över TSO:s 59 lägre bitar. Vid start används `assert_commit_ts` för att avvisa tidsstämplar som ligger utanför fönstret.

`PrimaryKeepalive.wal_end` överskrider inte `(min_unflushed_commit_ts - 1) << 1`, och hjärtat bekräftar inte transaktioner som ännu inte har levererats till repliken.

`ReplHandlerSpi` hanterar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` och `START_REPLICATION ... LOGICAL`. `systemid` hämtas från `hash64(pd_cluster_id, keyspace_id)` och exponerar inte PD-identifikatorn.

Alternativen `streaming`, `two_phase` och `messages` i `START_REPLICATION` skickas oförändrade vidare till `StreamSetup` och publiceringsflödet. `streaming` kräver att `proto_version` är minst 2, medan `two_phase` kräver minst 3 och att `two_phase` aktiverades när replikeringsplatsen skapades; annars returneras ett protokollfel.

Platsens status skrivs till `SYS_REPL_SLOT`, och hyresperiodens epoch ökar monotont. Hämtning, bekräftelse och frigöring utförs alla som compare-and-put-skrivningar till redan lästa rader; två workers kan inte vinna samma epoch samtidigt. Den gamla worker-n får `LeaseFenced` och skriver inte över redan bekräftade positioner. Varje `StandbyStatusUpdate` anropar PD:s `SetGCBarrier` med `confirmed_commit_ts - 1` för att installera en GC-barriär, identifierad som `anydb_ks{id}_slot_{id}` med keyspace-prefix.

`SYS_REPL_SNAPSHOT` sparar på klusternivå poster för `SNAPSHOT 'export' | 'use' | 'nothing'`. En `tablesync`-worker på vilken kärna som helst kan läsa samma `snapshot_ts`. Vid export av en snapshot registreras även en säkerhetspunkt i PD-tjänsten för att förhindra att den initiala `COPY`-operationen rensas bort av GC innan den är klar.

## Ramar

`ResolvedHeap` slår samman dataflödet med händelser i `SYS_META_OBJ` / `SYS_DDL_JOB` till en enda sekvens enligt `(commit_ts, start_ts)`.

- I mönster A sänder en `TRUNCATE` en `Truncate ('T')` vid sin egen committetidsstämpel, med flaggor för instruktionens `CASCADE`- och `RESTART IDENTITY`-alternativ. Den registrerar det utrangerade gamla omfånget och blockerar fördröjda raderingsnycklar för `old_scope_id`.
- Utökade typer (`i8..u128`, `vector`) skickar en `Type ('Y')` innan den första `Relation ('R')` som refererar till dem.
- `Relation` sätter endast primärnyckelflaggan `0x01`; `NOT NULL` och standardvärden tillhandahålls av replikens katalog.
- En `OldValue` som saknas vid en kall miss söks upp vid `commit_ts - 1`; om den fortfarande saknas rapporteras ett fel, och en uppdatering tolkas aldrig som en insättning.
- Avbrottsposter i v4 innehåller 24 bytes för `abort_lsn` / `abort_time`.
- Transaktioner produceras rad för rad, och sändkön rensas mellan varje rad. Ett enskilt flöde buffrar högst 64 MiB (`ReplConfig::max_buffer_len`).

## Inkommande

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

`SslMode` accepterar `disable`, `allow`, `prefer`, `require`, `verify-ca` och `verify-full`.

`PgReplSubscriber` utför i tur och ordning `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, den initiala `COPY`-operationen och `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` anger den senast sparade committpositionen, som anroparen kan spara persistent och skicka till `resume_from` efter en återanslutning.

`InboundState` tillämpar mottagna meddelanden på `InboundSink`. `Origin` registrerar den senaste positionen från källan och konsumerar den, `Message` konsumeras utan att ändra tillståndet, `BeginPrepare` inleder en tvåstegstransaktion och `Prepare` skickas vidare till `InboundSink::prepare`. När en `'u'`-kolumn stöts på läses den aktuella raden i TiKV först och originalvärdet skrivs tillbaka; `NULL` skrivs aldrig.

När diskladdningshooken samtidigt får `session_replication_role = replica` märker motorn varje transaktion med `REPL_INBOUND_SOURCE = 1`, vilket tillsammans med den utgående `filter_loop` skapar en tvåvägsslinga utan återkoppling.

## Backendgräns

`ReplBackend` är det enda lagringskontraktet. Implementeringslagret realiserar den med keyspace-klienter, katalogcache och PD-klienter; `pg/repl` ligger under `pg/server` och är endast beroende av `pg/spi`.

`PgReplService` implementerar `ReplHandlerSpi`. Anslutningen behålls av servern, som blandar och dirigerar SQL och replikeringskommandon enligt kraven från PostgreSQL 19:s `tablesync`.

## Begränsningar

- Avvisa fysiska replikationskommandon (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` på tabeller med `REPLICA IDENTITY NOTHING` avvisas: `pgoutput` kan inte tillhandahålla nyckeltupeln.
- `prefer` använder TLS först och faller tillbaka till okrypterad kommunikation endast om servern nekar uppgraderingen; `allow` använder okrypterad kommunikation först och byter till TLS om servern nekar den. Autentiseringsfel återskjuts inte.
- Motorn är frikopplad från backenden; TiKV-adaptern och PostgreSQL 19-kontainers end-to-end-tester tillhör drift- och integrationsskiktet.
