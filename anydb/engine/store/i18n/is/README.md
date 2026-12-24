# anydb_store

Línugeymsla og atburðarleiðsla í anydb.

Línodögun er kóðuð samkvæmt TiKV Línuformi v2 með CRC32-skilyrðingu; innihald `values` er merkleyst v2-hleðsla (heiltölur með minnstu breidd í lítil-endi, fluttfærur í 8-bytna samanburðarkóða, texti og viggar sem óhöndluð bylt), í samræmi við `write_v2_as_datum` í TiKV. Skilyrðingargögn eru reiknuð samkvæmt `encode_for_checksum` reglunum `i64_le`, `u64_le`, `u32_le(len) || raw`. Skilyrðingin er endurreiknuð beint á rafrænu hleðslusniði, hlutlægur dálkprógen skilgreinir eða afritar ekki óbeðnar dálka. Við lest er dálkamaski notaður, vantar dálka fái sjálfgefið gildi `ColumnMeta::default_val`, þannig að `ADD COLUMN DEFAULT <fasti>` krefst ekki endurritunar á núverandi línum.

Hvert les- og ritlykil í sameiginlegum töflum í Hamla A bærir `_scope_id`, skannabilar eru takmörkuð innan `[0x04 || scope, 0x04 || (scope + 1))`, engin krysslestur milli samtaka.

