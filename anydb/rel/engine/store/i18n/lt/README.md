# anydb_store

anydb eilučių saugojimas ir transakcijų maršrutizavimas.

Eilučių duomenys koduojami pagal TiKV Row Format v2 ir pridedamas CRC32 patikrinimas; `values` viduje – be žymų v2 naudingasis krūva (sveikieji skaičiai – mažiausio pločio mažojo pabaigos formatu, slankiojo kablelio – 8 baitų palyginamais kodavimu, tekstas ir vektoriai – neapdorotais baitais), atitinkantis TiKV `write_v2_as_datum`, o patikrinimo baitai skaičiuojami pagal `encode_for_checksum` taisykles `i64_le`, `u64_le`, `u32_le(len) || raw`. Patikrinimas iš naujo apskaičiuojamas tiesiogiai iš neapdoroto krūvos fragmento; dalinis stulpelių projektavimas neatkoduoja ir nekopijuoja neprašomų stulpelių. Skaitymo metu projektavimas atliekamas pagal stulpelių kaukę, trūkstamiems stulpeliams automatiškai taikomas `ColumnMeta::default_val`, todėl `ADD COLUMN DEFAULT <konstanta>` nereikia perrašyti esamų eilučių.

A režimo bendro naudojimo lentelėse kiekvienas skaitymo ir rašymo raktas nešioja `_scope_id`, o skenavimo intervalas ribojamas intervalu `[0x04 || scope, 0x04 || (scope + 1))`, todėl organizacijos tarpusavyje nebeskaito.

Transakcijų sluoksnis vienodai valdo pesimistinę, optimistinę ir konvejerinę formas: vieno rakto taškiniam užraktui naudojamas `WakeUpModeForceLock`, o daugelio rakto partiniams užraktams – `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` atitinka TiKV 9 bendro naudojimo užraktus, `FOR UPDATE` / `FOR NO KEY UPDATE` – išskirtinius užraktus, abu palaiko `NOWAIT` ir `SKIP LOCKED`.

`READ COMMITTED` pagal nutylėjimą įjungia `RcCheckTs`: konfliktai per `TimeoutBudget` atliekama ribota pakartoti; puslapiuojant skenavimą, atnaujinant laiko žymą, visas skenavimas pradedamas iš naujo, kad tas pats sakinys skirtinguose puslapiuose nematytų skirtingų momentinių vaizdų.

`SAVEPOINT` vietiniame papildomame sluoksnyje pagal gylį išsaugo įrašymus, `NOTIFY` ir kiekvieno rakto užrakto stiprumą; atšaukiant subtransakciją atlaisvinami tik šio sluoksnio naujai pridėti eilučių užraktai; kai šis sluoksnis atnaujina išorinio sluoksnio bendro naudojimo užraktą iki išskirtinio, atšaukimas jį vėl nuleidžia iki bendro naudojimo užrakto, o išorinis užraktas lieka nepakitęs. Atlaisvinami užraktai deduplikuojami maišos rinkiniu, todėl atšaukimo sąnaudos proporcingos šio sluoksnio užraktų skaičiui.

`SERIALIZABLE` naudojamas taškinių skaitymo raktų `Mutation::Lock` ir lentelės lygio `SYS_SSI_EPOCH` versijų eilučių patikrinimą; patvirtinant atmetami konkurentiški rašymo poslinkiai ir grąžinama `40001`. Skaitymo rinkinio užraktas ir epochos eilutės išankstinis įrašymas abu turi `DoConstraintCheck`, kad TiKV 9 nepraleistų versijų konfliktų patikros. Tiesiogiai kviečiant `SqlTxn::scan*`, epocha registruojama pagal intervalo priešdėlę: be žymos arba bendro naudojimo rankenos pagrindiniai rakčiai ir A režimo mastas baitų lygiu neatskiri, todėl vienu metu registruojamos ir be masto, ir galimos masto epochos, kad B režimo skenavimas nepraleistų lentelės lygio fantominių skaitymų. Tos pačios lentelės ar masto epocha skaitoma tik vieną kartą.

## Naudojimas

Žemiau pateiktuose pavyzdžiuose įjungiamas `mock` bruožas ir tiesiogiai valdomas procese įdiegtas imituojamas klasteris:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Įrašai lieka vietiniame papildomame sluoksnyje ir į TiKV patenka tik atliekant patvirtinimą.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Sąsajos

### Eilučių saugojimas

