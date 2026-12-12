# anydb_base

Seòrsaichean bunasach a tha co-roinnte thar gach sreath de anydb: aithne thasantaich is oibicht, bitichean cead, raon-iuchraichean, bràiste-bhreis, àireamhan PostgreSQL, `Datum` gun chopa, micro-baidsean colbhach is mearachdan aon-ghnàthaichte.

Chan eil e an urra ri ach `anydb_int`, chan eil e a' dèanamh IO. Bidh sreathan nas àirde a' cleachdadh e gus leantainn tasantaich, crìochan spas-iuchrach, seòrsaichean air-loidhne is ciall fhailligeadh a mhìneachadh.

Tha `OwnedDatum`, `SqlDecimal` is seòrsaichean bràiste-bhreis air an cleachdadh aig an aon àm le inneal SQL, codachadh sreath `core/tuple` is slighean dhiodearach `kv/tikv`, mar sin tha eisimeileachdh decimil àrd-ghnàth is ùine a' fuireach co-roinnte aig ìre crate, gun a bhith a' sgaradh feartan a rèir dialact SQL.

## Cleachdadh

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tha tasanta 0 air a shàbhaileadh don chatalog siostaim; feumaidh tasantaichean gnìomhachaidh a bhith neo-nul.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Raon leth-fhalamh [prefix, strinc(prefix)); leigidh roimh-ghin 0FF uile-sa sìos gu deireadh spas-iuchrach.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tha numeric PostgreSQL a' cur taic ri NaN is neo-chrìochnachd dearbh is àicheil.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Bidh micro-baidsean colbhach a' savaladh colbaichean leinn sgiobalta, is a' cleachdadh bitmap annasach airson luachan falamh a chlàradh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Eadar-aghaidh

### Aithne is Cead

- `TenantId`: aithne `u64` tasanta, tha `SYS` a' ciallachd 0 is air a shàbhaileadh don chatalog siostaim; bidh `check_user` a' cur às do thasanta siostaim.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: aithnean oibicht chatalog is nan ceithir ìrean nanas-raoin (`ScopeId` airson leantainn roimh-ghin teimpleid cho-roinnte Mod A, `ColId` air a chleachdadh cuideachd mar ID Tag Fory).
- `RoleScope`: farsaingd riaghlaidh pàirtean, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, mìneachadh singilte tron t-seirbheis gu lèir, `to_u8` / `from_u8` airson codachadh is dhiodearachadh meata-dhàta.
- `StorageEpoch`: gineal eileagair-stòraidh, bidh `advance` a' cleachdadh airson gearradh O(1) is leantainn obair chanaich.
- `PrivFlag`: bitichean cead `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, le taic do dh'obairichean bitichean is cothlamadh `ALL`.

### Sreathadh Stòraidh

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, tha slighe teth a' gabhail `Hot` mar dhùil.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: sreathadh is poileasaid sgrìobh `Copy`, tha `HOT_ONLY` na dhùil gun chosgais, `is_hot_only` is `allows_write` nan `const fn`; bidh `Cold` no `ReadOnly` a' cur às do sgrìobhadh.

### Raon Iuchraich

- `KeyBound`: trì ceann-phasgan - `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: raon leth-fhalamh `[begin, end)`, a' toirt seachad `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` is `fingerprint`.
- `strinc`: an leanadair dhìreach air roimh-ghin; bidh roimh-ghin fhalamh no roimh-ghin 0FF uile-sa a' tilleadh `None`.

### Dreach is Spas-Iuchrach

