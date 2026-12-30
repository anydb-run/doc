# anydb_fts

anydb:n kolme toissijaista ominaisuutta: täysihaku, rivi-tason turvallisuus ja joukkotapahtuilmoitukset.

Kolme alijärjestelmää ovat toisistaan riippumattomia, ja kaikki on suunniteltu yksi-ytimen omistajuudelle: istunnot, suunnitteluvälimuisti ja tallennuskohteesheet eivät ole jaettuina eri kienten välillä, ja ydinten välillä viestit välitetään ainoastaan `hio_mesh`-alustan kautta.

## Täysihaku

`TsVector` säilyttää sanakirjajärjestyksessä jäsennellyt tokenit, sijat ja painot; `TsQuery` tukee operaattoreita `&`, `|`, `!` sekä `<->`-sijaintifraasin.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Englanninkieliset asetukset poistavat stop-sanat, mutta sijaintilaskenta etenee normaalisti, joten lausekkeen etäisyys stop-sanojen yli vastaa PostgreSQLiä. Tokenointi suorittaa ainoastaan ASCII-pienkirjaimistuksen; monibytiset merkit säilytetään alkuperäisine tavuineen.

Käänteisindeksi ei aseta koko posting-listaa yhteen avainmerkkiin. Kaikki rivit jakavat etuliitteen `t{phys}_i{idx}{scope}`, ja `ShardedGin::with_prefix` mahdollistaa ei-SQL-moottoreille loogisen etuliitteen `v{org}{db}V{ver}` käytön:

- `\x00 || tokeni || \x01 || u48-leike`: tiivistetty leike, jossa arvo on `roaring::RoaringBitmap` ja joka leikeessä on enintään `2^16` asiakirjakohdistetta.
- `\x02 || doc_id`: tiivis rivi asiakirjasta kohteesheet; `\x03 || tyyppi || kohteesheet`: kohteesheet asiakirjanumeroon.
- `\x04 || tokeni || \x01 || doc_id`: reaaliaikaisen kirjoittamisen `+1` / `-1`-muutokset.
- `\x06 || doc_id`: täysi `tsvector`, luetaan ainoastaan fraasin tai järjestelyn tarkkan validoinnin yhteydessä.
- `\x07 || doc_id`: BM25-tilastorivi, joka koodaa asiakirjan pituuden ja kunkin tokenin esiintymistiheyden; lajittelua varten ei tarvitse lukea täysiä vektoreita uudelleen.

Asiakirjanumero jaetaan `anydb_autoid`:n `GinDoc`-syyllä; uudelleenkäynnistys, poisto ja tiivistäminen eivät ole peruutettavia.

Booleinen arviointi kääntää ensin kyselyn postfiikki-ohjelmaan ja suorittaa sen iteratiivisesti ilman, että kullekkin solmulle luodaan pakattu tulevaisuus. `Not` käyttää virtaustyyppistä täydennysjoukon skannausta asiakirjariveille eikä enää materialisoi kaikkia asiakirjoja etukäteen; `And`-operaation negatiiviset termit vähennetään suoraan edellisen termin tuloksesta. Frasin negointi ja painotettu negointi vaatisivat silti tarkan validoinnin sijainnin tai painon perusteella, joten koko ehdokasjoukko säilytetään ja takaisinluku supistaa sitä. Takaisinluku lukee vektoreita ja kohteesheet `SCAN_PAGE`-sivutusjärjestyksessä, joten laajat kyselyt eivät pidä kaikkia vektoreita samanaikaisesti muistissa.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Tuotantoympäristössä `TiKvGinStore` sitoo `GinStore`:n nykyiseen `SqlTxn`:iin; jokainen luku- tai kirjoitusmenetelmä tarkistaa ja soveltaa kutsujan `TimeoutBudget`:n, ja vanhentunut budjetti palauttaa `Error::Timeout` ennen eräpyynnön lähettämistä. `GinStore`:n muut toteumet ovat käytettävissä upotuksiin ja testaukseen.

## Rivi-tason turvallisuus

