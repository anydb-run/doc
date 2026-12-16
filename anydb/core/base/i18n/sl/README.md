# anydb_base

Temeljni tipi, skupni vsem plastem sistema anydb: identifikatorji organizacij in objektov, biti privilegijev, območja ključev, različične znamke, PostgreSQL-ovi numerični tipi, `Datum` brez kopiranja, stolpčni mikroseriji in poenotene napake.

Odvisen je samo od `anydb_int` in ne izvaja nobenega vhoda/izhoda. Višje plasti ga uporabljajo za opis izolacije organizacij, meja prostora ključev, tipov podatkovnih vodov in semantike napak.

`OwnedDatum`, `SqlDecimal` in tipi časovnih žigov so sočasno uporabljeni v SQL-ovem pogonskem mehanizmu, kodiranju vrstic `core/tuple` in poti dekodiranja `kv/tikv`. Odvisnosti glede visokoločljivostnih decimalnih številk in časa zato ostanejo skupne na ravni knjižnice in niso razdeljene na funkcionalnosti za posamezne dialekte SQL.

## Uporaba

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 je rezervirana za sistemski katalog; poslovne organizacije morajo biti različne od nič.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Polodprto intervalno območje [prefix, strinc(prefix)); predpona, sestavljena iz samih 0xFF, sega do konca prostora ključev.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-ov numerični tip podpira NaN ter pozitivno in negativno neskončnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stolpčni mikroseriji shranjujejo stolpce s stalno širino in uporabljajo ločeno bitno sliko za beleženje vrednosti null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Vmesnik

### Identiteta in privilegiji

- `OrgId`: identifikator organizacije tipa `u64`; `SYS` je 0 in je rezerviran za sistemski katalog. `check_user` zavrne sistemsko organizacijo.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorji štirinivojskega prostora imen in objektov kataloga (`ScopeId` zagotavlja vodilno izolacijo za skupne predloge načina A; `ColId` služi tudi kot ID oznake Fory).
- `RoleScope`: administrativni doseg vloge — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Enotna definicija v celotnem repozitoriju; za kodiranje in dekodiranje metapodatkov sta na voljo `to_u8` / `from_u8`.
- `StorageEpoch`: generacija shranjevanja. `advance` se uporablja za obrezovanje v času O(1) in za izolacijo zastarelih opravil.
- `PrivFlag`: biti privilegijev za `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` in `MAINTAIN`, s podporo za bitne operacije in kombinacijo `ALL`.