- `Tso`: oraclaiche bràiste-bhreis mono-tonach 64-bit air a dhìleagadh le TiKV PD (46 bit àrda eileamaideil milliseakan + 18 ìosal cunntaire loidsigeach), a' toirt seachad `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: dearbhadh ID spas-iuchrach 24-bit a' chluimh TiKV API v2 (uast `MAX_KEYSPACE_ID = 0x00FF_FFFF`), bidh `api_v2_prefix` a' toirt a-mach 4 bytes `[b'x', b2, b1, b0]`; bidh `api_v2_upper_bound` a' toirt crìoch uachdar aisteil, bidh spas-iuchrach mu dheireadh a' tilleadh `[b'y']` gus aonachadh ri riaghailt `end_key` neo-fhalamh TiKV.
- `KeyPrefix`: roimh-ghin iuchair fiosaigeach le stòras-stac san-raon (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), a' toirt seachad `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` is `range`.
- `RootScope`: raon leantainn fùirich ìre chluimh TiKV, a' gabhail a-steach `Default` (`"anydb"`), `Named` (a' togail le `named` a' dearbhadh gu bheil e neo-fhalamh is gun `'/` ann) is `Id(KeyspaceId)`.

### Àireamhan is Seòrsaichean

- `PgNumeric`: decimil crìochail a bharrachd air `NaN`, `Infinity`, `-Infinity`, le sgrìobhadh a' leantainn PostgreSQL; taic ri parsachadh, foirmleachadh is lùghdachadh leth air falbh bho niallas.
- `SqlType`: 19 seòrsa a-staigh PostgreSQL, seòrsaichean leud-àrd gun sian is leud àrd (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), a bharrachd air `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` bho MariaDB is Oracle; mapaidh dhà-shligheach `oid` / `from_oid`, bidh seòrsaichean leud-àrd a' toirt mapaidh array OID shuidhichte is a-choimeasach.
- `OidMap`: OID tùsaidh PostgreSQL is raon leudachaidh seasmhach `EXT_BASE`.

### Modal Dàta

- `Datum<'a>`: iomradh air teacsa, sreang bytes is àireamhan, dhiodearachadh gun chopa; a bharrachd air `Date` (latha bho eileamaid Unix), `Time` / `TimeTz` (microsiakan), `Interval`, `Vector`, `Oid` is `Jsonb`.
- `OwnedDatum`: tha teacsa, sreang bytes is vector aig e fhèin, faodar a chleachdadh a-rithist mar iomradh `Datum`.
- `PgInterval`: riochd thri-phàirteach mìosan, latha is microsiakan airson `interval` PostgreSQL, far a bheil mìosan is latha nan cruth cailbhir nach e fad seasmhach.
- `RowSlice<'a>`: sreath le 16 luach inline ann an `SmallVec`。
- `BatchChunk`: bhuafan colbh leann fìos, bitmap-fhalamh agus taghadh sreathan gnìomhach `SelVec`; tha `SelVec` a' cur taic ris an taghadh gu lèir agus am putan bit。

### Faoileachadh

- `TimeoutKind`: coigcheapan de fhaoileachadh - aithghearr, transa, cianail a-staigh transa, feitheamh luach, agus cianail seisein; tha `sqlstate` agus `message` a' freagairt ri SQLSTATE agus teacsa PostgreSQL 19, tha `is_fatal` a' dealachadh `ERROR` bho `FATAL`。
- `TimeoutCeiling`: uachdar cruaidh air a chur air cùis, bunas-dàta no rùil; bheir `strict_multi_tenant` luach stamh airson earrannadh iomilteach; `0` a' ciallachadh nach eil uachdar ann an an cùis. Tha `validate_child` a' toirt air falbh suidheachadh nas fharsainge na an t-seannar phàrant, tha `validate_explicit_set` a' toirt air falbh luach a-muigh agus `0` soilleir (cleachd `RESET` airson oidirbh) nuair nach eil an t-seannar phàrant neoni, tha `clamp_to` a' teannachadh suidheachadh ann an obair a rèir an t-seannra phàrant。
- `TimeoutCfg`: luach faoileachaidh a tha seisein ag iarraidh, `0` a' ciallachadh nach eil iarrtas ann, chan urrainn seachain uachdar sam bith nach eil neoni。
- `EffectiveTimeout`: tha `resolve` a' gabhail an luach as lugha nach eil neoni eadar an t-iarrtas seisein agus na cùisean cùis, bunas-dàta, rùil; chan eil `lock_ttl_cap_ms` air a dhearbhadh ach le na trì cùisean mu dheireadh, chan eil uachdar cruaidh ann an ìre phròiseis。
- `resolve_conn_limit`: a' gabhail an uachdar ceangail as lugha nach eil neoni eadar na trì cùisean - cùis, bunas-dàta, rùil; `0` agus àireamh-dhiùlach a' ciallachadh nach eil uachdar ann an an cùis no gu bheil oidirbh; ma dh'fhalbhas gach cùis gun uachdar, thèid `0` a thilleadh。
- `TimeoutBudget`: trì seataichean de `Instant` mu dheireadh airson aithghearr, transa agus luach; a' toirt `effective_deadline`, `remaining_ms`, `remaining_dur` agus `expired_kind`; nuair a tha co-chothrom, tha luach a' buannach, tha faoileachadh transa a' buannach le `FATAL` airson a' chur gu bàrr。

### Mearainn agus uirlisichean

- `Error`: mearainn ro-innse, `sqlstate` a' mapadh SQLSTATE PostgreSQL, `is_retryable` a' comharrachadh co-chonnan ath-tharrachail, `to_pg_diag` a' tionndadh gu diagnosis air-loidhne。
- `PgDiag`: a' mapadh raointean `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de `ErrorResponse` v3 PostgreSQL, a' toirt `with_detail`, `with_hint`, `with_position`, `with_object` agus structairean mearainn àbhaisteach。
- `pg_err`: 269 cunbhalach SQLSTATE agus 3603 ìomhaigh mearainn air an gineil le `tool/pgErrSync.js` bho PostgreSQL 19; tha `lookup_errmsg_sqlstate` a' lorg mearainn le eadar-dhealachadh litreach agus a' tilgeil SQLSTATE。
- `Result<T>`: ainm eile a tha gu math sèidichte a' cleachdadh `Error`。
- `crc32`, `now_us`: dearbhadh clàraidh agus uaire ìre-micromionaid le mionaideachd。
