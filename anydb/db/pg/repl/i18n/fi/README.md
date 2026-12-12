# anydb_pg_repl

Kaksisuuntainen logiinen replikointi standardin PostgreSQL 19:n ja TiKV:n välillä.

Poispäin suuntaava muuntaa TiKV CDC:n muotoon `pgoutput` v1–v4; muuttamaton PostgreSQL 19 -tiedoslaaja voi suorittaa `CREATE SUBSCRIPTION`-komenنون suoraan kohdetta `anydb` vasten.

Sisäänpäin suuntaava kuluttaa standardia primääriä, säilyttää muuttumattomat TOAST-sarakkeet ja merkitsee jokaisen kirjoituksen, jotta poispäin suuntaava CDC ei palauta kirjoitusta primäärille.

## Poispäin

`LsnTsoCodec` kartottaa yhden TiKV:n commit-aikaleiman kolmeen PostgreSQL-positioon:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Kartutus muodostaa täydellisjärjestyksen TSO:n alemmilla 59 bitalla. Käynnistyksessä `assert_commit_ts` hylkää ikkunan ulkopuolella olevat aikaleimat.

`PrimaryKeepalive.wal_end` ei ylitä arvoa `(min_unflushed_commit_ts - 1) << 1`; sykepalaa ei vahvista transaktioita, jotka eivät ole vielä saapuneet tiedoslaajalle.

`ReplHandlerSpi` käsittelee komennot `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ja `START_REPLICATION ... LOGICAL`. Kenttä `systemid` saa arvon `hash64(pd_cluster_id, keyspace_id)`; PD-tunnistetta ei paljasteta.

`START_REPLICATION`-komenon optiot `streaming`, `two_phase` ja `messages` siirtyvät muuttamattomina `StreamSetup`:iin ja julkaisuvirtaan. `streaming` vaatii `proto_version`-arvon vähintään 2, `two_phase` vähintään 3 ja että `two_phase` oli otettu käyttöön slotsiin luotaessa; muuten palautetaan protokollavirhe.

Slotin tila kirjoitetaan tauluun `SYS_REPL_SLOT`; vuokraus-epoch kasvaa monotonisesti. Hankinta, vahvistus ja vapautus ovat kaikkea aiemmin luettua riviä kohtaan suoritettuja compare-and-put-kirjoituksia, joten kaksi workeria ei voi voittaa samaa epochia samanaikaisesti. Vanhentunut worker saa virheen `LeaseFenced` eikä ylikirjoita vahvistettua positiota. Jokainen `StandbyStatusUpdate` kutsuu PD:n `SetGCBarrier`-menetelmää argumeentilla `confirmed_commit_ts - 1` asentaakseen GC-aidon; tunnistekoodi on `anydb_ks{id}_slot_{id}` keyspace-etuliitteellä.

`SYS_REPL_SNAPSHOT` säilyttää clusterssa tasolla tiedostoja arvosta `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync`-worker missä tahdossa ydin voi lukea saman `snapshot_ts`:n. Kuvaeksportoinnissa rekisteröidään myös PD:n palveluturvasa, jotta GC ei rekylisi dataa ennen alkuperäisen `COPY`:n loppumista.

## Puitteet

`ResolvedHeap` sulauttaa datavirran ja tapahtumat `SYS_META_OBJ` / `SYS_DDL_JOB` yhdeksi järjestykseksi avainparilla `(commit_ts, start_ts)`.

- Muoti A:n `TRUNCATE` lähettää `Truncate ('T')`-viestin omassa commit-aikaleimassaan, mukana lauseen `CASCADE`- ja `RESTART IDENTITY`-valitsimet, kirjaa eläkeytetyn vanhan scopeen ja peittää `old_scope_id`:n viivästyneet poistoaavaimet.
- Lajennetyypit (`i8..u128`, `vector`) lähetetään `Type ('Y')`-viestinä ennen ensimmäistä `Relation ('R')`-viestiä, joka viittaa niihin.
- `Relation` asettaa ainoastaan `0x01`-pääavainlipan; `NOT NULL`-rajoitteet ja oletusarvot tulee tiedoslaajan hakemistosta.
- Kylmä osumattomuus `OldValue`:lle haetaan takaisin arvolla `commit_ts - 1`; jos se on yhä puuttuva, syntyy virhe — päivitystä ei koskaan tulkita lisäykseksi.
- v4:n keskeytystietue sisältää 24 tavun kentät `abort_lsn` / `abort_time`.
- Transaktiot luodaan rivi kerrallaan; lähetysjono tyhjennetään jokaisen rivin jälkeen. Yksittäinen virta buforoi enintään 64 MiB (`ReplConfig::max_buffer_len`).

## Sisäänpäin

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

`SslMode` hyväksyy arvot `disable`, `allow`, `prefer`, `require`, `verify-ca` ja `verify-full`.

`PgReplSubscriber` suorittaa peräkkäin komennot `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, alkuperäinen `COPY` ja `START_REPLICATION ... (origin 'none', proto_version '4')`. Kenttä `applied_lsn` ilmoittaa viimeisen levylle tallennetun commit-paikan; kutsuja voi persistoida sen ja välittää sen `resume_from`-argumentiksi uudelleen yhteydenoton jälkeen.

`InboundState` soveltaa saapuneet viestit kohteeseen `InboundSink`. `Origin` kirjaa uusimman ylästream-lähdeposition ja kulutetaan; `Message` kulutetaan muuttamatta tilaa; `BeginPrepare` avaa kahden vaiheen transaktion; `Prepare` siirretään eteenpäin menetelmään `InboundSink::prepare`. Jos kohdataan saraketta `'u'`, TiKV:n nykyinen rivi luetaan ensin ja alkuperäinen arvo kirjoitetaan takaisin — arvoa ei koskaan tulkita `NULL`:iksi.

Tallennushakkeri saa myös arvon `session_replication_role = replica`; moottori merkitsee jokaisen transaktion arvoilla `REPL_INBOUND_SOURCE = 1`, ja yhdessä poispäin suuntaavan `filter_loop`:in kanssa tämä varmistaa kaksisuuntaisen nolupyörörakenteen.

## Taka-rajapinta

`ReplBackend` on ainoa tallennussopimus. Lajittelukerros toteuttaa sen keyspace-asiakkaiden, hakemistovälimuistin ja PD-asiakkaiden avulla; `pg/repl` sijaitsee moduulin `pg/server` alla ja riippuu ainoastaan moduulista `pg/spi`.

`PgReplService` toteuttaa rajapinnan `ReplHandlerSpi`; yhteys pysyy palvelinpuolella, ja se ohjeistaa sekä SQL-komentoja että replikointikomentoja sekaisin PostgreSQL 19:n `tablesync`-vaatimusten mukaisesti.

## Rajoitukset

- Fyysiset kopiointikomennot (`BASE_BACKUP`, `UPLOAD_MANIFEST`) hylätään.
- Tauluilla, joilla on `REPLICA IDENTITY NOTHING`, `DELETE`-komentot hylätään: `pgoutput` ei pysty tuottamaan avaintuplea.
- `prefer` yrittää ensin TLS:ää ja palaa selkokieleen vain, jos palvelin hylkää yhteyspäivityksen; `allow` yrittää ensin selkokieltä, ja jos palvelin hylkää selkokielen, yrittää uudelleen TLS:llä. Vahvistusvirheitä ei yritetä uudelleen.
- Moottori on eristetty backendistä; TiKV-sovittimen ja PostgreSQL 19 -kontin päästä päähän -testit kuuluvat käyttöönotto- ja integraatiokerrokseen.