`RlsPolicy` vastaa yhtä riviä `pg_policy`-taulukossa. `RlsPlanner::compile` kääntää yhden `RlsRequest`:n `using`-, `check`-, turvallisuusaidan ja suunnitteluvälimuistin avaimen muodossa.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Yhdistämissäännöt vastaavat PostgreSQLiä: `PERMISSIVE`-politiikat yhdistetään ensin `OR`:illa, sitten `RESTRICTIVE`-politiikat `AND`:lla, ja ryhmien välillä käytetään `AND`:ta. Jos yhtään sovellettavaa permissiivistä politiikkaa ei ole, oletuksena on hylkäys. Politiikan tyhjä `role_li`-arvo vastaa `PUBLIC`-ta.

`WITH CHECK` kattaa operaatiot `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` ja `COPY FROM`. Jos päivityslauseessa ei ole määritelty `WITH CHECK`-osaa, palataan `USING`:iin. Validoinnin epäonnistumisen yhteydessä palautetaan `Error::RlsViolation`, SQLSTATE `42501`; virheilmoitus osoittaa ensimmäisen politiikan, joka todella tuottaa `WITH CHECK`-lauseketta, ei politiikkaa, joka osallistuu ainoastaan `USING`:iin tai käytetään vain `SELECT`:issä.

`LEAKPROOF`-aita jakaa politiikan predikaatin kahteen osaan:

- `barrier.pushdown` sisältää ainoastaan leakproof-lausekkeet, jotka voidaan turvallisesti työntää alaspäin tallennustasolle tai indeksiin;
- `barrier.local` sisältää muut lausekkeet, jotka on arvioitava aitan yläpuolella.

Käyttäjän antamat ei-leakproof-ehdot eivät koskaan suoriteta ennen politiikan predikaattia, joten `1 / (secret - 10)` ei näe politiikan piilottamia rivejä. `AND`-lauseke purketaan termeittäin; jos `OR`-lausekkeessa on edes yksi ei-leakproof-haarautuminen, koko `OR`-lauseke sytetään paikallisesti.


Suunnitteluvälimuistin avain `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` sisältää näkymän turvallisuuskontekstista ratkaistun toimivan roolin sekä predikaattiin kiinnitetyn moodi A:n toimintaparin. `SECURITY DEFINER`-näkymät sopivat strategioita omistajan roolin mukaan ja kuljettavat `SecurityMode::definer`:n kautta eksplisiittisesti omistajan `bypass_rls`/`is_owner`-liput, joten edes `BYPASSRLS`-oikeuden tai taulun omistajan identiteetin omaava kutsuja ei voi nostaa toiminnon oikeuksia; `SECURITY INVOKER` käyttää kutsujan omia lippuja.

`INSERT ... ON CONFLICT DO UPDATE` ja `MERGE` voivat yhden lausekkeen sisällä käydä usean haaran. `RlsPlan::branch_check_li` ja `branch_using_li` pitävät yllä erillisiä predikaatteja jokaiselle toiminnolle; `enforce_branch` ja `visible_branch` validoivat vain todellisesti suoritettavan haaran, kun taas `enforce` säilyttää kaikkien haarujen konservatiivisen `AND`-yhdistelmän.

`FilterPlan::barrier` osoittaa, vaaditaanko aita politiikan predikaatin ja käyttäjän ehdon yhdistämisen jälkeen; vaikka kaikki politiikat olisivat leakproof, lippu on tosi, jos käyttäjän ehto ei ole leakproof.

## Joukkotapahtuilmoitukset

`NotifyBuffer` tallentaa `NOTIFY`-ilmoitukset väliaikaisesti transaktion sisällä:

- Kuorman enimmäiskoko on 8000 tavua, kanavan nimen enimmäispituus on 63 merkkiä;
- `(kanava, kuorma)`-parit deduplicoidaan samassa transaktiossa;
- `SAVEPOINT` kirjaa syvyyden, `RELEASE` yhdistää sisemmät ilmoitukset vanhemmalle tasolle ja `ROLLBACK TO` hävittää vain sisemmän kerroksen;
- Vain kun kutsuja suorittaa `COMMIT`-toiminnon, `commit_buffer` kirjoittaa elollisuusilmoituksen saman transaktion `MutationOverlay`-rakenneeseen.

