# anydb_base

Aina za msingi zinazoshirikiwa katika tabaka zote za anydb: vitambulisho vya kundi na vitu, biti za ruhusa, masafa ya ufunguo, alama za toleo, nambari za PostgreSQL, `Datum` isiyo na nakili, makundi madogo ya safu, na makosa ya pamoja.

Inategemea tu `anydb_int` na haifanyi I/O yoyote. Tabaka za juu zinautumia kuelezea upweke wa kundi, mipaka ya nafasi ya ufunguo, aina za waya, na maana ya kushindwa.

`OwnedDatum`, `SqlDecimal`, na aina za alama ya muda hutumiwa kwa wakati mmoja na injini ya SQL, uwekaji wa safu wa `core/tuple`, na njia ya utafsiri wa `kv/tikv`. Kwa hiyo, utegemezi wa desimali na muda wenye usahihi wa juu unabaki kuwa wa pamoja katika kiwango cha crate na haugawanywi katika vipengele kwa kila dialect ya SQL.

## Matumizi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Kundi 0 limehifadhiwa kwa ajili ya katalogi ya mfumo; makundi ya biashara lazima yawe yenye thamani isiyosifuri.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Kipindi chisichofungwa kabisa [prefix, strinc(prefix)); kiambishi cha 0xFF chote hupanuka hadi mwisho wa nafasi ya ufunguo.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Nambari za PostgreSQL zinaunga mkono NaN na ukomo chanya/hasi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Makundi madogo ya safu huhifadhi safu zenye upana thabiti na kutumia bitmap tofauti kurekodi thamani zisizopo.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Kiolesura

### Utambulisho na Ruhusa

- `OrgId`: utambulisho wa kundi wa `u64`; `SYS` ni 0 na imehifadhiwa kwa ajili ya katalogi ya mfumo. `check_user` hukataa kundi la mfumo.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: vitambulisho vya kiwango cha nne vya nafasi na vitu vya katalogi (`ScopeId` hutoa upweke wa kwanza kwa mifano inayoshirikiwa ya Mode A; `ColId` pia hutumika kama ID ya Fory Tag).
- `RoleScope`: upana wa utawala wa jukumu — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ni ufafanuzi mmoja tu katika hifadhi nzima; `to_u8` / `from_u8` zinapatikana kwa ajili ya uwekaji na utafsiri wa metadeta.
- `StorageEpoch`: kizazi cha uhifadhi. `advance` hutumiwa kwa ukataji wa O(1) na kutenganisha kazi zilizopitwa na wakati.
- `PrivFlag`: biti za ruhusa za `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, na `MAINTAIN`, zenye uwezo wa operesheni za biti na mchanganyiko wa `ALL`.

### Uwekaji wa tabaka za uhifadhi

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; njia ya `Hot` ndiyo chaguo-msingi.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: tabakishaji na sera ya uandishi kwa `Copy`; `HOT_ONLY` ndiyo chaguo-msingi lisilo na gharama ya ziada; `is_hot_only` na `allows_write` ni `const fn`; `Cold` au `ReadOnly` zote mbili hukataa uandishi.

### Masafa ya funguo

- `KeyBound`: aina tatu za ncha — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: kipindi cha nusu-wazi `[begin, end)`; hutoa `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, na `fingerprint`.
- `strinc`: mwandamizi wa moja kwa moja wa kiambishi awali; hurudisha `None` kwa kiambishi awali tupu au kiambishi awali chenye `0xFF` zote.

### Toleo na nafasi ya funguo

- `Tso`: Timestamp Oracle ya biti 64 inayopanda kwa mpangilio iliyotengwa na TiKV PD (biti 46 za juu za milisekunde halisi + biti 18 za chini za kihesabu cha kimantiki); hutoa `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: inathirisha kitambulisho cha keyspace cha jumla cha biti 24 kwa TiKV API v2 (kikomo cha juu `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` inatoa baiti 4 `[b'x', b2, b1, b0]`; `api_v2_upper_bound` inatoa kikomo cha juu kinachozuiwa, kinarejesha `[b'y']` kwa keyspace ya mwisho ili kulingana na sera ya `end_key` isiyo-tupu ya TiKV.
- `KeyPrefix`: utangi wa kiti cha kiti cha kimwili katika stack inayojaa ndani (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); inatoa `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, na `range`.
- `RootScope`: eneo la utengano wa mizizi cha kiwango cha jumla cha TiKV, linalomoja `Default` (`"anydb"`), `Named` (inajengwa kupitia `named`; inathibitishwa si-tupu na isiyo na `'/'`), na `Id(KeyspaceId)`.

### Namba na aina

