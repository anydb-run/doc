# anydb_base

Llojet themelore të përbashkëta në të gjitha shtresat e anydb-së: identifikuesit e org-ut dhe të objekteve, bitat e privilegjeve, diapazonet e çelësave, vulat e versionit, numëroret e PostgreSQL-it, `Datum`-i me zero-kopjim, mikro-batch-et kolonare dhe gabimet e unifikuara.

Varet vetëm nga `anydb_int` dhe nuk kryen asnjë I/O. Shtresat e sipërme e përdorin për të përshkruar izolimin e org-ut, kufijtë e hapësirës së çelësave, llojet e rrjetit dhe semantikën e dështimit.

`OwnedDatum`, `SqlDecimal` dhe llojet e vulës kohore përdoren njëkohësisht nga motori SQL, kodimi i rreshtave `core/tuple` dhe rruga e dekodimit `kv/tikv`. Prandaj, varësitë e numëreve dhjetorë me saktësi të lartë dhe të kohës mbeten të përbashkëta në nivelin e crate-it dhe nuk ndahen në veçori sipas dialekteve SQL.

## Përdorimi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 është rezervuar për katalogun e sistemit; org-ët e biznesit duhet të jenë jo-zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervali gjysmë i hapur [prefix, strinc(prefix)); një prefix i përbërë vetëm nga 0xFF zgjerohet deri në fund të hapësirës së çelësave.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Numëroja e PostgreSQL-it mbështet NaN-in dhe pafundësinë pozitive/negative.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro-batch-et kolonare ruajnë kolona me gjerësi të fiksuar dhe përdorin një bitmap të veçantë për të shënuar vlerat null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Ndërfaqja

### Identiteti dhe privilegjet

- `OrgId`: një identifikues org `u64`; `SYS` është 0 dhe rezervohet për katalogun e sistemit. `check_user` refuzon org-un e sistemit.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikues të objekteve të katalogut dhe të hapësirës së emërtimit me katër nivele (`ScopeId` siguron izolimin hyrës për modelet e përbashkëta të Mode A; `ColId` shërben gjithashtu si ID e Fory Tag).
- `RoleScope`: gjerësia administrative e një roli — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Është përkufizimi i vetëm në të gjithë repozitorin; `to_u8` / `from_u8` ofrohen për kodimin dhe dekodimin e metadatave.
- `StorageEpoch`: gjenerata e ruajtjes. `advance` përdoret për prerjen O(1) dhe për të izoluar detyrat e vjetruara.
- `PrivFlag`: bitat e privilegjeve për `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` dhe `MAINTAIN`, me mbështetje për operacionet bitore dhe kombinimin `ALL`.

