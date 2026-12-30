# anydb_ddl

anydb-ren DDL linealko geruza eta ikuspegi materializatuen freskatzeko geruza.

`DdlJob`-ak `hash64(org_id)` bidez `SYS_DDL_JOB`-eko hainbat fragmentutan banatzen dira; erakunde desberdinetako `CREATE`, `ALTER` eta `DROP` operazioek bakoitzak bere giltza erabiltzen du, ez dago ez blokeo globalik ezta lerro beroik.

`TRUNCATE` eta `DROP TABLE`-k direktorio-transakzio bakarrean taula fisikoaren zenbakia edo baliogunea trukatzen dute, taularen deskribapena kentzen dute, eta zaharreko errenkada-eremuak zein indexazio-eremu guztiak GC ilarara idazten dituzte. Eremuen suntsitzea Keyspace bakoitzeko `GcCoordinator`-ek bultzatzen du: PD API v2-ko GC segurtasun-puntua zein zerbitzuaren segurtasun-puntua `drop_ts`-tik aurrera igarotzen direnean bakarrik deitzen da `unsafe_destroy_range`; hortaz, aurrealdeko denbora ez da taularen tamainaren mende.

`CREATE INDEX`-ak lau fase jarraituz aurrera egiten du: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. `WriteOnly` fasean idazketa berriek indexazioa mantentzen dute; `WriteReorg` fasean, transakzio mugatuen bidez, aurrez dauden errenkadak berriro betetzen dira; `Public` denean bakarrik ikusgarria da optimizagailurako, eta fase bakoitzaren aurrerapena `SYS_DDL_JOB`-an idazten da.

`ADD COLUMN DEFAULT <konstante>`-k `ColumnMeta::default_val` bakarrik eguneratzen du eta `table_version` handitzen du; irakurketa-aldeak balio lehenetsia erabiliz gehitzen du zutabea, eskaneatu beharrik gabe. `random()`, segidak eta bestelako balio lehenetsi aldakorrak balio mugatuko loteetan berriro betetzera aldatzen dira.

`ALTER TABLE`-k direktorioaren deskribapena eta OID mapaketa berridazten ditu soilik; taula fisikoaren zenbakia edo baliogunea aldatzea debekatuta dago, eta fisikoaren identitatea aldatzeko `TRUNCATE` erabili behar da.

Region partekatuko Mode A taulak `StaleRead(target_ts)` eta transakzioaren desberdintasunen berridaztea erabiltzen dituzte, Region izoztu gabe; taula fisiko bakarra erabiltzen dutenek soilik deitzen dute Region-mailako flashback-a administratzailearen baimenarekin eta `target_ts >= gc_safe_point` betetzen denean.

Ikuspegi materializatuek taula trukatze bidezko freskatz integral atomikoa eta giltza bakarraren kanpo-konexioetan oinarritutako freskatz konkurrentea onartzen dituzte. Freskatz konkurrenteak giltza bakarraren arabera orrialdekatzen ditu bi aldeetako snapshot-ak, transakzio mugatuen bidez desberdintasun minimoak commit egiten ditu, eta snapshot bakar bat ere ez du osorik memoriara irakurtzen. CDCren mantentze inkrementalak eskaera aljebraikoki mantengarriak soilik onartzen ditu, eta `SYS_IVM_LEASE`-eko idazle bakarreko errenta erabiltzen du nodo anitzeko freskatzaren mugak ezartzeko.

Direktorioaren idazketa guztiak beren `commit_ts`-arekin batera commit egiten dira; CDCk ikusitako egitura-aldakuntzak eta DML-ak commit-ordenari zorrotz jarraituz antolatzen dira.

## Erabilera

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
  // Erakunde bereko DDL-ak segidan exekutatzen dira; gainerako fragmentuak ez dira kaltetzen.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfazeak

### Fragmentu-ilarak

- `DdlQueue::new`, `shard_of`: erakundearen arabera fragmentu finkoetara banatzen dute.
- `DdlQueue::submit`, `next`, `pending`, `complete`: fragmentu barruko zereginak idazteko, irakurtzeko eta ezabatzeko.
- `DdlQueue::try_lease`: fragmentu bakarra errentan hartzea; fragmentu desberdinak aldi berean errentan har daitezke.

### Taulen berreraikuntza eta birziklatzea

