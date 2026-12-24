# anydb_store

Stôr rhwyd a rhwydirio gweithrediadau mewn anydb.

Mae data rhwyd yn cael ei godio yn ôl TiKV Row Format v2 gyda chynnydd CRC32; mewn `values` mae llwyth v2 heb labelo (cyfanrifau yn y lled minimwm mewn lôn bach, manwl gyferiol yn codiad 8 byted cymharadwy, testun a fectorau yn bythau gwrthrychol), yn cydlyn â `write_v2_as_datum` TiKV, a rhoddir y bythau gwiriad yn ôl safon `i64_le`, `u64_le`, `u32_le(len) || raw` `encode_for_checksum`. Cyfrifir y gwiriad trwy ail-ghyfrifo ar y gwrthrychol llwyth arferol; nid yw prosiectio colofnau rhannol yn dadcodio na chopïo colofnau heb eu gofyn. Ar ddarlleniad, prosiectir yn ôl mesc colofn, a dyma colofnau coll yn cymryd `ColumnMeta::default_val` yn awtomatig, felly nid oes angen ail-ysgrifennu rhwydau preswyl ar `ADD COLUMN DEFAULT <cysonyn>`.

Mae pob allwedd darllen a chlymedd mewn rhwydau cydffarw Mode A yn cario `_scope_id`, a chyfyngir ystod darllen yn `[0x04 || scope, 0x04 || (scope + 1))`; nid yw darlleniadau croes yn digwydd rhwng grwpiau.

Mae haen gweithrediadau yn gyrru'r tri siâp—byrrfynol, optifemg, a phipelin—yn unedig: mae clo pwynt allwedd unigol yn defnyddio `WakeUpModeForceLock`, a mae clo llwyth allweddau lluosog yn defnyddio `WakeUpModeNormal`; mae `FOR SHARE` / `FOR KEY SHARE` yn mapio i glo cydffarw TiKV 9, a `FOR UPDATE` / `FOR NO KEY UPDATE` yn mapio i glo arbenigol, a chynnull `NOWAIT` a `SKIP LOCKED` ar y ddau.

Mae `RcCheckTs` yn cael ei agor yn arferol ar `READ COMMITTED`: mae gwrthdrawod yn ailbrawfio'n gyfyngedig o fewn `TimeoutBudget`; mae darlleniad tudalen yn ailagor y darlleniad cyfan wrth adnewyddu'r marc amser, gan osgoi i'r un mynegiad weld sbaenweddau gwahanol rhwng tudalennau.

Mae `SAVEPOINT` yn cadw ysgrifennau, `NOTIFY` a chryfder clo pob allwedd yn y haen adran lleol yn ôl uchder; nid yw taro'n ôl yr is-geithrediad ond yn rhyddhau cloeon rhwyd newydd yr haen hon; pan ddatblyga'r haen hon glo cydffarw allanol i glo arbenigol, mae taro'n ôl yn lleihau'n ôl i glo cydffarw, gyda chlo allanol yn aros heb newid. Defnyddir set hash i ddileu cloeon i'w rhyddhau, a cost taro'n ôl yn gyfradd â nifer cloeon yr haen hon.

Mae `SERIALIZABLE` yn gwrthod gweithrediadau croes-ddatblygu ysgrifennu gyfoes ac yn dychwelyd `40001` trwy gwirio `Mutation::Lock` allweddau darllen pwynt a llinell fersiwn `SYS_SSI_EPOCH` ar lefel y taflun ar gomiwneiddio. Mae cloeon set darllen a chofnodion cyfnod yr haen yn cario `DoConstraintCheck` i osgoi i TiKV 9 anghofio gwirio gwrthdrawod fersiwn. Ar glwyfio uniongyrchol `SqlTxn::scan*`, cofnodir cyfnod yn ôl allwedd ystod: nid yw allweddau penparod anarwydd neu adolygiad cyffredin a hymadrodd Mode A yn cael eu gwahaniaethu ar y lefel byth, felly cofnodir cyfnod heb ymadrodd a chyfnod ymadrodd arfaethedig ar yr un pryd, gan roi atal i darlleniad Mode B golli darlleniad ffantasm ar lefel y taflun. Dim ond unwaith y darllennir cyfnod yr un taflun neu ymadrodd.

## Defnyddio

Mae'r enghreifftiau canlynol yn galluogi'r nodwedd `mock`, gan gyrru clustd arbrofol fewn-gynlluniad yn uniongyrchol:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Mae ysgrifennau yn aros yn y haen adran lleol; dim ond ar gomiwneiddio maent yn myned i TiKV.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Rhyngwyneb

### Stôr Rhwyd

