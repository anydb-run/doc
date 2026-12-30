# anydb_store

Складирање редова и рутовање трансакција у anydb-у.

Подаци о редовима кодирају се према TiKV Row Format v2 и прате CRC32 провером; `values` садржи оптерећење v2 без ознака (цели бројеви у најмањој ширини у малом ендијану, покретни зарез у 8-бајтном упоредивом кодовању, а текст и вектори као сирови бајтови), у складу са TiKV-овим `write_v2_as_datum`, док се бајт провере израчунавају према спецификацијама `encode_for_checksum` за `i64_le`, `u64_le` и `u32_le(len) || raw`. Провера се поново израчунава директно на сировом сегменту оптерећења; пројекција појединих колона не декодира нити копира незатражене колоне. При читању врши се пројекција према маски колона, а за недостајуће колоне аутоматски се узима `ColumnMeta::default_val`, па `ADD COLUMN DEFAULT <константа>` не захтева преписивање постојећих редова.

У режиму A сваки кључ за читање и писање заједничке табеле носи `_scope_id`, а интервали скенирања ограничени су на `[0x04 || scope, 0x04 || (scope + 1))`, тако да организације не могу међусобно читати туђе податке.

Ниво трансакција уједињено покреће песимистички, оптимистички и пиплајнски облик: закључавање појединачног кључа користи `WakeUpModeForceLock`, док пакетно закључавање више кључева користи `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` пресликавају се на заједничке браве TiKV 9, а `FOR UPDATE` / `FOR NO KEY UPDATE` на ексклузивне браве, при чему оба подржавају `NOWAIT` и `SKIP LOCKED`.

`READ COMMITTED` подразумевано укључује `RcCheckTs`: при сукобу врши се ограничено поновно покушавање у оквиру `TimeoutBudget`; при пагинацији скенирања цео поступак поново се покреће након ажурирања временске ознаке, како би се избегло да иста инструкција на различитим страницама види различите снимке стања.

`SAVEPOINT` на локалном преклопном слоју чува по дубини уписе, `NOTIFY` и јачину браве за сваки кључ; враћање поттрансакције ослобађа само редне браве додате на овом слоју. Када овај слој надогради спољашњу заједничку браву у ексклузивну, враћање је снижава назад на заједничку браву, док се спољашња брава не мења. Браве које треба ослободити уклањају се дупликати помоћу хеш-скупа, па је трошак враћања пропорционалан броју браве на овом слоју.

`SERIALIZABLE` користи `Mutation::Lock` за кључеве појединачног читања и проверу редова са верзијом `SYS_SSI_EPOCH` на нивоу табеле; приликом потврђивања одбацује конкурентне дисбалансе писања и враћа `40001`. И закључавање скупа читања и предписивање редова епохе носе `DoConstraintCheck`, како би се избегло да TiKV 9 прескочи проверу сукоба верзија. При директном позивању `SqlTxn::scan*` епоха се региструје према префиксу интервала: беззнаочни или јавни рукохвати главних кључева нису се бајтовски разликују од домена режима A, па се истовремено региструју и епоха без домена и кандидатски домен, како би се избегло да скенирање режима B пропусти фантомска читања на нивоу табеле. Епоха за исту табелу или домен чита се само једном.

## Употреба

Следећи пример укључује функцију `mock` и директно покреће интрапроцесни симулирани кластер:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Уписи остају у локалном преклопном слоју и у TiKV улазе тек приликом потврђивања.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Интерфејси

### Складирање редова

