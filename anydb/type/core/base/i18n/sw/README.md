# anydb_base

Aina za msingi zinazoshirikiwa na tabaka zote za `anydb`: vitambulisho vya shirika na vitu, biti za ruhusa, masafa ya ufunguo, timu za wakati za toleo, aina za thamani za PostgreSQL, `Datum` zisizohitaji nakili, vipande vidogo vya data katika umbo la safu, pamoja na hitilafu zilizounganishwa.

Moduli hii inategemea tu `anydb_int` na haifanyi shughuli yoyote ya I/O. Moduli za juu zinautumia kuelezea upatikanaji wa shirika, mipaka ya nafasi ya ufunguo, aina za usafirishaji wa mtandao, na maana ya kushindwa.

`OwnedDatum`, `SqlDecimal`, na aina za timu za wakati hutumiwa kwa wakati mmoja na injini ya SQL, uwekaji safu katika `core/tuple`, na njia ya utatuzi ya `kv/tikv`. Kwa hiyo, viambatisho vinavyohitaji usahihi mkubwa wa decimali na vinavyohusiana na wakati hubaki kuwa vya pamoja katika kiwango cha crate, badala ya kugawanywa katika sifa tofauti kulingana na dialekti ya SQL.

## Kupima matumizi ya CPU kulingana na ombi

`cpu::CpuMeter` husoma saa za CPU za utelezi wakati wa kuanza na kumaliza kutekeleza kazi za asinkroni. Wakati wa kusimama huku ikisubiri mtandao na funguo haupimwi. Kikomo cha muda wa CPU kwa kila mara katika kundi la kawaida la huduma inayosimamiwa ni sekunde 1.

`UsageSlice` ni rekodi thabiti ya baiti 128 inayotolewa na kiini cha kazi kwa mkusanyaji. `user_id` ni namba thabiti ya mtumiaji wa database wakati wa uthibitishaji; sifuri inamaanisha hakuna mtumiaji aliyehusishwa. `cpu_ns` huhifadhi nanosekundi za CPU za utelezi, ambazo hutungwa kulingana na mtumiaji kisha zikageuzwa. Naibu wa kuingia na hesabu za utambuzi zinazopimwa kwa mikrosekundi hazihesabiwi katika malipo.

## Mfano wa matumizi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Shirika 0 limehifadhiwa kwa ajili ya katalogi ya mfumo; mashirika ya biashara lazima yawe tofauti na sifuri.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Nafasi iliyofungwa kushoto na kufunguliwa kulia [prefix, strinc(prefix)); kiambishi cha 0xFF chote kinaweza kupanuliwa hadi mwisho wa nafasi ya ufunguo.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Aina za thamani za PostgreSQL zinazidi NaN pamoja na ukomo chanya na hasi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Vipande vidogo vya data katika umbo la safu huhifadhi safu zenye upana thabiti na kutumia mchoro tofauti wa biti kurekodi thamani zisizopo.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Kiolesura

### Utambulisho na ruhusa

- `OrgId`: kitambulisho cha shirika cha aina ya `u64`; `SYS` inalingana na 0 na imehifadhiwa kwa ajili ya katalogi ya mfumo. `check_user` itakataa shirika la mfumo.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：vitambulisho vya nafasi ya majina ya viwango vinne na vitu vya saraka.
- `RoleScope`: ukanda wa usimamizi wa naibu — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ufafanuzi huu ni wa kipekee katika msimbo mzima; unatoa mbinu `to_u8` / `from_u8` kwa ajili ya uwekaji na utatuzi wa metadeta.
- `StorageEpoch`: zama za uhifadhi. `advance` hutumiwa kutekeleza ukataji wa O(1) na kutenganisha kazi zilizopitwa na wakati.
- `PrivFlag`: biti za ruhusa zinazolingana na `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, na `MAINTAIN`; zinazidi uendeshaji wa biti pamoja na mkusanyiko wa `ALL`.

### Uwekaji wa tabaka za uhifadhi

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; njia ya haraka hutumia `Hot` kama chaguo-msingi.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: sera ya tabaka na uandishi ya `Copy`; `HOT_ONLY` ni thamani ya kawaida isiyo na gharama; `is_hot_only` na `allows_write` ni `const fn`; `Cold` au `ReadOnly` zote huzuia uandishi.

### Masafa ya ufunguo

- `KeyBound`: aina tatu za ncha — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: nafasi ya nusu-ufungu `[begin, end)`; inatoa `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, na `fingerprint`.
- `strinc`: mwanzilishi unaofuata moja kwa moja wa kiambishi; kiambishi tupu au kiambishi cha `0xFF` chote hurejesha `None`.

### Toleo na nafasi ya funguo

- `Tso`: kinabashiri cha timu za wakati cha biti 64 kinachongezeka kwa utaratibu, kinachotolewa na TiKV PD (biti 46 za juu ni milisekundi za kimwili + biti 18 za chini ni kizidishaji cha kimantiki); kinatoa `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: kitambulisho cha nafasi ya ufunguo cha kundi cha biti 24 kinachothibitisha TiKV API v2 (kikomo cha juu ni `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` hutoa baiti 4 `[b'x', b2, b1, b0]`; `api_v2_upper_bound` hurejesha kikomo cha juu kisichojumuisha ncha, huku nafasi ya mwisho ya ufunguo ikirejesha `[b'y']` ili kufuata kanuni ya TiKV kwamba `end_key` haiwezi kuwa tupu.
- `KeyPrefix`: kiambishi cha kimwili cha ufunguo kilichowekwa moja kwa moja kwenye steke (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); kinatoa `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, na `range`.
- `RootScope`: ukanda wa upatikanaji wa kiwango cha juu wa kundi la TiKV, unaojumuisha `Default` (`"anydb"`), `Named` (inayoundwa kwa `named`; inathibitisha kuwa si tupu na hauna `'/'`), na `Id(KeyspaceId)`.

