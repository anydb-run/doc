# anydb_ddl

Sraith DDL in aghaidh na héidireachta agus athnuachana radhairc ábharthaí in anydb.

Scaiptear `DdlJob` de réir `hash64(org_id)` i nslíotaí ilionna `SYS_DDL_JOB`; leanann `CREATE`, `ALTER` agus `DROP` ar eanglaí éagsúla a gcuid eiscíne féin, gan aon chlú ghlóbalach ná rónna te.

Ní dhéanann `TRUNCATE` ná `DROP TABLE` ach, i bhfianáin chatalaigh amháin, an t-uiscinne fhísiciúil nó an raon a ailíothú, cur síos ar an bhfíol a bhaint, agus na slíoga rónna ba sheana agus slíoga innéacs go léir a chur isteach sa tsrianta GC. Taifeachtaíonn `GcCoordinator` in aghaidh gach Keyspace scrionnadh slíoga: ní gairtear `unsafe_destroy_range` ach nuair a bhíonn pointe sábháilte GC PD API v2 agus pointe sábháilte an tsluaistíne thar `drop_ts`, mar sin tá am tacaíocht an tosaigh neamhspleách ar mhéid na huaice.

Leanann `CREATE INDEX` trí cheithre chúig: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Ó `WriteOnly` amach, coinníonn sgríobhanna nua an t-innéacs; le linn `WriteReorg`, athlíontar rónna eatarrainge i bhfianáin teoranta; ní bhíonn ach `Public` le feiceáil ag an n-optimiséir, agus scríobhtar tacaíocht gach cúig isteach i `SYS_DDL_JOB`.

Ní dhéanann `ADD COLUMN DEFAULT <tairimheach>` ach `ColumnMeta::default_val` a nuashonrú agus `table_version` a mhéadaí; leanann an taobh ábhair colún a chomhlánú de réir an luacha réamhshocraithe, gan scanadh a theastáil. Athraítear luacha réamhshocraithe inbhuanaithe mar `random()`, seicheamh srl. go bhfuil athlíonadh i mbaithead teoranta.

Ní dhéanann `ALTER TABLE` ach cur síos catalaigh agus an maip OID a athscríobh; togtar uiscinne fhísiciúil nó raon a athrú; chun aithne fisiceach a athrú, ní mór `TRUNCATE` a úsáid.

Úsáideann táblaí Mode A comhroinnte ar `StaleRead(target_ts)` in aice le difríocht fianáin a chur ar aghaidh, gan an Reigiún a ghlasáil; ní gairtear athnuachan leibhéil Reigiún ach do fhíolta fisiceacha dílseacha nuair a bhíonn cead mhalartóra ar fáil agus `target_ts >= gc_safe_point`.

Tacaíonn radhairc ábhartha le hathnuachan iomlán malartaithe táblaí adamhach, agus le hathnuachan comhthreomhar bunaithe ar cheangal lasmuigh eiscíne uathair. Léann athnuachan comhthreomhar dhá shnáip sa mheán de réir eiscíne uathair, cuireann an difríocht is lú ar aghaidh i bhfianáin teoranta, gan aon shnáip iomlán a léamh chuig cuimhne. Ní ghlacann cothabhair méadaitheach CDC ach ceannáilta algéabracha incoinnithe, agus cuirtear athnuachan ilnódach faoi láimh le caoibheas scríbbeora amháin `SYS_IVM_LEASE`.

Cuirtear gach scríobh catalaigh ar aghaidh sa fhianáin chéanna lena `commit_ts`; tá athruithe struchtúir a fheiceálann CDC agus DML ordaithe go daingean de réir ord na gcomharrán.

## Úsáid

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
  // DDL an eangail chéanna in ord seicheamhach, gan tionchar ar na sliota eile.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Idéavanna

### Sraith Sliota

- `DdlQueue::new`, `shard_of`: scaoileann eangail chuig sliotaí seasmhacha.
- `DdlQueue::submit`, `next`, `pending`, `complete`: scríobh, léamh agus scrios tascanna laistigh den sliot.
- `DdlQueue::try_lease`: faigheann sliot amháin; is féidir sliotaí éagsúla a chur faoi láimh ag an am céanna.

### Athdhéanta agus Aisghabháil Táblaí

- `DdlExecutor::truncate_table`: roghnaíonn Mode B uiscinne nua fhísiciúil, cuireann Mode A an raon ar aghaidh, agus ceadaíonn sé tasc GC a fhreagrann do shlíoga ba sheana.
- `DdlExecutor::drop_table`: bain cur síos ar an bhfíol agus an maip OID, agus cláraigh na slíoga go léir.
- `DdlExecutor::alter_table`: méadaíonn leagan na huaice agus athscríobhann cur síos agus an maip OID go hadamhach; dhiúltófar aithne fisiceach a athrú.
- `DdlExecutor::create_index`: tógann innéacs in aghaidh na héidireachta, ceadaíonn cur síos deiridh, líon na rónna athlíonta, `job_id` agus an sliot; ar theip, cuireann sé an tasc ina `Failed` agus is féidir le cúigthe comhréimaithe leanúint a dhéanamh.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: nuair a chomhrrúitear `DROP` nó `TRUNCATE`, athshocraíonn sé an gáinneán bealt lógach don tábla chomhfhreagrach go nialas; ní gá don taobh tairgthe fanacht le drifte a chothromú.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: níl slíoga á gcailleadh ach nuair a bhíonn an pointe sábháilte thar `drop_ts`.
- `GcQueue::acquire_lease`: faigh nó athnuachan caoibheas trí ghearráid agus scríobh ar rón catalaigh; i gcomhraith comhthreomhar, ní bhíonn ach croí amháin rathúil, agus cuirtear caoibheas seascaithe faoi láimh le `lease_epoch` níos airde.
- `prefix_next`, `table_range`: teorainn uachtarach slíogán gan sárú; nuair atá `i64::MAX` ann, críochnaíonn sé le `b'u'`.

