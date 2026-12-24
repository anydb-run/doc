# Bunús anydb

Cineálacha bonnacha atá roinnte ag gach leibhéal anydb: sainaithnithe eagraíochtaí agus oibiacht, bearta ceadanna, raonta eochrach, staimpsíl ama leagain, cineálacha uimhriúla PostgreSQL, `Datum` nialaschóipe, micribhaisc cholbhnacha agus earráid aontaithe.

Ní bhraitheann an modúl seo ach ar `anydb_int` agus ní bhíonn aon oibríocht I/O ann. Úsáidann modúil uachtair é chun scaradh eagraíochta, teorainneacha spáis-eochrach, cineálacha seolta líonra agus semintíocht teip a dhíscríobh.

Úsáidtear `OwnedDatum`, `SqlDecimal` agus cineálacha staimpsíl ama go comhthreomhar ag inneall SQL, ag cóidiú sraitheanna `core/tuple` agus ag bealaí dhíchóide `kv/tikv`. Mar sin, coinnítear spleáchais ar dheachaimí ard-éagsúlachta agus ar am comhroinnte ag leibhéal an crate, agus ní roinntear iad ina ngnéithe éagsúla de réir dialeacht SQL.

## CPU a thomhas de réir iarratais

Léann `cpu::CpuMeter` clog CPU an snáithín nuair a thosaíonn agus a chríochnaíonn tasc asionachasach. Ní chuirtear am foscáilte ag fanacht le líonra nó glas sa chuntas. Is é soicind amháin an teorainn ama CPU aonair don ghrúpa réamhshocraithe na seirbhíse óstacha.

Is taifead seasta 128 bhite é `UsageSlice` a thugann an croí oibre don bhailitheoir. Is uimhir sheasta úsáideoirí bunachar sonraí í `user_id` ag an bhfíordheimhniú; ciallaíonn nialas nach bhfuil sí leagtha as. Coinníonn `cpu_ns` nanaisgoirí CPU an snáithín agus déantar iad a chruinniú de réir úsáideora sula n-athraítear iad. Ní ghlacann ról logála isteach ná cuntais tionscnamhacha i mícreachónaid leis an gcuntas.

## Sampla úsáide

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Coinnítear eagraíocht 0 ar leataobh do threorach an chórais; ní mór go mbeadh luach neamh-nialas ag eagraíochtaí gnó.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Raon clós ar an taobh clé, oscailte ar an taobh deas [prefix, strinc(prefix)); is féidir le roimhsheasúr 0FF iomlán leathnú go deireadh an spáis-eochrach.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tacaíonn na cineálacha uimhriúla PostgreSQL le NaN agus le neamhchríochtaí dearfacha agus diúltacha.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stóráiltear micribhaisc cholbhnacha colbhní le leithead seasta agus úsáidtear léarscáil bhíonta ar leith chun luachanna folama a thaifeadadh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Comhéadan

### Aitheantas agus ceadanna

- `OrgId`: sainaithneoir eagraíochta den chineál `u64`; freagraíonn `SYS` do 0 agus coinnítear é ar leataobh do threorach an chórais. Diúltóidh `check_user` d'eagraíocht chórais.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：sainaithnitheoirí do spásanna ainmneacha ceithre leibhéal agus do réada clár.
- `RoleScope`: raon rialaithe ról — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Is uathúil an sainmhíniú seo ar fud an chórais chódaithe; soláthraíonn sé modhanna `to_u8` / `from_u8` chun sonraí mheithe a chódú agus a dhíchódú.
- `StorageEpoch`: glúin stórála. Úsáidtear `advance` chun gearrthógáil O(1) a chur chun feidhme agus tascanna imithe in éag a scaradh.
- `PrivFlag`: bearta ceadanna a chomhfreagraíonn do `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` agus `MAINTAIN`; tacaíonn sé le hoibríochtaí bit ar bit agus le cumasc `ALL`.

