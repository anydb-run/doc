# Bunús anydb

Cineálacha bunaithe a roinntear ar fud gach sraithe de anydb: aitheantóirí org agus oibiachta, beidí priviléige, raonta eochair, staimpí leagain, uimhreacha PostgreSQL, `Datum` gan chóipeáil, micreathoscairíní colúna, agus earráidí aontaithe.

Ní bhraitheann sé ach ar `anydb_int` agus ní dhéanann sé aon I/O. Úsáideann na sraitheanna uachtair é chun idirscaradh org, teorainneacha spáis eochair, cineálacha sreinge, agus lachtmhíniú theipe a thuairisciú.

Úsáidtear `OwnedDatum`, `SqlDecimal`, agus cineálacha stampála ama go comhuaineach ag inneall SQL, ag códú róanna `core/tuple`, agus ag bealach déchódaithe `kv/tikv`. Dá bhrí sin, fanann spleáchais ar dhéach agus ar am ard-mhionchruinnis roinnte ag leibhéal an chiste agus ní roinntear iad ina bhfeidhmeanna de réir dialect SQL.

## Úsáid

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tá Org 0 coinnithe ar leataobh do chatalóg an chórais; níor cheart organna gnó a bheith nialasach.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Idirghabháil leathfhoscailte [prefix, strinc(prefix)); leathnaíonn prefix 0xFF ar fad go deireadh an spáis eochair.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tacaíonn uimhreacha PostgreSQL le NaN agus le críochtheas dearfach/dhiúltach.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stóráiltear micreathoscairíní colúna le colúin le fad seasta agus úsáidtear bitmap ar leith chun nialais a thaifeadadh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Comhéadan

### Féiniúlacht agus Priviléigí

- `OrgId`: aitheantóir org `u64`; is é `SYS` an 0 agus tá sé coinnithe ar leataobh do chatalóg an chórais. Diúltaíonn `check_user` d'org an chórais.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: aitheantóirí spásainmneacha ceithre leibhéal agus oibiachtaí catalóige (`ScopeId` soláthraíonn idirscaradh tosaigh do theimpléid chomhroinnte Míne A; freastalaíonn `ColId` freisin mar Fory Tag ID).
- `RoleScope`: fairsinge riaracháin ról — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Is é an t-aon sainmhíniú amháin é ar fud an stórais iomláin; soláthraítear `to_u8` / `from_u8` chun sonraíocht a chódú agus a dhéchódú.
- `StorageEpoch`: glúin an stórála. Úsáidtear `advance` chun gearradh ar leibhéal O(1) agus chun tascanna seanaithe a idirscaradh.
- `PrivFlag`: beidí priviléige do `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, agus `MAINTAIN`, le tacaíocht do oibríochtaí beidí agus don chomhcheangal `ALL`.

### Sraitheáil stórála

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; is é `Hot` an rogha réamhshocraithe don bhealach te.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: cisealú agus polasaim scríbhneoireachta do `Copy`; is é `HOT_ONLY` an rogha réamhshocraithe gan oireadacht; is `const fn` iad `is_hot_only` agus `allows_write`; diúltaíonn `Cold` nó `ReadOnly` do scríbhneoireacht.

### Raonta eochair

- `KeyBound`: trí chineál phointe deiridh — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: idirthréimhse leathfhoscailte `[begin, end)`; soláthraíonn sé `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, agus `fingerprint`.
- `strinc`: an comharba díreach ar réamhshlabhra; fillonn sé `None` do réamhshlabhra folamh nó do réamhshlabhra ina bhfuil `0xFF` ar fad.

### Leagan agus spás eochair

- `Tso`: Oracle Timpiste 64-bhite monatónaic a dháilíonn TiKV PD (46 bhite fhisiciúla milliseicindí ard-ordaithe + 18 bhite cuntaire loighciúil íseal-ordaithe); soláthraíonn sé `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: fíoraitheann sé ID spás eochair 24-bhite an chluiche don API TiKV v2 (uaslimithe `MAX_KEYSPACE_ID = 0x00FF_FFFF`); soláthraíonn `api_v2_prefix` 4 bhait `[b'x', b2, b1, b0]`; tugann `api_v2_upper_bound` an t-uislimithe eisiach, agus fillonn sé `[b'y']` don spás eochair deireanach chun rialach `end_key` neamhfholamh TiKV a chomhlíonadh.
- `KeyPrefix`: réamhshlabhra eochair fhisiciúil ar stach istigh (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); soláthraíonn sé `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, agus `range`.
- `RootScope`: scóip insliúcháin fhéamhach leibhéal cluiche TiKV, lena bhfuil `Default` (`"anydb"`), `Named` (cruthaithe trí `named`; fíoraithe neamhfholamh agus saor ó `'/'`), agus `Id(KeyspaceId)`.

### Uimhreacha agus cineálacha