### Razvrščanje plasti shranjevanja

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; za vročo pot je privzeto `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: plastenje in politika zapisovanja za `Copy`; `HOT_ONLY` je privzeta nastavitev brez dodatne obremenitve; `is_hot_only` in `allows_write` sta `const fn`; `Cold` ali `ReadOnly` oboje zavračata zapise.

### Območja ključev

- `KeyBound`: trije tipi končnih točk — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polodprto intervalno območje `[begin, end)`; zagotavlja `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` in `fingerprint`.
- `strinc`: neposredni naslednik predpone; za prazno predpono ali predpono, sestavljeno izključno iz `0xFF`, vrne `None`.

### Različica in prostor ključev

- `Tso`: 64-bitni monotonični orakelj časovnih žigov, ki ga dodeli TiKV PD (46 bitov za višji fizikalni milisekundni del + 18 bitov za nižji logični števec); zagotavlja `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: preverja 24-bitni ID prostora ključev klastera za TiKV API v2 (zgornja meja `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` izpiše 4 bajte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` podaja izključno zgornjo mejo, za zadnji prostor ključev pa vrne `[b'y']`, da ustreza TiKV-jevemu pravilu o nepraznem `end_key`.
- `KeyPrefix`: fizikalna predpona ključa, shranjena v vgrajenem skladišču na zlagu (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); zagotavlja `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` in `range`.
- `RootScope`: korenno izolacijsko območje na ravni klastera TiKV, ki vsebuje `Default` (`"anydb"`), `Named` (ustvarjen prek `named`; preverja se, da ni prazen in ne vsebuje `'/'`) ter `Id(KeyspaceId)`.

### Numerični in podatkovni tipi

- `PgNumeric`: končne decimalne številke ter `NaN`, `Infinity`, `-Infinity`; urejanje sledi PostgreSQLju; podpira razčlenjevanje, oblikovanje in zaokrožanje, pri katerem se polovice zaokrožujejo stran od nič.
- `SqlType`: vgrajeni tipi PostgreSQL 19, neoznačeni in razširjeni tipi velikega obsega (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ter MariaDB-jevi in Oraclejevi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` omogočata dvosmerno pretvorbo, razširjeni tipi pa nosijo tudi naprej in nazaj preslikave array-OID.
- `OidMap`: izvorni OID PostgreSQLja in fiksni razpon razširitev `EXT_BASE`.

### Model podatkov

- `Datum<'a>`: izposoja besedila, nizov bajtov in numeričnih vrednosti za dekodiranje brez kopiranja; vključuje tudi `Date` (dnevi od Unixovega začetka), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` in `Jsonb`.
- `OwnedDatum`: lasti besedilo, nize bajtov in vektorje ter ga je mogoče znova izposoditi kot `Datum`.
- `PgInterval`: Trikomponentna predstavitev PostgreSQLovega `interval`a v mesecih, dneh in mikrosekundah, kjer meseci in dnevi predstavlja koledarske količine in ne fiksna trajanja.
- `RowSlice<'a>`: Vrstica, ki vgradi 16 vrednosti neposredno v `SmallVec`.
- `BatchChunk`: Podatkovni blok s podstavkom fiksne širine, bitno masko za ničelne vrednosti in `SelVec` za izbor aktivnih vrstic; `SelVec` podpira izbiro vseh in bitno masko.

### Časovna omejitev

- `TimeoutKind`: Pet kategorij časovnih omejitev – izrek, transakcija, mirovanje v transakciji, čakanje na zaklep in mirovanje seje. `sqlstate` in `message` se nanašata na SQLSTATE in prvotno besedilo sporočila v PostgreSQL 19; `is_fatal` razlikuje `ERROR` od `FATAL`.
- `TimeoutCeiling`: Trdna zgornja meja, določena na ravni organizacije, baze podatkov ali vloge. `strict_multi_org` zagotovi privzeto vrednost za izolacijo med več organizacijami; `0` pomeni, da na tej ravni ni omejitve. `validate_child` zavrne nastavitev na podrejeni ravni, ki je ohlapnejša od nadrejene; `validate_explicit_set` zavrne tako vrednosti izven območja kot izrecen `0`, ko je nadrejena vrednost različna od nič (za podedovanje uporabite `RESET`); `clamp_to` v teku obdelave stisne obstoječe nastavitve na zgornjo mejo nadrejenega.
- `TimeoutCfg`: Vrednost časovne omejitve, ki jo zahteva seja; `0` pomeni, da ni zahtevana in ne more zaobiti nobene zgornje meje, ki ni enaka 0.
- `EffectiveTimeout`: `resolve` izbere najmanjšo ničkno vrednost med štirimi ravmi: zahteva seje, organizacije, baze podatkov in vloge; `lock_ttl_cap_ms` določa izključno zadnje tri ravni, brez globalne omejitve na ravni procesa.
- `resolve_conn_limit`: Izbere najmanjšo učinkovito omejitev števila povezav med ravnmi organizacije, podatkovne zbirke in vloge; `0` ali negativna vrednost pomeni, da na tej ravni ni omejitve oziroma da se omejitev podeduje. Če nobena od treh ravni ne določa omejitve, vrne `0`.
- `TimeoutBudget`: Trije sklopi rokov `Instant` za navodila, transakcije in zaklepe, ki izpostavljajo `effective_deadline`, `remaining_ms`, `remaining_dur` in `expired_kind`. V primeru enake prioritete imajo prednost časi izteka zaklepa; časi izteka transakcij se prikažejo prvi, ker so `FATAL`.

### Napake in pripomočki

- `Error`: Razvrščene napake. `sqlstate` se preslika v PostgreSQL SQLSTATE, `is_retryable` označi ponovljive konflikte in `to_pg_diag` pretvori v diagnostično sporočilo za omrežno povezavo.
- `PgDiag`: Preslika polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz PostgreSQL v3 `ErrorResponse`; zagotavlja `with_detail`, `with_hint`, `with_position`, `with_object` in konstruktorje za pogoste primere napak.
- `pg_err`: 269 konstant SQLSTATE in 3.603 predlogov za sporočila o napakah, ustvarjenih iz PostgreSQL 19 s `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` ujame sporočila po dobesednih fragmentih in vrne SQLSTATE.
- `Result<T>`: Pseudonim za rezultat, ki vedno uporablja `Error`.
- `crc32`, `now_us`: Zabeležita kontrolni vsoti in grobo ločljivo uro z mikrosekundno ločljivostjo.
