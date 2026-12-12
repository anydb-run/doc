# anydb_base

Skupne osnovne vrste za vse plasti anydb: identifikatorji najemnikov in objektov, dovoljenja, intervali ključev, časovni žigi, vrednosti PostgreSQL, `Datum` brez kopiranja, stolpčni mikrobatchi in enotna obravnava napak.

Odvisen je samo od `anydb_int` in ne izvaja vhodno-izhodnih operacij. Višje

`OwnedDatum`, `SqlDecimal` in tipi časovnih žigov so skupaj v uporabi za SQL gonilo, kodiranje vrstic v `core/tuple` in odkodirane poti v `kv/tikv`; zato decimali visoke natančnosti in časovne odvisnosti ostajajo deljene na stopnji crate-ja, ne razdeljene po SQL narekih.

## Uporaba

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 je rezerviran za sistemski katalog; poslovni tenanti morajo biti različni od nič.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Polodprto območje [prefix, strinc(prefix)); polni 0xFF predpona se razteza do konca prostora ključev.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric podpira NaN ter pozitivno in negativno neskončnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stolpčna mikro-šarža shranjuje stolpce fiksne širine in z ločenim bitnim zemljevidom beleži prazne vrednosti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Vmesnik

### Identitete in pooblastila

- `TenantId`: identifikator tenanta `u64`; `SYS` je 0 in rezerviran za sistemski katalog; `check_user` zavrne sistemski tenant.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorji imenskih prostorov in katalogskih objektov na štirih ravneh (`ScopeId` za izolacijo skupne predloške v načinu A; `ColId` hkrati služi kot Fory ID značke).
- `RoleScope`: upravljalna širina vlog – `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; edina definicija v celotnem skladišču; `to_u8` / `from_u8` za kodiranje in odkodiranje metapodatkov.
- `StorageEpoch`: generacija shranjevanja; `advance` za odrez v O(1) in izolacijo starih nalog.
- `PrivFlag`: pravilni bitovi `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; podpira bitne operacije in kombinacijo `ALL`.

### Shranjevanje v plasteh

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; vroča pot privzeto uporablja `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: plast in pisna politika za `Copy`; `HOT_ONLY` je privzeta vrednost brez stroškov; `is_hot_only` in `allows_write` sta `const fn`; `Cold` ali `ReadOnly` zavrneta pisanje.

### Območja ključev

- `KeyBound`: trije končni točki – `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polodprto območje `[begin, end)`; ponuja `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` in `fingerprint`.
- `strinc`: neposredni naslednik predpone; prazna predpona ali polni `0xFF` predpona vrne `None`.

### Verzije in prostori ključev

- `Tso`: 64-bitni monotonen časovni orakel, dodeljen s strani TiKV PD (višjih 46 bitov fizikalni milisekundi + nižjih 18 bitov logični števec); ponuja `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: preverja 24-bitni ID ključnega prostora clusterja za TiKV API v2 (zgornja meja `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` izpiše 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` da izključujočo zgornjo mejo – zadnji ključni prostor vrne `[b'y']`, da ustreza TiKV pravilu o nepraznem `end_key`.
- `KeyPrefix`: predpona fizičnega ključa s shrambo na trgu na stacku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ponuja `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` in `range`.
- `RootScope`: korenski izolacijski domen na raven clusterja TiKV; vsebuje `Default` (`"anydb"`), `Named` (konstrukcija z `named` validacijo, da ni prazno in ne vsebuje `'/'`) in `Id(KeyspaceId)`.

### Števila in tipi

