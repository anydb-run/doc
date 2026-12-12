# anydb_base

Llojet bazë të përbashkëta për të gjitha shtresat e anydb-së: identifikuesit e tenantëve dhe të objekteve, bitat e lejeve, intervalet e çelë

Ajo varet vetëm nga `anydb_int` dhe nuk kryen IO. Shtresat e sipërme e përdorin për të përshkruar izolimin e qiraseve, kufijtë e hapësirës së çelësave, llojet në prodhim dhe semantikën e dështimit.

`OwnedDatum`, `SqlDecimal` dhe llojet e vulave kohore përdoren njëkohësisht nga motori SQL, kodimi i rreshtave në `core/tuple` dhe rruga e dekodimit në `kv/tikv`; për këtë arsye, varësitë e numrave dhjetorë me saktësi të lartë dhe të kohës ruhen të përbashkëta në nivelin e crate-it, pa i ndarë veçoritë sipas dialekteve SQL.

## Përdorimi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Qirasi me numër 0 rezervohet për katalogun e sistemit; qirasit e biznesit duhet të jenë jozero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervali gjysmë i hapur [prefix, strinc(prefix)); prefiksi i plotë me 0xFF shtrihet deri në fund të hapësirës së çelësave.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Lloji numeric i PostgreSQL mbështet NaN, si dhe plus dhe minus pafundësinë.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ruajtja mikro-batch në formë kolonash ruan kolona me gjerësi të fiksuar dhe përdor një bitmap të veçantë për të shënuar vlerat bosh.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaqe

### Identifikuesit dhe lejet

- `TenantId`: identifikuesi i qirasit si `u64`; `SYS` është 0 dhe rezervohet për katalogun e sistemit; `check_user` i refuzon qirasit e sistemit.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikuesit e hapësirave emërtuese të katër niveleve dhe të objekteve të katalogut (`ScopeId` përdoret për izolimin e pararendësit të shablloneve të përbashkëta në Mode A, ndërsa `ColId` përdoret edhe si Fory Tag ID).
- `RoleScope`: shtrirja administrative e rolit, me vlerat `ClusterSuperuser`, `TenantAdmin` dhe `DatabaseScoped`; përkufizimi është unik në të gjithë depozitën, ndërsa `to_u8` / `from_u8` përdoren për kodimin dhe dekodimin e metadatave.
- `StorageEpoch`: brezi i ruajtjes; `advance` përdoret për shkurtim me O(1) dhe izolimin e detyrave të vjetra.
- `PrivFlag`: bitat e lejeve `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` dhe `MAINTAIN`; mbështet operacionet bitore dhe kombinimin me `ALL`.

### Shtresëzimi i ruajtjes

- `StorageTier`: `Hot`, `Hybrid` dhe `Cold`; rruga e nxehtë përdor si parazgjedhje `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` dhe `ReadOnly`.
- `TierPolicy`: strategjitë e shtresëzimit dhe të shkrimit për `Copy`; `HOT_ONLY` është vlera parazgjedhje pa kosto shtesë, ndërsa `is_hot_only` dhe `allows_write` janë `const fn`; si `Cold` ashtu edhe `ReadOnly` i refuzojnë shkrimet.

### Intervale të çelësave

- `KeyBound`: tre lloje skajesh: `Unbounded`, `Included` dhe `Excluded`.
- `KeyRange`: interval gjysmë i hapur `[begin, end)`, që ofron `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` dhe `fingerprint`.
- `strinc`: pasuesi i menjëhershëm i prefiksit; prefiksi bosh ose prefiksi i plotë me `0xFF` kthen `None`.

### Versionet dhe hapësira e çelësave

