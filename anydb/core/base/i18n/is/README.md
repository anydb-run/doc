# anydb_base

Grunngerðir sameiginlegar öllum lögum anydb: samtaka- og hlutaauðkenni, leyfisbitar, lyklabil, útgáfustimplar, PostgreSQL-tölur, núllafritun `Datum`, dálkakerfis-smálotur og samræmd mistök.

Hún er aðeins háð `anydb_int` og framkvæmir enga inntakustarfsemi. Ytri lög nota hana til að lýsa samtakaeinangrun, lyklarúmismörkum, netgerðum og mistakaskilningi.

`OwnedDatum`, `SqlDecimal` og tímasetningargerðir eru notaðar samtímis af SQL-vélinni, `core/tuple`-röðunarkóðuninni og `kv/tikv`-afkóðunarleiðinni. Hákvæmisdeildar og tímaháðni verða því að vera sameiginlegar á crate-stigi og eru ekki skiptar í eiginleika eftir SQL-máli.

## Notkun

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Samtök 0 eru áskilin kerfisskránni; viðskiptasamtök verða að vera ónúll.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Hálfsleitt bil [forskeyti, strinc(forskeyti)); forskeyti sem er eingöngu 0xFF nær til enda lyklarúmsins.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-tölur styðja NaN og jákvætt og neikvætt óendanlegt.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Dálkakerfis-smálotur geyma fastbreiddar dálka og nota sérstaka bitamynd til að skrá núllgildi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Viðmót

### Auðkenni og leyfi

- `OrgId`: `u64`-auðkenni samtaka; `SYS` er 0 og áskilið kerfisskránni. `check_user` hafnar kerfissamtökunum.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: fjögursneaða nafnarúms- og skráarhlutaauðkenni (`ScopeId` veitir leiðandi einangrun fyrir sameiginleg sniðmát í A-ham; `ColId` þjónur einnig sem Fory-merki auðkenni).
- `RoleScope`: stjórnsýsluútbreiðsla hlutverks — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Þetta er eina skilgreiningin í öllu geymslunni; `to_u8` / `from_u8` eru veitt til kóðunar og afkóðunar lýsigagna.
- `StorageEpoch`: geymsluættkvísl. `advance` er notað fyrir O(1)-skörun og til að einangra úreltar verkefni.
- `PrivFlag`: leyfisbitar fyrir `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, með stuðningi fyrir bitaátverk og `ALL`-samsetningu.

### Lagaskipting geymslu

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; sjálfgefið gildi fyrir heita leiðina er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagaskipan og ritstýring fyrir `Copy`; `HOT_ONLY` er sjálfgefið gildi án aukakostnaðar; `is_hot_only` og `allows_write` eru `const fn`; bæði `Cold` og `ReadOnly` hafna ritum.

### Lykilbil

- `KeyBound`: þrjár gerðir enda — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: hálfslopið bil `[begin, end)`; býður upp á `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: næsti liður eftir forskeyti; skilar `None` fyrir autt forskeyti eða forskeyti sem inniheldur eingöngu `0xFF`.

### Útgáfa og lyklarými