- `TableStore::new`: везује опис табеле и колону главног кључа, те проверава физички број табеле и домен режима A.
- `TableStore::row_key`, `row_range`: кључеви редова и интервали са доменом.
- `TableStore::get`, `batch_get`, `scan`: читају према маски колона, а недостајуће колоне допуњују подразумеваним вредностима из каталога; `batch_get` најпре проверава преклопни слој трансакција, док се преостали кључеви спајају у једно пакетно читање снимка стања, за потребе враћања на табелу у `BatchPointGet` и `IndexLookUp`.
- `TableStore::scan_index`: скенира секундарне индексе; у режиму `SERIALIZABLE` истовремено региструје верзију предиката на нивоу табеле. Интервали кључева претварају крајње тачке `Included` / `Excluded` у полускенирајуће границе.
- `TableStore::put_row`, `insert`, `update`, `delete`: уписи и одржавање секундарних индекса; `put_row` не одржава индексе; када `tier_policy` одбије упис, враћа `Error::ReadOnlyTier` (`25006`). `insert` прилаже `Assertion::NotExist` главном кључу и јединственим индексним кључевима који нису снижени на `NULL`, а предписивање одбија дупликате уписе. Брисање и ажурирање поново користе дужину раније прочитаног сировог реда; брисање декодира само кључ и колоне потребне за предикат; приликом брисања прекривајућег индекса кључ се конструише само помоћу `IndexSpec::key_of`, па колоне из `INCLUDE` не морају да уђу у пројекцију брисања.
- `TableStore::prepare_backfill`: генерише поновно употребљиве спецификације индекса за изградњу индекса уживо, које DDL по редовима може поново да користи при попуњавању.
- `encode_row`, `decode_row`: кодирање и декодирање Row v2; оптерећење се ослобађа ознака, а `decode_row` поново израчунава CRC32 на сировом оптерећењу према спецификацији TiKV-а.

### Трансакције

- `SqlTxn::begin_mock`, `begin_tikv`: креирају трансакцију, при чему `SqlTxnCfg` задаје ниво изолације, режим конкуренције, `txn_source` и буџет за време чекања. `begin_mock` компилира се само када је функција `mock` укључена; у производним изградњама интрапроцесни симулирани кластер подразумевано није укључен.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: појединачно читање најпре проверава преклопни слој, а затим чита снимак стања из TiKV-а; `batch_get` у пакетно читање снимка стања шаље само кључеве који нису пронађени у преклопном слоју; скенирање чита по страницама и спаја локалне уписе, при чему локално брисање не може смањити резултат испод `limit`; скенирање интервала након пиплајнског избрисавања није подржано.
- `SqlTxn::lock_key_li`, `get_for_update`: закључавају према `LockStrength` и `LockWait`; `NoWait` враћа `55P03`, а `SkipLocked` прескаче сукобљене кључеве.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: бафери уписе и обавештења поттрансакција; основна дубина не бележи одозго преклопљене евиденције поништавања; `RELEASE` и `ROLLBACK TO` директно уклањају податке из евиденције поттрансакција и спајају их са матичним слојем, без клонирања за сваки кључ.
- `SqlTxn::flush_chunk`: Pipeline ispis omogućen je samo kada ne postoje pesimističke blokade niti tačke sačuvanja; nakon ispisa odbija se `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Pre commit-a izvršava se SSI validacija, rollback odmah oslobađa sve blokade. Stvarni TiKV koristi skup tačkastih čitanja `RcCheckTs` nad `start_ts`-om za jednokratno otkrivanje konkurentnih commit-ova, bez dodatnog zahteva za PD vremenskim žigom; simulator upituje lokalnu tabelu verzija.
- `SqlTxn::attach_schema_validator`: Povezuje lokalni dokaz iznajmljivanja čvora; kada je iznajmljivanje važeće i verzija usklađena, commit preskače čitanje kataloga, dok kod isteka ili neusklađenosti verzije se vraća na autoritativnu katalogsku barijeru provere.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Bilja se `UsageDelta` po dubini tačaka sačuvanja (bajtovi redova, bajtovi indeksa, broj napisanih redova); `RELEASE` spaja, `ROLLBACK TO` odbacuje, a sklapanje se vrši isključivo u `TxnOutcome.usage` kod `COMMIT`.

### Stanje i greške

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; nakon neuspeha dozvoljen je samo rollback, kod greške `25P02`.
- `Error::sqlstate`: `40001` neuspeh serializacije, `55P03` blokada nedostupna, `57014` istek vremena izraza, `25P04` istek vremena transakcije, `25P03` istek neaktivnosti u transakciji, `25006` read-only sloj, `0A000` nije podržano; obuhvaćene katalogske i indeksne greške zadržavaju sopstveni SQLSTATE i usklađene su sa `to_pg_diag().sqlstate`.
