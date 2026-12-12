# anydb_base

Grunngagnategundir sem hverjar lög anydb eiga sameiginleg: leigutjáns- og hlutaauðkennir, réttindabítar, lykilbil, útgáfuframerki, PostgreSQL tölur, núllafrits-`Datum`, dálkareðlur og samstillt villulýsing.

Hún treystir aðeins á `anydb_int` og tekur ekki fram IO. Efri lög nota hana til að lýsa leigutjánsaáskilum, lykilrúmsamamörkum, línumtögum og villugáttfræði.

`OwnedDatum`, `SqlDecimal` og tímabelgategundir eru notaðar samtímis af SQL vélinni, `core/tuple` línukóðun og `kv/tikv` afkóðunarleiðum; þar af leiðir að háa nákvæmni rætur og tímaáhrif verða sameiginleg á crate-stigi og ekki skipt sundur eftir SQL málfræði.

## Notkun

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Leigutjón 0 er áskilinn kerfislýsingu; atvinnuleigutjánsir verða að vera ónúll.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Hálfopinn bil [prefix, strinc(prefix)); fullt 0xFF undanfót spreiðist fram á enda lykilrúmsins.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL tölutegund styður NaN og jákvæð/neikvæð óendlega tölur.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Dálkareðlur geyma fastbreiddar dálka og nota frjálstan bítmynstri til að skrá tóm gildi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Gagnvæðingar

### Auðkenningar og réttindi

- `TenantId`: `u64` leigutjánsauðkenning; `SYS` er 0 og áskilin kerfislýsingu; `check_user` hafnar kerfisleigutjáns.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: fjórflokkur nafnrúms og lýtkaauðkenningar (`ScopeId` er notuð fyrir framburðaráskilning sameiginlegra skjala í Mode A, `ColId` er einnig notuð sem Fory merki-ID).
- `RoleScope`: stjórnviðskiptahefð rollu, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; eina skilgreiningin í heila rásinni, `to_u8` / `from_u8` fyrir ræðuskilaskil og -afskilun gögna.
- `StorageEpoch`: geymslaaldur; `advance` er notuð til O(1) skurðs og einangrunar gamaldra verkefna.
- `PrivFlag`: réttindabítar `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; styður bítareikninga og `ALL` samsetningu.

### Geymsluhlaðanir

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; heita leiðin er sjálfgefin `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: hlaðanir og skrifaáætlun fyrir `Copy`; `HOT_ONLY` er núllkostnað sjálfgefn gildi, `is_hot_only` og `allows_write` eru `const fn`; bæði `Cold` og `ReadOnly` hafna skriftum.

### Lykilbil