- `DdlExecutor::truncate_table`: Mode B-k taula fisikoaren zenbaki berria esleitzen du; Mode A-k baliogunea aurrera eramaten du, eta zaharreko eremuei dagozkien GC zereginak itzultzen ditu.
- `DdlExecutor::drop_table`: taularen deskribapena eta OID mapaketa kentzen ditu, eta eremu guztiak erregistratzen ditu.
- `DdlExecutor::alter_table`: taularen bertsioa handitzen du, eta deskribapena zein OID mapaketa atomikoki berridazten ditu; fisikoaren identitatea aldatzea baztertzen da.
- `DdlExecutor::create_index`: lineako indexazioa sortzen du, eta deskribapen finala, berriro betetako errenkada-kopurua, `job_id` eta fragmentua itzultzen ditu; huts eginez gero, zeregina `Failed` gisa markatzen da, eta commit egin diren faseak horren arabera jarrai daitezke.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` eta `TRUNCATE`-k, commit egiten dutenean, dagokien taularen byte logikoen kontagailua zero berrezartzen dute; fakturazio-aldeak ez du driftaren kontabilitaterako itxaron behar.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: eremuak `drop_ts`-tik aurrerako segurtasun-puntua igarotzen denean bakarrik ezabatzen dituzte.
- `GcQueue::acquire_lease`: direktorio-errenkaden konparazio eta idazketa bidez lortzen edo berritzen da; lehiaketa konkurrentean nukleo bakar batek lortzen du, eta errenta iraungitua `lease_epoch` handiagorekin mugatzen da.
- `prefix_next`, `table_range`: gaindiardunik gabeko eremuen goiko mugak; `i64::MAX` denean, `b'u'`-n amaitzen dira.

### Zutabeak eta berreskuratzea

- `DdlExecutor::add_column`: balio lehenetsi konstanteak zuzenean idazten dira direktorioan; balio lehenetsi aldakorrerako `BackfillJob` itzultzen da.
- `DdlExecutor::run_backfill`: tokiko Region-aren cachetik abiatuta eskaneatze-zereginak zatitzen ditu, eta loteetan berridazten ditu aurrez dauden errenkadak. Eskaerek `not_fill_cache` eta `internal_ddl` iturburua daramate; idazketa-gatazkak sortuz gero, loteari txikitu eta berriro saiatzen da, zikloen artean koordinazioz programazioa utziz; guztizkoa `TimeoutBudget`-ek mugatzen du.
- `DdlExecutor::flashback_shared`: `StaleRead` eskaneatze bidez desberdintasunak berridazten ditu; errenkadak eta bigarren mailako indexazio guztiak transakzio berean berreskuratzen dira, Region izoztu gabe.
- `DdlExecutor::flashback_isolated`: administratzailearen baimena eta segurtasun-puntua egiaztatu ondoren, `RegionFlashbackHook` deitzen du.
- `load_table`: direktorioaren objektu-giltzaren arabera irakurtzen du taularen deskribapenik eguneratuen.

### Ikuspegi materializatuak eta mantentze inkrementala

- `MatView`: ikuspegiaren identifikatzailea, izena, ikusgai dagoen taula fisikoa, freskatz-aljebraren balio monotonikoa, beteta dagoen ala ez, eta hautagai diren giltza bakarreko indexazioen zerrenda; `MatView::new`-k betetako ikuspegia sortzen du, eta `MatView::new_without_data`-k, berriz, ez-betetako ikuspegia.
- `UniqueIndex`, `UniqueIndexSpec`: freskatz konkurrenterako behar diren giltza bakarreko indexazioen deskribapenak; desberdintasunak parekatzeko soilik erabil daitezke giltza bakarreko indexazio sinpleak, baliozkoak, ez-partzialak, ez-atzeratuak eta ez-adierazpenak direnak.
- `validate_concurrent`: ez-betetako ikuspegiak edo giltza bakarreko indexazio egokirik gabeko freskatz konkurrenteak baztertzen ditu, eta `55000` itzultzen du.
- `refresh_full`: `phys_table_id` atomikoki trukatzen du, taula zaharraren eremuak `DestroyHost`-ari ematen dizkie atzeratutako birziklatzerako, eta freskatz-aljebraren balioa aurrera eramaten du.
- `refresh_concurrently`: gakorikako bakunaren arabera orrialdekatuz irakurri snapshot zaharrak eta berriak, transakzio mugatu bidez desberdintasun minimoa bidali; `begin_refresh`-k lehenik ikuspegi bakoitzeko freskatzeko hesia hartzen du, bigarren freskatze konkurrenteak zuzenean jasotzen du `RefreshEpochChanged`, eta erdian huts eginez gero hesia askatu eta ikuspegiak karga osoko berrikuspena behar duela markatzen du, ikusgai dagoen taula markagabeko erdibideko freskatu-egoeran geratzea saihesteko.
- `MatViewHost`: taula-aldaera, irakurketa partekatuen kronotxapa, snapshot orrialdekatuen eskaneatzea, transakzio bakar bateko desberdintasunen aplikazioa, freskatzeko hesia hartzea eta huts egitean askatzea kudeatzen dituen ostalari-nagusia; desberdintasunen aplikazioak behar-beharrezkoa du egiaztatzea `expected_phys_table_id` eta `expected_refresh_epoch`.
- `ViewShape`, `action_for`: erabaki galderak mantentze inkrementala onartzen duen; taula biko iragazketa-proiekzioak, giltza primario-kanpoko konexio barne mugatuek eta `COUNT`/`SUM`/`AVG`-k `Delta` sortzen dute; gainerako kasuetan itzulpen fresketa osorara.
- `ivm_lease_key`: mantentze inkrementaleko arrendamendua `SYS_IVM_LEASE`-n aurkitzen da; gakoa erakundeak, datu-baseak eta ikuspegiak osatzen dute.
- `acquire`, `renew`, `mark_applied`, `release`: konparaziozko idazketaren bidez arrendamendua mantendu; `acquire`-k jabe zeroaren zaintzailea bazterten du (`22023` itzultzen du), arrendamendu iraungituak epoch handiagoarekin hartzen da, eta idazle zaharra hurrengo idazketan hesiaren atzean geratzen da.
