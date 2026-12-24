# anydb_store

anydb ridade salvestus ja transaktsioonide suunamine.

Ridade andmed kodeeritakse TiKV Row Format v2 vormingus ja kaasneb CRC32 kontrollsumma; `values` sisaldab sildideta v2 koormust (täisarvud minimaalses laiuses little-endian, ujukomaarvud 8-baitses võrdlustugevas kodeeringus, tekst ja vektorid originaalsete baitidena), mis on kooskõlas TiKV `write_v2_as_datum`-iga; kontrollbaidid arvutatakse `encode_for_checksum` spetsifikatsiooni `i64_le`, `u64_le`, `u32_le(len) || raw` kohaselt. Kontroll arvutatakse otse algse koormuse viilu suhtes, osaline veergude projekteerimine ei dekodeeri ega kopeeri mittepalutud veerge. Lugemisel projekteeritakse veergumaski järgi, puuduvad veerud võtavad automaatselt `ColumnMeta::default_val` väärtuse, seega `ADD COLUMN DEFAULT <konstant>` ei nõua olemasolevate ridade ümberkirjutamist.

Mode A jagatud tabelis kannab iga lugemis- ja kirjevõti `_scope_id`, skaneerimisvahemik on piiretatud vahemikku `[0x04 || scope, 0x04 || (scope + 1))`, organisatsioonide vahel ei toimu ristside lugemist.

Transaktsioonihind juhib ühtsesti kolme vormi – pessimistlikku, optimistlikku ja torujuhtme: üksikvõtme punktilukk kasutab `WakeUpModeForceLock`, mitme võtmega partiijalukk kasutab `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` kaardistatakse TiKV 9 jagatud lukuna, `FOR UPDATE` / `FOR NO KEY UPDATE` kaardistatakse erandlukuna, mõlemad toetavad `NOWAIT` ja `SKIP LOCKED`.

`READ COMMITTED` lubab vaikimisi `RcCheckTs`: konfliktidel tehakse piiratud uuestikatset `TimeoutBudget` piires; lehekülgede skaneerimine avab kogu skaneerimise uuesti ajandi uuendamisel, et vältida sama lause nähtamist erinevatest hetkseisudest lehekülgede vahel.

`SAVEPOINT` salvestab kohalikus kihistuses sügavuse järgi kirjed, `NOTIFY` ja iga võtme lukutugevuse; alustransaktsiooni tagasirolimine vabastab ainult selles kihis lisatud ridade lukud. Kui see kiht uuendab välise jagatud luka erandlukuks, tagasirolimine langetab ta jagatud lukuni, välised lukud jäävad puutumata. Vabastatavad lukud de-dupleeritakse räästuhulgaga, tagasirolimise maksumus on proportsionaalne selles kihis olevate lukude arvuga.

`SERIALIZABLE` keelab käsitlusel konkureeriva kirje kallutuse ja tagastab `40001` punktide lugemise võtmete `Mutation::Lock` ja tabelitasandi `SYS_SSI_EPOCH` versioonirida kontrolli kaudu. Lugemishulga lukud ja versioonirida eelkirje kannavad mõlemad `DoConstraintCheck`, et vältida TiKV 9 versioonikonflikti kontrolli unarvamist. Otsekäsur `SqlTxn::scan*` registreerib versioonid vahemiku eesliidete järgi: märkimeta või ühise käepideme põhivõti ja Mode A vahemik on baiditasandi eristamatu, seega registreeritakse samaaegselt nii vahemikuta kui ka kandidaat-vahemiku versioonid, et vältida Mode B skaneerimisel tabelitasandi fantoomlugemiste kõrvalejätmist. Sama tabeli või vahemiku versioon loetakse ainult üks kord.

## Kasutamine

Alljärgnevad näited lubavad `mock` omaduse ja ajendavad otse protsessisisest simuleeritud klastrit:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Kirjed jäävad kohaliku kihistusesse, TiKV-ile saadetakse alles käsitlusel.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Liidesed

### Ridade salvestus