- `PgNumeric`: končne decimalne vrednosti ob `NaN`, `Infinity`, `-Infinity`; razvrščanje sledi PostgreSQL; podpira razlago, oblikovanje in zaokroževanje na pol navzven od nič.
- `SqlType`: 19 vgrajenih tipov PostgreSQL, brezpredznaki in razširjeni tipi z večjo širino (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ter MariaDB in Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` dvosmerna preslikava; razširjeni tipi hkrati ponujajo direktno in inverzno preslikavo OID-jev nizov.
- `OidMap`: nativni OID PostgreSQL in fiksno razširjeno območje `EXT_BASE`.

### Podatkovni model

- `Datum<'a>`: posojeno besedilo, nizi bajtov in številke; odkodiranje brez kopiranja; poleg tega `Date` (štev dni od Unix ere), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` in `Jsonb`.
- `OwnedDatum`: lastnik besedila, nizov bajtov in vektorjev; lahko znova posodi kot `Datum`.
- `PgInterval`: trosegmentna predstava `interval` v PostgreSQL (meseci, dnevi, mikrosekunde); meseci in dnevi so koledarske količine, ne fiksna trajanja.
- `RowSlice<'a>`: vrstica s 16 vgrajenimi vrednostmi v `SmallVec`.
- `BatchChunk`: polnoširinski stolpčni seznami, bitni zemljevid vrednosti NULL in izbor aktivnih vrstic s `SelVec`; `SelVec` podpira izbiro vseh in bitno masko.

### Časovanja

- `TimeoutKind`: pet vrst časovanj – izjave, transakcije, neaktivnosti v transakciji, čakanja na klen in neaktivnosti seje; `sqlstate` in `message` ustrezata SQLSTATE in izvirnemu sporočilu v PostgreSQL 19; `is_fatal` razlikuje `ERROR` in `FATAL`.
- `TimeoutCeiling`: trda zgornja mea, ki jo naloži katerakoli od ravni najemnika, baze podatkov ali vlogi; `strict_multi_tenant` določa privzeto vrednost za izolacijo več najemnikov; `0` pomeni, da ta raven nima omejitve. `validate_child` zavrne nastavitve na podrejeni ravni, ki so širše od nadrejene, `validate_explicit_set` pa kadar je nadrejena raven različna od nič, zavrne tako vrednosti zunaj obsega kot eksplicitno `0` (namesto tega uporabite `RESET` za dedovanje), `clamp_to` pa v času izvajanja po nadrejeni ravni zoži obstoječe nastavitve.
- `TimeoutCfg`: vrednost časovanja, ki jo seja zahteva; `0` pomeni, da ni bila zahtevana, in ne more obiti nobene zgornje meje, ki je različna od nič.
- `EffectiveTimeout`: `resolve` vzame najmanjšo vrednost, različno od nič, med zahtevo seje in ravmi najemnika, baze podatkov in vlog; `lock_ttl_cap_ms` je določeno izključno s zadnjimi tremi ravmi, na ravni procesa ne obstaja nobena globalna zgornja mea.
- `resolve_conn_limit`: vzame najmanjšo veljavno zgornjo mejo povezav med ravmi najemnika, baze podatkov in vlog; `0` in negativna števila pomenijo, da ta raven nima omejitve ali da deduje, če nobena od treh ravni nima omejitve, vrne `0`.
- `TimeoutBudget`: trije sklopi rokov `Instant` za izjavo, transakcijo in klen; ponuja `effective_deadline`, `remaining_ms`, `remaining_dur` in `expired_kind`; v primeru izenačenja ima klen prednost, časovanje transakcije pa se zaradi `FATAL` prijavi prvi.

### Napake in orodja

- `Error`: razvrščena napaka; `sqlstate` preslika SQLSTATE v PostgreSQL, `is_retryable` označi ponovljive spore, `to_pg_diag` pa pretvori v diagnostiko na omrežju.
- `PgDiag`: preslika polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` v PostgreSQLovem `ErrorResponse` (v3); ponuja `with_detail`, `with_hint`, `with_position`, `with_object` ter konstruktorje za pogoste napake.
- `pg_err`: 269 konstant SQLSTATE in 3603 predlogov sporočil napak, generiranih iz PostgreSQL 19 s `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` ujema sporočila po literalnih fragmentih in vrne SQLSTATE.
- `Result<T>`: tipovni alias rezultata, ki vedno uporablja `Error`.
- `crc32`, `now_us`: kontrola zapisov in ura z grobo ločljivostjo v mikrosekundah.
