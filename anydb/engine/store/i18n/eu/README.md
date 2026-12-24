# anydb_store

`anydb`-ren errenkada-biltegiratzea eta transakzioen bideratzea.

Errenkada-datuak TiKV Row Format v2 bidez kodetzen dira eta CRC32 egiaztapena daramate; `values` barruan etiketak kendutako v2 zama erabilgarria dago (osokoak gutxieneko zabalerako little-endian, flotagarriak 8 byteko kode konparagarri bidez, testua zein bektoreak jatorrizko byte gisa), TiKV-ko `write_v2_as_datum`-arekin bat etorriz; egiaztapen-byteak, berriz, `encode_for_checksum`-eko `i64_le`, `u64_le` eta `u32_le(len) || raw` arauaren arabera kalkulatzen dira. Egiaztapena zuzenean birkalkulatzen da jatorrizko zama-zatiaren gainean; zutabe-proiekzio partialek ez dute deskodetzen edo kopiatzen eskatu gabeko zutabeak. Irakurtzean, zutabe-maskaren arabera egiten da proiekzioa, eta falta diren zutabeetarako automatikoki `ColumnMeta::default_val` hartzen da; beraz, `ADD COLUMN DEFAULT <konstantea>`-k ez du lehendik dauden errenkadak berridatzi behar.

A moduko partekatutako taulen irakurketa- eta idazketa-gako bakoitzak `_scope_id` darama; eskaneatze-tartea `[0x04 || scope, 0x04 || (scope + 1))` tartean mugatzen da, eta erakundeek ez dute besteen datuak nahasik irakurri.

Transakzio-geruzak hiru modu bateratuak bultzatzen ditu: pentsatiboa, optimista eta lerro-pista. Gako bakarreko puntu-blokeoak `WakeUpModeForceLock` erabiltzen du, eta gako anitzeko talde-blokeoak `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` TiKV 9-ko blokeo partekatuetara mapatzen dira, eta `FOR UPDATE` / `FOR NO KEY UPDATE` esklusiboei; bi multzoek `NOWAIT` eta `SKIP LOCKED` onartzen dituzte.

`READ COMMITTED`-ek `RcCheckTs` aktibatzen du lehenetsiz: talkak `TimeoutBudget` barruan mugatutako berrsaio egiten ditu; orrialdekatutako eskaneatzeak hasiera-hasieratik berrabiarazten du timestamp-a freskatzean, adierazpen berek orrialdeen zehar snapshot desberdinak ikusi ez ditzaten.

`SAVEPOINT`-ek, bertako geruza gainjartzailean, sakoneraren arabera gordetzen ditu idazketak, `NOTIFY` mehatxuak eta gako bakoitzaren blokeo-indarra; azpitransakzio bat atzera botatzean, geruza horretan gehitutako errenkada-blokeoak bakarrik askatzen dira. Geruza honek kanpoko geruzako blokeo partekatua esklusibo batera igo eta atzera botatzen denean, blokeo partekatura jaisten da, kanpoko blokeoa aldatu gabe geratuz. Askatu beharreko blokeoak hash-multzo bidez desduplicatzen dira; atzera-botatzeko kostua geruza horretako blokeo-kopuruarekin proportzionala da。

`SERIALIZABLE`-k, puntu-bidezko irakurketetako `Mutation::Lock` bidez eta taula-mailako `SYS_SSI_EPOCH` bertsio-errenkadaren egiaztapenaren bidez, konmitatzean idazketa-desbideratze konkurrentea baztertzen du eta `40001` itzultzen du. Irakurketa-multzoaren blokeoak eta era-errenkadaren aurrealduak `DoConstraintCheck` daramate, TiKV 9-ek bertsio-tolaketen egiaztapena saltatzea saihesteko. `SqlTxn::scan*` zuzenean deitzean, tarteko prefijoen arabera erregistratzen da era-lerroa: balio gabeko edo kudeatzaile partekatuaren giltza nagusiak eta A moduko esparruak ezin dira byte-mailan bereizi; beraz, esparrurik gabeko eta esparru-kandidatu bakoitzeko era-lerroak aldi berean erregistratzen dira, B moduko eskaneatzeek taula-mailako irakurketa ilusorioak ez galtzeko. Taula edo esparru bereko era-lerroa behin baino ez da irakurtzen.

## Erabilera

Hurrengo adibideak `mock` ezaugarria aktibatzen du, prozesu barruko kluster simulatua zuzenean bultzatzeko:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Idazketak bertako geruza gainjartzailean geratzen dira; konmitatzean bakarrik sartzen dira TiKV-n.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfazeak

### Errenkada-biltegiratzea

