# anydb_ddl

anydb veebipõhine DDL ja materjaliseeritud vaadete värskenduskiht.

`DdlJob` hajutatakse `hash64(org_id)` põhjal `SYS_DDL_JOB` mitmesse fragmenti; erinevate organisatsioonide `CREATE`, `ALTER` ja `DROP` kasutavad igaüks oma võtit, ilma globaalse lukustamata ega kuumade ridadeta.

`TRUNCATE` ja `DROP TABLE` vahetavad ühes kataloogitransaktsioonis ainult füüsilise tabelinumbri või -ulatuse ning eemaldavad tabeli kirjelduse; vanad ridade ja kõigi indeksite intervallid kirjutatakse GC järjekorda. Intervallide hävitamist juhib iga Keyspace'i `GcCoordinator`: `unsafe_destroy_range` kutsutakse välja alles siis, kui nii PD API v2 GC turvapunkt kui ka teenuse turvapunkt on `drop_ts`-st edasi liikunud, mistõttu esmasel tasandil kuluv aeg ei sõltu tabeli suurusest.

`CREATE INDEX` edeneb neljas etapis: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. `WriteOnly` alustab uute kirjutiste indeksi haldamist, `WriteReorg` ajal täidetakse olemasolevad read piiratud transaktsioonidega ning ainult `Public` olek on optimeerija jaoks nähtav; iga etapi edenemine kirjutatakse `SYS_DDL_JOB`-i.

`ADD COLUMN DEFAULT <konstant>` uuendab ainult `ColumnMeta::default_val`-i ja suurendab `table_version`-i; lugemiskülg täiendab veergu vaikimisi väärtusega ilma skaneerimata. Muutuvad vaikimisi väärtused, nagu `random()` ja sekvendid, asendatakse piiratud partiidena tagasisisestusega.

`ALTER TABLE` ülekirjutab ainult kataloogikirjelduse ja OID-kaardistuse; füüsilise tabelinumbri või -ulatuse muutmine on keelatud. Füüsilise identiteedi muutmiseks tuleb kasutada `TRUNCATE`-i.

Jagatud Region'i kasutav Mode A tabel rakendab `StaleRead(target_ts)`-i koos transaktsioonierinevuste tagasisisestusega, ilma Region'i külmutamata. Ainult eraldiseisva füüsilise tabeli korral kutsutakse administraatori volituse ja tingimuse `target_ts >= gc_safe_point` alusel välja Region'i tasemel flashback.

Materjaliseeritud vaated toetavad aatomilist tabelivahetusega täisvärskendust ning konkureerivat värskendust, mis põhineb unikaalvõtme välisühendusel. Konkureeriv värskendus loeb unikaalvõtme järgi lehekülgedena mõlema poole hetktõmmiseid, kinnitab piiratud transaktsioonidega minimaalsed erinevused ja ei laadi ühtki hetktõmmist tervikuna mälu. CDC inkrementaalne haldamine aktsepteerib ainult algebraliselt hooldatavaid päringuid ning kasutab `SYS_IVM_LEASE` ühekirjutajaga renti mitmesõlmeliste värskenduste piiramiseks.

Kõik kataloogisisestused kinnitatakse koos oma `commit_ts`-iga ühes transaktsioonis; CDC jaoks nähtavad struktuurimuutused ja DML-operatsioonid on rangelt kinnitamise järjekorras.

## Kasutamine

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
  // Sama organisatsiooni DDL-d täidetakse järjestikku; teisi fragmente see ei mõjuta.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Liidesed

### Fragmentide järjekorrad

- `DdlQueue::new`, `shard_of`: hajutavad organisatsiooni põhjal kindlatesse fragmentidesse.
- `DdlQueue::submit`, `next`, `pending`, `complete`: kirjutavad, loevad ja kustutavad ülesandeid fragmendis.
- `DdlQueue::try_lease`: rendib ühe fragmendi; erinevaid fragmente võib rendida korraga.

### Tabeli ümberloomine ja taaskasutus