- `Tso`: Timestamp Oracle 64-bit monotone, i caktuar nga TiKV PD (46 bitët e sipërm për milisekondat fizike + 18 bitët e poshtëm për numëruesin logjik); ofron `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: verifikon keyspace ID-në 24-bit të TiKV API v2 (kufiri i sipërm `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` prodhon 4 baitet `[b'x', b2, b1, b0]`; `api_v2_upper_bound` jep kufirin e sipërm ekskluziv, ndërsa keyspace-i i fundit kthen `[b'y']` për të përputhur rregullin e TiKV për `end_key` jo-bosh.
- `KeyPrefix`: prefiksi fizik i çelësit i ruajtur në stivë të integruar (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), që ofron `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` dhe `range`.
- `RootScope`: domeni rrënjëzor i izolimit në nivel klasteri të TiKV, që përfshin `Default` (`"anydb"`), `Named` (i krijuar me `named` dhe që verifikohet të jetë jo-bosh dhe të mos përmbajë `'/'`) dhe `Id(KeyspaceId)`.

### Numra dhe lloje

- `PgNumeric`: numra dhjetorë të kufizuar plus `NaN`, `Infinity` dhe `-Infinity`; renditja ndjek PostgreSQL; mbështet analizimin, formatimin dhe rrumbullakosjen gjysmë larg zeroje.
- `SqlType`: llojet e integruara të PostgreSQL 19, llojet e zgjeruara pa shenjë dhe me gjerësi të lartë (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), si edhe `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` dhe `clob` të MariaDB dhe Oracle; `oid` / `from_oid` realizojnë pasqyrim të dyanshëm, ndërsa llojet e zgjeruara ofrojnë gjithashtu pasqyrimin e drejtë dhe të anasjelltë të OID-ve të vektorëve.
- `OidMap`: OID-të origjinale të PostgreSQL dhe intervali i fiksuar i zgjerimeve `EXT_BASE`.

### Modeli i të dhënave

- `Datum<'a>`: huazon tekstin, vargjet e bajteve dhe numrat për dekodim pa kopjim; ka gjithashtu `Date` (ditët që nga epoka Unix), `Time` / `TimeTz` (mikrosekonda), `Interval`, `Vector`, `Oid` dhe `Jsonb`.
- `OwnedDatum`: zotëron tekstin, vargjet e bajteve dhe vektorët, dhe mund t'i huazojë përsëri si `Datum`.
- `PgInterval`: përfaqësimi me tri pjesë i `interval` të PostgreSQL, me muaj, ditë dhe mikrosekonda; muajt dhe ditët janë sasi kalendarike, jo kohëzgjatje të fiksuar.
- `RowSlice<'a>`: Rresht me 16 vlera të integruara (inline) në `SmallVec`.
- `BatchChunk`: Puffer për kolona me gjerësi fikse, bitmap për vlera NULL dhe `SelVec` për përzgjedhjen e rreshtave aktivë; `SelVec` mbështet përzgjedhjen e të gjithëve dhe maskimin me bitë.

### Skadimi i kohës

- `TimeoutKind`: Pesë lloje skadimesh – deklarata, transaksioni, kohë pa veprim brenda transaksionit, pritja për kyçje dhe seanca pa veprim; `sqlstate` dhe `message` i përfaqësojnë SQLSTATE-in dhe tekstin origjinal të PostgreSQL 19, ndërsa `is_fatal` i dallon `ERROR` nga `FATAL`.
- `TimeoutCeiling`: Kufi i fortë i vendosur në nivelin e tenantit, bazës së të dhënave ose rolit; `strict_multi_tenant` jep vlerën parazgjedhëse për izolimin me shumë tenantë; `0` do të thotë se ky nivel nuk ka kufi. `validate_child` refuzon konfigurime të nënnivelit më të lirë se ai i nivelit prind; `validate_explicit_set`, kur niveli prind ka vlerë jozero, refuzon si vlerat jashtë kufijve, ashtu edhe `0`-në eksplicite (duke përdorur në vend të saj `RESET` për trashëgim); `clamp_to` ngushton në kohën e ekzekutimit konfigurimin ekzistues sipas nivelit prind.
- `TimeoutCfg`: Vlera e skadimit e kërkuar nga seanca; `0` do të thotë se nuk është kërkuar dhe nuk mund të anashkalojë asnjë kufi jozero.
- `EffectiveTimeout`: `resolve` merr vlerën më të vogël jozero nga katër nivelet – kërkesa e seancës, tenanti, baza e të dhënave dhe roli; `lock_ttl_cap_ms` përcaktohet vetëm nga tri nivelet e fundit dhe nuk ekziston kufi global në nivel procesi.
- `resolve_conn_limit`: Merr kufirin më të vogël efektiv të lidhjeve nga tri nivelet – tenanti, baza e të dhënave dhe roli; `0` dhe numrat negativë do të thotë se ky nivel nuk ka kufi ose trashëgon; kur asnjëri nga tri nivelet nuk vendos kufi, kthehet `0`.
- `TimeoutBudget`: Tri grupe afatesh `Instant` për deklarata, transaksione dhe kyçje; ofron `effective_deadline`, `remaining_ms`, `remaining_dur` dhe `expired_kind`; në rast barazimi kyçjet kanë përparësi, ndërsa skadimi i transaksionit raportohet i pari për shkak të `FATAL`.

### Gabime dhe mjete

- `Error`: Gabime të klasifikuara; `sqlstate` i mapon SQLSTATE-ve të PostgreSQL, `is_retryable` shënon konflikte që mund të riprovohen, ndërsa `to_pg_diag` i shndërron në diagnostikim online.
- `PgDiag`: Mapon fushat `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` të `ErrorResponse` v3 të PostgreSQL; ofron `with_detail`, `with_hint`, `with_position`, `with_object` dhe konstruktorë për gabime të shpeshta.
- `pg_err`: 269 konstante SQLSTATE dhe 3603 modele mesazhesh gabimi të gjeneruara nga `tool/pgErrSync.js` nga PostgreSQL 19; `lookup_errmsg_sqlstate` përputh fragmente të tekstit literal në mesazhe dhe kthen SQLSTATE-in përkatës.
- `Result<T>`: Alias i përcaktuar për rezultate që përdorin gjithmonë `Error`.
- `crc32`, `now_us`: Verifikim integriteti të regjistrimeve dhe orë me rezolucion të përafërt në nivel mikrosekondi.
