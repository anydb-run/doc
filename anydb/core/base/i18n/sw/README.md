# anydb_base

Aina za msingi zinazoshirikiwa na tabaka zote za anydb: utambulisho wa mwenye akaunti na vitu, biti za ruhusa, vipindi vya ufunguo, vibonyeo vya toleo, thamani za PostgreSQL, `Datum` isiyoitoa nakili, mikundi midogo ya data ya kimini na hitilafu ya pamoja.

Inategemea tu `anydb_int` na haifanyi IO. Tabaka za juu zinatumiwa kuelezea utengano wa mwenye akaunti, mipaka ya nafasi ya ufunguo, aina za mtandaoni na maana ya kushindwa.

`OwnedDatum`, `SqlDecimal` na aina za vibonyeo vya wakati zinatumiwa kwa wakati mmoja na injini ya SQL, uwekaji safu wa `core/tuple` na njia za utatuzi wa `kv/tikv`; kwa hiyo, decimali za usahihi wa juu na utegemezi wa wakati hubaki kushirikiwa kwa kiwango cha crate, zisigawanywe kama vipengele kulingana na dialekta ya SQL.

## Matumizi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Mwenye akaunti namba 0 huhifadhiwa kwa ajili ya katalogi ya mfumo; mwenye akaunti wa biashara lazima asifanye sifuri.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Mfululizo wa nusu-wazi [prefix, strinc(prefix)); mfululizo wa awali wenye 0xFF zote unaendelea hadi mwisho wa nafasi ya ufunguo.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric inasaidia NaN pamoja na infinity chanya na hasi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikundi midogo ya kimini huhifadhi safu zenye upana thabiti na kutumia mchoro tofauti wa biti kurekodi thamani zisizopo.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Vizio

### Utambulisho na Rhusa