- `PgNumeric`: desimali za kikomo pamoja na `NaN`, `Infinity`, `-Infinity`; mpangilio unafuata PostgreSQL; inaruhusu uchanganuzi, muundo, na udunganyaji wa nusu-kutoka-sifuri.
- `SqlType`: aina 19 za asili za PostgreSQL, aina za upanuzi zisizo na ishara na za upana (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pamoja na `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` za MariaDB na Oracle; `oid` / `from_oid` ni ya pande mbili, na aina za upanuzi pia zina mifanyo ya OIDs za orodha ya mbele na ya kurudi.
- `OidMap`: OID asilia ya PostgreSQL na hatua ya upanuzi isiyobadilika `EXT_BASE`.

### Muundo wa Data

- `Datum<'a>`: Inatumia kukopwa kwa maandishi, ncha za baiti, na thamani za nambari kwa dechoditi isiyotumia nakala; pia inajumuisha `Date` (siku tangu Unix epoch), `Time` / `TimeTz` (sekunde ndogo), `Interval`, `Vector`, `Oid`, na `Jsonb`.
- `OwnedDatum`: Inamilika maandishi, ncha za baiti, na vekta, na inaweza kukopwa tena kama `Datum`.
- `PgInterval`: Maelezo ya sehemu tatu ya `interval` ya PostgreSQL kwa miezi, siku, na microsekunde, ambapo miezi na siku ni kiasi zinazotegemea kalenda badala ya muda wa kudumu.
- `RowSlice<'a>`: Safu inayoweka thamani 16 ndani ya `SmallVec`.
- `BatchChunk`: Buffer ya safu ya unene wa kudumu, bitmap ya null, na `SelVec` kwa uchaguzi wa safu hai; `SelVec` inaung mkito select-all na bitmask.

### Kutapita muda

- `TimeoutKind`: Aina tano za kutapita muda—taarifa, muamali, usitawa kati ya muamali, kusubiri lock, na usitawa wa session. `sqlstate` na `message` huungana na SQLSTATE ya PostgreSQL 19 na maandishi ya habari ya asili; `is_fatal` hutofautisha `ERROR` kutoka `FATAL`.
- `TimeoutCeiling`: Mpaka wa juu wa kudhalilisha unaoingizwa kiwango cha kampuni, hifadhi ya data, au rolli. `strict_multi_org` hutoa chaguo-msingi kwa utengano wa multi-org; `0` inamaanisha hakuna kikwango kiwango hicho. `validate_child` huzuia mipangilio ya kiwango cha mtoto iliyozeidi ya yale ya mzazi; `validate_explicit_set` huzuia thamani za nje ya kikwango na `0` iliyowekwa kwa daima wakati mzazi si sifuri (tumia `RESET` ili kupokea badala yake); `clamp_to` inakata mipangilio iliyopo wakati wa utumishi hadi mpaka wa juu wa mzazi.
- `TimeoutCfg`: Thamani ya kutapita muda iliyotakiwa na session; `0` inamaanisha haijatakiwa na haiwezi kupitisha mpaka wowote usiwe sifuri.
- `EffectiveTimeout`: `resolve` inachagua thamani ndogo zaidi isiwe sifuri kutoka katika ngeli nne za ombi la session, kampuni, hifadhi ya data, na rolli; `lock_ttl_cap_ms` inapatikana kwa ngeli tatu za nyuma peke yake, bila mpaka wa jumla wa kiwango cha mchakato.
- `resolve_conn_limit`: Inachagua kikwango ndogo zaidi cha mawasiliano katikati ya ngeli tatu za kampuni, hifadhi ya data, na rolli; `0` au thamani hasi inamaanisha hakuna kikwango au kupokea kiwango hicho. Ikiwa ngeli zote tatu hazikuhakikisha kikwango, inarudi `0`.
- `TimeoutBudget`: Seti tatu za `Instant` za mabadalo ya taarifa, muamali, na locks, zinazotoa `effective_deadline`, `remaining_ms`, `remaining_dur`, na `expired_kind`. Wakati wa usawa, kutapita muda la lock husimama mbele; kutapita muda la muamali huchejwa kwanza kwa sababu ni `FATAL`.

### Hitilafu na Vifaa

- `Error`: Hitilafu zilizogawanywa kwa makundi. `sqlstate` huungana na SQLSTATE ya PostgreSQL, `is_retryable` hualamisha migogoro inayoweza kurudishwa, na `to_pg_diag` huandaeza kuwa taarifa ya ufupisho ya mtandao.
- `PgDiag`: Huungana na sehemu `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` za `ErrorResponse` ya PostgreSQL v3; huhakikisha `with_detail`, `with_hint`, `with_position`, `with_object`, na vifaa vya kujenga kwa kesi za kawaida za hitilafu.
- `pg_err`: Thabiti 269 za SQLSTATE na mifumo 3,603 ya ujumbe wa hitilafu iliyozalishwa kutoka PostgreSQL 19 kwa kutumia `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` hulinganisha ujumbe kwa kutumia vipande vya maneno halisi na kurudisha SQLSTATE.
- `Result<T>`: Jina jingine la matokeo ambalo daima hutumia `Error`.
- `crc32`, `now_us`: Kurekodi thamani za ukaguzi na saa ya usahihi wa chini wenye kikomo cha mikrosekunde.
