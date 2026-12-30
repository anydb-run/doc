# anydb_store

anydb:n rivimuodosti ja transaktioruuttaus.

Riviaineisto koodataan TiKV:n Row Format v2 -mukaisesti CRC32-tarkistuskoodin kera; `values`-kentässä on tagiton v2-payload (kokoluvut pienimmän mahdollisen leveyden mukaisesti little-endian-järjestyksessä, liukuluvut 8 tavun verrattavassa koodauksessa, teksti ja vektorit alkuperäisbyteinä), yhdenmukainen TiKV:n `write_v2_as_datum`:n kanssa; tarkistustavut lasketaan `encode_for_checksum`-määrittelyn mukaisesti: `i64_le`, `u64_le`, `u32_le(len) || raw`. Tarkistus lasketaan uudelleen suoraan alkuperäisen payloadin viitteestä; osittainen sarakkeiprojeksio ei dekoodaa tai kopioi pyytämättömiä sarakkeita. Lukemisessa projektoidaan sarakemaskin mukaan; puuttuvat sarakkeet ottavat automaattisesti arvon `ColumnMeta::default_val`, joten `ADD COLUMN DEFAULT <vakio>` ei vaadi olemassa olevien rivien uudelleenkirjoittamista.

Mode A:n jaetuissa tauluissa jokainen luku- ja kirjoitusavain sisältää `_scope_id`:n, ja skannausväli rajataan välille `[0x04 || scope, 0x04 || (scope + 1))`, jolloin organisaatiot eivät lue toistensa dataa.

Transaktiotaso ohjaa yhtenäisesti kolmea muotoa: pessimistisen, optimistisen ja putkitetun. Yksittäisen avaimen pistelukka käyttää `WakeUpModeForceLock`ia, monien avaimen erälukka `WakeUpModeNormal`ia; `FOR SHARE` / `FOR KEY SHARE` karttuvat TiKV 9:n jakoluukksi, `FOR UPDATE` / `FOR NO KEY UPDATE` erikoislukuksi, molemmat tukevat `NOWAIT`:ia ja `SKIP LOCKED`:ia.

`READ COMMITTED`-eristystasossa `RcCheckTs` on oletuksena käytössä: konfliktit toistetaan rajattuna `TimeoutBudget`-aikarajauksen sisällä; sivutetun skannauksen aikaleiman päivityksessä koko skannaus aloitetaan alusta, jotta sama lause ei näe eri sivuilla eri hetkivalokuvia.

`SAVEPOINT` tallentaa paikallisessa päällyskerroksessa syvyyden mukaan kirjoitukset, `NOTIFY`-ilmoitukset ja jokaisen avaimen lukun voimakkuuden; alitapahtuman palautus vapauttaa vain tämän kerroksen uudet rivilukot. Jos kerros on päivittänyt ulomman jakolukon erikoislukoksi, palautus laskee sen takaisin jakoluukoksi ja ulomman lukon tila säilyy. Vapautettavat luoit dedusoitiin hajautustalukella, jolloin palautuksen kustannus suhteutuu tämän kerroksen lukumäärään.

`SERIALIZABLE`-tasolla pistelukupiirin `Mutation::Lock` ja taulutason `SYS_SSI_EPOCH`-versionsarakkeen validointi hylkäävät samanaikaisen kirjoitushajotuksen ja palauttavat koodin `40001` commitin yhteydessä. Lukusarjan lukot ja epoch-rivin esikirjoitukset sisältävät `DoConstraintCheck`:in, jotta TiKV 9 ei ohita versioverkon konfliktitarkistusta. Kun `SqlTxn::scan*`-menetelmää kutsutaan suoraan, epochit rekisteröidään välin etuliitteen mukaan: merkitön tai julkisen kätteen pääavain ja Mode A:n toimialue ovat tavutasolla erottamattomia, joten rekisteröidään samanaikaisesti sekä ilman toimialuetta että vaihtoehtoinen toimialue – epochit, jotta Mode B -skannauksessa ei jää taulutason phantom-lukuja huomioimatta. Saman taulun tai toimialueen epoch luetaan vain kerran.

## Käyttö

Seuraava esimerkki käyttää `mock`-ominaisuutta ja ohjaa suoraan prosessin sisäistä simuloitua klusteria:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Kirjoitukset pysyvät paikallisessa päällyskerroksessa ja siirtyvät TiKV:hin vasta commitin yhteydessä.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Rajapinta

### Rivivarastointi

