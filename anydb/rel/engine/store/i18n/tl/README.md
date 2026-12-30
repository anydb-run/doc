# anydb_store

Ang pag-imbak ng row at routing ng transaction sa anydb.

Ang bawat hanay ng datos ay naka-encode gamit ang TiKV Row Format v2 na may CRC32 checksum; ang loob ng `values` ay walang-label na v2 payload (integer ay minimum-width little-endian, floating-point ay 8-byte comparable encoding, teksto at vector ay raw bytes), na nakasama sa TiKV `write_v2_as_datum`; ang checksum bytes naman ay kinakalkula ayon sa `encode_for_checksum` spec ng `i64_le`, `u64_le`, `u32_le(len) || raw`. Ang checksum ay direktang naka-recalculate sa raw payload slice; ang partial column projection ay hindi dededecode o kikopyahin ang mga column na hindi hinihiling. Sa pagbabasa, ginagamit ang column mask projection, at ang mising column ay awtomatikong kinukuha mula sa `ColumnMeta::default_val`, kaya hindi kailangang i-rewrite ang existing rows para sa `ADD COLUMN DEFAULT <konstante>`.

Sa bawat shared table ng Mode A, ang bawat read/write key ay may `_scope_id`; ang scan range ay naka-clamp sa loob ng `[0x04 || scope, 0x04 || (scope + 1))`, kaya walang cross-organization na pagbabasa.

Ang transaction layer ay nagsisilbing unified driver ng tatlong anyo: pessimistic, optimistic, at pipeline. Ang single-key point lock ay gumagamit ng `WakeUpModeForceLock`; ang multi-key batch lock naman ay `WakeUpModeNormal`. Ang `FOR SHARE` / `FOR KEY SHARE` ay mauugnay sa TiKV 9 shared lock, ang `FOR UPDATE` / `FOR NO KEY UPDATE` ay exclusive lock; parehong naka-suportahan ang `NOWAIT` at `SKIP LOCKED`.

Ang `READ COMMITTED` ay default na naka-enable ang `RcCheckTs`: ang conflict ay may bounded retry sa loob ng `TimeoutBudget`. Ang pag-scann sa pagbabahagi ay bumubukas ulit ng buong scan kapag na-refresh ang timestamp, upang hindi makita ng parehong statement ang magkakaibang snapshot sa pagitan ng mga pahina.

Ang `SAVEPOINT` sa local overlay ay nagse-save ng mga write, `NOTIFY`, at lock strength ng bawat key ayon sa lalim; ang rollback ng sub-transaction ay nagrerelease lamang ng mga bagong row lock sa current layer. Kapag in-upgrade ng current layer ang outer shared lock patungong exclusive lock, ang rollback ay pinuputol pabalik sa shared lock, at ang outer lock ay naiiwan na. Ang mga lock na aararalin ay ginagamit ang hash set dedup, at ang gastos ng rollback ay proporsyonal sa bilang ng lock sa current layer.

Ang `SERIALIZABLE` ay gumagamit ng `Mutation::Lock` sa point-read key at table-level `SYS_SSI_EPOCH` version row check; sa commit ay tinatanggihan ang concurrent write skew at binabalik ang `40001`. Ang read-set lock at epoch pre-write ay parehong may `DoConstraintCheck`, upang hindi laktawan ng TiKV 9 ang version conflict check. Kapag direct ang tawag sa `SqlTxn::scan*`, ang epoch ay narehistro sa range prefix: ang unsigned o public handle primary key at Mode A scope ay hindi maiiwasan sa antas ng byte, kaya parehong narehistro ang walang-scope at candidate-scope epoch, upang maiwasan na ang Mode B scan ay mabuhay ang table-level phantom. Ang epoch ng parehong table o scope ay babasain lamang isang beses.

## Paggamit

Ang mga sumusunod na halimbawa ay naka-enable ang `mock` feature at direktang pinapatakbo ang in-process simulated cluster:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Ang mga write ay nasa local overlay; sa commit lamang ay pumasok sa TiKV.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Mga interface

### Pag-imbak ng hanay

