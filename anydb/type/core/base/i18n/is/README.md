# anydb_base

Samtíma-efnaðir grunnflokkar sem allir lagir í anydb deila: auðkenntökur fyrir skipulag og hluti, leyfisbitar, lyklabil, útgáfutímastimplar, tölutegundir PostgreSQL, núllafritun `Datum`, dálkavinnslu-smálotur og samræmd villumeðferð.

Þessi eining er aðeins háð `anydb_int` og framkvæmir engar I/O-aðgerðir. Yfirbyggingareiningar nota hana til að lýsa aðskilnaði skipulags, mörkum lyklarúms, netflutningstegundum og merkingu mistaka.

`OwnedDatum`, `SqlDecimal` og tímastimplategundir eru notaðar samtímis af SQL-vélinni, línukóðun í `core/tuple` og afkóðunarleiðinni í `kv/tikv`. Því eru hákvæmis tíugakerfi og tímaþættir haldnir sameiginlegir á crate-stigi og skildir ekki í mismunandi eiginleika eftir SQL-dialektum.

## CPU-mæling eftir beiðni

`cpu::CpuMeter` les CPU-klokku þráðarins þegar ósamhliða verkefni hefst og lýkur. Tími sem eytt er í bið eftir neti eða lásum telst ekki með. Sjálfgefinn CPU-tímaþröskuldur fyrir einu sinni hjá hýstu þjónustuhópnum er 1 sekúnda.

`UsageSlice` er fast 128-bahta skráning sem vinnukjarninn afhendir safnara. `user_id` er stöðugt gagnagrunnsnotandanúmer frá vottun; núll táknar að engin tilheyrsla sé fyrir hendi. `cpu_ns` varðveitir CPU-nanosekúndur þráðarins og er tekið saman eftir notanda áður en það er umreiknað. Innskráningarhlutverk og greiningartalningar á míkrósekúndustigi teljast ekki með í gjaldtölu.

## Dæmi um notkun

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Skipulag 0 er varið fyrir kerfisskráar; rekstrarskipulag verður að vera ónúllgildi.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Lokað-opna bil [prefix, strinc(prefix)); forlokk með öllum 0xFF getur stækkað að enda lyklarúmsins.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tölutegundir PostgreSQL styðja NaN og jákvæð og neikvæð óendanleg gildi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Dálkavinnslu-smálotur geyma dálka með föstu breidd og nota sjálfstæða bitamynd til að skrá tómgildi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Viðmót

### Auðkenni og leyfi

- `OrgId`: auðkenni skipulags af gerðinni `u64`; `SYS` samsvarar 0 og er varið fyrir kerfisskráar. `check_user` hafnar kerfisskipulagi.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`: Auðkennar fyrir fjögurra stiga rýmisheiti og skráarhluti.
- `RoleScope`: stjórnsýslu umfang hlutverks — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Þessi skilgreining er einstök í allri kóðagrunninum; aðferðirnar `to_u8` / `from_u8` eru veittar fyrir kóðun og afkóðun lýsigagna.
- `StorageEpoch`: geymsluálfara. `advance` er notað til að framkvæma O(1)-skurð og einangra úrelt verkefni.
- `PrivFlag`: leyfisbitar sem samsvara `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`; styðja bitahöndun og safnið `ALL`.

### Lagaskipting geymslu

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; sjálfgefið heitt ferli er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: flokkunar- og ritstefna fyrir `Copy`; `HOT_ONLY` er sjálfgefið gildi án aukakostnaðar; `is_hot_only` og `allows_write` eru `const fn`; bæði `Cold` og `ReadOnly` hafna ritun.

### Lyklabil

- `KeyBound`: þrír gerðir enda — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: lokað-opna bil `[begin, end)`; veitir `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: bein eftirmaður forlokkar; fyrir tóma forlokk eða forlokk með öllum `0xFF` skilar `None`.

### Útgáfa og lyklarými

- `Tso`: 64-bitinn einhali vaxandi tímastimplagjafi sem TiKV PD úthlutar (46 efstu bitar fyrir eðlisfræðilegar millisekúndur + 18 neðstu bitar fyrir rökfræðilegan teljara); veitir `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: staðfestir 24-bita klöstrulyklarúmsauðkenni í TiKV API v2 (efra mark `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` skilar fjórum báðum `[b'x', b2, b1, b0]`; `api_v2_upper_bound` skilar útilökandi efra marki, en síðasta lyklarúmið skilar `[b'y']` til að uppfylla reglu TiKV um að `end_key` sé ekki tómt.
- `KeyPrefix`: staðbundin eðlisfræðileg lykkjaforlokk á staki (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); veitir `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: rótaraðskilunarsvið á TiKV-klöstrustigi, sem inniheldur `Default` (`"anydb"`), `Named` (smíðað með `named`; staðfestir að það sé ekki tómt og innihaldi ekki `'/'`) og `Id(KeyspaceId)`.