`SYS_NOTIFY_LOG`-avaimen muoto on:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Kaikki skannaukset ja GC-operaatiot alkavat `(org_id, database_id)`-etuliitteestä, ja ne eivät ole näkyvissä organisaatioiden välillä. Aikaluukut jaetaan TSO-fyysisen millisekunnin perusteella 60 sekunnin välein; GC poistaa vain kokonaisia luukkuja eikä koske nykyistä luukkua.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` saa rakenteessaan käynnistyksen `now_tso`-arvon ja tilaa tapahtumalokista kyseisestä aikaleimasta eteenpäin; aiempaa historiaa ei lueta uudelleen. `poll` skannaa joka kerta kyseisestä vesitasosta alkaen ja deduplikoi vakiintuneiden avainten perusteella: avaimet on järjestetty `start_ts`-järjestykseen, mutta transaktiot ovat näkyvissä commit-järjestyksessä. Jos avainjärjestystä käytettäisiin vesitasoksi, myöhäisemmin committautuvat pitkät transaktiot jäisivät pysyvästi huomioimatta. Deduplikaatiokokoelma on tämän oikeellisuuden hinta; `advance_since_ts` siirtää vesitason GC:n vakuuden commit-rajalle ja tyhjää kaikki rajan alapuolella olevat avaimet, jolloin kokoelman koko pysyy rajattuna pitkän tilauksen aikana.

`poll` laittaa `'A'`-kehyksen kohdeistunnon jonoon ja herättää sen jälkeen vastaavan Worker Coren `WakeMatrix`in `CoreWakeGate`-rajapinnan kautta; käynnissä oleva core ei aiheuta järjestelmähuoltoa, vaan vain unireunalla tapahtuu todellinen herättely. `drain_core_frame_li` luovuttaa yhden coren kaikki lähetettävät kehykset Infra Corelle, joka lähettää ne meshin kautta; lopullinen `SessionNotifyQueue` on Worker Coren hallinnassa, ja se vapautetaan kutsumalla `ready_for_query`:n.

Jokaisen istunnon kehykset lähetetään vain `ReadyForQuery('I')`-rajan kohdalla. `T`- tai `E`-rajalla bufferointi jatkuu, joten ilmoitukset eivät sisälly monirivisen `DataRow`-kehyksen keskelle.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Käyttörajoitukset

- Yksi indeksi ja yksi kanavan tilauskokoelma on yhden coren hallinnassa; kirjoittajat eivät jaa muistia, ja ydinten välinen toimitus tapahtuu `hio_mesh`in kautta.
- Dokumenttisijat käyttävät `u16`-tyyppiä, ja yhden dokumentin sisällä voidaan edustaa 16383 tokenin sijaintia.
- Tokenointi taittaa vain ASCII-kirjainkokoa; tokenoija ei suorita runkosupistamista, ja `english`-asetus suodattaa vain ohitussanat.
- Sijaintilausekkeen operaattorien on oltava tokenia tai fraasia; booleinen alalauseke ei pysty antamaan sijaintiväliä, kun se osallistuu `<->`-operaattoriin.
- `NotifyHub` tilaa Hub-tason vesitason perusteella, ja avainten deduplikaatio varmistaa, että myöhäisesti committautuvat transaktiot eivät kadota; vakiintunutta lokia ei ole commit-järjestyksen jono.
- `drain_core_frame_li` on ydinten välinen vaihtopiste: kehykset poistuvat Hub-mappingista ja saavuttavat meshin kautta istuntoa omistavan Workerin.
- GC toimii koko aikaluukun yksikössä; nykyistä luukkua ei puhdisteta etukäteen.

## Testit

`engine/fts/tests/` kattaa:

- Shardien välillä useasti esiintyvien termien leikkaus ja pakattu merge. Testi aloittaa asiakirjanumerojen sijoittamisen ennen shardin rajaa ja validoi automaattisen mergen, manuaalisen inkrementin tyhjennyksen sekä osumakokoelmien yhtenevyyden ennen ja jälkeen mergen;
- Fraasien `<->` ja etäisyyden `<N>` operaattorit, hautakivet ja uudelleenrakentaminen;
- RLS:n löysän/tarkan yhdistelmät, oletuksena hylkäys, `WITH CHECK`:n `42501`, ON CONFLICT/`MERGE`-haaran validointi, `LEAKPROOF`-aidat, tila A:n toimialue ja suunnitelman välimuistin avain;
- Ilmoitusten deduplikaatio, `SAVEPOINT`-palautus, commit/paluupäivätyksen lokitus, organisaation ja tietokannan eristys, käynnistyshistorian ei toista, myöhäiset commit-transaktiot, ydinten välinen kehysvaihto, unessa olevan coren herättely, `ReadyForQuery('I')`-kehysraja.