### Shtresëzimi i ruajtjes

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; shtegu i nxehtë ka vlerë të paracaktuar `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: shtresëzimi dhe politika e shkrimit për `Copy`; `HOT_ONLY` është vlera e paracaktuar me kost zero; `is_hot_only` dhe `allows_write` janë `const fn`; `Cold` ose `ReadOnly` të dyja refuzojnë shkrimet.

### Intervalet e çelësave

- `KeyBound`: tri lloje pikash fundore — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval gjysmë i hapur `[begin, end)`; ofron `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` dhe `fingerprint`.
- `strinc`: pasardhësi i menjëhershëm i një parashtese; kthen `None` për një parashtesë bosh ose një parashtesë me të gjitha `0xFF`.

### Versioni dhe hapësira e çelësave

- `Tso`: një Orakull Kohe monoton 64-bitësh i alokuar nga TiKV PD (46 bitët e rendit të lartë të milisekondave fizike + 18 bitët e rendit të ulët të numëruesit logjik); ofron `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: vërteton ID-në 24-bitëshe të hapësirës së çelësave të klasterit për TiKV API v2 (kufiri i sipërm `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` jep 4 bajte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` jep kufirin e sipërm ekskluziv, duke kthyer `[b'y']` për hapësirën e fundit të çelësave që përputhet me rregullin e TiKV për `end_key` jo-bosh.
- `KeyPrefix`: parashtesë e çelësit fizik në një grumbull inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofron `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` dhe `range`.
- `RootScope`: fushë izolimi rrënjësore në nivel klasteri TiKV, që përmban `Default` (`"anydb"`), `Named` (e ndërtuar përmes `named`; vërtetohet jo-bosh dhe pa `'/'`) dhe `Id(KeyspaceId)`.

### Numerike dhe llojet

- `PgNumeric`: numra dhjetorë të fundëm plus `NaN`, `Infinity`, `-Infinity`; renditja ndjek PostgreSQL; mbështet analizimin, formatimin dhe rrumbullakosjen gjysmë larg zeros.
- `SqlType`: llojet e integruara të PostgreSQL 19, llojet e shtrira pa shenjë dhe të gjera (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` të MariaDB dhe Oracle; `oid` / `from_oid` janë të dyanshëm, dhe llojet e shtrira mbartin gjithashtu hartime përpara/mbrapsht të OID-ve të vargjeve.
- `OidMap`: OID-ja vendase e PostgreSQL dhe intervali i fiksuar i zgjerimeve `EXT_BASE`.

### Modeli i të dhënave

- `Datum<'a>`: huazon tekst, vargje bajtesh dhe vlera numerike për dekodim pa kopjim; përfshin gjithashtu `Date` (ditë që nga epoka e Unix-it), `Time` / `TimeTz` (mikrosekonda), `Interval`, `Vector`, `Oid` dhe `Jsonb`.
- `OwnedDatum`: zotëron tekst, vargje bajtesh dhe vektorë, dhe mund të huazohet përsëri si `Datum`.
- Përfaqësimi me tre komponentë i `interval`-it të PostgreSQL-it në muaj, ditë dhe mikrosekonda, ku muajt dhe ditët janë sasi bazuar në kalendar, jo kohëzgjatje fikse.
- Një rresht që integron 16 vlera brenda një `SmallVec`.
- Një tampon kolone me gjerësi fikse, një bitmap null dhe një `SelVec` për përzgjedhjen e rreshtave aktivë; `SelVec` mbështet përzgjedhjen e të gjithëve dhe maskën bitore.

### Kohëprerja

- Pesë kategori kohëprerjesh—deklarata, transaksion, pandërprerje brenda transaksionit, pritja e kyçjes dhe pandërprerja e seancës. `sqlstate` dhe `message` pasqyrojnë SQLSTATE-n dhe tekstin origjinal të mesazhit të PostgreSQL 19; `is_fatal` i dallon `ERROR` nga `FATAL`.
- Një kufi i fortë i vendosur në nivel organizate, baze të dhënash ose roli. `strict_multi_org` siguron vlerën parazgjedhëse për izolimin me shumë organizata; `0` do të thotë se nuk ka kufi në atë nivel. `validate_child` refuzon një cilësim në nivel nëntare më të lirë se ai i prindit; `validate_explicit_set` refuzon si vlerat jashtë intervalit, ashtu edhe `0`-në e shprehur kur prindi nuk është zero (përdorni `RESET` për të trashëguar në vend); `clamp_to` i rreptëson gjatë ekzekutimit cilësimet ekzistuese deri në kufirin e prindit.
- Vlera e kohëprerjes e kërkuar nga seanca; `0` do të thotë se nuk është kërkuar dhe nuk mund të anashkalojë asnjë kufi jozero.
- `resolve` zgjedh vlerën më të vogël jozero nga katër nivelet: kërkesa e seancës, organizata, baza e dhënave dhe roli; `lock_ttl_cap_ms` përcaktohet vetëm nga tri nivelet e fundit, pa asnjë kufi global në nivel procesi.
- `resolve_conn_limit`: Zgjedh kufirin më të vogël efektiv të lidhjeve midis niveleve të organizatës, bazës së dhënave dhe rolit; `0` ose një vlerë negative do të thotë se nuk ka kufi ose se trashëgohet në atë nivel. Nëse asnjëra nga tri nivelet nuk vendos një kufi, kthen `0`.
- Tri grupe afatesh `Instant` për deklaratat, transaksionet dhe kyçjet, duke ofruar `effective_deadline`, `remaining_ms`, `remaining_dur` dhe `expired_kind`. Në rast barazimi, kohëprerjet e kyçjeve kanë përparësi; kohëprerjet e transaksioneve raportohen së pari, sepse janë `FATAL`.

### Gabime & Mjete ndihmëse

- Gabime të kategorizuara. `sqlstate` pasqyron SQLSTATE-n e PostgreSQL-it, `is_retryable` shënon konflikte që mund të riprovohen, ndërsa `to_pg_diag` i shndërron në një diagnostikë për transmetim.
- Pasqyron fushat `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` të `ErrorResponse`-it të PostgreSQL v3; ofron `with_detail`, `with_hint`, `with_position`, `with_object` dhe konstruktorë për raste të zakonshme gabimesh.
- `pg_err`: 269 konstante SQLSTATE dhe 3,603 modele mesazhesh gabimi të gjeneruara nga PostgreSQL 19 nga `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` përputh mesazhet sipas fragmenteve letterale dhe kthen SQLSTATE-n.
- `Result<T>`: Një alias rezultati që përdor gjithmonë `Error`.
- `crc32`, `now_us`: Regjistrojnë kontrolle integriteti dhe një orë me granularitet të gjerë me rezolucion në mikrosekonda.
