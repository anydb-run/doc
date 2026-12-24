# anydb_base

Llojet bazë të përbashkëta për të gjitha shtresat e anydb-së: identifikuesit e organizatave dhe të objekteve, bitat e privilegjeve, diapazonet e çelësave, vulat kohore të versioneve, llojet numerike të PostgreSQL-së, `Datum`-et zero-copy, mikro-batch-et kolonare dhe gabimet e unifikuara.

Ky modul mbështetet vetëm nga `anydb_int` dhe nuk përfshin asnjë veprimtari I/O. Modelet e shtresave të sipërme e përdorin për të përshkruar izolimin organizativ, kufijtë e hapësirës së çelësave, llojet e transmetimit në rrjet dhe semantikën e dështimit.

`OwnedDatum`, `SqlDecimal` dhe llojet e vulave kohore përdoren njëkohësisht nga motori SQL, kodimi i rreshtave në `core/tuple` dhe rruga e dekodimit në `kv/tikv`. Prandaj, varësitë që lidhen me numrat dhjetorë me saktësi të lartë dhe kohën mbeten të përbashkëta në nivelin e crate-it dhe nuk ndahen në veçori të ndryshme sipas dialekteve SQL.

## Matja e CPU-së sipas kërkesës

`cpu::CpuMeter` lexon orën e CPU-së së fijeve kur detyrat asinkrone fillojnë dhe përfundojnë ekzekutimin. Koha e pezulluar për pritjen e rrjetit dhe të kyçjeve nuk llogaritet. Kufiri kohor i CPU-së për grupin parazgjedhor të shërbimeve të menaxhuara është 1 sekondë.

`UsageSlice` është një rekord i fiksuar prej 128 bajtësh që bërthamat punuese i dorëzojnë mbledhësit. `user_id` është numri i qëndrueshëm i përdoruesit të databazës gjatë autentifikimit; zero tregon se përdoruesi nuk i përket asnjë grupi. `cpu_ns` ruan nanosekundat e CPU-së së fijeve, të cilat mbledhen sipas përdoruesit dhe më pas konvertohen. Roli i hyrjes dhe numërimet diagnostikuese në mikrosekonda nuk përfshihen në llogaritje.

## Shembull përdorimi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizata 0 rezervohet për katalogun e sistemit; organizatat e biznesit duhet të kenë një vlerë jozero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Diapazoni i mbyllur majtas dhe i hapur djathtas [prefix, strinc(prefix)); prefiksi i përbërë plotësisht nga 0xFF mund të zgjerohet deri në fund të hapësirës së çelësave.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Llojet numerike të PostgreSQL-së mbështesin NaN, si dhe plus dhe minus pafundësinë.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro-batch-et kolonare ruajnë kolona me gjerësi të fiksuar dhe përdorin bitmap-e të veçanta për të regjistruar vlerat e munguara.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Ndërfaqja

### Identiteti dhe privilegjet

- `OrgId`: identifikuesi i organizatës i llojit `u64`; `SYS` i përgjigjet vlerës 0 dhe rezervohet për katalogun e sistemit. `check_user` i refuzon organizatat e sistemit.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：Identifikues të hapësirës emërtimi me katër nivele dhe të objekteve të katalogut.
- `RoleScope`: fusha e menaxhimit të rolit — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ky përkufizim është unik në të gjithë bazën e kodit; ofron metodat `to_u8` / `from_u8` për kodimin dhe dekodimin e metadatave.
- `StorageEpoch`: versioni i ruajtjes. `advance` përdoret për të realizuar prerje në O(1) dhe për të izoluar detyrat e skaduara.
- `PrivFlag`: bitat e privilegjeve që i përgjigjen `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` dhe `MAINTAIN`; mbështet veprimet bitore dhe kombinimin `ALL`.