- `TableStore::new`: sitoo taulun kuvauksen ja pääavainsarakkeet, validoi fyysisen taulunumeron ja Mode A:n toimialueen.
- `TableStore::row_key`, `row_range`: toimialueelliset rivin avain ja väli.
- `TableStore::get`, `batch_get`, `scan`: luku sarakemaskin mukaan, puuttuvat sarakkeet täytetään hakemiston oletusarvoilla; `batch_get` tarkistaa ensin transaktiokerroksen ja yhdistää loput avaimet yhdeksi snapshot-eräluuksi, `BatchPointGet`- ja `IndexLookUp`-taulukonhakuja varten.
- `TableStore::scan_index`: skannaa toissijaisen indeksin; `SERIALIZABLE`-tasossa rekisteröi samalla taulutason predikaatinversion. Avainvälin `Included` / `Excluded`-päät muunnetaan puoliavoin skannausrajaksi.
- `TableStore::put_row`, `insert`, `update`, `delete`: kirjoitus- ja toissijaisen indeksin ylläpito; `put_row` ei ylläpidä indeksejä; `tier_policy`:n kieltäessä kirjoituksen palautuu `Error::ReadOnlyTier` (`25006`). `insert` lisää `Assertion::NotExist`-varauksen pääavainavaimelle ja ei-heikennetyille `NULL`-yleisindeksin avaimille; toistuva insert hylätään esikirjoituksen kautta. Poisto ja päivitys käyttää luettua alkuperäistä rivin pituutta; poisto dekoodaa vain avaimen ja predikaatin tarvitsemat sarakkeet; päällekkäisen indeksin poisto käyttää vain `IndexSpec::key_of`:a avaimen rakentamiseen, joten `INCLUDE`-sarakkeita ei tarvitse sisällyttää poiston projekointiin.
- `TableStore::prepare_backfill`: luo palautettavan indeksin määrittelyn online-indeksin luontia varten, DDL-täytön rivikohtaista käyttöä varten.
- `encode_row`, `decode_row`: Row v2 -koodaus ja dekoodaus; payload on tagiton, `decode_row` laskee CRC32:n uudelleen TiKV:n määrittelyn mukaan alkuperäispayloadista.

### Transaktiot

- `SqlTxn::begin_mock`, `begin_tikv`: luo transaktion; `SqlTxnCfg` määrittää eristystason, concurrent-moodin, `txn_source`n ja aikakatkaisbudjetin. `begin_mock` käännetään vain, kun `mock`-ominaisuus on käytössä; tuotantorakenteessa ei ole oletuksena prosessin sisäinen simuloitu klusteri.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: pisteluku tarkistaa ensin päällyskerroksen ja lukee sitten TiKV-snapshotin; `batch_get` lähettää vain päällyskerrokseen osumattomat avaimet yhdeksi massi-snapshot-lukukerraksi; skannaus lukee sivuja ja yhdistää paikalliset kirjoitukset, paikallinen poisto ei vähennä tulosta `limit`:n alle; putkitetun flushin jälkeinen välin skannaus palauttaa tuen puutteen.
- `SqlTxn::lock_key_li`, `get_for_update`: lukitus `LockStrength`in ja `LockWait`:n mukaan; `NoWait` palauttaa `55P03`, `SkipLocked` ohittaa konfliktissa olevat avaimet.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: alitapahtuman kirjoitukset ja ilmoituspuskuri; perussyvyys ei tallenna päällyskerroksen kumousloogin, `RELEASE` ja `ROLLBACK TO` siirtävät alitapahtuman logit suoraan pois ja yhdistävät ne vanhemman tason logiin, avaimia ei kloonoita yksitellen.
- `SqlTxn::flush_chunk`: putkistotus aktivoituu vain, kun pessimistisiä lukkoja ei ole eikä tallennuspisteitä ole; putkistuksen jälkeen `ROLLBACK TO SAVEPOINT` hylätään.
- `SqlTxn::commit` ja `rollback`: ennen commitia suoritetaan SSI-validointi, ja rollback vapauttaa kaikki lukot välittömästi. Todellisessa TiKV:ssä samanaikaiset committit havaitaan yhdellä kertaa `RcCheckTs`-pistelukujoukolla `start_ts`:n perusteella, eikä PD:n aikaleimaa pyydetä erikseen; simulaattori kysyy paikallista versiotaulukkoa.
- `SqlTxn::attach_schema_validator`: kiinnittää solmun paikallisen vuokran todistuksen; kun vuokra on voimassa ja versiot vastaavat, commit ohittaa hakemistolukemisen, ja kun vuokra on vanhentunut tai versiot eivät vastaa, palautetaan valtuutettuun hakemistoaidan tarkistukseen.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: kirjaa `UsageDelta`:n (rivien tavut, indeksien tavut, kirjoitetut rivit) tallennuspisteen syvyyden mukaan; `RELEASE` yhdistää ja `ROLLBACK TO` hylkää, ja ne taitetaan vain `COMMIT`:n `TxnOutcome.usage`-kenttään.

### Tila ja virheet

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; virheen jälkeen vain rollback on sallittu, virhekoodi `25P02`.
- `Error::sqlstate`: `40001` sarjastus epäonnistui, `55P03` lukko ei käytettävissä, `57014` lauseen aikakatkaisu, `25P04` transaktion aikakatkaisu, `25P03` transaktion sisäinen valmiusajan aikakatkaisu, `25006` vain-lukuinen tasoitus, `0A000` ei tueta; käärityn hakemisto- ja indeksivirheen SQLSTATE säilyy omassa muodossaan ja vastaa `to_pg_diag().sqlstate`:tä.