### Namba na aina

- `PgNumeric`: decimali zenye ukomo pamoja na `NaN`, `Infinity`, na `-Infinity`; mpangilio unafuata PostgreSQL; unazidi uchanganuzi, uundaji wa umbo, na kuzungusha kwa mbali kutoka sifuri.
- `SqlType`: aina zilizojengwa ndani za PostgreSQL 19, aina zisizo na alama na aina pana zilizopanuliwa (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pamoja na `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, na `clob` za MariaDB na Oracle; `oid` / `from_oid` hufanya ubadilishaji wa pande mbili, na aina zilizopanuliwa pia zina mifano ya OID ya array ya mbele na ya kinyume.
- `OidMap`: OID za asili za PostgreSQL pamoja na masafa yaliyotengwa ya upanuzi `EXT_BASE`.

### Muundo wa Data

- `Datum<'a>`: hufungua data bila kukopa maandishi, mifuatano ya byte na thamani; pia inajumuisha `Date` (siku tangu mwanzo wa Unix), `Time` / `TimeTz` (mikrosekundo), `Interval`, `Vector`, `Oid` na `Jsonb`.
- `OwnedDatum`: inamiliki maandishi, mifuatano ya byte na vekta, na inaweza kuyakopa tena kuwa `Datum`.
- aina ya `interval` ya PostgreSQL inayowakilishwa na vipengele vitatu—mwezi, siku na mikrosekundo—ambapo mwezi na siku ni vipimo vya wakati vinavyotegemea kalenda, si thamani zenye muda thabiti.
- muundo wa safu unaouweka moja kwa moja thamani 16 ndani ya `SmallVec`.
- unajumuisha kumbukumbu za safu zenye upana thabiti, bitimapu ya thamani zisizopo na `SelVec` ya kuchagua safu zinazofanya kazi; `SelVec` inasaidia kuchagua kila kitu na maski ya biti.

### Kutapita muda

- aina tano za muda wa kutarajiwa—amri, shughuli, utulivu ndani ya shughuli, kusubiri kufuli na utulivu wa kikao. `sqlstate` na `message` zinalingana na SQLSTATE na maandishi ya awali ya ujumbe katika PostgreSQL 19; `is_fatal` hutumika kutofautisha kati ya `ERROR` na `FATAL`.
- kikomo kali kinachowekwa kwa kiwango cha shirika, hifadhidata au jukumu. `strict_multi_org` hutoa thamani ya kawaida kwa kutenganisha mashirika mengi; `0` inamaanisha hakuna kikomo katika kiwango hicho. `validate_child` hukataa mipangilio ya kiwango cha chini inayoruhusu zaidi kuliko ya kiwango cha juu; `validate_explicit_set` hukataa thamani zilizo nje ya wigo na `0` iliyowekwa waziwazi wakati kiwango cha juu si sifuri (tumia `RESET` ikiwa unahitaji kurithi); `clamp_to` hupunguza mipangilio iliyopo wakati wa uendeshaji ili iendane na kikomo cha kiwango cha juu.
- thamani ya muda wa kutarajiwa iliyoodhewa na kikao; `0` inamaanisha hakuna ombi lililowekwa, na haiwezi kupindukia kikomo chochote kisicho sifuri.
- `resolve` huchagua thamani ndogo zaidi isiyo sifuri kati ya viwango vinne vya ombi la kikao, shirika, hifadhidata na jukumu; `lock_ttl_cap_ms` huamuliwa tu na viwango vitatu vya mwisho na haikuweki kikomo cha jumla cha kiwango cha mchakato.
- `resolve_conn_limit`: huchagua kikomo kidogo zaidi kinachofaa cha idadi ya viungo kati ya viwango vya shirika, hifadhidata na jukumu; `0` au thamani hasi inamaanisha hakuna kikomo katika kiwango hicho au kwamba kinarithiwa kutoka kiwango cha juu. Ikiwa viwango vyote vitatu havina kikomo kilichowekwa, hurejesha `0`.
- unajumuisha vikundi vitatu vya muda wa mwisho wa `Instant`—kwa amri, shughuli na kufuli—na hutoa `effective_deadline`, `remaining_ms`, `remaining_dur` na `expired_kind`. Ikiwa muda wa kufuli na wa shughuli unafikia wakati mmoja, muda wa kufuli hupewa kipaumbele; muda wa shughuli huanza kwanza kwa sababu kiwango chake ni `FATAL`.

### Hitilafu na Vifaa

- kosa la uainishaji. `sqlstate` inalingana na SQLSTATE ya PostgreSQL, `is_retryable` huweka alama ya mgongano unaoweza kujaribiwa tena, na `to_pg_diag` huliigeuza kuwa taarifa za uchunguzi zinazotumwa mtandaoni.
- hupanga uga `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` katika `ErrorResponse` ya PostgreSQL v3; hutoa `with_detail`, `with_hint`, `with_position`, `with_object` na majengo ya uundaji kwa ajili ya hali za kawaida za makosa.
- `pg_err`: inajumuisha vigeu 269 vya SQLSTATE na mifano 3,603 ya ujumbe wa makosa iliyotengenezwa kutoka PostgreSQL 19 na `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` hulinganisha ujumbe kwa kutumia vipande vya maandishi halisi na kurejesha SQLSTATE.
- `Result<T>`: jina jingine la matokeo yanayotumia `Error` daima.
- `crc32`, `now_us`: zinarekodi kodi ya uthibitishaji na saa ya kiwango cha jumla yenye usahihi wa mikrosekundo.
