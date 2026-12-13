# anydb_pg_repl

Standard PostgreSQL 19 és TiKV közötti kétirányú logikai replikáció.

Kifelé a TiKV CDC-t `pgoutput` v1–v4 formátumra alakítja; a módosítatlan PostgreSQL 19 másodlagos példány közvetlenül végrehajthatja a `CREATE SUBSCRIPTION` parancsot az `anydb` adatbázison.

Befelé a standard elsődleges példányból fogyaszt, megőrzi a változatlan TOAST-oszlopokat, és minden írást megjelöl, hogy a kifelé irányuló CDC ne küldje vissza az írásokat az elsődleges példányra.

## Kifelé

`LsnTsoCodec` egy TiKV-bejelentkezési időbélyeget három PostgreSQL-helyzetre képez le:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ez a leképezés a TSO legalsó 59 bitjén teljes sorrendet alkot. Indításkor az `assert_commit_ts` elutasítja az ablakon túli időbélyegeket.

`PrimaryKeepalive.wal_end` nem haladhatja meg a `(min_unflushed_commit_ts - 1) << 1` értéket; a szívverések nem erősíthetnek meg olyan tranzakciókat, amelyek még nem érték el a másodlagos példányt.

`ReplHandlerSpi` kezeli az `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` és `START_REPLICATION ... LOGICAL` parancsokat. A `systemid` értéke `hash64(pd_cluster_id, keyspace_id)`, így a PD-azonosító nem kerül nyilvánosságra.

A `START_REPLICATION` `streaming`, `two_phase` és `messages` opciói változatlanul bekerülnek a `StreamSetup`-ba, majd továbbításra kerülnek a publikációs folyamathoz. A `streaming` legalább 2-es, a `two_phase` pedig legalább 3-as `proto_version`-t igényel; emellett a slot létrehozásakor engedélyezve kell lennie a `two_phase` lehetőségnek, különben protokollhiba kerül visszaadásra.

A slot állapotát a `SYS_REPL_SLOT` táblába írják; a bérlet epoch-értéke monoton növekszik. A lekérés, az erősítés és a felszabadítás egyaránt az olvasott soron végrehajtott compare-and-put művelet; két worker nem nyerheti meg egyszerre ugyanazt az epoch-ot. A régi worker `LeaseFenced` hibát kap, és nem írhatja felül a megerősített helyzetet. Minden `StandbyStatusUpdate` alkalmával a `confirmed_commit_ts - 1` értékkel meghívják a PD `SetGCBarrier` szolgáltatását egy GC-gát beállításához; a gát azonosítója a keyspace-előtagot viselő `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` klaszterszinten tárolja a `SNAPSHOT 'export' | 'use' | 'nothing'` beállításokat; a különböző magokon futó `tablesync` worker-ek egyaránt olvashatják ugyanazt a `snapshot_ts` értéket. A pillanatfelvétel exportálásakor PD-szolgáltatás-biztonsági pontot is regisztrálnak, hogy a kezdeti `COPY` befejeződése előtt ne távolítsa el a GC.

## Keretek

`ResolvedHeap` az adatfolyamot és a `SYS_META_OBJ` / `SYS_DDL_JOB` eseményeket `(commit_ts, start_ts)` alapján egyetlen sorrendbe egyesíti.

- Az A mód `TRUNCATE` parancsa a saját bejelentkezési időbélyegenél kiadja a `Truncate ('T')` üzenetet, magával hordozva az utasítás `CASCADE` és `RESTART IDENTITY` opcióinak bitjeit; regisztrálja a kivonásba vont régi scope-okat, valamint letilthatja az `old_scope_id` késleltetett törlési kulcsait.
- A bővített típusokat (`i8..u128`, `vector`) az őket hivatkozó első `Relation ('R')` üzenet előtt elküldik a `Type ('Y')` üzenetben.
- A `Relation` kizárólag a `0x01` elsődleges kulcs-jelzőt állítja be; a `NOT NULL` korlátozásokat és az alapértelmezett értékeket a másodlagos példány katalógusa biztosítja.
- A hiányzó `OldValue` értékét a `commit_ts - 1` időpontban keresik vissza; ha továbbra sem található meg, hiba kerül visszaadásra – egy frissítést soha nem kezelnek beillesztésként.
- A v4-es megszakítási rekord 24 bájtos `abort_lsn` / `abort_time` mezőt tartalmaz.
- A tranzakció soronként állít elő adatot; minden sor között kiürítik a küldési sort, így egyetlen folyamat legfeljebb 64 MiB-et pufferelhet (`ReplConfig::max_buffer_len`).

## Befelé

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

`SslMode` a következő értékeket fogadja el: `disable`, `allow`, `prefer`, `require`, `verify-ca` és `verify-full`.

`PgReplSubscriber` sorban végrehajtja az `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, a kezdeti `COPY` és a `START_REPLICATION ... (origin 'none', proto_version '4')` műveleteket. Az `applied_lsn` megadja a legutóbb lemezen rögzített bejelentkezési pozíciót; a hívó fél ezt tartósan elmentheti, majd az újracsatoláskor átadhatja a `resume_from` paraméternek.

`InboundState` a fogadott üzeneteket az `InboundSink`-ra alkalmazza. Az `Origin` nyilvántartja a legfrissebb felsőáramlási forráspozíciót és elfogyasztja az üzenetet; a `Message` elfogyasztásra kerül, de nem módosítja az állapotot; a `BeginPrepare` elindít egy kétfázisú tranzakciót, amelyet a `Prepare` továbbad az `InboundSink::prepare`-nek. `'u'` oszlop esetén előbb betöltik a TiKV aktuális sorát, majd visszaírják az eredeti értéket; `NULL`-t soha nem írnak.

A lemezre írási hook egyszerre kapja meg a `session_replication_role = replica` beállítást; az engine minden tranzakciót `REPL_INBOUND_SOURCE = 1` jelöléssel lát el, a kifelé irányuló `filter_loop`-tal együtt kétirányú, nulla hurokú működést biztosítva.

## Háttérrendszeri határok

`ReplBackend` az egyetlen adattárolási szerződés. A telepítési réteg keyspace-klienssel, katalógus-cache-vel és PD-klienssel valósítja meg; a `pg/repl` a `pg/server` alatt helyezkedik el, és kizárólag a `pg/spi` szolgáltatásától függ.

`PgReplService` megvalósítja a `ReplHandlerSpi` interfészt; a kapcsolatot a szerver tartja fenn, és a PostgreSQL 19 `tablesync` követelményei szerint keveri az SQL-parancsokat a replikációs utasításokkal.

## Korlátozások

- A fizikai replikációs parancsok (`BASE_BACKUP`, `UPLOAD_MANIFEST`) elutasítása.
- A `REPLICA IDENTITY NOTHING` beállítású táblákon a `DELETE` el lesz utasítva: a `pgoutput` nem tud kulcs-tuplust biztosítani.
- A `prefer` először TLS-t használ, és csak akkor tér át nem titkosított kapcsolatra, ha a szerver elutasítja a frissítést; az `allow` először nem titkosított kapcsolatot használ, és ha a szerver ezt elutasítja, TLS-sel próbálkozik újra. Hitelesítési hiba esetén nem történik újrapróbálkozás.
- A motor és a backend szét van választva; a TiKV-adapter és a PostgreSQL 19 konténer end-to-end tesztjei a telepítési és integrációs réthez tartoznak.