- `TableStore::new`: bumabind ng table descriptor at primary key columns; binibigyan ng validation ang physical table number at Mode A scope.
- `TableStore::row_key`, `row_range`: may-scope na row key at range.
- `TableStore::get`, `batch_get`, `scan`: pagbabasa ayon sa column mask; ang mising column ay pinupuno ng catalog default. Ang `batch_get` ay unang tumitingin sa transaction overlay; ang natitirang keys ay pinagsasama sa isang snapshot batch read, para sa `BatchPointGet` at `IndexLookUp` table lookups.
- `TableStore::scan_index`: pag-scann ng secondary index; sa `SERIALIZABLE` ay kasama ring narehistro ang table-level predicate version. Ang key range ay nagco-convert ng `Included` / `Excluded` endpoints patungong half-open scan boundaries.
- `TableStore::put_row`, `insert`, `update`, `delete`: mga write at secondary index maintenance. Ang `put_row` ay hindi pinapanatili ang index; kapag tinanggian ng `tier_policy` ang write, binabalik ang `Error::ReadOnlyTier` (`25006`). Ang `insert` ay nagdadagdag ng `Assertion::NotExist` sa primary row key at non-degraded `NULL` unique index key; ang duplicate insert ay tinatanggihan ng pre-write. Ang delete at update ay naga-redo ng na-read na original row length; ang delete ay nagdedecode lamang ng key at predicate columns; ang covering index delete ay gumagamit lamang ng `IndexSpec::key_of` para sa key construction, kaya ang `INCLUDE` columns ay hindi kailangang pumasok sa delete projection.
- `TableStore::prepare_backfill`: naglikha ng reusable index specification para sa online index creation, para sa DDL backfill per-row reuse.
- `encode_row`, `decode_row`: Row v2 codec; walang-label ang payload; ang `decode_row` ay naka-recalculate ng CRC32 sa raw payload ayon sa TiKV spec.

### Transaksyon

- `SqlTxn::begin_mock`, `begin_tikv`: paglikha ng transaksyon; ang `SqlTxnCfg` ay nagse-specify ng isolation level, concurrency mode, `txn_source`, at timeout budget. Ang `begin_mock` ay na-compile lamang kapag naka-enable ang `mock` feature; sa production build ay default na hindi kasama ang in-process simulated cluster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: ang point reads ay unang tumitingin sa overlay, pagkatapos sa TiKV snapshot; ang `batch_get` ay nagsasama lamang ng mga hindi naka-overlay ng keys sa isang batch snapshot read; ang scan ay naghahati ng mga pahina sa pagbabasa at nagsasama ng local writes; ang local delete ay hindi pumupupa ang result kumpara sa `limit`; ang range scan pagkatapos ng pipeline flush ay hindi naaasikaso.
- `SqlTxn::lock_key_li`, `get_for_update`: pag-lock ayon sa `LockStrength` at `LockWait`; ang `NoWait` ay binabalik ang `55P03`, ang `SkipLocked` ay lalaktawan ang mga conflicting keys.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: mga write at notification buffer ng sub-transaction; ang base depth ay hindi nagre-record ng overlay upper-layer undo log; ang `RELEASE` at `ROLLBACK TO` ay direkta nang nagpapalabas ng sub-transaction log at nagsasama sa parent layer, walang per-key cloning.
- `SqlTxn::flush_chunk`: I-e-enable ang pipeline flush lamang kapag walang pessimistic lock at walang savepoint; pagkatapos ng flush, itinatanggi ang `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Bago ang commit, isasagawa ang SSI validation; sa rollback, agad na palalagin ang lahat ng lock. Sa totoong TiKV, ginagamit ang `RcCheckTs` na nakapatag sa `start_ts` bilang point-read set para matukoy nang isang beses ang mga parallel na commit, at hindi na kailangang humingi ng timestamp mula sa PD; sa simulator, tinatanong ang lokal na version table.
- `SqlTxn::attach_schema_validator`: Ikinakabit ang lokal na lease proof ng node; kapag valid ang lease at tumutugma ang version, lalaktawan ang directory read sa commit. Kapag expired na o hindi tumutugma ang version, babalik sa awtoritatibong directory fence check.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Itatala ang `UsageDelta` (bytes ng row, bytes ng index, bilang ng naibahaging row) ayon sa lalim ng savepoint; pinagsasama sa `RELEASE`, tinatapon sa `ROLLBACK TO`, at ikinoco-collapse lamang sa `TxnOutcome.usage` ng `COMMIT`.

### Estado at Error

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; pagkatapos mabigo, rollback lamang ang pinapayagan, na may error code na `25P02`.
- `Error::sqlstate`: `40001` para sa serialization failure, `55P03` para sa hindi magamit na lock, `57014` para sa statement timeout, `25P04` para sa transaction timeout, `25P03` para sa idle timeout sa loob ng transaction, `25006` para sa read-only layer, at `0A000` para sa hindi suportado; ang mga naka-wrap na directory at index error ay gagamitin ang sarili nilang SQLSTATE, na pareho sa `to_pg_diag().sqlstate`.