- `TableStore::new`: cynnys taflun a cholofn allwedd bennaf, a gwydnau cyflenwi'r rhif taflun ffisegol a hymadrodd Mode A.
- `TableStore::row_key`, `row_range`: allwedd a hylledd rhwyd gyda hymadrodd.
- `TableStore::get`, `batch_get`, `scan`: darllen yn ôl mesc colofn, gyda gwerthoedd rhagorol yn cael eu cymhwyso o'r catellog i golofnau coll; `batch_get` yn chwilio haen adran gweithrediadau yn gyntaf, ac mae allweddau eraill yn cael eu cyfuno'n ddarllen sbaen batch un, ar gyfer `BatchPointGet` a `IndexLookUp` i ddychwelyd at y taflun.
- `TableStore::scan_index`: darlleniad arddallun eilradd; o dan `SERIALIZABLE`, cofnodir fersiwn perybydd taflun ar yr un pryd. Mae ystod allwedd yn troi pennoedd `Included` / `Excluded` yn ffiniau darlleniad hanner-agored.
- `TableStore::put_row`, `insert`, `update`, `delete`: ysgrifennu a chadw arddallun eilradd; nid yw `put_row` yn cadw arddallun eilradd; mae `tier_policy` yn gwrthod ysgrifennu trwy dychwelyd `Error::ReadOnlyTier` (`25006`). Mae `insert` yn ychwanegu `Assertion::NotExist` i'r allwedd rhwyd bennaf a allweddau unigol arddallun eilradd heb eu gwaharddod i `NULL`; mae ail-ychwanegu yn cael ei wrthod gan y cofnod arall. Mae dileu a chadw'n ôl yn defnyddio hyd rhwyd arferol sydd wedi'i darllen; mae dileu dim ond yn dadcodio'r allwedd a cholofnau sydd eu hangen ar y perybydd; mae dileu arddallun eilradd yn defnyddio `IndexSpec::key_of` i adeiladu'r allwedd yn unig, felly nid oes angen i golofnau `INCLUDE` gynnig i'r prosiectiad dileu.
- `TableStore::prepare_backfill`: creu arddallun eilradd gweithredol o arddallun eilradd gweithredol, ar gyfer DDL i'w addefnyddio rhwyd wrth ryd.
- `encode_row`, `decode_row`: codio a dadgodi Row v2; mae'r llwyth heb labelo, a `decode_row` yn ailgyfrifo CRC32 ar y llwyth gwrthrychol yn ôl safon TiKV.

### Gweithrediadau

- `SqlTxn::begin_mock`, `begin_tikv`: creu gweithrediad; mae `SqlTxnCfg` yn penodi lefel arwahan, modd cyfoes, `txn_source` a gyllideb amseredau. Dim ond pan fydd y nodwedd `mock` wedi'i galluogi y caiff `begin_mock` ei chompilo; nid yw adeiladau cynhyrchu yn gyfarchol yn gyrru clustd arbrofol fewn-gynlluniad.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: mae darllen pwynt yn chwilio'r haen adran yn gyntaf, yna'n darllen sbaen TiKV; nid yw `batch_get` ond yn anfon allweddau heb eu hollan yn y haen adran i ddarllen sbaen batch; mae darlleniad tudalen yn darllen ac yn cyfuno ysgrifennau lleol, nid yw dileu lleol yn gwneud canlyniadau lai na `limit`; nid yw darlleniad ystod ar ôl gollwng pipelin yn cael ei gefnoga.
- `SqlTxn::lock_key_li`, `get_for_update`: cloi yn ôl `LockStrength` a `LockWait`; mae `NoWait` yn dychwelyd `55P03`, a `SkipLocked` yn sipo allweddau gwrthdro.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: bfffer ysgrifennu a hysbysu is-geithrediad; nid yw uchder sylfaenol yn cofnodi log atgan haen uwch, mae `RELEASE` a `ROLLBACK TO` yn symud log is-geithrediad i fyny yn uniongyrchol i'r haen rhiant, heb gopïo pob allwedd.
- `SqlTxn::flush_chunk`: Dim ond pan nad oes clo pesimistaidd na phwynt cadw y gellir galluogi blwshio liflin; ar ôl blwshio, gwrthodir `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Cyn cyflwyno, cyflawnir prawf SSI; wrth ddychwelyd, rhyddheir pob clo ar unwaith. Mewn TiKV go iawn, defnyddir casgliad darllen pwynt `RcCheckTs` ar `start_ts` i ganfod cyflwyniadau cydamserol mewn un tro, heb ofyn am ddyddiadur amser PD ychwanegol; mae'r efelychydd yn ymholi'r tabl fersiynau lleol.
- `SqlTxn::attach_schema_validator`: Cysylltir tystiolaeth rhent lleol y nod; os yw'r rhent yn ddilys ac mae'r fersiynau'n cyfateb, mae'r cyflwyniad yn neidio dros ddarllen y catalog; os yw wedi dod i ben neu os nad yw'r fersiynau'n cyfateb, dychweliad i'r prawf catalog awdurdodol.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Cofnodir `UsageDelta` (bytiau rhes, bytiau mynegai, nifer y rhesau a ysgrifennodd) yn ôl dyfnder y pwynt cadw; cyfunir â `RELEASE`, caiff `ROLLBACK TO` ei daflu, dim ond y gellir ei grynhoi yn `TxnOutcome.usage` y `COMMIT`.

### Cyflwr a chamgymeriadau

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`：`Idle`, `Active`, `Failed`; ar ôl methu, dim ond ail-ddadlawni sydd yn cael ei ganiatáu; cod gwall `25P02`.
- `Error::sqlstate`：`40001` methiawn seriali, `55P03` clawr ddim ar gael, `57014` trothwy amser y hysbysiad, `25P04` trothwy amser y traffn, `25P03` trothwy amser anweithredol o fewn traffn, `25006` haen unig ddarllen, `0A000` heb ei gefnogi; mae gwallau catelogaeth a mynegynnau sydd wedi'u ffwrâio yn defnyddio eu SQLSTATE eu hunain, ac yn gyson â `to_pg_diag().sqlstate`.
