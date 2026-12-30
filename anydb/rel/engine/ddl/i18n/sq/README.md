# anydb_ddl

Shtresa e DDL-ut online dhe e rifreskimit të pamjeve të materializuara e anydb.

`DdlJob` shpërndahet sipas `hash64(org_id)` në disa fragmente të `SYS_DDL_JOB`; `CREATE`, `ALTER` dhe `DROP` të organizatave të ndryshme përdorin çelësa të veçantë, pa kyçje globale dhe pa rreshta pikë nxehtësie.

`TRUNCATE` dhe `DROP TABLE` vetëm në një transaksion katalogu këmbëndon numrin fizik të tabelës ose gamën e veprimit, hiqen përshkrimet e tabelës, dhe intervalat e vjetër të rreshtave si dhe të gjitha intervalat e indekseve shkruhen në radhën GC. Shkatërrimi i intervalëve shoqërohet nga `GcCoordinator` për çdo Keyspace: `unsafe_destroy_range` thërrllet vetëm pasi pika e sigurt GC e PD API v2 dhe pika e sigurt e shërbimit të kenë kaluar `drop_ts`, prandaj koha e parapassit nuk varet nga madhësia e tabelës.

`CREATE INDEX` vazhdon në katër faza `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: `WriteOnly` fillon mirëmbajtjen e indeksit për shkrime të reja, gjatë `WriteReorg` rreshtat ekzistues mbushen përsëri me transaksione me kufi, vetëm `Public` është i dukshëm për optimizuesin, dhe progresi i secilës faze shkruhet në `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstantë>` përditëson vetëm `ColumnMeta::default_val` dhe rrit `table_version`; ana e leximit plotëson kolonën me vlerën e paracaktuara, pa nevojë për skanim. Vlerat e paracaktuara të ndryshueshme si `random()`, sekuencat etj. përdorin mbushje përsëri me batche me kufi.

`ALTER TABLE` rishkruan vetëm përshkrimin e katalogut dhe hartimin OID, ndalon ndryshimin e numrit fizik të tabelës ose gamës së veprimit; ndryshimi i identitetit fizik kërkon përdorimin e `TRUNCATE`.

Tabela Mode A me Region të përbashkët përdorin `StaleRead(target_ts)` me shkruarje përsëri të ndryshimeve transaksionale, pa ngrirë Region; vetëm tabelat fizike të ekskluzive thërrasin flashback nivel-Region kur administratori ka autorizim dhe `target_ts >= gc_safe_point`.

Tregimet e materializuara mbështesin azhurnim të plotë me këmbëngatje atomike të tabelave dhe azhurnim paralel bazuar në bashkime jashtë me çelës unik. Azhurnimi paralel lexon snapshots e dy anëve me faqe sipas çelësit unik, dërgon ndryshimin minimal me transaksione me kufi, dhe nuk lexon asnjë snapshot si i tërë në memorie. Mbajtja inkrementale CDC pranon vetëm pyetje të mbajtshme algabrike, dhe përdor `SYS_IVM_LEASE` me huaxhirje njëshkrues për të mbyllur azhurnimin me shumë nyje.

Të gjitha shkrimet e katalogut dërgohen me transaksionin e njëjtë si `commit_ts`; ndryshimet strukturore dhe DML që vëren CDC radhiten rreptësisht sipas rendit të dërgimit.

## Përdorim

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
  // DDL i të njëjtës organizatë është serial, shardet e tjera nuk preken.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interface

### Radha e shardeve

- `DdlQueue::new`, `shard_of`: hash sipas organizatës në shard fiks.
- `DdlQueue::submit`, `next`, `pending`, `complete`: shkruaj, lexo dhe fshi detyrat brenda shardit.
- `DdlQueue::try_lease`: merr huaxhirje për një shard; shardet e ndryshme mund të marrin huaxhirje njëkohësisht.

### Rindërtimi dhe rikuperimi i tabelave

- `DdlExecutor::truncate_table`: Mode B ndan numër fizik të ri i tabelës, Mode A rrit gamën e veprimit, kthen detyrën GC që përkon intervalin e vjetër.
- `DdlExecutor::drop_table`: hiq përshkrimin e tabelës dhe hartimin OID, dhe regjistro të gjitha intervalat.
- `DdlExecutor::alter_table`: rrit versionin e tabelës dhe rishkruan atomikisht përshkrimin dhe hartimin OID; ndryshimet e identitetit fizik refuzohen.
- `DdlExecutor::create_index`: krijon indeks online, kthen përshkrimin përfundimtar, numrin e rreshtave të mbushur përsëri, `job_id` dhe shardin; në dështim, detyra shënohet si `Failed`, fazat e dërguara mund të vazhdojnë sipas këtij.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` zerozojnë numërimin logjik të byte-ve të tabelës korresponente në dërgim, ana e faturimit nuk pret përshtatje drifti.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: fshin intervalat vetëm pas kalimit të pikës së sigurt mbi `drop_ts`.
- `GcQueue::acquire_lease`: merr ose rinovon huaxhirjen me krahasim-dhe-shkrim mbi rreshtin e katalogut; në garë konkurente vetëm një bërës arrin sukses, huaxhirjet e skaduara mbyllen me `lease_epoch` më të lartë.
- `prefix_next`, `table_range`: kufi i sipërm i intervalit pa overflow, në `i64::MAX` përfundon te `b'u'`.

