# anydb_base

Seòrsaichean bunaiteach a thathar a' co-roinn aig gach sreath de anydb: comharran eagrachaidh is oibseact, bhìosan cead, raointean iuchair, stampaidhean-ama tionndaidh, seòrsaichean àireamhach PostgreSQL, `Datum` gun leth-bhreac, buidhnean beaga colbhach agus mearachdan aonaichte.

Chan eil an modail seo an urra ach ri `anydb_int`, agus chan eil e a' buntainn ri gin de ghnìomhan I/O. Cleachdaidh modalan nas àirde e gus eadar-dhealachadh eagrachaidh, crìochan spàs nan iuchair, seòrsaichean ceadachaidh lìonraidh agus seantansachd fàilligeadh a mhìneachadh.

Tha `OwnedDatum`, `SqlDecimal` agus seòrsaichean stampaidh-ama air an cleachdadh gu fo-bhrosnach leis an einnsean SQL, an còdadh loidhne `core/tuple` agus slighean de-chòdachaidh `kv/tikv`. Mar sin, cumaidh eisimeileachdan àrd-mhionaideachd deicheach agus co-cheangailte ri ùine a bhith air an co-roinn aig ìre crate, gun an sgoltadh gu feartan eadar-dhealaichte a rèir diaileact SQL.

## Tomhas CPU a rèir iarrtais

Tha `cpu::CpuMeter` a' leughadh cloc CPU na snàithlaidh nuair a thòisicheas gnìomhan asioncronach agus nuair a chrìochnaicheas iad. Cha chunntar ùine a chaidh a chaitheamh a' feitheamh fo sgàil airson lìonraidh no glasan. Is e 1 diog an crìoch-ùine CPU airson aon iarrtas ann am buidheann àbhaisteach seirbheis chòmhdaichte.

'S e clàr seasmhach 128 bhist a bheir an cridhe-obrach don chruinneachadair a th' ann an `UsageSlice`. 'S e `user_id` àireamh chleachdaiche stèidhichte aig àm dearbhadh; tha neoni a' ciallachadh nach eil e air aithneachadh. Glèidhidh `cpu_ns` nanoseicendan CPU na snàithlaidh, agus thèid an cruinneachadh a rèir chleachdaiche mus tèid an tionndadh. Cha bhi caractaran logaichte no cunntasan deuchainn ann am microdhiogan a' cur ris a' chunntas.

## Eisimpleir cleachdaidh

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tha eagrachadh 0 air a ghlèidheadh airson catalòg an t-siostaim; feumaidh eagrachaidhean gnìomhachais a bhith neo-neoni.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Eadar-èifeachd fhosgailte air an taobh chlì agus dùinte air an taobh dheas [prefix, strinc(prefix)); faodar ro-ràdh làn 0xFF a leudachadh gu deireadh spàs nan iuchair.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tha seòrsaichean àireamhach PostgreSQL a' toirt taic do NaN agus do chrìochan àrda is ìosal.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stòras buidhnean beaga colbhach aig a bheil colbhan le leud seasmhach, agus cleachdaidh e bitmap sònraichte gus luachan àbhaisteach a chlàradh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Eadar-aghaidh

### Aithne agus ceadan

- `OrgId`: comharra eagrachaidh de sheòrsa `u64`; freagras `SYS` air 0 agus tha e air a ghlèidheadh airson catalòg an t-siostaim. Cuiridh `check_user` eagrachadh an t-siostaim às.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：sònraichean-àite ceithir ìrean agus sònraichean-oibseactan clàir.
- `RoleScope`: raon stiùiridh an charactair — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tha am mìneachadh seo gun choimeas air feadh an leabhair chòd; tha modhan `to_u8` / `from_u8` ann airson còdachadh is de-chòdachadh meata-dàta.
- `StorageEpoch`: ginealach stòrais. Cleachdar `advance` gus gearradh a dhèanamh ann an O(1) agus gus gnìomhan a dh'fhalbh a sgaradh.
- `PrivFlag`: bhìosan cead a fhreagras ri `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` agus `MAINTAIN`; tha iad a' toirt taic do ghnìomhan bit agus don chomharrachadh `ALL`.

