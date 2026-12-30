# anydb_catalog

Ang walang-hanggang `u64` na directory, single-track na physical layout `phys_table_id`, at millisecond-level na invalidation ng anydb.

Walang limitasyon ang apat na antas na namespace na `OrgId -> DatabaseId -> SchemaId -> TableId`. Nakaimbak ang metadata sa mga reserved system table kung saan ang `phys_table_id` ay `1..=1023`. Kinukuha ang bawat object ayon sa pangangailangan, at ang nasa memorya lang ay nakadepende sa bilang ng mga hot table.


## Paggamit

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Ang lahat ng global identifier ay inilalagay nang tayo ng `anydb_autoid::SysIdAllocator`, at hindi na nagpapanatili ng sariling allocator ang directory layer.

## Interface

### Namespace at System Table

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: nakaayos ayon sa `(org, database, schema, table)` para sa point query ng mga row.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` para sa reverse lookup; ang `1..=16383` ay nakareserba para sa mga built-in na bootstrap object, habang nagsisimula ang mga user object sa `16384`.
- Ang CDC metadata range ay `[SYS_META_DB, 64)`, na kinabibilangan ng mga database, schema, object, reverse OID, role table, at organization system table; ginagamit ng `meta_stream_range` ang siyam-byte na table prefix bilang boundary, at sakop nito ang parehong `_r` row space at `_i` index space.
- Nasa `[64, 71]` ang mga coordination table: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; ang high-frequency na `SYS_SSI_EPOCH=72`. Hindi sila pumapasok sa CDC metadata stream.
- Hindi-CDC na system area `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; sumasakop ng `is_system_key` ang buong range, ang key encoding/decoding ay nagsisimula sa `org_id_be || db_id_be || ... || node_id`, sumusuporta sa lock-free na per-node update.
- `SYS_AUTOID`: auto-increment window watermark, ang key ay `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` ay nagbibigay ng eksaktong range para sa per-organization cleanup.
- `SYS_GC_LEASE`: lease ng bawat Keyspace GC koordinator. Ang holder ay 128-bit na process-unique identifier, ang expiration ay PD TSO physical milliseconds; ang `Catalog::acquire_gc_lease` ay gumagamit ng iisang `start_ts` para sa pagbasa, expiration check, at CAS write; ang missing row ay pumapasok sa `Assertion::NotExist`.
- `SYS_NODE_LEASE`: node heartbeat, nagre-record ng node number, lease holder, applied na schema version, at pinakalumang active transaction `start_ts`.

Ang lahat ng system table ay sumusunod sa `b't' || encode_i64(id) || b"_r"`, maaaring gamitin ang TiKV transactions, Row v2, at CDC nang direktang paraan. Ang catalog at auto-increment layer ay may iisang shared commit kernel: kung isang-rehiyon at hindi lalampas ang bilang ng key sa limit, tinitiyak ang one-phase commit; kung tumugma sa `already_committed_ts`, diretso ang tagumpay; kapag hindi pa nakapagsolusyon ang one-phase, read-only lang ang pag-eksplora ng primary key status; pagpasok na sa second phase, hindi na ipinapadala ang rollback sa mga secondary key.

### Single-track na physical layout `phys_table_id`

- Ang physical table, schema, view, sequence, OID, row number, GIN document number, GC task number, at DDL job number ay pare-parehong nailalagay sa pamamagitan ng stateless na monotonic window ng `anydb_autoid`; lahat ng computation node ay nagbabahagi ng iisang watermark row.

### Cache at Invalidation

- `BoundedLru`: `hio_slab::Slab` slot na may intrusive doubly-linked list; ang hit, insert, at eviction ay lahat O(1); ang slot table at index ay lumalaki ayon sa pangangailangan, at kapag may free recycling, tinutumpat at pinapalabas ang container.
- Ang `CatalogCache` ay naglilimbag ng `Rc<TableMeta>` at dialect extension; ang hit ay zero-copy; ang `get_cached` ay direktang nagbabalik ng shared entry.
- `CatalogInvalidation`: `Copy` na mensahe na may lima pang `u64` lamang, maibabaw sa ibang core gamit ang `hio` mesh; ang `table_id == 0` ay nangangahulugang linisin ang buong cache, habang ang iba ay tumatanggal lamang ng target table. Ang `apply_invalidation` ay humihingi lamang ng `&self`.
- `MetaStream::invalidation`: ang mga CDC event sa loob ng nine-byte metadata range ay mino-project bilang invalidation message; ang mga non-metadata key ay zero-allocation na skip.

### Metadata Model

- `ColumnMeta`: `col_id >= 1`, ang `default_val` ay sumusuporta sa Row v2 zero-rewrite column addition, at ang `attgenerated` ay nagpapakilala ng regular, stored generated, at virtual generated column.
- `ConstraintMeta`: Sumusuporta ang first-class `NOT NULL` constraint ng PostgreSQL 17+ (`contype = 'n'`) pati ang `conenforced` at `conperiod`.
- `IndexMeta`: Nilulupad ang sequence expression bytes, `nulls_not_distinct`, mga `INCLUDE` column, at online status.
- `OrgMeta`: Ang `timeout_ceiling` ang pinaka-awtoridad sa organisasyon-antas; ang `max_conn` ang limitasyon sa bilang ng connection ng organisasyon (`0` = walang limitasyon); ang `require_tls` ang pagpilit ng TLS bawat organisasyon.
- `DatabaseMeta`: Bukod sa pangalan ng database, owner, at collation info, idinagdag ang `timeout_ceiling` at `max_conn`; sa pagwrit, hindi dapat mas malawak kaysa sa mag-umbak na organisasyon.
- `RoleMeta`: Iniimbak ayon sa `(org_id, role_id)`, may name index sa `(org_id, name)`; kasama ang `scope`, `allowed_db_id`, mga flag para sa login at paglikha ng database/role/audit/replication, `conn_limit`, `rolvaliduntil`, SCRAM verifier, at `timeout_ceiling`. Ang magkakaibang organisasyon ay maaaring magkapareho ng pangalan ng role tulad ng `app` at `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Noong pagwrit, tinataya na hindi mas malawak ang child level kaysa sa organisasyon; ang paglabag ng limitasyon ay SQLSTATE `42501`, ang parehong organisasyon at pangalan ng role ay `42710`; ang paglikha at pagpapalit-pangalan ay gumagamit ng non-existence assertion upang tiyakin ang unika ng name index, habang ang pagtanggal at pagpapalit-pangalan ay sabay na pinapanatiling tama ang name index.
- `TableMeta.tier_policy`: Hot/cold tiering at write policy; default ay `HOT_ONLY`.
- `DatabaseMeta`: Napabilangan ang `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- May iisang eksaktong compact format lang ang encoding: fixed core fields na sunod ang optional dialect TLV tail. Ang array column ay nagpapanatili ng parehong specific `*Array` at `AnyArray + elem_type` na representasyon; ang `elem_type` ay lossless round-trip.
- Lahat ng composite write operation ay natatapos ang read validation at pre-write sa iisang `start_ts`; bago magwrit ang `register_table`, nakalagay ang nakikitang invalidation watermark, pagkatapos ng commit ay pinalalawak ang cache ayon sa freshness.
