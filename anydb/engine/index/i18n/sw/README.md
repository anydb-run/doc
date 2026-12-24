# anydb_index

Vipangilio vya pili vya anydb, thamani za kikusanyika, vipangilio vya vekta na ufumishaji wa mtandaoni。

Ufupi wa kiini-thamani unalingana kikamilifu na `IndexScanExecutor` ya TiKV 9: kipangilio kipekee cha kikusanyika huandika `IndexValueForClusteredIndexVersion1`, vipangilio vya kawaida huongeza mkakamizi mwishoni mwa kiini, `NULLS DISTINCT` na `NULLS NOT DISTINCT` za PostgreSQL zote zina maana yaliyothibitishwa。Vipangilio vya sehemu na vya mfano hukadirishwa ndani kabla ya kuandika, safu zilizofunikwa za `INCLUDE` zinahifadhiwa kama thamani za ndani, na `KvScan` hufupi na haifikishwi kwa TiKV。

Kipangilio cha vekta hutoa orodha ya uwasilishano ya KV na mpangilio wa baibini wa `VectorFloat32`, huzungushwa kulingana na `[0x04, scope]` ya Mode A, na huchukulia utafutaji wa L2, cosine na zalisho la ndani。Uundaji wa kipangilio mtandaoni hutumia mshakati wa hali `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, na `Public` pekee inaonekana kwa optimizari。

## Matumizi

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Kufupi kurudi safu za kiini, safu za INCLUDE na mkakamizi, bila kuhitaji kurudi kwenye jedwali。
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfesi

### Kiini na Thamani

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`。
- `Handle`: `Int` ni baaitaba nane; `Common` (ikiwa na jedwali zote za Mode A) hutumia kichwa cha tufe `tail_len | 125 | 1 | 127 | u16_be(len)`。
- `IndexSpec::entry`: inabainisha kulingana na `UNIQUE NULLS [NOT] DISTINCT` kama inapaswa kuongeza mkakamizi na alama ya thamani; `IndexSpec::key_of` hufupi kiini tu, kwa kutumika tena kwa kufuta na vipangilio vya ufikishaji。
- `IndexSpec` wakati wa matumizi ya kwanza huhifadhi awali ya kiini ya pamoja kwenye cache, na vipengele na ufupi wa baadaye hawatoa tena uchunguzi wa mpangilio。
- `IndexSpec::decode`: kurudisha safu za kiini, safu za `INCLUDE` na mkakamizi。
- `supports_tikv_index_pushdown`: inarejea `false` wakati kuna safu ya `INCLUDE`。

### Vipangilio vya Sehemu na Vipangilio vya Mfano

- `ExprPlan`: hupigwa programu na `compile_expr` kutoka baiti kwenye saraka, na hutumia tena ukadirishaji wa flat IR ya `anydb_expr`。
- `Maintainer::on_update`: wakati sharti linabadilika kati ya `false/NULL <-> true`, huongeza au hufuta kipengele kinacholingana tu。

### Kipangilio cha Vekta

- `KvHnsw`: sehemu za kiini za safu za uwasilishano, safu za vekta, safu za alama za kufuta na mstari wa kushikamana, mwamo wa Mode A unazingatiwa kwa asili。
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: kuandika, kushikamana, alama za kufuta na utafutaji; utafutaji kwenye chatu isiyokamilika hufanyika kwa kukamilisha mkoa uliowekewa mipaka, hushukii kuwa tathmini ya vekta yote。
- `KvHnswIndex::with_logical_prefix`: inabadilisha awali ya logic ya mwingizaji kwa awali ya jedwali la kimwili la SQL, ili kengele za si-SQL kama Valkey Search zifanye matumizi ya pamoja katika mpangilio na mkoa wa kurejesha tofauti。
- `KvHnswIndex::with_hnsw_params`: hutengeneza `M` na `EF_CONSTRUCTION` zinazotumika wakati wa kuandika safu ya mwelekeo ya kwanza。
- `UpperLayerCache`: cache ya tu-kusoma ya safu za uwasilishano iliyojengwa kwenye `BoundedLru`; wakati wa kupata matokeo, haitumi tena kusoma safu za alama za kufuta, na ushikamano huzimia tu vifaa vilivyobadilishwa。

### Ufumishaji wa Mtandaoni

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`。
- `Maintainer::on_insert`, `on_delete`, `backfill`: inabainisha kulingana na hali kama inapaswa kudumisha kuandika na kufuta。
- `write_reorg_batch`: huandika idadi iliyo na mipaka ya vipengele vya historia katika mawasiliano mmoja wa TiKV; wakati kumaliza cha awali mmoja hurejea `one_pc_commit_ts`, unamalizika wima bila kutuma tena `Commit`。Kumaliza cha awali mawili huchukua thamani kubwa kati ya `min_commit_ts` na `tso`, kushindwa kwa kumaliza hutafakari kuondoa vifungo。Vipengele vya `NULLS DISTINCT` vilivyoshushwa hatakiwi tena kuongezwa `Assertion::NotExist`, ufumishaji mara nyingi hausemachi kikilichuo cha kipekee kila wakati。
