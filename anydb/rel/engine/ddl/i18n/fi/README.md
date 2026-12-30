# anydb_ddl

anydb:n online-DDL- ja materialisoitujen näkymien päivitystaso.

`DdlJob` jakautuu `hash64(org_id)`-perusteella useisiin `SYS_DDL_JOB`-shardoihin; eri organisaatioiden `CREATE`, `ALTER` ja `DROP`-operaatiot käyttävät kukin oman avaimensa. Yleistä lukkoa ei ole eikä kuumia rivejä.

`TRUNCATE` ja `DROP TABLE` vaihtavat yhden catalog-transaktion sisällä fyysisen taulunumeron tai laajuuden, poistavat taulun kuvauksen ja kirjoittavat vanhat rivivälit sekä kaikki indeksivälit GC-jonoon. Välien tuhoamisesta huolehtii jokaisen Keyspacen `GcCoordinator`: `unsafe_destroy_range` kutsutaan vain kun PD API v2:n GC-turvapiste ja palvelun turvapiste ovat molemmat ohittaneet `drop_ts`:n, jolloin etualan kesto ei riipu taulun koosta.

`CREATE INDEX` edistyy neljässä vaiheessa: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. `WriteOnly`-vaihe alkaen uudet kirjoitukset ylläpitävät indeksiä, `WriteReorg`-vaiheen aikana varastorivit takaisintäytetään rajoitetuissa transaktioissa, vain `Public` on optimoijalle näkyvä, ja kunkin vaiheen edistyminen kirjoitetaan `SYS_DDL_JOB`:iin.

`ADD COLUMN DEFAULT <vakio>` päivittää vain `ColumnMeta::default_val`-n ja lisää `table_version`:n; lukupää täydentää sarakkeen oletusarvolla ilman skannauksta. `random()`, sarjat ja muut muuttuvat oletusarvot takaisintäytetään rajoitetuissa erissä.

`ALTER TABLE` kirjoittaa uudelleen vain catalog-kuvauksen ja OID-kartoituksen; fyysisen taulunumeron tai laajuuden muuttaminen on kielletty. Fyysisen identiteetin muuttamiseen on käytettävä `TRUNCATE`:ia.

Mode A -taulukot, jotka jakavat Regionin, käyttävät `StaleRead(target_ts):a` ja transaktioeron takaisin kirjoittamista; Regioniä ei jäädytetä. Vain eristyneet fyysiset taulut kutsuvat Region-tason flashbacksin, kun hallinnon myöntäminen on voimassa ja `target_ts >= gc_safe_point`.

Materialisoidut näkymät tukevat atomista taulun vaihtoa täydepäivityksenä sekä unikkiavaimen ulkoiseen liitokseen perustuvaa rinnakkaista päivitystä. Rinnakkainen päivitys lukee molemmat snapshotit unikkiavaimen mukaan sivuilta ja lähettää minimierot rajoitetuissa transaktioissa; mikään snapshot ei lueteta kokonaan muistiin. CDC:n inkrementaalinen ylläpito hyväksyy vain algebrallisesti ylläpidettävät kyselyt ja käyttää `SYS_IVM_LEASE`:n yksikkokirjoittajan vuokrausta eristämään monisolmepäivityksen.

Kaikki catalog-kirjoitukset lähetetään samassa transaktiossa kuin niiden `commit_ts`; CDC:n havaitsemat rakenteelliset muutokset ja DML ovat tiukassa lähetysjärjestyksessä.

## Käyttö

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Saman organisaation DDL suoritetaan sarjallisesti, muut shardit eivät kärsi.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Rajapinta

### Shard-jono

- `DdlQueue::new`, `shard_of`: hashaa organisaation mukaan kiinteisiin shardoihin.
- `DdlQueue::submit`, `next`, `pending`, `complete`: kirjoittaa, lukee ja poistaa tehtäviä shardin sisältä.
- `DdlQueue::try_lease`: vuokraa yhden shardin; eri shardit voidaan vuokrata samanaikaisesti.

### Taulun uudelleenrakennus ja rekolektointi

- `DdlExecutor::truncate_table`: Mode B allokaa uuden fyysisen taulunumeron, Mode A etenee laajuutta, palauttaa GC-tehtävän, joka vastaa vanhoja välejä.
- `DdlExecutor::drop_table`: poistaa taulun kuvauksen ja OID-kartoituksen sekä rekisteröi kaikki välit.
- `DdlExecutor::alter_table`: lisää taulun versionumeron ja kirjoittaa atomisesti uudelleen kuvauksen ja OID-kartoituksen; fyysisen identiteetin muutos hylätään.
- `DdlExecutor::create_index`: luo indeksin online, palauttaa lopullisen kuvauksen, takaisintäytettyjen rivien määrän, `job_id`:n ja shardin; epäonnistuessaan merkitsee tehtävän `Failed`iksi, jolloin lähetetyt vaiheet voidaan jatkaa tämän perusteella.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` ja `TRUNCATE` nollaavat vastavan taulun logiikan tavutuslaskurin lähetettäessä; laskutuspuoli ei tarvitse odottaa poikkeaman sovittamista.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: poistavat välit vain kun turvapiste on ohittanut `drop_ts`:n.
- `GcQueue::acquire_lease`: hakee tai uudelleen vuokraa catalog-rivin vertaa-ja-kirjoita-toimitolla; rinnakkaisessa kilpailussa vain yksi ydin onnistuu, vanhentuneet vuokraukset eristetään korkeammalla `lease_epoch`:lla.
- `prefix_next`, `table_range`: yläraja ilman ylivirtausta; `i64::MAX`-tapauksessa päättyy `b'u`:hin.

