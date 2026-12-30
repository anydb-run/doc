# anydb_index

anydb හි ද්විතීයික දර්ශක, ක්ලස්ටර් අගයන්, දෛශික දර්ශක සහ ඔන්ලයින් පසුබැඳීම.

යතුරු-අගය කේතනය TiKV 9 `IndexScanExecutor` සමඟ දැඩිව පෙළගැස්වේ: අනන්‍ය ක්ලස්ටර් දර්ශක `IndexValueForClusteredIndexVersion1` වෙත ලියයි, සාමාන්‍ය දර්ශක හැන්ඩ්ලර් යතුරේ අගට එක් කරයි, PostgreSQL හි `NULLS DISTINCT` සහ `NULLS NOT DISTINCT` යන දෙකටම නිශ්චිත අර්ථය ඇත. කොටස් දර්ශක සහ ප්‍රකාශන දර්ශක ලියන්නට පෙර ප්‍රාදේශීයව අගය කෙරේ, `INCLUDE` ආවරණ තීරු ප්‍රාදේශීය අගයන් ලෙස ගබඩා කෙරේ, `KvScan` මඟින් විකේතනය කරන අතර TiKV වෙත පහළට යවන්නේ නැත.

දෛශික දර්ශක KV අසල්වැසි කවුළුව සහ `VectorFloat32` ද්විමය සැකැස්ම සපයයි, Mode A හි `[0x04, scope]` අනුව කොටස් කරන අතර L2, කෝසයින් සහ අභ්‍යන්තර ගුණිත සෙවුම් සඳහා සහාය දක්වයි. ඔන්ලයින් දර්ශක නිර්මාණය `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` තත්ත්ව යන්ත්‍රය භාවිත කරයි, `Public` පමණක් ප්‍රශස්තිකර්තායට දෘශ්‍යමාන වේ.

## භාවිතය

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

  // යතුරු තීරු, INCLUDE තීරු සහ හැන්ඩ්ලර් විකේතනය කර ආපසු ගෙන එයි; වගුවට ආපසු යාම අවශ්‍ය නැත.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## අතුරුමුහුණත්

### යතුරු සහ අගයන්

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` සඳහා ස්ථිර බයිට් අටක්; `Common` (Mode A වගු සියල්ල ඇතුළුව) සඳහා අනුවාදිත හිස්කඩ `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` අනුව හැන්ඩ්ලර් සහ අගය සලකුණු එක් කළ යුතුද යන්න තීරණය කරයි; `IndexSpec::key_of` යතුර පමණක් කේතනය කරයි, එය මැකීම සහ ආවරණ දර්ශක සඳහා නැවත භාවිත කළ හැකිය.
- `IndexSpec` පළමු වරට භාවිත කළ විට පොදු යතුරු පූර්වපදය කැෂ් කරයි; පසුකාලීන අයිතම සහ විකේතනයේදී සැකැස්ම නැවත පරීක්ෂා නොකරයි.
- `IndexSpec::decode`: යතුරු තීරු, `INCLUDE` තීරු සහ හැන්ඩ්ලර් පුනර්ඵෝජනය කරයි.
- `supports_tikv_index_pushdown`: `INCLUDE` තීරු පවතින විට `false` ආපසු දෙයි.

### කොටස් දර්ශක සහ ප්‍රකාශන දර්ශක

- `ExprPlan`: `compile_expr` මඟින් නිෂ්පාදන ජාතියේ බයිට්වලින් සංයුක්ත කෙරේ; `anydb_expr` හි පැතලි IR අගය කිරීම නැවත භාවිත කරයි.
- `Maintainer::on_update`: ප්‍රකාශනය `false/NULL <-> true` අතර වෙනස් වන විට, අදාළ අයිතම පමණක් එක් කර හෝ මකයි.

### දෛශික දර්ශක

- `KvHnsw`: අසල්වැසි පේළි, දෛශික පේළි, පුළුටු පේළි සහ ඒකාබද්ධ කිරීමට නියමිත පෝලිමේ යතුරු පරාස; Mode A කාර්යක්ෂේත්‍ර ස්වභාවයෙන්ම වෙන් කරයි.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: ලිවීම, ඒකාබද්ධ කිරීම, පුළුටු සහ සෙවුම්; සෙවුම් විරල ජාලයක සීමිත අසල්වැසි ප්‍රදේශ භාවිතයෙන් පූරණය කරන බැවින් සම්පූර්ණ දෛශික ස්කෑන්වලට පහළ නොයයි.
- `KvHnswIndex::with_logical_prefix`: කැඳවුම්කරුගේ තාර්කික පූර්වපදය භාවිතයෙන් SQL භෞතික වගු පූර්වපදය වෙනස් කරයි; Valkey Search වැනි SQL නොවන ඉංජිනුන්ට ස්වාධීන සංවිධාන සහ ප්‍රතිචක්‍රීකරණ කාර්යක්ෂේත්‍ර තුළ එකම ක්‍රියාන්විතය පොදුවේ භාවිත කළ හැකිය.
- `KvHnswIndex::with_hnsw_params`: පළමු ලිවීමේ වින්‍යාස පේළිය ලියන විට භාවිත කරන `M` සහ `EF_CONSTRUCTION` නිශ්චිත කරයි.
- `UpperLayerCache`: `BoundedLru` මත පදනම් වූ අසල්වැසි පේළිවල කියවීමට පමණක් කැෂ් එකක්; කැෂ් පහරක් ලැබුණහොත් අමතර පුළුටු පේළි කියවන්නේ නැත, ඒකාබද්ධ කිරීමෙන් වෙනස් කළ යතුරු පමණක් අවලංගු වේ.

### ඔන්ලයින් පසුබැඳීම

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: තත්ත්වය අනුව ලිවීම් සහ මැකීම් නඩත්තු කළ යුතුද යන්න තීරණය කරයි.
- `write_reorg_batch`: එක් TiKV ගනුදෙනුවක් තුළ සීමිත ප්‍රමාණයක ඉතිහාසික අයිතම ලියයි; පළමු අදියරේ ඉදිරිපත් කිරීම `one_pc_commit_ts` ආපසු දුන් විට කෙළින්ම අවසන් වන අතර `Commit` නැවත යවන්නේ නැත. දෙවන අදියරේ ඉදිරිපත් කිරීමේදී `min_commit_ts` සහ `tso` අතරින් විශාල අගය ගනී; ඉදිරිපත් කිරීම අසාර්ථක වුවහොත් අගුළු හැකි තරම් ආපසු ගනී. `NULLS DISTINCT` පහළට බැස්සවූ අයිතමවලට තවදුරටත් `Assertion::NotExist` අමුණන්නේ නැත; නැවත පසුබැඳීම අනන්‍යතා ගැටුමක් ලෙස වැරදියට හඳුනා නොගනී.