- `TableStore::new`: seob tabeli kirjelduse ja põhivõtme veergude, kontrollib füüsilise tabelinumbrit ja Mode A vahemikku.
- `TableStore::row_key`, `row_range`: vahemikuga ridavõti ja vahemik.
- `TableStore::get`, `batch_get`, `scan`: lugemine veergumaski järgi, puuduvad veerud täidatakse kataloogi vaikeväärtustega; `batch_get` kontrollib esmalt transaktsiooni kihistust, ülejäänud võtmed kogutakse üheks hetkseisuse partiilugemiseks, et teenindada `BatchPointGet` ja `IndexLookUp` tagasitabelisse lugemist.
- `TableStore::scan_index`: skaneerib sekundaarindekseid; `SERIALIZABLE` all registreerib samal ajal tabelitasandi predikaadi versiooni. Võtivahemik teisendab `Included` / `Excluded` otspunktid poolavatuks skaneerimispiiriks.
- `TableStore::put_row`, `insert`, `update`, `delete`: kirjed ja sekundaarindeksite hooldus; `put_row` ei hoolda indekse; kui `tier_policy` keelab kirjed, tagastatakse `Error::ReadOnlyTier` (`25006`). `insert` lisab alusrida võtmele ja mittealanevale `NULL` unikaalindeksi võtmele `Assertion::NotExist`, korduv sisestamine keelatakse eelkirjaga. Kustutamine ja uuendamine taaskasutavad lugemist algse rida pikkust, kustutamine dekodeerib ainult võtme ja predikaadile vajalikud veerud; katvuseindeksi kustutamine ehitab võtme ainult `IndexSpec::key_of` abil, seega `INCLUDE` veerud ei pea sisestuma kustutusprojektsiooni.
- `TableStore::prepare_backfill`: genereerib taustatöödeks indeksi spetsifikatsiooni, mida DDL täitmine rida kaupa taaskasutab.
- `encode_row`, `decode_row`: Row v2 kodeerimine ja dekodeerimine; koormus on sildideta, `decode_row` arvutab CRC32 uuesti originaalset koormust TiKV spetsifikatsiooni kohaselt.

### Transaktsioonid

- `SqlTxn::begin_mock`, `begin_tikv`: loob transaktsiooni, `SqlTxnCfg` määratleb eraldusastme, konkurentsmoodi, `txn_source` ja aegumise eelarve. `begin_mock` kompileeritakse ainult, kui `mock` omadus on lubatud; produktsiooniesindus ei sisalda vaikimisi protsessisisest simuleeritud klastrit.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punktide lugemine kontrollib esmalt kihistust, siis TiKV hetkseisu; `batch_get` saadab ainult kihistuses mitte leitud võtmed üheks partiilugemiseks; skaneerimine jagab lugemist ja ühendab kohalikke kirjeid, kohalikud kustutused ei vähenda tulemust alla `limit`; torujuhtme käsitlusjärgne vahemiku skaneerimine ei toeta.
- `SqlTxn::lock_key_li`, `get_for_update`: lukud vastavalt `LockStrength` ja `LockWait`; `NoWait` tagastab `55P03`, `SkipLocked` jätab konfliktvõtmed vahele.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: alustransaktsiooni kirjed ja teavituse puhver; baassügavus ei kirjuta kihistuskilpide tühistamispäevikku, `RELEASE` ja `ROLLBACK TO` liigutavad alustransaktsiooni päeviku otse välja ja liidavad vanemkihiga, kloonimata iga võtit eraldi.
- `SqlTxn::flush_chunk`: aktiveerib vooluujahuluse kirjutamise ainult siis, kui pessimistlikke lukke ega salvestuspunkte pole; kirjutamise järel lükkab tagasi `ROLLBACK TO SAVEPOINT`-i.
- `SqlTxn::commit`, `rollback`: enne kinnitamist tehakse SSI-kontroll, tagasivõtmisel vabastatakse kohe kõik lukud. Tegelik TiKV kasutab `start_ts`-i kohal `RcCheckTs` punktiloendit, et ühes korras avastada konkureerivad kinnitused, ja taotleb enam PD ajatempli ei; simulaator küsib kohalikku versioonitabelit.
- `SqlTxn::attach_schema_validator`: liidab sõlme kohaliku lepingutõendi; kui leping on kehtiv ja versioonid ühtivad, jäetakse kinnitamisel kataloogiloendus vahele, aegumise või versioonide mittesobivuse korral tagastatakse autoritatiivse kataloogibarjääni kontrolli juurde.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: salvestatakse `UsageDelta` (read byteid, indeksbyteid ja kirjutatud ridade arv) salvestuspunkti sügavuse järgi; `RELEASE` korral liidetakse, `ROLLBACK TO` korral visatakse ära, koondatakse ainult `COMMIT`-i `TxnOutcome.usage`-s.

### Olekud ja vead

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; ebaõnnestumise järel on lubatud ainult tagasivõtmine, veakood on `25P02`.
- `Error::sqlstate`: `40001` seerialiseerimise ebaõnnestumine, `55P03` lukk pole saadaval, `57014` lause aegumine, `25P04` transaktiooni aegumine, `25P03` transaktioonis olekuta aegumine, `25006` ainult-lugemisega kihistus, `0A000` pole toetatud; ümberpakitud kataloogi- ja indeksivead kasutavad omaenda SQLSTATE-d ja need on kooskõlas `to_pg_diag().sqlstate`-ga.