### Sarakkeet ja palautus

- `DdlExecutor::add_column`: vakio-oletusarvo kirjoitetaan suoraan catalogiin; muuttuva oletusarvo palauttaa `BackfillJob`:in.
- `DdlExecutor::run_backfill`: jaksaa skannaustehtävät paikallisen Region-välimuistin mukaan, kirjoittaa varastorivit erissä uudelleen; pyyntöihin liitetään `not_fill_cache`- ja `internal_ddl`-lähde, kirjoitusristiriidoissa erä pienennetään ja toistetaan, silmukoilla vuorotetaan ajoitusta, koko operaatio on `TimeoutBudget`:n rajoittama.
- `DdlExecutor::flashback_shared`: `StaleRead`-skannaus ja eron takaisin kirjoittaminen; rivit ja kaikki toissijaiset indeksit palautetaan samassa transaktiossa, Regioniä ei jäädytetä.
- `DdlExecutor::flashback_isolated`: kutsuu `RegionFlashbackHook`:in hallinnon myynnin ja turvapisteen validoinnin jälkeen.
- `load_table`: lukee uusin taulun kuvauksen catalogin olioavaimen mukaan.

### Materialisoidut näkymät ja inkrementaalinen ylläpito

- `MatView`: näkymän tunnisteen, nimen, näkyvän fyysisen taulun, monotonisen päivityssukupolven, täytetyn tilan ja ehdokkaiden uniikkien indexien lista; `MatView::new` luo täytetyn näkymän, `MatView::new_without_data` luo täyttämättömän näkymän.
- `UniqueIndex`, `UniqueIndexSpec`: rinnakkaista päivitystä varten vaadittavan uniikin indexin kuvaus; vain kelvollinen, ei-osa, ei-viivästyvä, ei-lausekkeellinen yksinkertainen sarakkeen uniikki indeksi soveltuu erojen osumaan.
- `validate_concurrent`: hylkää täyttämättömän näkymän tai sopivan uniikin indexin puuttumisen rinnakkaisen päivityksen, palauttaa `55000`.
- `refresh_full`: vaihtaa atomisesti `phys_table_id`:n, luovuttaa vanhan taulun välin `DestroyHost`:lle myöhäistetyn rekolektoinnin ja etenee päivityssukupolvi.
- `refresh_concurrently`: Lukitaan vanhat ja uudet välitaulut sivullisesti uniikilla avaimella ja toimeksiantaan pienimmät erot rajatussa tapahtumassa; `begin_refresh` varaa ensin näkymäkohtaisen virkistysaitauksen, toinen samanaikainen virkistys saa suoraan `RefreshEpochChanged`, keskeytyessä aitaus vapautetaan ja näkymä merkataan vaativan täydellisen uudelleenlatauksen, jotta näkyvä taulu ei jää merkittömään puolivirkistystilaan.
- `MatViewHost`: Taulujen vaihto, jaettu lukutimestampi, sivullinen välitauluskannaus, yhden tapahtuman differenssien soveltaminen sekä virkistysaitauksen varaus ja keskeytyksen vapauttaminen isännöivän roolina; differenssien soveltamisen on vahvistettava `expected_phys_table_id` ja `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Määritetään, voidaanko kyselyä ylläpitää inkrementaalisesti; yksitaulun suodatettu projektointi, rajattu pääavain–vieraavaavain-sisällysliitos sekä `COUNT`/`SUM`/`AVG` generoivat `Delta`; muissa tilanteissa palataan täyteen virkistykseen.
- `ivm_lease_key`: Inkrementaaliylease sijaitsee taulussa `SYS_IVM_LEASE`; avain koostuu organisatiosta, tietokannasta ja näkymästä.
- `acquire`, `renew`, `mark_applied`, `release`: Leasaa ylläpidetään vertaus-ja-kirjoitusmenetelmällä; `acquire` hylkää tyhjän omistajan sentineli (palauttaa `22023`), vanhentunut leasa otetaan haltuun korkeammalla epookilla, ja vanha kirjoittaja aitautetaan seuraavassa kirjoituksessa.