### Sraitheáil stórála

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; is é `Hot` an réamhshocru don bhealach te.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: straitéis leibhéalaithe agus scríbhneoireachta do `Copy`; is é `HOT_ONLY` an luach réamhshocraithe gan chostas; is `const fn` iad `is_hot_only` agus `allows_write`; diúltóidh `Cold` nó `ReadOnly` do scríbhneoireacht.

### Raonta eochrach

- `KeyBound`: trí chineál deiridh — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: raon leath-oscailte `[begin, end)`; soláthraíonn sé `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` agus `fingerprint`.
- `strinc`: an t-eochair a thagann díreach tar éis an roimhsheasúir; má tá an roimhsheasúr folamh nó má tá 0FF uile ann, faigheann `None`.

### Leagan agus spás eochair

- `Tso`: réamhaisnéiseoir staimpsíl ama 64-bit monatóna ardaithe a shannann PD TiKV (46 mbhít arda milliseicindí fisiciúla + 18 mbhít íseal comhaireadheoir loighciúil); soláthraíonn sé `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID spáis-eochrach clúise 24-bit a fhíoraíonn API v2 TiKV (uasteorainn `MAX_KEYSPACE_ID = 0x00FF_FFFF`); scaoileann `api_v2_prefix` amach 4 bhít `[b'x', b2, b1, b0]`; faigheann `api_v2_upper_bound` an teorainn uachtair eisiúcháin, agus faigheann an spás-eochrach deireanach `[b'y']` chun rialacha TiKV maidir le `end_key` neamhfolamh a chomhlíonadh.
- `KeyPrefix`: roimhsheasúr eochrach fisiciúil comhtháite sa staca (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); soláthraíonn sé `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` agus `range`.
- `RootScope`: raon scartha fréamha ag leibhéal an chlúise TiKV, lena n-áirítear `Default` (`"anydb"`), `Named` (tógta trí `named`; fhíoraítear nach bhfuil sé folamh agus nach bhfuil `'/'` ann) agus `Id(KeyspaceId)`.

### Uimhreacha agus cineálacha

- `PgNumeric`: deachaimí ginearálta agus `NaN`, `Infinity`, `-Infinity`; leanann ordú PostgreSQL; tacaíonn sé le parsáil, formáidiú agus slánú leath-ó'n nialas.
- `SqlType`: cineálacha isteach PostgreSQL 19, cineálacha gan comhartha agus cineálacha leathnaithe leathan (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), in éineacht le `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ó chuid MariaDB agus Oracle; déantar `oid` / `from_oid` a thiontú sa dá threo, agus iolraíonn cineálacha leathnaithe mapaí OID aonair sa dá threo freisin.
- `OidMap`: OID dúchasacha PostgreSQL agus an raon leathnaithe seasta `EXT_BASE`.

### Samhail Sonraí

- `Datum<'a>`: Déanann sé dechódú gan chóipeáil trí theicnící téacs, sreanga baithe agus luachanna a fhuinneamh; cuimsíonn sé freisin `Date` (laethanta ó choinnleacht Unix), `Time` / `TimeTz` (micreaghnátha), `Interval`, `Vector`, `Oid` agus `Jsonb`.
- `OwnedDatum`: Tá teicnící téacs, sreanga baithe agus veicteoirí aige; is féidir iad a fhuinneamh arís mar `Datum`.
- An cineál `interval` PostgreSQL a léirítear trí thrí chomhpháirt — míonna, laethanta agus micreaghnátha — ina bhfuil na míonna agus na laethanta ina thomhas ama bunaithe ar fhéile, seachas luachanna le fad ama seasta.
- Struchtúr rónna a chomhthaifeann 16 luach go díreach i `SmallVec`.
- Cuimsíonn sé buafoilí colúin le leithead seasta, léarscáil bhití do luachanna folmha agus `SelVec` le haghaidh roghnú earnálacha gníomhacha; tacaíonn `SelVec` le roghnú iomlán agus le mascanna bhití.