Atburðarlagið ræðir einu skipanarferli varkára, sámsamtanda og ræðustreymisferla: einlykla punktálknot notar `WakeUpModeForceLock`, fjöllykla lotulokur notar `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` er skilgreint sem sameiginleg lókur í TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` sem eingöngulókur, bæði styðja `NOWAIT` og `SKIP LOCKED`.

`READ COMMITTED` virkjar sjálfgefið `RcCheckTs`: hornmörk eru endurtilreiknuð innan `TimeoutBudget`; lotusnið skunnunar er endurræst í heild sinni við tímauppfærslu til að forðast að sömu skipun sjái mismunandi skotmyndir á lótnum.

`SAVEPOINT` varðveitir skrif, `NOTIFY` og lókurstyrk hvers lykla í staðbundnum yfirlagi í dýptarröð; afturköllun undiratriðar losar aðeins línulökur sem bæst við á þessum stað; þegar yfirlagið hreyfir ytri sameiginlegri lóku yfir í eingöngulóku, afturköllun lækkar hana aftur í sameiginlegri lóku, ytri lóku er óyggð. Lókur til losunar eru skilgreindar í háskrunni, afturköllunarkostnaður er í hlutfalli við fjölda lóka á þessum stað.

`SERIALIZABLE` neitar samfallandi ritvillingi við skilgreiningu og kemur aftur `40001` með `Mutation::Lock` á punktleslyklum og töflustig `SYS_SSI_EPOCH` útgáfulínu. Lesmengi lókur og tímarammalínu fyrirritun bera bæði `DoConstraintCheck`, til að forðast að TiKV 9 sleppi útgáfusamstöðupreiðslu. Bein gögn á `SqlTxn::scan*` skrá tímaramma samkvæmt bilsforskeyti: ómerktur eða sameiginlegur höndun lykill og Hamla A svið eru ógreinanleg á byltistigi, skrá því bæði ósviðað og viðeigandi svið tímaramma til að forðast að Hamla B skunnun missi töflustig skotmýr. Tímarammi sömu töflu eða sviðar er aðeins lesinn einu sinni.

## Notkun

Efnisdæmi hér neðan virkja `mock` eiginleika og stýra beint hermunarþjónustu innan ferlis:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skrif sitja í staðbundnu yfirlagi, komast ekki í TiKV fyrr en við skilgreiningu.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Milið

### Línugeymsla

- `TableStore::new`: tengi tafluskýrslu og aðallykladalka, staðfesti líkamlegt taflanúmer og Hamla A svið.
- `TableStore::row_key`, `row_range`: línalýklar og bil með sviði.
- `TableStore::get`, `batch_get`, `scan`: lest með dálkamaski, vantar dálka fái sjálfgefin gildi úr efnaskrá; `batch_get` skoðar fyrst atburðaryfirlagið, aðrir lyklar eru samrunaðir í eina lotulesu á spjaldmynd, fyrir `BatchPointGet` og `IndexLookUp` til tilbæringar í töfluna.
- `TableStore::scan_index`: skannaðir hliðvísunir; undir `SERIALIZABLE` er töflustig spássmáls útgáfa skráð einnig. Lykilbil breyta `Included` / `Excluded` enda í hálfopna skunnarmörk.
- `TableStore::put_row`, `insert`, `update`, `delete`: skrif og hliðvísunar viðhald; `put_row` viðheldur ekki vísun; ef `tier_policy` hafnar skrifum kemur `Error::ReadOnlyTier` (`25006`). `insert` bætir við `Assertion::NotExist` fyrir aðal línulýkl og óhlaðna `NULL` einstaka vísunarlykla, endurtekning er hafið af fyrirritun. Eyðing og uppfærsla endurnýtir lengd rafrænu línu sem var lesin, eyðing skilgreinir aðeins lykl og spássmáladalka; endurgreip vísun eyðingar notar aðeins `IndexSpec::key_of` til að mynda lykil, þannig að `INCLUDE` dálkar þurfa ekki að koma inn í eyðingsprógen.
- `TableStore::prepare_backfill`: myndi endurnýtanlegt vísunarsnið fyrir vísunarskilgreiningu í rafrénni ferli, til endurnýtingar í DDL fyllingu línu fyrir línu.
- `encode_row`, `decode_row`: Línu v2 kóðun og aðkóðun; hleðsla er merkleyst, `decode_row` endurreiknar CRC32 á rafrænu hleðslu samkvæmt TiKV reglum.

### Atburðar

- `SqlTxn::begin_mock`, `begin_tikv`: stofna atburði, `SqlTxnCfg` tilgreinir einangrunarstig, samhliða ham, `txn_source` og tímaþrýsting. `begin_mock` er aðeins samsettur þegar `mock` eiginleiki er virkjaður; framleiðslusamsetning inniheldur sjálfgefið ekki hermunarþjónustu innan ferlis.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punktlesur skoðar fyrst yfirlagið, les síðan spjaldmynd í TiKV; `batch_get` sendir aðeins lykla sem ekki treifa yfir yfirlagið í eina lotulesu á spjaldmynd; lotusnið skunnunar les og sameinar staðbundin skrif, staðbundin eyðing mun ekki valda því að niðurstaða sé minni en `limit`; bilskunnun eftir ræðustreymisrit kemur aftur með óstytt.
- `SqlTxn::lock_key_li`, `get_for_update`: lóka samkvæmt `LockStrength` og `LockWait`; `NoWait` kemur aftur með `55P03`, `SkipLocked` sleppir ósamlíkum lyklum.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: undiratriðaskrif og tilkynningarsafn; grunndýpt skráir ekki afturköllunargögn yfirlaga, `RELEASE` og `ROLLBACK TO` fjarlægja beint undiratriðagögn og sameina með móðurlagi, engin afritun hvers lykla.
- `SqlTxn::flush_chunk`: Virkjar streymishreinsun aðeins þegar engin neikvæð læsingu er í gildi og engir varðpunktur eru til staðar; eftir hreinsun er `ROLLBACK TO SAVEPOINT` hafnað.
- `SqlTxn::commit`, `rollback`: Fyrir lögðun er SSI-skýrsla framkvæmd; við afturköllun eru öll lásun gefin tafarlaust upp. Í raunverulegu TiKV er `RcCheckTs` við `start_ts` notað til að finna samþróaða lögðun í einu skrefi, án þess að sækja um frekari PD-tíma; hermi
- `SqlTxn::attach_schema_validator`: Festir inn staðbundna leiguviðurlagstaðfestingu hnúts; þegar leigan er gild og útgáfan samsvarar, sleppir skráring kataloglesti, en þegar hún er útrúin eða útgáfan ósamræmist, fellur aftur í trúverðuga katalogfjörðuleiðir.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Skráir `UsageDelta` eftir dýpt vistunarpunkts (röðarbætur, vísitölubætur og fjöldi skrifaðra raða); `RELEASE` sameinar, `ROLLBACK TO` fjarlægir, og er aðeins tekið saman í `TxnOutcome.usage` við `COMMIT`.

### Staða og villur

- `IsolationLevel`：`ReadCommitted`、`RepeatableRead`、`Serializable`。
- `TxnStateTag`：`Idle`、`Active`、`Failed`；eftir mistök er aðeins heimilt að afturkalla, villukóði `25P02`。
- `Error::sqlstate`：`40001` röðunarmistök、`55P03` læsing ófáanleg、`57014` fyrirspurn rennur út、`25P04` viðskipti renna út、`25P03` frestur fyrir leysi innan viðskipta rennur út、`25006` aðeins-lestrarlag、`0A000` styður ekki；innbúin villur gagnagrunna og vísana nota eigið SQLSTATE og samræmast `to_pg_diag().sqlstate`。
