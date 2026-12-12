# anydb_base

Cineálacha bunúsacha a roinntann gach céim in anydb: aithintí úsáideoirí agus réadaí, slata ceada, raonta íon, stapaí leagan, luachanna uimhríocha PostgreSQL, `Datum` gan chóipeáil, micreabairteanna cholúnaí agus earráid aonadach.

Ní bhraicheann sé ach ar `anydb_int`, ní dhéanann sé aon IO. Úsáideann na céimeanna uachtaraí é chun scaradh úsáideoirí, teorainneacha spáis íon, cineálacha ar an líne agus semantach teip a chur in aithne.

Úsáidtear `OwnedDatum`, `SqlDecimal` agus cineálacha stampaí ama in éineacht leis an innlíne SQL, codáil línte `core/tuple` agus bealaíí dhíchódaithe `kv/tikv`; mar sin coinnítear deachú ardchruinnis agus spleáchas ama ar leibhéal roinnte an crate, gan gnéithe a bhriseadh de réir dialeacht SQL.

## Úsáid

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Cinnítear an t-úsáideoir 0 do chatalog an chórais; caithfidh úsáideoirí gnotha a bheith neamh-nialas.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Raon leathoscailte [prefix, strinc(prefix)); síneann réamhíne 0xFF iomlán deireadh an spáis íon.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tacaíonn numeric PostgreSQL le NaN agus le neamhchríoch dhearfach agus diúltach.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Saicheann micreabairteanna cholúnaí colúin leithead seasta, agus úsáideann siad léaráid bhite ar leith chun luachanna folmha a thaifeadadh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Comhéadain

### Aithintí agus Ceadaí

