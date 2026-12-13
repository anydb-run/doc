# anydb_pg_repl

Štandardná obojsmerná logická replikácia medzi PostgreSQL 19 a TiKV.

V odchozom smere sa TiKV CDC konvertuje na `pgoutput` v1–v4; nezmenená replika PostgreSQL 19 môže priamo na `anydb` vykonať `CREATE SUBSCRIPTION`.

V prichádzajúcom smere sa spotrebuje štandardná hlavná databáza, zachovajú sa nezmenené stĺpce TOAST a každému zápisu sa pridá označenie, aby odchozí CDC nevrátil zápis späť do hlavnej databázy.

## Odchozí smer

`LsnTsoCodec` mapuje časovú pečiatku potvrdenia TiKV na tri pozície v PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Toto mapovanie vytvára na 59 najnižších bitoch TSO úplne usporiadaný poriadok. Pri spustení `assert_commit_ts` odmieta časové pečiatky mimo okna.

`PrimaryKeepalive.wal_end` neprekračuje `(min_unflushed_commit_ts - 1) << 1`; heartbeat nepotvrdzuje transakcie, ktoré ešte neboli doručené replice.

`ReplHandlerSpi` spracúva `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` a `START_REPLICATION ... LOGICAL`. `systemid` sa berie ako `hash64(pd_cluster_id, keyspace_id)`; identifikátor PD sa nezverejňuje.

Možnosti `streaming`, `two_phase` a `messages` z `START_REPLICATION` sa bez úprav odovzdávajú do `StreamSetup` a streamu publikácie. `streaming` vyžaduje `proto_version` aspoň 2, `two_phase` aspoň 3 a povolenie `two_phase` pri vytvorení slotu; inak sa vráti chyba protokolu.

Stav slotu sa zapisuje do `SYS_REPL_SLOT` a epocha prenájmu sa monotónne zvyšuje. Získanie, potvrdenie aj uvoľnenie prebiehajú ako operácie compare-and-put na už prečítaných riadkoch; dvaja pracovníci preto nemôžu súčasne získať rovnakú epochu. Starý pracovník dostane `LeaseFenced` a neprečerpá už potvrdenú pozíciu. Každá správa `StandbyStatusUpdate` zavolá v PD `SetGCBarrier` s hodnotou `confirmed_commit_ts - 1` a nainštaluje bariéru GC s identifikátorom `anydb_ks{id}_slot_{id}` s prefixom keyspace.

`SYS_REPL_SNAPSHOT` ukladá na úrovni klastra záznamy `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync` pracovník na ľubovoľnom jadre môže prečítať rovnaký `snapshot_ts`. Pri exporte snímky sa zároveň zaregistruje bezpečnostný bod služby PD, aby snímka nebola odstránená GC skôr, než sa dokončí počiatočný `COPY`.

## Snímky

`ResolvedHeap` spája dátový tok a udalosti `SYS_META_OBJ` / `SYS_DDL_JOB` do jedného usporiadaného toku podľa `(commit_ts, start_ts)`.

- `TRUNCATE` v režime A vydá pri vlastnej časovej pečiatke potvrdenia `Truncate ('T')` spolu s bitmi možností `CASCADE` a `RESTART IDENTITY` daného príkazu, zaregistruje ukončený starý rozsah a zablokuje kľúč oneskoreného odstránenia `old_scope_id`.
- Rozšírené typy (`i8..u128`, `vector`) odosielajú `Type ('Y')` pred prvou referenciou na ne v `Relation ('R')`.
- `Relation` nastavuje iba flag hlavného kľúča `0x01`; obmedzenia `NOT NULL` a predvolené hodnoty poskytuje adresár repliky.
- Pri chladnej chýbajúcej hodnote sa `OldValue` vyhľadáva späť pri `commit_ts - 1`; ak stále chýba, nastane chyba a aktualizácia sa nikdy nespracuje ako vloženie.
- Záznamy o zrušení vo verzii v4 obsahujú 24 bajtov `abort_lsn` / `abort_time`.
- Transakcie sa generujú riadok po riadku; medzi jednotlivými riadkami sa odosielacia fronta vyprázdni a jeden stream môže vyrovnávať najviac 64 MiB (`ReplConfig::max_buffer_len`).

## Prichádzajúci smer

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

`SslMode` akceptuje hodnoty `disable`, `allow`, `prefer`, `require`, `verify-ca` a `verify-full`.

`PgReplSubscriber` postupne vykoná `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, počiatočný `COPY` a `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` uvádza poslednú trvalo uloženú pozíciu potvrdenia; volajúci ju môže trvalo uložiť a po opätovnom pripojení odovzdať v `resume_from`.

`InboundState` aplikuje prijaté správy do `InboundSink`. `Origin` zaznamenáva najnovšiu pozíciu horného prúdu a spotrebúva ju, `Message` sa spotrebuje, ale nezmení stav, `BeginPrepare` spustí dvojfázovú transakciu a `Prepare` následne odovzdá do `InboundSink::prepare`. Pri stĺpci `'u'` sa najprv prečíta aktuálny riadok v TiKV a potom sa doň zapíše pôvodná hodnota; nikdy sa nezapisuje `NULL`.

Keď hook zápisu na disk zároveň obdrží `session_replication_role = replica`, motor označí každú transakciu `REPL_INBOUND_SOURCE = 1`, čo spolu s odchozím `filter_loop` vytvorí obojsmerný tok bez spätného obehového cyklu.

## Zadná hranica

`ReplBackend` je jediným zmluvným rozhraním pre úložisko. Vrstva nasadenia ho implementuje pomocou klienta keyspace, vyrovnávacej pamäte adresára a klienta PD; `pg/repl` sa nachádza pod `pg/server` a závisí iba od `pg/spi`.

`PgReplService` implementuje `ReplHandlerSpi`; spojenie si naďalej udržiava server, ktorý podľa požiadaviek `tablesync` v PostgreSQL 19 mieša smerovanie SQL a replikačných príkazov.

## Obmedzenia

- Odmietnuť príkazy fyzickej replikácie (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Príkaz `DELETE` na tabuľke s `REPLICA IDENTITY NOTHING` bude odmietnutý: `pgoutput` nedokáže poskytnúť kľúčový tuple.
- `prefer` najprv používa TLS a na nešifrované spojenie prejde iba vtedy, keď server odmietne prechod na TLS; `allow` najprv používa nešifrované spojenie a ak ho server odmietne, opätovne skúsi TLS. Pri zlyhaní autentifikácie sa znovupokúšanie neuskutoční.
- Engine je oddelený od backendu; end-to-end testovanie adaptéra TiKV a kontajnera PostgreSQL 19 patrí do vrstvy nasadenia a integrácie.