### Tölur og gerðir

- `PgNumeric`: endanleg tugatala ásamt `NaN`, `Infinity` og `-Infinity`; raðun fylgir PostgreSQL; styður greiningu, sniðmótun og hálffjarlæga núllnám.
- `SqlType`: innbyggðar tegundir PostgreSQL 19, ótegnar og víðtækar útvíkkunartegundir (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), auk `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` frá MariaDB og Oracle; `oid` / `from_oid` veita tvíhliða umbreytingu, og útvíkkunartegundir bera einnig fram- og afturvirka reiknilista-OID-vörpun.
- `OidMap`: innfædd PostgreSQL-OID og fast útvíkkunarsvið `EXT_BASE`.

### Gagnamynstur

- `Datum<'a>`: Núllafritunarafrýjun með lánuðum texta, bætistringum og tölugildum; inniheldur einnig `Date` (dagar frá upphafi Unix-tímamótis), `Time` / `TimeTz` (míkrosekúndur), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: Eignast texta, bætistringum og vigrum og getur lánað þá aftur sem `Datum`.
- PostgreSQL-gerðin `interval` sem er framstáð með þremur þáttum: mánuði, degi og míkrosekúndum; mánuður og dagar eru dagtarðbundnar tímaeiningar en ekki tölugildi fastar tímalengdar.
- Raðgerð sem inniheldur 16 gildi beint inni í `SmallVec`.
- Inniheldur minnisbúferli fyrir stöðugbreiddir dálka, bitamynd fyrir tóm gildi og `SelVec` til að velja virkar raðir; `SelVec` styður bæði val allra raða og bitumösku.

### Tímatakmark

- Fimm flokkar af tímamörkum — fyrirspurn, viðskipti, tómarás innan viðskipta, bið eftir læsingu og tómarás samsetningar. `sqlstate` og `message` samsvara SQLSTATE og upprunalegu skilaboðatextanum í PostgreSQL 19; `is_fatal` greinir á milli `ERROR` og `FATAL`.
- Strangt hámarksgildi sem er sett á stjórnunar-, gagnagrunns- eða hlutverkastigi. `strict_multi_org` veitir sjálfgefið gildi fyrir aðskilnað fleiri stjórnana; `0` þýðir að ekkert takmark sé á viðkomandi stigi. `validate_child` hafnar undirlagðum stillingum sem eru lausari en foreldrastillingin; `validate_explicit_set` hafnar gildum sem eru utan marka og `0` sem er sett skýrt þegar foreldragildið er ekki núll (notaðu `RESET` til að erfða gildið); `clamp_to` skarðar núverandi stillingar á keyrslutíma svo þær samræmist hámarki foreldurs.
- Tímamarkið sem samsetningin óskar eftir; `0` þýðir að ekkert tímamark hafi verið óskað eftir og að ekkert núllmismunandi hámark megi víkja frá.
- `resolve` velur minnsta núllmismunandi gildi af fjórum stigum: samsetningar, stjórnunar, gagnagrunns og hlutverks; `lock_ttl_cap_ms` ákvörðast aðeins af síðustu þremur stigunum og hefur ekkert almennt hámark á ferilastigi.
- `resolve_conn_limit`: Velur minnsta gilda hámarkstakmark fyrir tengingafjölda af stigum stjórnunar, gagnagrunns og hlutverks; `0` eða neikvætt gildi þýðir að ekkert takmark sé á viðkomandi stigi eða að erfð sé frá yfirleggjandi stigi. Ef ekkert takmark er sett á neitt af þremur stigunum skilst `0`.
- Inniheldur þrjú hóp af `Instant`-lokatímum fyrir fyrirspurnir, viðskipti og læsingar og býður upp á `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Við jafngildi hafa læsingartímamörk forgang; viðskiptatímamörk birtast fyrst vegna þess að stig þeirra er `FATAL`.

### Villur og hjálpaverkfæri

- Flokkunarvilla. `sqlstate` samsvarar PostgreSQL SQLSTATE, `is_retryable` merkir endurvinnanlegt árekstur, `to_pg_diag` umbreytir því í netgreiningarupplýringar.
- Virkjar `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` reitina í `ErrorResponse` í PostgreSQL v3; veitir byggingarfalla fyrir `with_detail`, `with_hint`, `with_position`, `with_object` og algengar villustöður.
- `pg_err`: 269 SQLSTATE fastar og 3.603 villuskilaboðsmynstur sem `tool/pgErrSync.js` framleiddi úr PostgreSQL 19; `lookup_errmsg_sqlstate` finnur skilaboð með beinum textasniðum og skilar SQLSTATE.
- `Result<T>`: niðurstöðukenning sem alltaf notar `Error`.
- `crc32`, `now_us`: skráir yfirlitssummu og stórkornstíma með ömmukvörðunar nákvæmni.