### Colúin agus Aiseacht

- `DdlExecutor::add_column`: scríobhann luach réamhshocraithe tairimheach díreach isteach sa chatalog; ceadaíonn luacha réamhshocraithe inbhuanaithe `BackfillJob`.
- `DdlExecutor::run_backfill`: roghnaíonn tascanna scanadh de réir caché Reigiún áitiúil, athscríobhann rónna eatarrainge i mbaithead; cuireann an t-iarratas `not_fill_cache` agus foinsí `internal_ddl` in aithne; nuair a bhíonn buár scríobh ann, laghdaítear an mhaithead agus déanar iarraidh arís; ceadaíonn gach luathas socrú comhordaithe; agus tá an rath iomlán faoi `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: scanadh `StaleRead` in aice le difríocht a chur ar aghaidh, aisghabhann rónna agus gach innéacs dhara leibhéal sa fhianáin chéanna, gan Reigiún a ghlasáil.
- `DdlExecutor::flashback_isolated`: deimhneoidh cead malartóra agus pointe sábháilte sula gcaithfear `RegionFlashbackHook`.
- `load_table`: léann cur síos tábla is déanaí de réir eiscíne réad catalaigh.

### Radhairc Ábhartha agus Cothabhair Méadaitheach

- `MatView`: aitheantas radhairc, ainm, tábla fisiceach inbhá, leagan athnuachana monatóinim, an bhfuil sí líonta nó nár bhí, agus liosta innéacs uathair ionchais; cruthaíonn `MatView::new` radharc líonta, cruthaíonn `MatView::new_without_data` radharc gan líonadh.
- `UniqueIndex`, `UniqueIndexSpec`: cur síos ar innéacs uathair atá ag teastáil d'athnuachan comhthreomhar; ní féidir ach innéacs uathair colún simplí (bailí, neamh-chuidiúil, neamh-díomáilte, neamh-abhrú ar athrú) a úsáid do mheasc difríochtaí.
- `validate_concurrent`: dhiúltaíonn athnuachan comhthreomhar radhairc gan líonadh nó radhairc gan innéacs uathair inghlactha, ceadaíonn `55000`.
- `refresh_full`: ailíonn `phys_table_id` go hadamhach, ceadaíonn slíoga an tábla ba shaibhe don `DestroyHost` chun aisghabháil moillithe, agus cuireann an leagan athnuachana ar aghaidh.
- `refresh_concurrently`: léigh seanscéimeanna nua agus sean de réir phainéal de réir eochair uathúil, agus cuir an difríocht is lú i gcrích trí thionóisc teoranta; ghlacann `begin_refresh` ar dtús bacainn nuashonraithe de réir radhairc, agus má thosaíonn an dara nuashonrú comhuaineach, faigheann sé `RefreshEpochChanged` go díreach; má theipeann go lár, scaoiltear an bhacainn agus marcáiltear an radharc gur gá athlódáil iomlán, chun cosc a chur ar an tábla infheicthe fanacht i staid leath-nuashonraithe gan mharc.
- `MatViewHost`: ról an óstaigh a dhéanann athrú tábla, a roinneann stamp ama léiteoireachta, a scanann seanscéimeanna de réir phainéal, a chuireann difríochtaí i bhfeidhm i dtionóisc aonair, agus a ghlacann agus a scaoileann bacainní nuashonraithe i gcás teipe; ní mór `expected_phys_table_id` agus `expected_refresh_epoch` a dheimhniú le linn difríochtaí a chur i bhfeidhm.
- `ViewShape`, `action_for`: cinntigh an féidir an cheist a choinneáil go huathoibríoch; scaghadh agus teilgean ar aon tábla aonair, nasc isteach teoranta de réir phríomh-eochair agus eochair eachtrach, agus gineadh `Delta` le `COUNT`/`SUM`/`AVG`; i gcásanna eile, fill ar nuashonrú iomlán.
- `ivm_lease_key`: tá cíos cothabhála uathoibríoch suite in `SYS_IVM_LEASE`, agus déantar an eochair a chruthú as an eagraíocht, an bunachar sonraí agus an radharc.
- `acquire`, `renew`, `mark_applied`, `release`: coinnigh an cíos trí chomparáid agus scríobh; diúltaíonn `acquire` do sháinteoir nialasach úinéara (aisiarrann sé `22023`), agus glacadh le cíos atá éagtha ag epoch níos airde; cuirtear an scríbhneoir sean in áirithe ag an gcéad scríobh eile trí bhacainn.