### Kolonat dhe rikuperimi

- `DdlExecutor::add_column`: vlerat e paracaktuara konstante shkruhen drejtpërdrejtë në katalog; vlerat e paracaktuara të ndryshueshme kthejnë `BackfillJob`.
- `DdlExecutor::run_backfill`: ndan detyrat e skanimit sipas keshut lokal Region, rishkruan rreshtat ekzistues me batche; kërkesa ka `not_fill_cache` dhe burimin `internal_ddl`, në konflikt shkrimi ul batchin dhe provon përsëri, mes cikleve del kooperativisht nga planifikuesi, e gjitha kufizohet nga `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skanim me `StaleRead` plus shkruarje përsëri e ndryshimeve, rreshtat dhe të gjitha indeksat e dytë rikuperohen në një transaksion, pa ngrirë Region.
- `DdlExecutor::flashback_isolated`: pas verifikimit të autorizimit të administratorit dhe pikës së sigurt, thërrllet `RegionFlashbackHook`.
- `load_table`: lexon përshkrimin më të fundit të tabelës sipas çelësit të objektit të katalogut.

### Tregimet e materializuara dhe mbajtja inkrementale

- `MatView`: identifikues i tregimit, emri, tabela fizike e dukshme, xhenazë monotone e azhurnimit, nëse është mbushur dhe lista e indekseve unike kandidate; `MatView::new` krijon tregim të mbushur, `MatView::new_without_data` krijon tregim të pa mbushur.
- `UniqueIndex`, `UniqueIndexSpec`: përshkrimi i indeksit unik i nevojshëm për azhurnim paralel; vetëm indeksi unik i kolonave të thjeshta, i vlefshëm, jo i pjesshëm, jo i shtyer, jo shprehjeje përdoret për përputhje ndryshimesh.
- `validate_concurrent`: refuzon azhurnimin paralel për tregime të pa mbushura ose që mungon indeks unik i përshtatshëm, kthen `55000`.
- `refresh_full`: këmbëngatje atomike e `phys_table_id`, intervali i tabelës së vjetër kalohet te `DestroyHost` për rikuperim të vonuar, dhe rritet xhenaza e azhurnimit.
- `refresh_concurrently`: Lexon në faqe sipas çelësit unik për të marrë snapshot-et e reja dhe të vjetra, pastaj dorëzon diferencat minimale brenda një transaksioni të kufizuar; `begin_refresh` zë fillimisht gardhin e rifreskimit sipas pamjes, ndërsa rifreskimi i dytë konkurrent merr drejtpërdrejt `RefreshEpochChanged`. Në rast dështimi në mes, gardhi çlirohet dhe pamja shënohet për t'u ngarkuar plotësisht nga e para, duke shmangur që tabela e dukshme të mbetet në një gjendje gjysmë të rifreskuar pa shenjë.
- `MatViewHost`: Roli i pritësit për ndërrimin e tabelave, vulën kohore të përbashkët për lexim, skanimin e snapshot-eve në faqe, zbatimin e diferencave brenda një transaksioni të vetëm, zënien e gardhit të rifreskimit dhe çlirimin e tij pas dështimit; zbatimi i diferencave duhet të verifikojë `expected_phys_table_id` dhe `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Përcaktojnë nëse një pyetje mund të mirëmbahet në mënyrë shtesë; filtrimi dhe projektimi mbi një tabelë të vetme, bashkimi i kufizuar me çelës kryesor dhe të huaj (inner join) dhe `COUNT`/`SUM`/`AVG` gjenerojnë `Delta`; në rastet e tjera, kthehen te rifreskimi i plotë.
- `ivm_lease_key`: Qiraja për mirëmbajtjen shtesë ndodhet në `SYS_IVM_LEASE`, ndërsa çelësi përbëhet nga organizata, baza e të dhënave dhe pamja.
- `acquire`, `renew`, `mark_applied`, `release`: Mirëmbajnë qiranë përmes krahasimit dhe shkrimit; `acquire` refuzon sentinelët me pronar zero (kthen `22023`), qiratë e skaduara merren nëpër një epoch më të lartë, ndërsa shkruesit e vjetër bllokohen nga gardhi gjatë shkrimit të radhës.