- `TableStore::new`: susieja lentelės aprašą ir pagrindinio rakto stulpelį, patikrina fizinį lentelės numerį ir A režimo mastą.
- `TableStore::row_key`, `row_range`: su mastu apibrėžti eilučių raktai ir intervalai.
- `TableStore::get`, `batch_get`, `scan`: skaito pagal stulpelių kaukę, trūkstamiems stulpeliams prideda katalogo numatytąsias reikšmes; `batch_get` pirmiausia tikrina transakcijų papildomą sluoksnį, o likusius raktus sujungia į vieną momentinio vaizdo partinį skaitymą, skirtą `BatchPointGet` ir `IndexLookUp` lentelės atgaliniam susiejimui.
- `TableStore::scan_index`: skenuoja antrinius indeksus; `SERIALIZABLE` režimu taip pat registruoja lentelės lygio predikatų versijas. Rakto intervalas `Included` / `Excluded` galines reikšmes paverčia pusiau atviro skenavimo ribomis.
- `TableStore::put_row`, `insert`, `update`, `delete`: įrašymas ir antrinių indeksų priežiūra; `put_row` indeksų neprižiūri; kai `tier_policy` atmeta rašymą, grąžinama `Error::ReadOnlyTier` (`25006`). `insert` prie pagrindinio eilutės rakto ir nenuvertintų `NULL` unikalumo indekso raktų prideda `Assertion::NotExist`, pakartotinis įterpimas atmetamas išankstinio įrašymo metu. Trynimas ir atnaujinimas naudoja jau perskaitytą pradinę eilutės ilgį; trynimas atkoduoja tik rakto ir predikato reikalingus stulpelius; viršijamojo indekso trynimas rakto konstravimui naudoja tik `IndexSpec::key_of`, todėl `INCLUDE` stulpeliai neturi patekti į trynimo projektavimą.
- `TableStore::prepare_backfill`: sukuria pakartotinai panaudojamus indekso specifikacijas internetiniam indekso kūrimui, kad DDL atgalinis pildymas jas galėtų naudoti eilutė po eilutės.
- `encode_row`, `decode_row`: Row v2 kodavimas ir atkodavimas; krūvos žymos pašalinamos, o `decode_row` pagal TiKV specifikaciją iš naujo apskaičiuoja CRC32 neapdorotai krūvai.

### Transakcijos

- `SqlTxn::begin_mock`, `begin_tikv`: sukuria transakciją; `SqlTxnCfg` nurodo izoliacijos lygį, konkurencijos režimą, `txn_source` ir laiko limitą. `begin_mock` kompiliuojamas tik įjungus `mock` bruožą; gamybinėje konfigūracijoje procese įdiegtas imituojamas klasteris pagal nutylėjimą neįtraukiamas.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: taškinis skaitymas pirmiausia tikrina papildomą sluoksnį, tada skaito TiKV momentinį vaizdą; `batch_get` tik tuos raktus, kurie nepataikė į papildomą sluoksnį, siunčia į vieną partinį momentinio vaizdo skaitymą; skenavimas puslapiuojamai skaito ir sujungia vietinius įrašymus, vietinis trynimas negali sumažinti rezultatų sk
- `SqlTxn::lock_key_li`, `get_for_update`: pagal `LockStrength` ir `LockWait` užrakina; `NoWait` grąžina `55P03`, `SkipLocked` praleidžia konfliuojančius raktus.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: subtransactionų užrašymas ir pranešimų buferizavimas; bazinis gylis neįrašo persluoksniuotų viršutinių sluoksnių anulavimo žurnalų, `RELEASE` ir `ROLLBACK TO` tiesiogiai iškelia iš subtransactionų žurnalo ir sujungia su tėviniu žurnalu, neklonuoja kiekvieno rakto.
- `SqlTxn::flush_chunk`: tik tada, kai nėra pesimistinių užratų ir nėra saugos taškų, įjungiamas konvėjo išvalymas; po išvalymo atmetamas `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: prieš įkėlimą atliekamas SSI validavimas, atšaukiant iškart laisvinami visi užratai. Tikrasis TiKV per `start_ts` lygmenį taikant `RcCheckTs` taškinių skaitymų rinkinį vienu žingsniu aptinka lygiagrečius įkėlimus, nenaudodamas papildomų PD laiko žymų; simuliatorius kreipiasi į vietinę versijų lentelę.
- `SqlTxn::attach_schema_validator`: prisijungiamas mazgo vietinis leasas (nuomos įrodymas); kai leasas galioja ir versija atitinka, įkėlime praleidžiamas katalogo skaitymas, pasibaigus galiojimui arba versijai nesutapdant grįžtama prie autoritatinio katalogo barjero patikrinimo.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: pagal saugos taškų gylį registruojamas `UsageDelta` (eilučių baitai, indeksų baitai, įrašytų eilučių skaičius); `RELEASE` sujungia, `ROLLBACK TO` atmesta, susumavimas atliekamas tik `COMMIT` lauke `TxnOutcome.usage`.

### Būsena ir klaidos

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; po pralaimėjimo leidžiamas tik atšaukimas, klaidos kodas `25P02`.
- `Error::sqlstate`: `40001` serijavimo klaida, `55P03` užraktas nepasiekiamas, `57014` sakinio laiko viršijimas, `25P04` sandoros laiko viršijimas, `25P03` sandoros neaktyvumo laiko viršijimas, `25006` skaitymui tik skirtas sluoksnis, `0A000` nepalaikoma; supakuotos katalogo ir indeksų klaidos išlaiko savo SQLSTATE ir atitinka `to_pg_diag().sqlstate`.