### Shtresëzimi i ruajtjes

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; rruga e nxehtë përdor parazgjedhurisht `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: politika e shtresëzimit dhe e shkrimit për `Copy`; `HOT_ONLY` është vlera parazgjedhore pa kosto shtesë; `is_hot_only` dhe `allows_write` janë `const fn`; si `Cold`, ashtu edhe `ReadOnly` i refuzojnë shkrimet.

### Diapazonet e çelësave

- `KeyBound`: tri lloje skajesh — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: diapazoni gjysmë i hapur `[begin, end)`; ofron `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` dhe `fingerprint`.
- `strinc`: pasuesi i drejtpërdrejtë i prefiksit; për prefiksin e zbrazët ose atë të përbërë plotësisht nga `0xFF` kthen `None`.

### Versioni dhe hapësira e çelësave

- `Tso`: parashikuesi 64-bitësh me rritje monotone i kohës, i caktuar nga TiKV PD (46 bitët e sipërm për milisekundat fizike + 18 bitët e poshtëm për numëruesin logjik); ofron `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID-ja 24-bitëshe e hapësirës së çelësave të klasterit për verifikimin e TiKV API v2 (kufiri i sipërm `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` prodhon 4 bajtë `[b'x', b2, b1, b0]`; `api_v2_upper_bound` kthen kufirin e sipërm ekskluziv, ndërsa hapësira e fundit e çelësave kthen `[b'y']` për të përputhur rregullin e TiKV-së se `end_key` nuk mund të jetë bosh.
- `KeyPrefix`: prefiksi fizik i çelësit i integruar në stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofron `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` dhe `range`.
- `RootScope`: fusha izoluese rrënjësore në nivel klasteri të TiKV-së, që përfshin `Default` (`"anydb"`), `Named` (ndërtohet me `named`; verifikohet të mos jetë bosh dhe të mos përmbajë `'/'`) dhe `Id(KeyspaceId)`.

### Numerike dhe llojet

- `PgNumeric`: numra të fundit dhjetorë, si dhe `NaN`, `Infinity` dhe `-Infinity`; renditja ndjek PostgreSQL-n; mbështet analizimin, formatimin dhe rrumbullakosjen gjysmë të largët nga zeroja.
- `SqlType`: llojet e integruara të PostgreSQL 19, llojet pa shenjë dhe ato të zgjeruara me diapazon të gjerë (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), si edhe `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` të MariaDB-së dhe Oracle-it; `oid` / `from_oid` mundësojnë shndërrimin e dyanshëm, ndërsa llojet e zgjeruara mbartin edhe hartimet e përparme dhe të anasjella të OID-ve të vektorëve.
- `OidMap`: OID-të origjinale të PostgreSQL-së dhe diapazoni i fiksuar i zgjerimit `EXT_BASE`.

### Modeli i të dhënave

- `Datum<'a>`：dekodim zero-copy për tekste, vargje byte dhe vlera numerike; përfshin gjithashtu `Date` (numri i ditëve që nga epoka Unix), `Time` / `TimeTz` (mikrosekonda), `Interval`, `Vector`, `Oid` dhe `Jsonb`.
- `OwnedDatum`: mban në pronësi tekste, vargje byte dhe vektorë; mund të ripërdoret si `Datum`.
- Tipi `interval` i PostgreSQL, i përbërë nga tre komponentë: muaj, ditë dhe mikrosekonda; muaji dhe dita janë sasi kohore bazuar në kalendar, jo vlera numerike me zgjatje fikse.
- Strukturë rreshti që integron drejtpërdrejt 16 vlera brenda një `SmallVec`.
- Përfshin tamponë për kolona me gjerësi fikse, bitmap për vlerat NULL dhe `SelVec` për përzgjedhjen e rreshtave aktivë; `SelVec` mbështet përzgjedhjen e të gjithëve dhe maskat bitore.

### Kohëprerja

- Pesë kategori kohësh të skadimit: deklaratë, transaksion, pushim brenda transaksionit, pritja e bllokimit dhe pushimi i seancës. `sqlstate` dhe `message` i përgjigjen SQLSTATE-it dhe tekstit fillestar të mesazhit të PostgreSQL 19; `is_fatal` shërben për të ndarë `ERROR` nga `FATAL`.
- Kufi i rreptë i vendosur në nivel organizate, baze të dhënash ose roli. `strict_multi_org` siguron vlerën parazgjedhëse për izolimin me organizata të shumta; `0` do të thotë se ky nivel nuk ka kufizim. `validate_child` refuzon konfigurimet nën-nivele më të lehta se ato të nivelit prind; `validate_explicit_set` refuzon vlerat jashtë diapazonit, si edhe `0` të vendosur shprehurisht kur niveli prind nuk është zero (për trashëgimin, përdorni `RESET`); `clamp_to` e ngushton gjatë ekzekutimit konfigurimin ekzistues, që të përputhet me kufirin e nivelit prind.
- Vlera e kohës së skadimit e kërkuar nga seanca; `0` do të thotë se nuk është kërkuar dhe se asnjë kufi jozero nuk mund të anashkalohet.
- `resolve` zgjedh vlerën më të vogël jozero nga katër nivelet: kërkesa e seancës, organizata, baza e dhënave dhe roli; `lock_ttl_cap_ms` përcaktohet vetëm nga tri nivelet e fundit, pa kufi global në nivel procesi.
- `resolve_conn_limit`: zgjedh kufirin më të vogël të vlefshëm të numrit të lidhjeve nga nivelet e organizatës, bazës së dhënave dhe rolit; `0` ose një vlerë negative do të thotë se ky nivel nuk ka kufizim ose trashëgon nga niveli prind. Nëse asnjëri nga tri nivelet nuk ka kufizim, kthehet `0`.
- Përfshin tri grupe afatesh përfundimtare të tipit `Instant`: për deklaratën, transaksionin dhe bllokimin; ofron `effective_deadline`, `remaining_ms`, `remaining_dur` dhe `expired_kind`. Në rast përplasjeje, koha e skadimit të bllokimit ka përparësi; koha e skadimit të transaksionit aktivizohet e para, sepse niveli i saj është `FATAL`.

### Gabime & Mjete ndihmëse

- Gabim i klasifikuar. `sqlstate` i përgjigjet SQLSTATE-it të PostgreSQL; `is_retryable` shënon konfliktet që mund të riprovohen; `to_pg_diag` e konverton atë në informacion diagnostikues për transmetimin në rrjet.
- Mapon fushat `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` në `ErrorResponse`-in e PostgreSQL v3; ofron konstruktoret `with_detail`, `with_hint`, `with_position`, `with_object` si dhe për skenarë të zakonshëm gabimesh.
- `pg_err`: 269 konstante SQLSTATE dhe 3,603 modele mesazhesh gabimi të gjeneruara nga `tool/pgErrSync.js` nga PostgreSQL 19; `lookup_errmsg_sqlstate` përputh mesazhet sipas fragmenteve leksikale dhe kthen SQLSTATE-n.
- `Result<T>`: një alias i rezultatit që përdor gjithmonë `Error`.
- `crc32`, `now_us`: regjistrojnë shumën verifikuese dhe një orë me kokrrizim të trashë, me saktësi në nivel mikrosekondash.
