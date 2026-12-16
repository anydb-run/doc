# anydb_base

Seòrsaichean bunaiteach a thathar a' roinn eadar gach sreath de anydb: aithnichean eagrachaidh is nì, bithean ceadan, raointean iuchraichean, stiallan-ama tionndaidh, àireamhan PostgreSQL, `Datum` gun leth-bhreac, micre-bhataichean colbhach, is mearachdan aonaichte.

Chan eil e an urra ach ri `anydb_int` agus cha dèan e I/O sam bith. Cleachdas na sreathan gu h-àrd e gus aonaranachd eagrachaidh, crìochan spàs-iuchair, seòrsaichean càball, is seòmasachd theip a mhìneachadh.

Tha seòrsaichean `OwnedDatum`, `SqlDecimal`, is stamp-ama air an cleachdadh aig an aon àm leis an einnsean SQL, còdachadh sreathan `core/tuple`, is slighe dhì-chòdachaidh `kv/tikv`. Mar sin, fuirichidh eisimeileachdan deicheamh is ùine àrd-mhearachd air an roinn aig ìre a' chrate agus cha tèid an sgaradh gu feartan fa leth airson gach dualchainnt SQL.

## Cleachdadh

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tha Eagrachadh 0 air a ghlèidheadh airson catalòg an t-siostaim; feumaidh eagrachaidhean gnìomhachais a bhith neo-neoni.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Eadar-ama leth-fosgailte [prefix, strinc(prefix)); leudaicheas ro-làimhse uile-0xFF gu deireadh an spàs-iuchair.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tha àireamhach PostgreSQL a' toirt taic do NaN is do chrìochan adhartach is àicheil.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Tha micre-bhataichean colbhach a' stòradh colbhan le leud seasmhach is a' cleachdadh bitmap fa leth gus nullan a chlàradh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Eadar-aghaidh

### Aithne agus Prìobhaidheachdan

- `OrgId`: aithnichear org `u64`; tha `SYS` co-ionann ri 0 agus glèidhteach airson catalog an t-siostaim. Cuir `check_user` dhiùltas ri org an t-siostaim.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: aithnichearilean àiti-ainm ceithir ìre agus eileamaidean catalog (`ScopeId` a' toirt eadhailt chinn airson teimplidean roinnte Mode A; tha `ColId` cuideachd a' toirmeas mar ID Tag Fory).
- `RoleScope`: leud riail stèidhichte role — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Is e sin an sònrachadh singilte air feadh a' stòir gu lèir; thèid `to_u8` / `from_u8` a thoirt seachad airson eancodachd agus dhiòdair mheata-dàta.
- `StorageEpoch`: ginealach stòraidh. Tha `advance` air a chleachdadh airson gearradh O(1) agus eadhailt tasgaidean seann.
- `PrivFlag`: bitichean prìobhaidheachd airson `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, agus `MAINTAIN`, le taic airson gnìomhan bitichean agus co-mheasgadh `ALL`.

### Sgàileadh stòraidh

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; is e `Hot` an àbhaist airson an t-slighe theth.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: sreathachadh agus poileasaidh sgrìobhaidh airson `Copy`; is e `HOT_ONLY` an àbhaist gun chosgais a bharrachd; tha `is_hot_only` agus `allows_write` nan `const fn`; tha `Cold` no `ReadOnly` a' diùltadh sgrìobhaidhean.

### Raointean iuchair

- `KeyBound`: trì seòrsaichean de bhun-dhè — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: eadar-ama leth-fosgailte `[begin, end)`; a' toirt seachad `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, agus `fingerprint`.
- `strinc`: an athair sa bhad air ro-ràdh; a' tilleadh `None` airson ro-ràdh falamh no ro-ràdh làn de `0xFF`.

### Dreach agus spàs iuchair

- `Tso`: Oracle Timestamp 64-bit monotonach a tha air a ghabhail le TiKV PD (46 bhìotan fiosaigeach-mìleasan àrd-òrduigh + 18 bhìotan cunntadair loidsigeach ìosal-òrduigh); a' toirt seachad `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: a' dearbhadh ID spàs iuchair 24-bit clustair airson TiKV API v2 (crìoch àrd `MAX_KEYSPACE_ID = 0x00FF_FFFF`); tha `api_v2_prefix` a' toirt a-mach 4 bhait `[b'x', b2, b1, b0]`; tha `api_v2_upper_bound` a' toirt seachad a' chrìoch àrd eisimeileach, a' tilleadh `[b'y']` airson an spàs iuchair mu dheireadh gus freagairt ri riaghailt `end_key` neo-fhallamh TiKV.
- `KeyPrefix`: ro-ràdh iuchair fiosaigeach ann an stac in-lìne (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); a' toirt seachad `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, agus `range`.
- `RootScope`: raon iomallachaidh bunait aig ìre clustair TiKV, a' gabhail a-steach `Default` (`"anydb"`), `Named` (air a chruthachadh tro `named`; air a dhearbhadh mar neo-fhallamh agus saor bho `'/'`), agus `Id(KeyspaceId)`.

### Àireamhan agus seòrsaichean

- `PgNumeric`: deichean crìochnaichte a bharrachd air `NaN`, `Infinity`, `-Infinity`; tha an òrdugh a' leantainn PostgreSQL; a' toirt taic do pharsadh, fhoirmleachadh, agus cuairteachadh leathair air falbh bho neoni.
- `SqlType`: 19 seòrsa tùsail aig PostgreSQL, seòrsaichean leudaichte gun chomharra agus farsainge (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), a bharrachd air `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` aig MariaDB agus Oracle; tha `oid` / `from_oid` dà-ghluasadach, agus tha na seòrsaichean leudaichte cuideachd a' giùlan mhapachaidhean array-OID air adhart/air ais.
- `OidMap`: OID tùsail aig PostgreSQL agus raon leudachaidh stèidhichte `EXT_BASE`.