- `PgNumeric`: deiciméil theibí in éineacht le `NaN`, `Infinity`, `-Infinity`; leanann an t-ordú PostgreSQL; tacaíonn sé le parsáil, formáidiú, agus timpeallú leath-imeachta ón nialas.
- `SqlType`: 19 cineál bunaithe PostgreSQL, cineálacha leathnaithe neamhtheicniúla agus leitheada (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), in éineacht le `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` ó MhariaDB agus ó Oracle; tá `oid` / `from_oid` dhéthreoch, agus cuimhneacheann cineálacha leathnaithe mapálacha array-OID chun tosaigh/ais freisin.
- `OidMap`: OID dúchais PostgreSQL agus raon leathnaithe seasta `EXT_BASE`.

### Samhail Sonraí

- `Datum<'a>`: Iasachtóidh sé téacs, sreanganna baithe, agus luachanna uimhriúla chun dechódú gan chópú a dhéanamh; cuimsíonn sé freisin `Date` (lá ón bpointe tosaigh Unix), `Time` / `TimeTz` (mícroseicindí), `Interval`, `Vector`, `Oid`, agus `Jsonb`.
- `OwnedDatum`: Úinéireacht aige ar théacs, sreanganna baithe, agus veicteoirí, agus is féidir é a iasachtú arís mar `Datum`.
- Léiriú trí chomhpháirt d'`interval` PostgreSQL i míonna, laethanta agus micreashoicindí, áit a bhfuil na míonna agus na laethanta meáchain bhunaithe ar an bhféilire seachas ar fhadanna ama seasta.
- Sraith a chuireann 16 luach isteach go díreach laistigh d'`SmallVec`.
- Buffar colúin le leithead seasta, maitrís bhití neamhbhailí, agus `SelVec` le haghaidh roghnú sraitheanna gníomhacha; tacaíonn `SelVec` le roghnú-uile agus le masc-bhíte.

### Teorainn ama

- Cúig chatagóir teorainneacha ama—abairt, idirbheart, neamhghníomhachtain san idirbheart, fanacht ar ghlas, agus neamhghníomhachtain na seisiúin. Mapálann `sqlstate` agus `message` go SQLSTATE PostgreSQL 19 agus go téacs na buan-theachtaireachta; idirdhealaíonn `is_fatal` idir `ERROR` agus `FATAL`.
- Uasteorainn chrua a chuirtear i bhfeidhm ag leibhéal an eagraíochta, an bhunachair sonraí, nó an ról. Soláthraíonn `strict_multi_org` an réamhshocru don scaradh il-eagraíochta; ciallaíonn `0` nach bhfuil teorainn ag an leibhéal sin. Diúltaíonn `validate_child` do shocrú ar leibhéal fo-thaobh atá níos laige ná a thuismitheoir; diúltaíonn `validate_explicit_set` do luachanna lasmuigh den raon agus do `0` follasach nuair nach nialasach an tuismitheoir (úsáid `RESET` chun oidhreacht a fháil ina ionad); déanann `clamp_to` na socruithe atá ann cheana a théarnamh ag an am rite go dtí uasteorainn an thuismitheora.
- An luach teorann ama a d'iarr an seisean; ciallaíonn `0` nach ndearnadh é a iarraidh agus nach féidir aon uasteorainn neamh-nialasach a sheachaint.
- Roghnaíonn `resolve` an luach is lú nach nialasach ar fud na gceithre leibhéal: iarratas an tseisiúin, eagraíocht, bunachar sonraí, agus rol; cinntear `lock_ttl_cap_ms` ag na trí leibhéal deireanacha amháin, gan aon uasteorainn dhomhanda ag leibhéal an phróisis.
- Roghnaíonn `resolve_conn_limit` an t-uasteorainn éifeachtach is lú do nascanna idir na leibhéil eagraíochta, bunachair sonraí, agus ról; ciallaíonn `0` nó luach diúltach gan teorainn ná oidhreacht ag an leibhéal sin. Mura socraíonn aon cheann de na trí leibhéal teorainn, ar a fhilleann sé `0`.
- Trí thacar spriocdhátaí `Instant` do abairtí, idirbhearta, agus glasa, ag nochtadh `effective_deadline`, `remaining_ms`, `remaining_dur`, agus `expired_kind`. I gcás cothromaíochta, tá tosaíocht ag teorainn ama glasa; tugtar teorainn ama idirbheart chun solais ar dtús toisc gur `FATAL` iad.

### Earráidí & Uirlisí

- Earráidí catagóirithe. Mapálann `sqlstate` go SQLSTATE PostgreSQL, comharthaíonn `is_retryable` coinbhleachtaí athdhéanacha, agus tiontaíonn `to_pg_diag` iad ina dtáscarán ar an líne.
- Mapálann sé na réimsí `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` d'`ErrorResponse` PostgreSQL v3; soláthraíonn sé `with_detail`, `with_hint`, `with_position`, `with_object`, agus tionscnóirí do chásanna coitianta earráide.
- `pg_err`: 269 tairiseach SQLSTATE agus 3,603 teimpléad teachtaireachta earráide a ghintear ó PostgreSQL 19 le `tool/pgErrSync.js`; meaitseálann `lookup_errmsg_sqlstate` teachtaireachtaí de réir earnánna litriúla agus an SQLSTATE a thabhairt ar ais.
- `Result<T>`: Aliás toraidh a úsáideann `Error` i gcónaí.
- `crc32`, `now_us`: Suimeanna seiceála a thaifeadadh agus clog gharaigh le taifeach mhicreashoicind.