### Teorainn ama

- Cúig ghrúpa ama teoranta — abairt, idirbheart, fómhar in idirbheart, fanacht faoin nglas agus fómhar an tsheisiúin. Freagraíonn `sqlstate` agus `message` do SQLSTATE agus do theacs bunmheseáin PostgreSQL 19; úsáideann `is_fatal` chun idirdhealú a dhéanamh idir `ERROR` agus `FATAL`.
- Uasteorainn chrua a chuirtear i bhfeidhm ag leibhéal an eagraíochta, an bhunachair sonraí nó an ról. Soláthraíonn `strict_multi_org` luach réamhshocraithe do scaradh il-eagraíochta; ciallaíonn `0` nach bhfuil srian ag an leibhéal sin. Díreachaíonn `validate_child` socrúcháin chlainne atá níos fola ná an tuismitheoir; díreachaíonn `validate_explicit_set` luachanna lasmuigh den raon agus `0` a chuirtear chun cinn go sainráite nuair nach bhfuil an tuismitheoir nialasach (úsáid `RESET` chun oidhreacht a dhéanamh); déanann `clamp_to` an socrúchán reatha a théarnamh ag an-am rith chun comhréir a bheith aige leis an uasteorainn tuismitheora.
- Luach ama teoranta a iarrann an seisiún; ciallaíonn `0` nach ndearnadh iarratas, agus ní féidir aon uasteorainn neamhnialasach a sheachaint.
- Roghnaíonn `resolve` an luach neamhnialasach is lú idir ceithre leibhéal — iarratas an tsheisiúin, eagraíocht, bunachar sonraí agus ról; ní chinntear `lock_ttl_cap_ms` ach ag na trí leibhéal dheireanacha, gan uasteorainn dhomhanda ag leibhéal an phróisis.
- `resolve_conn_limit`: Roghnaíonn sé an uasteorainn is lú éifeachtaigh do líon nasc idir na leibhéil eagraíochta, bunachair sonraí agus ról; ciallaíonn `0` nó luach diúltach nach bhfuil srian ag an leibhéal sin nó go n-oidhritear é ón leibhéal uachtarach. Mura bhfuil srian socraithe ag aon cheann de na trí leibhéal, filltear `0`.
- Cuimsíonn sé trí ghrúpa de spriocdhátaí `Instant` — abairt, idirbheart agus glas — agus soláthraíonn sé `effective_deadline`, `remaining_ms`, `remaining_dur` agus `expired_kind`. Nuair a bhíonn siad coibhéann, tugtar toscaíocht d'ama teoranta an ghlais; is é ama teoranta an idirbhirt a bhuaileann ar dtús, toisc gurb é `FATAL` a leibhéal.

### Earráidí & Uirlisí

- Earráidí catagóireáilte. Freagraíonn `sqlstate` do SQLSTATE PostgreSQL, marcáiltear `is_retryable` do choinbhleachtaí in-athráite, agus déanann `to_pg_diag` iad a thiontú go faisnéis dhianagnóiseach tarchur líonra.
- Mapáiltear na réimsí `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i `ErrorResponse` v3 PostgreSQL; soláthraítear `with_detail`, `with_hint`, `with_position`, `with_object` agus tógálaithe do chásanna coitianta earráide.
- `pg_err`: 269 tairiseach SQLSTATE agus 3,603 teimpléad teachtaireachta earráide a ghintear ó PostgreSQL 19 ag `tool/pgErrSync.js`; déanann `lookup_errmsg_sqlstate` meaitseáil ar theachtaireachtaí trí chodáin litrealacha agus filltear SQLSTATE.
- `Result<T>`: Ailias toraidh a úsáideann `Error` i gcónaí.
- `crc32`, `now_us`: Taifeadann siad seiceáil-suim agus clog garbh-chreimnigh le cruinneas micreaghnáth.