- `DdlExecutor::truncate_table`: Mode B korral määrab uue füüsilise tabelinumbri, Mode A korral edendab ulatust ning tagastab vanade intervallidega seotud GC-ülesanded.
- `DdlExecutor::drop_table`: eemaldab tabeli kirjelduse ja OID-kaardistuse ning registreerib kõik intervallid.
- `DdlExecutor::alter_table`: suurendab tabeliversiooni ja aatomiliselt ülekirjutab kirjelduse ning OID-kaardistuse; füüsilise identiteedi muutmine lükatakse tagasi.
- `DdlExecutor::create_index`: loob indeksi veebis ning tagastab lõpliku kirjelduse, tagasisisestatud ridade arvu, `job_id` ja fragmendi; tõrke korral märgitakse ülesanne seisundiga `Failed` ning juba kinnitatud etappe saab selle põhjal jätkata.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` ja `TRUNCATE` nullivad kinnitamisel vastava tabeli loogiliste baitide arvu, mistõttu tasustamissüsteem ei pea ootama nihkega arvestust.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: kustutavad intervallid ainult siis, kui turvapunkt on `drop_ts`-st edasi liikunud.
- `GcQueue::acquire_lease`: hankib või pikendab renti kataloogiridade võrdleva kirjutamise teel; konkureeriva juurdepääsu korral saab edukas ainult üks tuum, aegunud renti piiratakse kõrgema `lease_epoch`-iga.
- `prefix_next`, `table_range`: intervalli ülempiir ilma ülevooluta; `i64::MAX` korral lõpeb see märgiga `b'u'`.

### Veerud ja taastamine

- `DdlExecutor::add_column`: konstantne vaikimisi väärtus kirjutatakse otse kataloogi; muutuv vaikimisi väärtus tagastab `BackfillJob`.
- `DdlExecutor::run_backfill`: jagab kohaliku Region'i vahemälu põhjal skaneerimisülesanded ja ülekirjutab olemasolevad read partiidena; päringud sisaldavad lippu `not_fill_cache` ja allikat `internal_ddl`, kirjutuskonflikti korral vähendatakse partii suurust ja proovitakse uuesti; tsüklite vahel loovutatakse ajastuskoht koostööna ning kogu protsessi piirab `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skaneerib `StaleRead`-iga ja teeb erinevuste tagasisisestuse; read ja kõik sekundaarsed indeksid taastatakse ühes transaktsioonis, ilma Region'i külmutamata.
- `DdlExecutor::flashback_isolated`: kontrollib administraatori volitust ja turvapunkti ning kutsub seejärel välja `RegionFlashbackHook`.
- `load_table`: loeb kataloogi objektivõtme põhjal tabeli uusima kirjelduse.

### Materjaliseeritud vaated ja inkrementaalne haldamine

- `MatView`: vaate identiteet, nimi, nähtav füüsiline tabel, monotoonselt kasvav värskendusalgel, kas vaade on täidetud, ning kandidaatide loetelu unikaalsetest indeksitest; `MatView::new` loob täidetud vaate, `MatView::new_without_data` aga täitmata vaate.
- `UniqueIndex`, `UniqueIndexSpec`: konkureeriva värskenduse jaoks vajalikud unikaalindeksi kirjeldused; erinevuste sobitamiseks sobib ainult kehtiv, mitte osaline, mitte viivitusega ja mitte väljenduslik lihtne veergude unikaalindeks.
- `validate_concurrent`: lükkab tagasi täitmata vaate või sobiva unikaalindeksita konkureeriva värskenduse ning tagastab `55000`.
- `refresh_full`: vahetab aatomiliselt `phys_table_id`, annab vana tabeli intervallid `DestroyHost`-ile viivitusega taaskasutuseks ning edendab värskendusalgelit.
- `refresh_concurrently`：loeb ainulaadse võtme järgi lehekülgedena nii vanad kui uued hetktõlbed ning kinnitab piiratud tehinguga minimaalsed erinevused; `begin_refresh` hõivab esmalt vaatepõhise uuendamise tõkeseina, teine paralleelne uuendusprotsess saab otse `RefreshEpochChanged`-i, keskel esineva tõrke korral vabastatakse tõkesein ja vaade märgitakse täieliku uuesti laadimise vajadusega, et nähtav tabel ei jääks märgistamata pooleldi uuendatud olekusse.
- `MatViewHost`：tabelivahetuse, ühise lugemise ajatempli, lehekülgede kaupa hetktõlke skaneerimise, ühe tehingu erinevuste rakendamise ning uuendamise tõkeseina hõivamise ja tõrke korral vabastamise peategelane; erinevuste rakendamisel tuleb kontrollida `expected_phys_table_id` ja `expected_refresh_epoch` väärtusi.
- `ViewShape`, `action_for`：määravad, kas päringut saab inkrementaalselt hooldada; ühetabeliline filtreerimine ja projitseerimine, piiratud põhi- ja võõravõtmete sisemine liitumine ning `COUNT`/`SUM`/`AVG` moodustavad `Delta`, muudel juhtudel tagastatakse täielik uuendamine.
- `ivm_lease_key`：inkrementaalse hoolduse rent asub `SYS_IVM_LEASE`-is ning võti koosneb organisatsioonist, andmebaasist ja vaatest.
- `acquire`, `renew`, `mark_applied`, `release`：hooldavad renti võrdleva kirjutamise abil; `acquire` lükkab tagasi null-omanikuga valvuri (tagastab `22023`), aegunud rendi üle võtab kõrgema epoch-iga kirjutaja ning vanem kirjutaja tõkestatakse järgmisel kirjutamisel.
