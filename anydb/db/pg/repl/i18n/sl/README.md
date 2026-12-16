# anydb_pg_repl

Dvosmerna logična replikacija med standardnim PostgreSQLom 19 in TiKV-om.

Izhodna smer pretvori TiKV CDC v `pgoutput` v1–v4; nespremenjena replika PostgreSqla 19 lahko neposredno izvede `CREATE SUBSCRIPTION` proti `anydb`.

Vhodna smer uporablja standardno primarno instanco, ohranja nespremenjene TOAST stolpce in vsak zapis označi s oznako, da prepreči, da bi izhodni CDC zapisom poslal nazaj v primarno instanco.

## Izhodna smer

`LsnTsoCodec` preslika TiKV-jev časovni žig potrditve v tri položaje PostgreSqla:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Preslikava določa totalni vrstni red po nizkih 59 bitih TSO-ja. Ob zagonu `assert_commit_ts` zavrne časovne žige, ki so zunaj tega območja.

`PrimaryKeepalive.wal_end` ne preseže `(min_unflushed_commit_ts - 1) << 1`; srčni utripi nikoli ne potrdijo transakcij, ki še niso bile dostavljene repliki.

`ReplHandlerSpi` obravnava `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` in `START_REPLICATION ... LOGICAL`. `systemid` je nastavljen na `hash64(pd_cluster_id, keyspace_id)`, pri čemer identiteta PD-ja ni razkrita.

Možnosti `streaming`, `two_phase` in `messages` v `START_REPLICATION` se dobesedno prenesejo v `StreamSetup` in tok objavljanja. `streaming` zahteva `proto_version` ≥ 2; `two_phase` zahteva ≥ 3 in da je bila možnost `two_phase` omogočena že ob ustvarjanju režijskega mesta, sicer se vrne napaka protokola.

Stanje režijskega mesta se shrani v `SYS_REPL_SLOT`; epoha najema se monotono povečuje. Pridobitev, potrditev in sprostitev so vse primerjalne operacije shranjevanja (compare-and-put) proti prej prebrani vrstici, zato si dva delavca nikoli ne moreta hkrati priboriti iste epohe; zastarel delavec prejme `LeaseFenced` in ne bo prepisal že potrjenega položaja. Vsak `StandbyStatusUpdate` pokliče PD-jev `SetGCBarrier` z `confirmed_commit_ts - 1`, da namesti oviro za avtomatsko čiščenje, označeno s `anydb_ks{id}_slot_{id}` s prefiksom prostora ključev.

`SYS_REPL_SNAPSHOT` shranjuje zapiske na ravni klasterja za `SNAPSHOT 'export' | 'use' | 'nothing'`, tako da lahko delavec `tablesync` na katerem koli jedru prebere isti `snapshot_ts`. Pri izvozu posnetka se registrira tudi varnostna točka storitve PD, da začetnega `COPY` ne odstrani avtomatsko čiščenje, preden se konča.

## Okvir

`ResolvedHeap` združi podatkovne tokove z dogodki `SYS_META_OBJ` / `SYS_DDL_JOB` v eno samo zaporedje, urejeno po `(commit_ts, start_ts)`.

- TRUNCATE v načinu A izpusti `Truncate ('T')` ob svojem časovnem žigu potrditve, pri čemer prenese možnosti `CASCADE` in `RESTART IDENTITY` iz navodila, registrira umaknjene stare obsege ter zavre ključ za odloženo brisanje za `old_scope_id`.
- Razširitvene vrste (`i8..u128`, `vector`) pošljejo `Type ('Y')` pred prvo `Relation ('R')`, ki nanje sklicuje.
- `Relation` nastavi samo zastorico `0x01` za primarni ključ; omejitve `NOT NULL` in privzete vrednosti zagotavlja katalog replike.
- Hladni mankd `OldValue` se išče pri `commit_ts - 1`; če še vedno ni na voljo, se sproži napaka — posodobitve se nikoli ne obravnavajo kot vstavitve.
- Zapisi o prekinitvi v različici v4 vsebujejo 24 bajtov `abort_lsn` / `abort_time`.
- Transakcije se izdajajo po vrsticah; pošiljalna vrstica se med vrsticami izprazni, en sam tok pa medčuje največ 64 MiB (`ReplConfig::max_buffer_len`).

## Vhodni tok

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

`SslMode` sprejema vrednosti `disable`, `allow`, `prefer`, `require`, `verify-ca` in `verify-full`.

`PgReplSubscriber` zaporedoma izvede `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, začetni `COPY` in `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` vrne zadnjo trajno shranjeno pozicijo potrditve, ki jo klicatelj lahko trajno shrani in po ponovni povezavi preda v `resume_from`.

`InboundState` prejete sporočila uporabi na `InboundSink`. `Origin` beleži najnovejšo pozicijo zgornjega izvora in se porabi; `Message` se porabi brez spreminjanja stanja; `BeginPrepare` odpre dvofazno transakcijo, `Prepare` pa delo prenese na `InboundSink::prepare`. Ko se pojavi stolpec `'u'`, se trenutna vrstica najprej prebere iz TiKV-ja, prvotna vrednost pa se zapiše nazaj — nikoli se ne zapiše kot `NULL`.

Pogreb za trajno shranjevanje prejme tudi `session_replication_role = replica`; pogon vsako transakcijo označi z `REPL_INBOUND_SOURCE = 1`, kar skupaj z izhodnim `filter_loop` tvori dvosmerno ničelno zanko.

## Meja zaledja

`ReplBackend` je edina pogodba za shranjevanje. Vdrožitvena plast ga implementira s strankinim vmesnikom za ključni prostor, predpomnilnikom kataloga in strankinim vmesnikom za PD; `pg/repl` je pod `pg/server` in je odvisen samo od `pg/spi`.

`PgReplService` implementira `ReplHandlerSpi`. Povezavo obdrži strežniška stran, ki v skladu z zahtevami PostgreSQL 19 `tablesync` meša in usmerja SQL ukaze ter ukaze za replikacijo.

## Omejitve

- Zavrženi so ukazi fizične replikacije (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Ukaz `DELETE` na tabelah z `REPLICA IDENTITY NOTHING` je zavrnjen: `pgoutput` ne more posredovati ključnega krotja.
- Možnost `prefer` najprej poskusi vzpostaviti TLS in se na nešifrirano povezavo vrne le, če strežnik zavrne nadgradnjo; možnost `allow` najprej poskusi vzpostaviti nešifrirano povezavo in jo ponovi z TLS, če strežnik zavrne nešifrirano povezavo. Neuspešnih poizkusov overjanja ni mogoče ponoviti.
- Pogon je ločen od zalednega sistema; končno testiranje prilagodilnika TiKV s kontejnerjem PostgreSQL 19 spada v plast uvedbe in integracije.