- `TenantId`: utambulisho wa mwenye akaunti wa `u64`; `SYS` ni 0 na huhifadhiwa kwa ajili ya katalogi ya mfumo; `check_user` hukataa mwenye akaunti wa mfumo.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: utambulisho wa nafasi ya majina ya viwango vinne na vitu vya katalogi (`ScopeId` hutumiwa kwa utengano wa awali wa kiolezo cha pamoja katika Mode A, `ColId` pia hutumiwa kama Fory Tag ID).
- `RoleScope`: upana wa utawala wa jukumu, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; hutambulishwa mara moja katika ghala lote, na `to_u8` / `from_u8` hutumiwa kwa uwekaji na utatuzi wa metadeta.
- `StorageEpoch`: kizazi cha uhifadhi; `advance` hutumiwa kwa kukata kwa O(1) na kutenganya majukumu ya zamani.
- `PrivFlag`: biti za ruhusa za `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; zinasaidia operesheni za biti na mchanganyiko wa `ALL`.

### Tabaka za Uhifadhi

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; njia ya haraka hutumia `Hot` kama chaguo-msingi.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: mikakati ya tabaka na uandishi ya `Copy`; `HOT_ONLY` ni thamani chaguo-msingi isiyo na gharama, `is_hot_only` na `allows_write` ni `const fn`; `Cold` au `ReadOnly` zote huzukia uandishi.

### Vipindi vya Ufunguo

- `KeyBound`: viisho vitatu: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: mfululizo wa nusu-wazi `[begin, end)`, unaotoa `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` na `fingerprint`.
- `strinc`: kile kinachofuata moja kwa moja baada ya mfululizo wa awali; mfululizo wa awali mtupu au wenye `0xFF` zote hurudisha `None`.

### Toleo na Nafasi ya Ufunguo

- `Tso`: Oracle ya Timestamp ya biti 64 inayozidi kwa utaratibu, inayotolewa na TiKV PD (biti 46 za juu ni milisekondi za kimwili + biti 18 za chini ni kizidishaji cha kimantiki); hutoa `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: inathibitisha keyspace ID ya klabu ya biti 24 ya TiKV API v2 (kikomo cha juu ni `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` hutoa baiti 4 `[b'x', b2, b1, b0]`; `api_v2_upper_bound` hutoa kikomo cha juu cha kipekee, huku keyspace ya mwisho ikirudisha `[b'y']` ili kuendana na kanuni ya TiKV ya `end_key` isiyo mtupu.
- `KeyPrefix`: mfululizo wa awali wa ufunguo wa kimwili uliohifadhiwa kwenye staki ya ndani (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), unaotoa `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` na `range`.
- `RootScope`: eneo la utengano la kiwango cha klabu cha TiKV, linalojumuisha `Default` (`"anydb"`), `Named` (inayoundwa na `named` na kuthibitisha kuwa si mtupu na hauna `'/'`) na `Id(KeyspaceId)`.

### Thamani na Aina

- `PgNumeric`: decimali yenye ukomo pamoja na `NaN`, `Infinity` na `-Infinity`; mpangilio unafuata PostgreSQL; inasaidia uchanganuzi, uundaji wa umbo na ukarabishaji wa nusu-ukali kutoka sifuri.
- `SqlType`: aina zilizojengwa ndani za PostgreSQL 19, aina zisizo na alama na zenye upana mkubwa zilizopanuliwa (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pamoja na `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` za MariaDB na Oracle; `oid` / `from_oid` hufanya uhamishaji wa pande mbili, na aina zilizopanuliwa pia hutoa uhamishaji wa mbele na wa kinyume wa OID za mizunguko.
- `OidMap`: OID asili za PostgreSQL na kipindi cha kudumu cha aina zilizopanuliwa `EXT_BASE`.

### Muundo wa Data

- `Datum<'a>`: inakopa maandishi, mifuanyiko ya baiti na thamani kwa ajili ya utatuzi usioitoa nakili; pia kuna `Date` (siku tangu enzi ya Unix), `Time` / `TimeTz` (mikrosekundi), `Interval`, `Vector`, `Oid` na `Jsonb`.
- `OwnedDatum`: inamiliki maandishi, mifuanyiko ya baiti na mizunguko, na inaweza kukopeshwa tena kama `Datum`.
- `PgInterval`: uwakilishi wa sehemu tatu za `interval` ya PostgreSQL—miezi, siku na mikrosekundi; miezi na siku ni vipimo vya kalenda, si muda thabiti.
- `RowSlice<'a>`: Safu inayounganisha thamani 16 ndani ya `SmallVec`.
- `BatchChunk`: Kumbukumbu ya safu zenye upana thabiti, ramani ya bit za thamani tupu na uchaguzi wa safu zinazofanya kazi wa `SelVec`; `SelVec` inasaidia kuchagua zote na kofia ya bit.

### Muda wa Kutarajiwa

- `TimeoutKind`: Aina tano za kutarajiwa muda—amri, shughuli, utulivu ndani ya shughuli, kusubiri kufuli na utulivu wa kikao; `sqlstate` na `message` zinalingana na SQLSTATE na maandishi ya asili ya PostgreSQL 19, huku `is_fatal` ikitofautisha `ERROR` na `FATAL`.
- `TimeoutCeiling`: Kikomo cha juu kilichowekwa katika kiwango chochote cha mwenyeji, hifadhidata au jukumu; `strict_multi_tenant` hutoa thamani ya kawaida ya kutenganisha mawenyeji kadhaa; `0` inamaanisha hakuna kikomo katika kiwango hicho. `validate_child` hukataa usanidi wa kiwango cha chini ulio pana zaidi kuliko cha kiwango cha juu; `validate_explicit_set` inapokuwa kiwango cha juu sio sifuri, hukataa thamani zinazovuka kikomo pamoja na `0` iliyowekwa wazi (badala yake tumia `RESET` kurithi); `clamp_to` hupunguza usanidi uliopo kulingana na kiwango cha juu wakati wa uendeshaji.
- `TimeoutCfg`: Thamani za kutarajiwa muda zilizotakiwa na kikao; `0` inamaanisha hakuna ombi, na haiwezi kupindukia kikomo chochote kisicho sifuri.
- `EffectiveTimeout`: `resolve` huchukua thamani ndogo zaidi isiyo sifuri kati ya ombi la kikao na viwango vinne vya mwenyeji, hifadhidata, jukumu; `lock_ttl_cap_ms` huamuliwa tu na viwango vitatu vya mwisho, na hakuna kikomo cha jumla cha kiwango cha mchakato.
- `resolve_conn_limit`: Huchukua kikomo cha chini kabisa cha uunganishaji kinachofaa kati ya viwango vitatu vya mwenyeji, hifadhidata na jukumu; `0` na nambari hasi zinaashiria kuwa kiwango hicho hakina kikomo au kinarithi; ikiwa viwango vyote vitatu havina kikomo, hurejesha `0`.
- `TimeoutBudget`: Vikundi vitatu vya muda wa mwisho wa `Instant` kwa amri, shughuli na kufuli; hutoa `effective_deadline`, `remaining_ms`, `remaining_dur` na `expired_kind`; ikiwa ni sawa, kufuli hupewa kipaumbele, na muda wa kutarajiwa wa shughuli hupewa kipaumbele katika kuripoti kwa sababu ya `FATAL`.

### Makosa na Zana

- `Error`: Makosa yaliyogawanywa kategoria; `sqlstate` hulinganisha SQLSTATE ya PostgreSQL, `is_retryable` huweka alama ya migongano inayoweza kujaribiwa tena, `to_pg_diag` huiabadilisha kuwa taarifa za utambuzi wa mtandaoni.
- `PgDiag`: Hulinganisha uga wa `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` wa `ErrorResponse` ya PostgreSQL v3, na hutoa `with_detail`, `with_hint`, `with_position`, `with_object` pamoja na vijenzi vya makosa yanayotokea mara kwa mara.
- `pg_err`: Konstanti 269 za SQLSTATE na mifano 3603 ya ujumbe wa makosa iliyotolewa na `tool/pgErrSync.js` kutoka PostgreSQL 19; `lookup_errmsg_sqlstate` hulinganisha ujumbe kwa kufuata vipande vya maandishi ya asili na kurejesha SQLSTATE.
- `Result<T>`: Aina mbadala ya matokeo inayotumia `Error` daima.
- `crc32`, `now_us`: Rekodi za uthibitishaji na saa ya kiwango cha jumla ya mikrosekundo.