- `KeyBound`: þrír endapunktar: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: hálfopinn bil `[begin, end)`, veitir `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: næsti nándareftir undanfóts; tómur undanfótur eða fullt `0xFF` undanfótur skilar `None`.

### Útgáfuframerki og lykilrúm

- `Tso`: 64 bíta einstefla tímaorakul sem TiKV PD úthlutar (hæstu 46 bít efnisligróðir + lægstu 18 bít gervirártalama), veitir `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: staðfestir 24 bíta hóp-lykilrúmsauðkenningu TiKV API v2 (hámark `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` gefur 4 bæti `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gefur óþegarstætt efst bärð, síðasti lykilrúminn skilar `[b'y']` til að passa við ótóm `end_key` reglu TiKV.
- `KeyPrefix`: efnisbundinn lykilundanfótur geymdur í innri stafl (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), veitir `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: hópstig efnislæg einangrunarsvið í TiKV, inniheldur `Default` (`"anydb"`), `Named` (byggð með `named` og staðfest önnuð en tóm og án `'/'`) og `Id(KeyspaceId)`.

### Tölur og tegundir

- `PgNumeric`: takmarkaðar rætur ásamt `NaN`, `Infinity`, `-Infinity`; röðun fylgir PostgreSQL; styður skurðslu, sniðslu og helming-frá-núlli rundun.
- `SqlType`: innbyggðar tegundir PostgreSQL 19, merkleysi og háa nákvæmni útstækkaðar tegundir (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), auk `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` frá MariaDB og Oracle; `oid` / `from_oid` tvíhliðað mappun, útstækkaðar tegundir veita einnig fram- og afturmiðun fyrir raða OID.
- `OidMap`: upprunalegir OID PostgreSQL og fastur útstækkaður bil `EXT_BASE`.

### Gagnamódel

- `Datum<'a>`: lánt texta, bátastranga og tölur, núllafritskurðun; að auki `Date` (dagar frá Unix tímafrægu), `Time` / `TimeTz` (mikrosekúndur), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: eigir texta, bátastranga og vigróð; getur lánað aftur sem `Datum`.
- `PgInterval`: þríparta framsetning PostgreSQL `interval` — mánuðir, dagar og mikrosekúndur — þar sem mánuðir og dagar eru dagafræðimæðir en ekki fastir tímaítrektir.
- `RowSlice<'a>`: röð sem innfelur 16 gildi með `SmallVec`.
- `BatchChunk`: búferir fyrir dálka með föstu breidd, bitamaska fyrir tómgildi og `SelVec` til að velja virkar raðir; `SelVec` styður val á öllu og bitamaska.

### Tímatakmark

- `TimeoutKind`: fimm tegundir tímatakmarka: fyrirspurn, viðskipti, óvirkni innan viðskipta, bíð eftir lás og óvirkni sess; `sqlstate` og `message` samsvara SQLSTATE og frumtexta í PostgreSQL 19, en `is_fatal` greinir á milli `ERROR` og `FATAL`.
- `TimeoutCeiling`: fast hámarkstak sem gildir á leigjanda-, gagnagrunns- eða hlutverksstigi; `strict_multi_tenant` gefur sjálfgefið gildi fyrir einangrun fleiri leigjenda; `0` þýðir að ekkert takmark er á því stigi. `validate_child` hafnar stillingum undirstiga sem eru lausari en yfirstigið, `validate_explicit_set` hafnar bæði gildum sem fara út fyrir takmarkið og skýrri `0` þegar yfirstigið er ekki núll (í staðinn er `RESET` notað til erfðaskipta), og `clamp_to` skerpar núverandi stillingu samkvæmt yfirstigi í keyrslu.
- `TimeoutCfg`: tímatakmarkagildi sem sessin óskar eftir; `0` þýðir að engin ósk hefur verið gerð og gildið má ekki fara yfir neitt núllgildi.
- `EffectiveTimeout`: `resolve` velur minnsta núllgildið af fjórum stigum: ósk sess, leigjandi, gagnagrunnur og hlutverk; `lock_ttl_cap_ms` er aðeins ákvarðað af síðustu þremur stigunum og engin almennt hámark er til á ferlastigi.
- `resolve_conn_limit`: velur minnsta gilda hámarkstak tenginga af þremur stigum: leigjandi, gagnagrunnur og hlutverk; `0` og neikvæð gildi þýða að ekkert takmark sé á því stigi eða að gildið er erfitt; ef ekkert takmark er á neinu stigi er `0` skilað.
- `TimeoutBudget`: þrír hópar `Instant` lokatíma fyrir fyrirspurn, viðskipti og lás; veitir `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`; við jafntefli hafa lásar forgang og tímatakmark viðskipta er tilkynnt fyrst vegna `FATAL`.

### Villur og verkfæri

- `Error`: flokkuð villa; `sqlstate` vísar í SQLSTATE PostgreSQL, `is_retryable` merkir að árekstur sé hægt að endurprófa og `to_pg_diag` umbreytir villunni í netgreiningu.
- `PgDiag`: vísar í reitina `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` í `ErrorResponse` PostgreSQL v3 og veitir `with_detail`, `with_hint`, `with_position`, `with_object` og smiðjuhluti fyrir algengar villur.
- `pg_err`: 269 SQLSTATE-fastar og 3603 villusniðmát sem `tool/pgErrSync.js` bjó til út frá PostgreSQL 19; `lookup_errmsg_sqlstate` berr saman textabrot við skilaboð og skilar SQLSTATE.
- `Result<T>`: skammtak fyrir niðurstöður sem nota alltaf `Error`.
- `crc32`, `now_us`: skráningu fyrir athugun og gróft klukkuviðmið á míkrósekúndustigi.
