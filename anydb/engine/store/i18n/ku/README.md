# anydb_store

Qeydkirina rêzan û rêveberiya transaksiyonan ji bo anydb.

Daneyên rêzan bi TiKV Row Format v2 kodkirî ne û kontrola CRC32 lê hatiye zêdekirin; di nav `values` de barkêşeya v2 bê nîşan e (hejmarên tam bi firehiya herî kurt bi endiya biçûk, hejmarên livîn bi 8 byte kodkirina berhevbar, nivîs û vektor byte-an xav in), bi TiKV `write_v2_as_datum` re hevwate ye; byte-an kontrolê jî bi prensîba `i64_le`, `u64_le`, `u32_le(len) || raw` ya `encode_for_checksum` têne hesibandin. Kontrol rasterast li ser perçeya barkêşeya xav a nûve tê hesibandin; projeya beşî ya stûnan stûnên nepêwîst nanavêje yan nanake. Dema xwendinê bi maska stûnan projekirin tê kirin, stûnên winda bi awayê xweber `ColumnMeta::default_val` digirin; ji ber vê yekê `ADD COLUMN DEFAULT <nirxa sabî>` ji nû ve nivîsandina rêzên hevgirê ne hewlê.

Her klema xwendin-nivîsînê ya tabloyên parveyî yên Mode A bi `_scope_id` re ye; navbera skanê di nav `[0x04 || scope, 0x04 || (scope + 1))` de hatiye sînorkirin, di navbera rêyên korganîzasyonê de xwendina derbasbûyî tune ye.

Qata transaksiyonê sê şêweyên pesimîst, optimîst û pîpelyînê bi awayekî yekgirtî birêve dibin: qûlika xalê ya yek klema `WakeUpModeForceLock` bikar tîne, qûlika partê ya pir-klema `WakeUpModeNormal` bikar tîne; `FOR SHARE` / `FOR KEY SHARE` wek qûlika parveyî ya TiKV 9 tên nîşandan, `FOR UPDATE` / `FOR NO KEY UPDATE` wek qûlika veqetandî tên nîşandan, her du jî `NOWAIT` û `SKIP LOCKED` piştgirî dikin.

`READ COMMITTED` bi awayekî xweber `RcCheckTs` vedigire: lişandî di nav `TimeoutBudget` de nûdixêrîna bi sînor dike; skana rûpelkirî dema nûvekirina nîşana demê tevahî skanê ji nû ve dikeve, ji bo ku emdîtina wêneyên cuda di navbera rûpelên heman daxuyaniyê de bê astengkirin.

`SAVEPOINT` di qata li-serê ya herêmî de bi kûrahî nivîsîn, `NOTIFY` û hêza qûlikê ya her klema diparêze; vegerandina jê-transaksiyonê tenê qûlikên rêzên nûzêdekirî yên vê qatê berdan dike; dema vê qatê qûlika parveyî ya derve bilind dike dibe qûlika veqetandî, vegerandin dakeve vegerî qûlika parveyî, qûlika derve li cihê xwe dimîne. Qûlikên bêberdan bi komê haşê tên cudakirin, lûtika vegerandinê bi hejmara qûlikên vê qatê re rasterast girêdayî ye.

`SERIALIZABLE` bi `Mutation::Lock` ya klema xwendina xalê û lêkolîna rêza wersiyona `SYS_SSI_EPOCH` ya asteya tabloyê, dema bicihkirinê terxîva nivîsînê ya hevparê red dike û `40001` vedigerîne. Qûlika koma xwendinê û pêş-nivîsîna rêza cîrê her du bi `DoConstraintCheck` re ne, ji bo astengkirina derbasbûna kontrola lişandina wersiyonê ya TiKV 9. Dema rasterast `SqlTxn::scan*` tê xwestin, cîr bi pirsîxê navberê re tê qeydkirin: serekeya bê nîşan an destgira lihevhatî û bersîna Mode A di byte-an de ji hev nayên cudakirin; ji ber vê yekê her du cîrên bê bersîn û bersîna nûner tên qeydkirin, ji bo astengkirina windabûna xwendina xuyayî ya asteya tabloyê di skana Mode B de. Cîrê heman tabloyê an bersînê tenê carekê tê xwendin.

## Bikaranîn

Mînakên jêr taybetmendiya `mock` vedigire û rasterast kûlîstê modelkirî ya nav pêvajoyê birêve dibin:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Nivîsîn di qata li-serê ya herêmî de dimîne, tenê dema bicihkirinê dikeve TiKV.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Rûber

### Qeydkirina Rêzan