- `TenantId`: aitheant `u64` don úsáideoir; is é 0 `SYS` agus cinnítear do chatalog an chórais; dhiúltaíonn `check_user` an t-úsáideoir córais.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: aithintí réadaí catáil agus spásainmna ceithre leibhéil (`ScopeId` chun scaradh réamhsholáthair a chumhdaíocht i gCás A, `ColId` chomhfreagairt Tag ID Fory freisin).
- `RoleScope`: réimse ról riarach, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, an t-únchóip choinnín sa bhacáin; `to_u8` / `from_u8` don mheidin-dhát a choineáil agus a dhíchódú.
- `StorageEpoch`: ginealach stórála; `advance` chun gearrtha O(1) agus chun tascanna sean a scaradh.
- `PrivFlag`: slata ceada `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, le tacaíocht do ghnáthphróiseáil bhite agus cumasc `ALL`.

### Ceamhardú Stórála

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; `Hot` mar réamhshocruit ar an mbhealach te.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: ceamhardú agus polasí scríbe `Copy`; `HOT_ONLY` mar luach réamhshocraithe gan chostas, `is_hot_only` agus `allows_write` mar `const fn`; dhiúltaíonn `Cold` nó `ReadOnly` scríobh.

### Raonta Íon

- `KeyBound`: trí thearna: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: raon leathoscailte `[begin, end)`, le `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` agus `fingerprint` ar fáil.
- `strinc`: an t-eolas díreach ina dhia don réamhíne; `None` as folamh nó as réamhíne 0xFF iomlán.

### Leagananna agus Spás Íon

- `Tso`: Oracle Amaíon 64 bhite a mhonatóine a dháilíonn PD TiKV (46 bhite ar aghaidh do mhílaoirí fisiciúla + 18 bhite ar an mbun do ríomhaire loighciúil), le `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: seiceáil ID spáis íon 24 bhite don API TiKV v2 (uasmhéid `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` ag asgabháil 4 bhite `[b'x', b2, b1, b0]`; `api_v2_upper_bound` a ghearrt uachtarach eitriúch, `[b'y']` as an spás íon deireanach chun rialacha `end_key` neamhfholmha TiKV a chomhaontú.
- `KeyPrefix`: réamhíne fisiciúil íon ar stáic inlíne (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), le `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` agus `range`.
- `RootScope`: raon scartha fréadach ar leibhéal an grúpa TiKV, le `Default` (`"anydb"`), `Named` (cruthaítear le `named` agus seiceáiltear go bhfuil sé neamhfholamh agus nach bhfuil `'/'` ann) agus `Id(KeyspaceId)`.

### Luachanna agus Cineálacha

- `PgNumeric`: deachú críochaithe in éineacht le `NaN`, `Infinity`, `-Infinity`; ordú de réir PostgreSQL; tacaíocht do phárseáil, formáidiú agus cláraíocht leath-íoc ó nialas.
- `SqlType`: 19 chineál inmhartha PostgreSQL, cineálacha gan chomhartha agus ardhleath leathan (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), in éineacht le `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ó MariaDB agus Oracle; léirmhíniú dachta `oid` / `from_oid`, agus léirmhíniú dearfach agus athdhéanta OID ailt do chineálacha leathanta.
- `OidMap`: OID ábhartha PostgreSQL agus raon leathantach seasta `EXT_BASE`.

### Samhail Dáta

- `Datum<'a>`: asur téacs, sreang bhitheanna agus luachanna uimhríocha, díchódú gan chóipeáil; chomh maith le `Date` (lána ó éra Unix), `Time` / `TimeTz` (míclaoirí), `Interval`, `Vector`, `Oid` agus `Jsonb`.
- `OwnedDatum`: úinéir téacs, sreang bhitheanna agus veictheoirí, in-asúrtha arís mar `Datum`.
- `PgInterval`: cur síos trí chodán – míonna, laethanta agus míclaoirí – do `interval` PostgreSQL; is méideanna calaiméadacha iad na míonna agus na lá, ní fad ama seasta.
- `RowSlice<'a>`: sraith inlíne le 16 luach in `SmallVec`.
- `BatchChunk`: buféar colúin le leithead seasta, maitrís bhití do luachanna nialasacha, agus roghnú sraitheanna gníomhacha trí `SelVec`; tacaíonn `SelVec` le roghnú uile agus le masc bití.

### Srian ama

- `TimeoutKind`: cúig chineál srian ama — abairt, trasdul, fómhar laistigh de thrasdul, fanacht glas, agus fómhar seisiúin; freagraíonn `sqlstate` agus `message` do SQLSTATE agus don téacs bunaidh in PostgreSQL 19, agus idirbhinníonn `is_fatal` idir `ERROR` agus `FATAL`.
- `TimeoutCeiling`: uasteorainn dhaingean a chuirtear i bhfeidhm ag leibhéal an chustaiméara, an bhunachair sonraí nó an ról; tugann `strict_multi_tenant` an luach réamhshocraithe do scaradh ilchustaiméara. Ciallaíonn `0` nach bhfuil srian ar an leibhéal sin. Diúltaíonn `validate_child` do chumraíocht fho-leibhéil atá níos leithne ná an leibhéal máthair; nuair nach nialasach an leibhéal máthair, diúltaíonn `validate_explicit_set` do luachanna lasmuigh den teorainn agus do `0` follasach freisin (úsáid `RESET` chun oidhreacht a fháil ina ionad); ag an am rite, ghéaraíonn `clamp_to` an chumraíocht atá ann cheana de réir an leibhéil mháthair.
- `TimeoutCfg`: an luach srian ama a iarrann an seisean; ciallaíonn `0` nach ndearnadh aon iarratas, agus ní féidir aon uasteorainn neamh-nialasach a sheachaint.
- `EffectiveTimeout`: tógann `resolve` an luach neamh-nialasach is lú as iarratas an tseisiúin agus na ceithre leibhéal — custaiméar, bunachar sonraí, rol; ní chinntear `lock_ttl_cap_ms` ach ag na trí leibhéal deireanacha, agus níl aon uasteorainn dhomhanda ag leibhéal an phróisis ann.
- `resolve_conn_limit`: tógann sé an t-uasteorainn cheangail éifeachtach is lú as na trí leibhéal — custaiméar, bunachar sonraí, rol; ciallaíonn `0` agus luachanna diúltacha nach bhfuil srian ar an leibhéal sin nó go bhfuil oidhreacht á húsáid; mura bhfuil srian ar cheachtar de na trí leibhéal, aisíocann sé `0`.
- `TimeoutBudget`: trí thacar de chnoic-theirmin `Instant` do abairt, trasdul agus glas; tugann sé `effective_deadline`, `remaining_ms`, `remaining_dur` agus `expired_kind` ar fáil. I gcás comhionannais, tá praitheas ag an glos; tuairiscítear srian ama trasdul ar dtús toisc go bhfuil `FATAL` aige.

### Earráidí agus uirlisí

- `Error`: earráidí aicmithe; mapálann `sqlstate` do SQLSTATE PostgreSQL, marcálann `is_retryable` coinbhleachtaí is féidir a athdhéanamh, agus tiontaíonn `to_pg_diag` iad ina ndiagnóis ar líne.
- `PgDiag`: mapálann sé réimsí `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de `ErrorResponse` PostgreSQL v3; tugann sé `with_detail`, `with_hint`, `with_position`, `with_object` agus tógálaithe do na hearráidí is coitianta ar fáil.
- `pg_err`: 269 tairiseach SQLSTATE agus 3603 teimpléad earráide a ghintear ó PostgreSQL 19 ag `tool/pgErrSync.js`; déanann `lookup_errmsg_sqlstate` teacht le teachtaireachtaí bunaithe ar phíosaí litreachais agus aisíocann sé SQLSTATE.
- `Result<T>`: ainm altair do thoradh a úsáideann `Error` go buan.
- `crc32`, `now_us`: cruthúnas taifeadta agus clog garbh ar leibhéal na míoseagind.