### Sgàileadh stòraidh

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; is e `Hot` an roghainn àbhaisteach airson slighean teth.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: ro-innleachd sreatha is sgrìobhaidh airson `Copy`; is e `HOT_ONLY` an luach àbhaisteach gun chosgais; tha `is_hot_only` agus `allows_write` nan `const fn`; cuirtear casg air sgrìobhadh ann an `Cold` no `ReadOnly`.

### Raointean iuchair

- `KeyBound`: trì seòrsaichean de chrìoch — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: eadar-èifeachd leth-fhosgailte `[begin, end)`; tha `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` agus `fingerprint` air an toirt seachad.
- `strinc`: an t-iuchair a thig dìreach an dèidh ro-ràdh; ma tha an ro-ràdh falamh no làn `0xFF`, tillear `None`.

### Dreach agus spàs iuchair

- `Tso`: oracul stampaidh-ama 64-bit a tha a' dol am meud gu monotonach, air a thoirt seachad le TiKV PD (46-bit àrd airson millisecondan fiosaigeach + 18-bit ìosal airson cunntair loidsigeach); tha `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` air an toirt seachad.
- `KeyspaceId`: ID spàs-iuchair 24-bit airson dearbhadh TiKV API v2 (an crìoch àrd `MAX_KEYSPACE_ID = 0x00FF_FFFF`); tha `api_v2_prefix` a' toirt a-mach 4 bhìta `[b'x', b2, b1, b0]`; tha `api_v2_upper_bound` a' tilleadh crìoch às-mhalairt, agus airson an spàs-iuchair mu dheireadh tillear `[b'y']` gus freagairt ri riaghailt TiKV nach eil `end_key` falamh.
- `KeyPrefix`: ro-ràdh iuchair fiosaigeach a tha air a chumail san t-stac (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tha `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` agus `range` air an toirt seachad.
- `RootScope`: raon eadar-dhealachaidh bunaiteach aig ìre clùite TiKV, a' gabhail a-steach `Default` (`"anydb"`), `Named` (air a chruthachadh le `named`; thèid dearbhadh nach eil e falamh agus nach eil `'/'` ann) agus `Id(KeyspaceId)`.

### Àireamhan agus seòrsaichean

- `PgNumeric`: àireamhan deicheach crìochnaichte agus `NaN`, `Infinity`, `-Infinity`; tha an òrdugh a' leantainn PostgreSQL; tha e a' toirt taic do phàrsadh, foirmleachadh agus cuairteachadh leth-fhada bhon neoni.
- `SqlType`: seòrsaichean togte PostgreSQL 19, seòrsaichean leudachaidh gun chomharradh is farsaing (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), a bharrachd air `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` aig MariaDB agus Oracle; faodar `oid` / `from_oid` a thionndadh anns gach taobh, agus tha seòrsaichean leudachaidh cuideachd a' giùlan mapaichean OID array aghaidh-is-ais.
- `OidMap`: OID tùsail PostgreSQL agus raon leudachaidh seasmhach `EXT_BASE`.

### Modal Dàta

- `Datum<'a>`: leas air teacsa, sreathan bhìod agus luachan airson leasachadh gun leth-bhreac; a' gabhail a-steach `Date` (latha bho linn Unix), `Time` / `TimeTz` (mìcheudan), `Interval`, `Vector`, `Oid` agus `Jsonb` cuideachd.
- `OwnedDatum`: a' cumail teacsa, sreathan bhìod agus vectar, agus faodar a leasachadh a-rithist mar `Datum`.
- Seòrsa `interval` PostgreSQL air a riochdachadh le trì phàirtean: mìos, latha agus mìcheudan; tha am mìos agus an latha nan tomhasan ùine stèidhichte air calandar, seach luachan le fad seasmhach.
- Structar loidhne a tha a' cumail 16 luach gu dìreach taobh a-staigh `SmallVec`.
- A' gabhail a-steach bufer le colbhan le leud seasmhach, bitmap nan luachan-fala, agus `SelVec` airson taghadh loidhnichean gnìomhach; tha `SelVec` a' toirt taic do thaghadh a h-uile càil agus do mhaisge bhit.

### Crìoch-ùine

- Còig seòrsaichean de chrìoch-ùine: aithris, iomairt, falamhachd taobh a-staigh iomairt, feitheamh airson glas agus falamhachd seisein. Tha `sqlstate` agus `message` a' freagairt ri SQLSTATE agus teacsa tùsail na teachdaireachd ann am PostgreSQL 19; cleachdar `is_fatal` airson `ERROR` agus `FATAL` a sgaradh.
- Crìoch chruaidh a chuirear an sàs aig ìre na h-eagrachaidh, a' chlàraidh-dàta no a' chleasaiche. Tha `strict_multi_org` a' toirt luach bunaiteach do sgaradh ioma-eagrachaidh; tha `0` a' ciallachadh nach eil crìoch ann air an ìre sin. Tha `validate_child` a' diùltadh suidheachaidhean cloinne nas fhaide na an t-athair; tha `validate_explicit_set` a' diùltadh luachan taobh a-muigh na raoin agus `0` a chaidh a shuidheachadh gu soilleir nuair nach eil an athair neoni (cleachd `RESET` ma tha feum air oidhrechas); tha `clamp_to` a' teannachadh suidheachaidhean làithrich aig àm ruith gus a chur ann an co-rèir ri crìoch an athar.
- Luach crìoch-ùine a dh'fheuchas an seisean; tha `0` a' ciallachadh nach deach iarraidh, agus nach gabh crìoch sam bith nach eil neoni a sheachnadh.
- Tha `resolve` a' taghadh an luach as lugha nach eil neoni bho na ceithir ìrean: iarrtas an t-seisein, an t-eagrachadh, an clàr-dàta agus an cleasaiche; chan eil `lock_ttl_cap_ms` air a dhearbhadh ach leis na trì ìrean mu dheireadh, agus chan eil crìoch choitcheann aig ìre a' phròiseis.
- `resolve_conn_limit`: a' taghadh an crìoch cheangail as lugha a tha dligheach bho na trì ìrean: an t-eagrachadh, an clàr-dàta agus an cleasaiche; tha `0` no luach àicheil a' ciallachadh nach eil crìoch ann air an ìre sin no gun tèid an athair a leantainn. Mura h-eil crìoch air a shuidheachadh air gin de na trì ìrean, thillear `0`.
- A' gabhail a-steach trì seataichean de chrìochan-ùine `Instant` airson aithris, iomairt agus glas; a' toirt seachad `effective_deadline`, `remaining_ms`, `remaining_dur` agus `expired_kind`. Nuair a bhios iad co-ionann, tha prìomhachas aig crìoch-ùine a' ghlais; bhrisidh crìoch-ùine na h-iomairt an toiseach, oir tha a h-ìre `FATAL`.

### Mearachdan & Utilitarianan

- Mearachd seòrsachaidh. Tha `sqlstate` a' freagairt ri SQLSTATE PostgreSQL, tha `is_retryable` a' comharrachadh còmhstri a ghabhas ath-dheuchainn, agus tha `to_pg_diag` a' tionndadh i gu fiosrachadh breithneachaidh airson ceadachd lìonraidh.
- A' mapadh nam fiar `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ann am `ErrorResponse` v3 PostgreSQL; a' toirt seachad `with_detail`, `with_hint`, `with_position`, `with_object` agus thagraichean airson suidheachaidhean cumanta mearachd.
- `pg_err`: 269 seasmhach SQLSTATE agus 3,603 teampaidhean teachdaireachdan mearachd a chaidh a ghineadh bho PostgreSQL 19 le `tool/pgErrSync.js`; tha `lookup_errmsg_sqlstate` a' co-fhreagairt teachdaireachdan le pìosan teacsa agus a' tilleadh an SQLSTATE.
- `Result<T>`: ainm eile airson toradh a bhios an-còmhnaidh a' cleachdadh `Error`.
- `crc32`, `now_us`: clàraichean airson dearbh-aithneachadh agus clocan garbh le mionaideachd mhìcheud.