- `TableStore::new`: girêdana nîqaşa tabloyê û stûna sereke, lêkolîna hejmara tabloya fîzîkî û bersîna Mode A.
- `TableStore::row_key`, `row_range`: klema rêza bi bersîn û navber.
- `TableStore::get`, `batch_get`, `scan`: xwendin bi maska stûnan, stûnên winda bi nirxên xwezeyî yên katalogê tên tûrkirin; `batch_get` berî tiştekî qata li-serê ya transaksiyonê lê dike, klema mayî li hev tên komkirin wek yek xwendina partê ya wêneyê, ji bo bikaranîna `BatchPointGet` û `IndexLookUp` a vegerana tabloyê.
- `TableStore::scan_index`: skana îndeksa duyemîn; di bin `SERIALIZABLE` de li hemberî wersiyona îfadeya asteya tabloyê qeyd dike. Navbera klem sînorên `Included` / `Excluded` vediguhêze sînorên skana nîvek-vekirî.
- `TableStore::put_row`, `insert`, `update`, `delete`: nivîsîn û parastina îndeksa duyemîn; `put_row` îndeksên diparêze; dema `tier_policy` nivîsînê red dike `Error::ReadOnlyTier` (`25006`) vedigerîne. `insert` ji bo klema serekeya rêzê û klema îndeksa yekta ya `NULL` ne-asteng `Assertion::NotExist` lê zêde dike; vegerandina dûbar dorpêçê red dike. Jêbirin û nûvekirin dirêjahiya xav a rêza hatî xwendinê ji nû ve bikar tîne; jêbirin tenê klem û stûnên ji bo îfadeyê pêwîst dikeve navber; jêbirina îndeksa dorhêl tenê bi `IndexSpec::key_of` klema çê dike, ji ber vê yekê stûnên `INCLUDE` nikarin di projeya jêbirinê de bin.
- `TableStore::prepare_backfill`: ji bo çêkirina îndeksa serhêlê nûma îspêkên îndeksa ji nû ve bikarhênî derdixe, ji bo vegerandina DDL rêz bi rêz.
- `encode_row`, `decode_row`: kodkirin û vekodkirina Row v2; barkêşe bê nîşan e, `decode_row` li gorî prensîba TiKV li ser barkêşeya xav CRC32 nûve dihesibîne.

### Transaksiyon

- `SqlTxn::begin_mock`, `begin_tikv`: çêkirina transaksiyonê; `SqlTxnCfg` asteya veqetandinê, şêweya hevparbûnê, `txn_source` û budjeya demê diyar dike. `begin_mock` tenê dema taybetmendiya `mock` hatiye vekirin tê kodicirin; sazkirina çalak bi xwezî kûlîstê modelkirî ya nav pêvajoyê nayê bûrîn.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: xwendina xalê berî tiştekî qata li-serê lê dike, piştre wêneya TiKV dixwîne; `batch_get` tenê klema ku qata li-serê nedîtiye dikeve nav yek xwendina partê ya wêneyê; skana rûpelkirî dixwîne û nivîsînên herêmî li hev dike, jêbirina herêmî encamê ji `limit` kurt nake; skana navberê piştî nûvekirina pîpelyînê nepiştgirî tê.
- `SqlTxn::lock_key_li`, `get_for_update`: qûlîkirin bi `LockStrength` û `LockWait` re; `NoWait` `55P03` vedigerîne, `SkipLocked` klema lişandî derbas dike.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: nivîsîn û buffera agahdariya jê-transaksiyonê; kûrahiya bingehîn loga vegerandina qatên li-serê nayê tomarkirin, `RELEASE` û `ROLLBACK TO` rasterast ji loga jê-transaksiyonê derdikevin û di nav qata dayikê de tên nîvandin, ji bo her klema klon nayê çêkirin.
- `SqlTxn::flush_chunk`: tenê dema qefla pesîmîstîk û xaleke parastinê nebin, nivîsandina rêzî tê çalak kirin; piştî nivîsandina rêzî, `ROLLBACK TO SAVEPOINT` tê qut kirin.
- `SqlTxn::commit`, `rollback`: berî pejirandinê kontrola SSI tê kirin; di vegerandinê de hemû qefl yekser tên berdan. TiKV-ya rastîn bi koma xwendina xalekî ya `RcCheckTs` li ser `start_ts`, pêşbaziya pejirandinan carekê vedibinin û êdî dema PD-ê zêde nayê daxwazkirin; simûlator tabloya guhertoyên herêmî dipirsîn.
- `SqlTxn::attach_schema_validator`: sîbûrnameya kirêya herêmî ya girêdanê tê girêdan; dema kirê derbasdar be û guherto hevaheng be, di dema pejirandinê de xwendina peldankê tê derbas kirin; dema kirê derbasdar nebûbe an guherto hev nebe, vedigere kontrola pêbawer a pêçana peldankê.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: li gorî kûrahiya xalên parastinê `UsageDelta` (bajên rêzan, bajên indeksan, hejmara rêzên nivîsandî) tê tomar kirin; di `RELEASE` de tê yekxistin, di `ROLLBACK TO` de tê avêtin, û tenê di `TxnOutcome.usage` ya `COMMIT` de tê komkirin.

### Rewş û xeletî

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; piştî têkçûnê tenê vegerandin destûr e, koda xeletiyê `25P02`.
- `Error::sqlstate`: `40001` têkçûna rêzkirinê, `55P03` qefl neberdest e, `57014` daxwaz dema xwe derbas kir, `25P04` dema danûstandinê derbas kir, `25P03` dema bêkêr a di nav danûstandinê de derbas kir, `25006` qata tenê-xwendinê, `0A000` nayê piştgirîkirin; xeletiyên peldank û indeksan ên pêçayî SQLSTATE-ya xwe bihîlin û bi `to_pg_diag().sqlstate` re hev ne.
