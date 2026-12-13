# anydb_pg_repl

Tvíhliða rökfræðileg endursögn milli staðlaðs PostgreSQL 19 og TiKV.

Í útgangsstefnu er TiKV CDC umbreytt í `pgoutput` v1–v4; óbreyttur PostgreSQL 19-afgangur getur beint keyrt `CREATE SUBSCRIPTION` á `anydb`.

Í inngangsstefnu eru staðlaðir aðalgagnagrunnar lesnir, óbreyttar TOAST-dálkar varðveittar og merking fest við hverja skrift til að koma í veg fyrir að útgangandi CDC sendi skriftirnar aftur til aðalgagnagrunnsins.

## Útgangur

`LsnTsoCodec` vísar TiKV-afritunartíma yfir á þrjá PostgreSQL-staðsetningar:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Vísunin tryggir heildarröðun á neðri 59 bitum TSO. Við ræsingu er `assert_commit_ts` notað til að hafna afritunartíma sem falla utan gluggans.

`PrimaryKeepalive.wal_end` fer ekki yfir `(min_unflushed_commit_ts - 1) << 1`; hjartsláttarboð staðfesta ekki viðskipti sem enn hafa ekki borist afganginum.

`ReplHandlerSpi` úrvinnur `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` og `START_REPLICATION ... LOGICAL`. `systemid` er tekið úr `hash64(pd_cluster_id, keyspace_id)` og PD-auðkenni er ekki afhjúpað.

Valkostirnir `streaming`, `two_phase` og `messages` í `START_REPLICATION` fara óbreyttir yfir í `StreamSetup` og útgangstreymi. `streaming` krefst þess að `proto_version` sé að minnsta kosti 2, en `two_phase` krefst þess að hún sé að minnsta kosti 3 og að `two_phase` hafi verið virkjað þegar búsið var búið; annars er samskiptavilla skilað.

Staða bússins er skrifuð í `SYS_REPL_SLOT` og leigu-epoch eykst stöðugt. Söfnun, staðfesting og losun eru allt compare-and-put-skriftir á lésnum röðum; tveir verkamenn geta því ekki hafið sömu epoch samtímis. Gamli verkamaðurinn fær `LeaseFenced` og yfirskrifar ekki staðsetningu sem þegar hefur verið staðfest. Við hverja `StandbyStatusUpdate` er `SetGCBarrier` hjá PD kallað með `confirmed_commit_ts - 1` til að koma á GC Barrier, sem er auðkennt með `anydb_ks{id}_slot_{id}` með keyspace-forskeyti.

`SYS_REPL_SNAPSHOT` varðveitir á klasterstigi skráningar um `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync`-verkamaður á hvaða kjarna sem er getur lesið sömu `snapshot_ts`. Við útflutning myndskeiðs er jafnframt skráð öryggispunktur PD-þjónustunnar til að koma í veg fyrir að GC fjarlægi gögnin áður en upphaflegi `COPY`-aðgerðin lýkur.

## Rammar

`ResolvedHeap` sameinar gagnastreymi og atburði úr `SYS_META_OBJ` / `SYS_DDL_JOB` í eina röð eftir `(commit_ts, start_ts)`.

- `TRUNCATE` í mynstri A sendir `Truncate ('T')` við eigin afritunartíma, fylgir valkostunum `CASCADE` og `RESTART IDENTITY` úr setningunni, skráir úrelt gamalt umfang og loka fyrir seinkaðri eyðingu lykla í `old_scope_id`.
- Fyrir útvíkluð gerðir (`i8..u128`, `vector`) er `Type ('Y')` sent áður en fyrsta `Relation ('R')` sem vísar í þær kemur.
- `Relation` setur aðeins aðallykilsmerkið `0x01`; `NOT NULL` og sjálfgefnir gildi eru veitt af afangaskrárkerfinu.
- `OldValue` sem vantar við kuldasetningu er leitað aftur við `commit_ts - 1`; ef það vantar enn er villa skilað og uppfærsla er aldrei meðhöndluð sem innskráning.
- Stöðvunarskráningar í v4 bera 24 baita `abort_lsn` / `abort_time`.
- Viðskipti eru framleidd línu fyrir línu og sendiritunin er tæmd milli lína; eitt streymi getur haldið að hámarki 64 MiB í buferi (`ReplConfig::max_buffer_len`).

## Inngangur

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

`SslMode` samþykkir `disable`, `allow`, `prefer`, `require`, `verify-ca` og `verify-full`.

`PgReplSubscriber` framkvæmir í röð `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, upphaflegan `COPY` og `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` gefur síðustu staðsetningu afritunar sem hefur verið skrifuð á disk; kallandinn getur vistað hana og sent hana til `resume_from` eftir endurtengingu.

`InboundState` beitir mótuðum skilaboðum á `InboundSink`. `Origin` skráir nýjustu staðsetningu uppsprettunnar og les hana; `Message` er lesin en breytir ekki stöðunni; `BeginPrepare` ræður tveggja stiga viðskipti og `Prepare` sendir þau síðan til `InboundSink::prepare`. Þegar dálkurinn `'u'` kemur fyrir er núverandi lína í TiKV lesin fyrst og upprunalega gildið skrifað aftur; `NULL` er aldrei skrifað.

Þegar skráningarhakkinn fær jafnframt `session_replication_role = replica` merkir vélkerfið hverju viðskipti með `REPL_INBOUND_SOURCE = 1`, sem ásamt `filter_loop` í útgangi myndar tvíhliða hringrás án endursögnar.

## Aðmót bakenda

`ReplBackend` er eini samningurinn fyrir geymslu. Innsetningarlagið útfærir hann með keyspace-þjónustukliðum, skráarbúferli og PD-þjónustukliðum; `pg/repl` er staðsett undir `pg/server` og er aðeins háð `pg/spi`.

`PgReplService` útfærir `ReplHandlerSpi`; tengingin er áfram haldin af þjóninum, sem sameinar og beinir SQL- og endursagnarbeiðnum samkvæmt kröfum `tablesync` í PostgreSQL 19.

## Takmarkanir

- Synjum fyrirmælum um fysíska afritun (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE`-aðgerðir á töflum með `REPLICA IDENTITY NOTHING` verða synjaðar: `pgoutput` getur ekki veitt lykilþrangl.
- `prefer` notar fyrst TLS og snýr aðeins aftur til ódulkraðs texta þegar þjónninn neitar uppfærslu; `allow` notar fyrst ódulkraðan texta og reynir aftur með TLS þegar þjónninn neitar honum. Engin endurtilraun ef auðkenning mistakast.
- Vélrænin er aðskilin frá bakendanum; endi-til-endi-prófunir á TiKV-aðlögunareiningunni og PostgreSQL 19-ímynd tilheyra uppsetningar- og samþættingarlaginu.