### Modal Dàta

- `Datum<'a>`: Gabhaidh e iasad air teacsa, sreathan bait, agus luachan àireamhach airson de-chòdachadh gun leth-bhreac; tha `Date` (làithean bho eipòc Unix), `Time` / `TimeTz` (mìcronadan), `Interval`, `Vector`, `Oid`, agus `Jsonb` ann cuideachd.
- `OwnedDatum`: Tha e a' seilbh air teacsa, sreathan bait, agus vectar, agus faodar a thoirt air iasad a-rithist mar `Datum`.
- `PgInterval`: Riochdachadh trì-phàirteach de `interval` PostgreSQL ann am mìosan, làithean is mìcheudan, far a bheil mìosan is làithean nan tomhasan stèidhichte air a' chalendair seach ùinean seasmhach.
- `RowSlice<'a>`: Ròigh a chuireas 16 luach an lìn taobh a-staigh `SmallVec`.
- `BatchChunk`: Bùfar colbh le leud seasmhach, bitmap null, agus `SelVec` airson taghadh sreathan gnìomhach; tha `SelVec` a' toirt taic do thaghadh uile agus do mhaisg bhìtean.

### Crìoch-ùine

- `TimeoutKind`: Còig roinnean crìoch-ùine—aonad-labhairt, iomlaid, falamhachd taobh a-staigh iomlaid, feitheamh airson glas, is falamhachd seisein. Tha `sqlstate` is `message` a' co-fhreagairt ri SQLSTATE agus teacsa tùsail amais PostgreSQL 19; tha `is_fatal` a' dèanamh eadar-dhealachadh eadar `ERROR` is `FATAL`.
- `TimeoutCeiling`: Crìoch chruaidh a chuirear an sàs aig ìre an eagrachaidh, a' bhunachd-dàta, no na rola. Tha `strict_multi_org` a' solarachadh an roghainn àbhaisteach airson sgaradh ioma-eagrachaidh; tha `0` a' ciallachadh gun chrìoch aig an ìre sin. Tha `validate_child` a' diùltadh suidheachadh aig ìre an fho-cheannard a tha nas laige na suidheachadh a' phàrant; tha `validate_explicit_set` a' diùltadh an dà chuid luachan taobh a-muigh na raoin agus `0` soilleir nuair nach eil am pàrant `0` (cleachd `RESET` gus inntrigidh an àite sin); tha `clamp_to` a' teannachadh suidheachaidhean a th' ann mar-thà aig àm ruith gu crìoch a' phàrant.
- `TimeoutCfg`: Luach na crìoch-ùine a dh'fhaighnich an seisean; tha `0` a' ciallachadh nach deach iarraidh is nach gabh e dol seachad air crìoch neo-neod sam bith.
- `EffectiveTimeout`: Taghaidh `resolve` am luach as lugha neo-neod am measg nan ceithir ìrean: iarrtas seisein, eagrachadh, bunachd-dàta, is rola; tha `lock_ttl_cap_ms` air a dhearbhadh le na trì ìrean mu dheireadh a-mhàin, gun chrìoch choitcheann aig ìre a' phròiseis.
- `resolve_conn_limit`: Taghaidh e an crìoch cheangail èifeachdach as lugha am measg nan ìrean eagrachaidh, bunachd-dàta, is rola; tha `0` no luach àicheil a' ciallachadh gun chrìoch no inntrigidh aig an ìre sin. Mura h-eil gin de na trì ìrean air crìoch a shuidheachadh, tilleadh `0`.
- `TimeoutBudget`: Trì seataichean de chrìochan-ama `Instant` airson aonadan-labhairt, iomlaid, is glasan, a' nochdadh `effective_deadline`, `remaining_ms`, `remaining_dur`, agus `expired_kind`. Ma tha iad co-ionann, tha prìomhachas aig crìochan-ama glasan; thathar a' nochdadh crìochan-ama iomlaid an toiseach oir tha iad `FATAL`.

### Mearachdan & Utilitarianan

- `Error`: Mearachdan air an seòrsachadh. Tha `sqlstate` a' mapadh gu SQLSTATE PostgreSQL, tha `is_retryable` a' comharrachadh còmhstridhean as urrainn ath-chur, agus tha `to_pg_diag` a' tionndadh gu breithneachadh air a' chlàr.
- `PgDiag`: A' mapadh raointean `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` `ErrorResponse` PostgreSQL v3; a' toirt seachad `with_detail`, `with_hint`, `with_position`, `with_object`, agus togadairean airson cùisean mearachd cumanta.
- `pg_err`: 269 cunbhalan SQLSTATE agus 3,603 teampaidhean teachdaireachdan-mearachd a chaidh a ghineadh bho PostgreSQL 19 le `tool/pgErrSync.js`; bidh `lookup_errmsg_sqlstate` a' co-fhreagairt teachdaireachdan tro phàirtean litearail agus a' tilleadh an SQLSTATE.
- `Result<T>`: Aliàs toraidh a bhios an-còmhnaidh a' cleachdadh `Error`.
- `crc32`, `now_us`: Clàraich suimean-dearbhair agus uaireadair garbh le mearastachd mhicreasheconde.