- `TableStore::new`: taularen deskribapena eta giltza nagusiko zutabeak lotzen ditu; taula fisikoaren zenbakia eta A moduko esparrua egiaztatzen ditu.
- `TableStore::row_key` eta `row_range`: esparruarekin doazen errenkada-gakoak eta tartea.
- `TableStore::get`, `batch_get` eta `scan`: zutabe-maskaren arabera irakurtzen dute, eta falta diren zutabeetarako katalogoko balio lehenetsia gehitzen du; `batch_get`-ek lehenik transakzio-geruza gainjartzailea kontsultatzen du, eta gainerako gakoak snapshot baten bidezko irakurketa partekatuko batean bateratzen ditu, `BatchPointGet` eta `IndexLookUp`-ek taulara itzultzean erabiltzeko.
- `TableStore::scan_index`: bigarren mailako indizeak eskaneatzen ditu; `SERIALIZABLE` moduan, taula-mailako predikatuaren bertsioa ere erregistratzen du aldi berean. Gako-tarteek `Included` / `Excluded` muturrak eskaneatze-muga erdikirotara bihurtzen ditu.
- `TableStore::put_row`, `insert`, `update` eta `delete`: idazketak eta bigarren mailako indizeen mantentzea; `put_row`-ek ez ditu indizeak mantentzen; `tier_policy`-k idazketak baztertzen dituenean, `Error::ReadOnlyTier` (`25006`) itzultzen du. `insert`-k `Assertion::NotExist` gehitzen die giltza nagusiko errenkadari eta `NULL` ez den maila beherakoko indizeetako giltzei; sarrera bikoitzak aurreidazkerek baztertzen ditu. Ezabatzean eta eguneratzean, irakurritako jatorrizko errenkadaren luzera berrerabiltzen da; ezabatzean, gakoa eta predikatuak behar dituen zutabeak baino ez dira deskodetzen; indize estaltzailea ezabatzean, `IndexSpec::key_of` bidez bakarrik eraikitzen da gakoa; beraz, `INCLUDE` zutabeak ez dira ezabatze-proiekzioan sartu behar.
- `TableStore::prepare_backfill`: lineako indizeen eraikuntzarako berrerabilgarriak diren indize-espezifikazioak sortzen ditu, DDL-ek atzera-betetzean errenkada bakoitzean berrerabil ditzan.
- `encode_row` eta `decode_row`: Row v2-ren kodetzea eta deskodetzea; zamaren etiketak kentzen ditu, eta `decode_row`-k jatorrizko zamaren CRC32 birkalkulatzen du TiKV-ren arauen arabera.

### Transakzioak

- `SqlTxn::begin_mock` eta `begin_tikv`: transakzio bat sortzen du; `SqlTxnCfg`-k isolamendu-maila, konkurrentzia-modua, `txn_source` eta denboramuga adierazten ditu. `begin_mock` `mock` ezaugarria aktibatuta dagoenean soilik konpilatzen da; ekoizpeneko konpilazioek, lehenetsiz, ez dute prozesu barruko kluster simulaturik sartzen.
- `SqlTxn::get`, `batch_get`, `scan`, `put` eta `delete`: puntu-bidezko irakurketak lehenik geruza gainjartzailea kontsultatzen dute, eta gero TiKV-ren snapshot-a; `batch_get`-k geruza gainjartzailean ez dauden gakoak soilik bidaltzen ditu snapshot baten bidezko irakurketa partekatu batera; eskaneatzeak orrialdeka irakurtzen ditu datuak eta bertako idazketak bateratzen ditu; bertako ezabatzeek ez dute emaitzak `limit`-etik behera uzten; lerro-pistako idazketa freskaduraren ondorengo tarteko eskaneatzeak ez dago onartuta.
- `SqlTxn::lock_key_li` eta `get_for_update`: blokeoak jartzen dituzte `LockStrength` eta `LockWait` araberako; `NoWait`-k `55P03` itzultzen du, eta `SkipLocked`-k talkadun gakoak saltatzen ditu.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint` eta `notify`: azpitransakzioetako idazketak eta mehatxuak buferatzen ditu; sakoneraren oinarriak ez ditu geruza gainjartzaileetako atzera-bote-egunerokoak gordetzen; `RELEASE` eta `ROLLBACK TO` azpitransakzioetako egunetxiki zuzenean kentzen dituzte datuak eta guraso-geruzara txertatzen dituzte, gako bakoitza klonatu gabe.
- `SqlTxn::flush_chunk`: pipeline bidezko flush-a gaitu bakarrik blokeo pesimistarik eta savepointik ez dagoenean; flush egin ondoren `ROLLBACK TO SAVEPOINT` baztertu。
- `SqlTxn::commit`, `rollback`: commit egin aurretik SSI egiaztapena egiten du; rollback-ak berehala askatzen ditu kate guztiak. Benetako TiKV-k `start_ts`-ean dagoen `RcCheckTs` puntu-irakurketa multzoarekin behin bakarrik aurkitzen ditu commit konkurrenteak, jada ez du PD denbora-zigilu gehigarririk eskatzen; simulatzaileak tokiko bertsio-taula kontsultatzen du。
- `SqlTxn::attach_schema_validator`: nodoaren tokiko maileguaren froga atxikitzen du; mailegua baliozkoa eta bertsioa bat datorrenean, commit-ak katalogo-irakurketa saltatzen du; iraungita edo bertsioa bat ez datorrenean, katalogoaren hesi-egiaztapen autoritarioenera egiten du atzera。
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: savepoint sakoneraren arabera erregistratzen du `UsageDelta` (errenkada-byteak, indize-byteak, idatzitako errenkada-kopurua); `RELEASE`-n batu egiten dira, `ROLLBACK TO`-n baztertu, eta `COMMIT`-eko `TxnOutcome.usage`-n bakarrik tolesten dira。

### Egoera eta erroreak

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`。
- `TxnStateTag`: `Idle`, `Active`, `Failed`; huts egitean, rollback bakarrik onartzen da, errore-kodea `25P02`。
- `Error::sqlstate`: `40001` serializazio-hutsegitea, `55P03` blokeoa ez dago erabilgarri, `57014` sententzia-denboraz gainditzea, `25P04` transakzio-denboraz gainditzea, `25P03` transakzio barruko tarte-denboraz gainditzea, `25006` irakurketa-soileko geruza, `0A000` ez onartua; bildutako katalogo- eta indize-erroreek beren SQLSTATE propioa mantentzen dute, eta `to_pg_diag().sqlstate`-rekin bat datoz。