- `Tso`: 64-bitas vaxandi tímamótamæling (Timestamp Oracle) sem TiKV PD úthlutar (46 efstu bitar fyrir eðlisfræðilegar millisekúndur + 18 neðstu bitar fyrir rökulegan teljara); býður upp á `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: sannreynir 24-bitas lyklarými-kenningu klustersins fyrir TiKV API v2 (efri mörk `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` skilar 4 bytum `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gefur óinnsigtlegt efra mark og skilar `[b'y']` fyrir síðasta lyklarýmið til að samræmast reglu TiKV um að `end_key` sé ekki autt.
- `KeyPrefix`: eðlisfræðilegt lykkjuforskeyti í innbyggðum stak (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); býður upp á `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: rótar einangrunarsvið á klústerstigi TiKV, sem inniheldur `Default` (`"anydb"`), `Named` (smíðað með `named`; sannreynt að vera ekki autt og án `'/'`) og `Id(KeyspaceId)`.

### Tölur og gerðir

- `PgNumeric`: endanlegar tugatalur ásamt `NaN`, `Infinity` og `-Infinity`; raðun fylgir PostgreSQL; styður greiningu, sniðun og hringingu hálfa leið frá núlli.
- `SqlType`: innbyggðar gerðir PostgreSQL 19, óteiknaðar og víðar útvíklaðar gerðir (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), auk `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` frá MariaDB og Oracle; `oid` / `from_oid` eru tvíhliða, og útvíklaðar gerðir bera einnig fram- og afturvirkar kortanir fylkja-OID.
- `OidMap`: innbyggð OID frá PostgreSQL og fast útvíkksvið `EXT_BASE`.

### Gagnamynstur

- `Datum<'a>`: lánar texta, byte-strengi og tölugildi til að afkóða án eintaks; inniheldur einnig `Date` (dagar frá Unix-tímamótum), `Time` / `TimeTz` (míkrosekúndur), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: á texta, byte-strengi og fylki og má lána aftur sem `Datum`.
- Þrístakna framsetning á `interval`-gildi PostgreSQL í mánuðum, dögum og míkrósekúndum, þar sem mánuðir og dagar eru dagatalstengdar stærðir fremur en föst tímalengd.
- Röð sem innfelur 16 gildi innan `SmallVec`.
- Fastbreitt dálkabúfer, núllbitamynd og `SelVec` fyrir val virkra raða; `SelVec` styður val á öllu og bitamasku.

### Tímatakmark

- Fimm flokkar tímatakmarka—beiðni, viðskipti, óvirkni í viðskiptum, bið eftir læsi og óvirkni sessar. `sqlstate` og `message` samsvara SQLSTATE og upprunalegum skilaboðatexta PostgreSQL 19; `is_fatal` greinir á milli `ERROR` og `FATAL`.
- Strangt hámark sem sett er á stofnunar-, gagnagrunns- eða hlutastigi. `strict_multi_org` gefur sjálfgefna gildi fyrir einangrun milli fleiri stofnana; `0` þýðir að ekkert takmark sé á viðkomandi stigi. `validate_child` hafnar stillingu á barnstigi ef hún er lausari en foreldrastillingin; `validate_explicit_set` hafnar bæði gildum utan marka og skýru `0` þegar foreldrastigið er ekki núll (notaðu `RESET` til að arfa í staðinn); `clamp_to` herfir núverandi stillingar á keyrtíma svo þær samræmast hámarki foreldrastigsins.
- Tímatakmarksgildið sem sessin óskar eftir; `0` þýðir að ekkert tímatakmark hafi verið óskað eftir og að það geti ekki farið fram yfir neitt núllmismunandi hámark.
- `resolve` velur minnsta núllmismunandi gildið á fjórum stigum: sessabeiðni, stofnun, gagnagrunn og hlut; `lock_ttl_cap_ms` ákvörðast eingöngu af síðustu þremur stigunum, án alheims takmarkar á ferlastigi.
- `resolve_conn_limit`: Velur minnsta virka tengingartakmarkið á stofnunar-, gagnagrunns- og hlutastigi; `0` eða neikvætt gildi þýðir ekkert takmark eða arf á viðkomandi stigi. Ef ekkert af stigunum þremur setur takmark skilar það `0`.
- Þrjú sett af `Instant`-loftárum fyrir beiðnir, viðskipti og læsi, sem bjóða `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Við jafntefli hafa læsitímatakmark á forgang; viðskiptatímatakmark birtist fyrst þar sem það er `FATAL`.

### Villur og hjálpaverkfæri

- Flokkaðar villur. `sqlstate` samsvarar SQLSTATE í PostgreSQL, `is_retryable` merkir endurkvæmanlegar árekstrarvillur, og `to_pg_diag` umbreytir þeim í netgreiningu.
- Myndar sviðin `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` í `ErrorResponse` PostgreSQL v3; býður `with_detail`, `with_hint`, `with_position`, `with_object` og smiði fyrir algengar villustöður.
- `pg_err`: 269 SQLSTATE-fastir og 3.603 villuskilaboðamynstur, búin til úr PostgreSQL 19 með `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` bætir skilaboðum við með beinum brotum og skilar SQLSTATE.
- `Result<T>`: Samheiti niðurstöðu sem notar alltaf `Error`.
- `crc32`, `now_us`: Skráa heildarstýringar og gróft tímaþáttakerfi með míkrósekúnduupplausn.
