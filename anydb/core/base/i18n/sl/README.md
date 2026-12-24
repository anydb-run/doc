# anydb_base

Osnovne vrste, skupne vsem plastem anydb: identifikatorji organizacij in objektov, bitke dovoljenj, obsegi ključev, časovni žigi različic, numerične vrste PostgreSQL, `Datum` brez kopiranja, stolpčni mikroseriji in enotne napake.

Ta modul je odvisen samo od `anydb_int` in ne izvaja nobenih operacij I/O. Nadrejeni moduli ga uporabljajo za opis organizacijske izolacije, mej prostorov ključev, vrst omrežnega prenosa in semantike neuspehov.

`OwnedDatum`, `SqlDecimal` in vrste časovnih žigov so sočasno uporabljeni v SQL-ovskem pogonu, kodiranju vrstic `core/tuple` ter poti dekodiranja `kv/tikv`. Zato so odvisnosti, povezane z visokoločljivostnimi decimalnimi števili in časom, na ravni sklada ohranjene kot skupne in se glede na dialekt SQL ne razdelijo na različne funkcionalnosti.

## Merjenje CPU-ja po zahtevah

`cpu::CpuMeter` ob začetku in koncu izvajanja asinhronih nalog bere CPU-jevski časovnik niti. Čas, porabljen za čakanje na omrežje in zaklepala, se ne obračunava. Privzeti CPU-jevski časovni limit za eno izvedbo v privzeti skupini gostenih storitev znaša 1 sekundo.

`UsageSlice` je fiksni 128-bajtni zapis, ki ga delovno jedro posreduje zbiralniku. `user_id` je stabilen številčni identifikator uporabnika podatkovne zbirke ob preverjanju pristnosti; nič pomeni, da uporabnik ni dodeljen. `cpu_ns` shranjuje CPU-jeve nanosekunde niti, ki se po združitvi po uporabnikih pretvorijo. Vloge prijave in diagnostična števila, izražena v mikrosekundah, se ne obračunavajo.

## Primer uporabe

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 je rezervirana za sistemske imenike; poslovne organizacije morajo imeti vrednost, različno od nič.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Polzaprt interval [prefix, strinc(prefix)); predpona iz samih 0FF se lahko razširi do konca prostora ključev.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Numerične vrste PostgreSQL podpirajo NaN ter pozitivno in negativno neskončnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stolpčni mikroseriji shranjujejo stolpce s stalno širino in za beleženje praznih vrednosti uporabljajo ločene bitne mape.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Vmesnik

### Identiteta in dovoljenja

- `OrgId`: identifikator organizacije tipa `u64`; `SYS` ustreza vrednosti 0 in je rezerviran za sistemske imenike. `check_user` zavrne sistemske organizacije.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorji štiriravnezijskega prostora imen in predmetov imenika.
- `RoleScope`: obseg upravljanja vloge — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ta definicija je edinstvena v celotni kodi; zagotavlja metodi `to_u8` / `from_u8` za kodiranje in dekodiranje metapodatkov.
- `StorageEpoch`: generacija shranjevanja. `advance` se uporablja za izvedbo skrajšanja O(1) in izolacijo zastarelih nalog.
- `PrivFlag`: bitke dovoljenj, ki ustrezajo `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` in `MAINTAIN`; podpirajo bitne operacije ter kombinacijo `ALL`.

### Razvrščanje plasti shranjevanja

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; pot vročega dostopa privzeto uporablja `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: strategija razvrščanja in zapisovanja za `Copy`; `HOT_ONLY` je privzeta vrednost brez dodatnih stroškov; `is_hot_only` in `allows_write` sta `const fn`; `Cold` in `ReadOnly` zavrneta zapis.

### Obsegi ključev

- `KeyBound`: tri vrste končnih točk — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: polzaprt interval `[begin, end)`; zagotavlja `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` in `fingerprint`.
- `strinc`: neposredni naslednik predpone; za prazno predpono ali predpono iz samih `0FF` vrne `None`.

### Različica in prostor ključev

- `Tso`: 64-bitni monotono naraščajoči časovni žig, ki ga dodeli TiKV PD (46 bitov za fizikalne milisekunde + 18 bitov za logični števec); zagotavlja `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: 24-bitni ID prostora ključev klasterja za preverjanje TiKV API v2 (zgornja meja `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vrne 4 bajte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vrne ekskluzivno zgornjo mejo, zadnji prostor ključev pa vrne `[b'y']`, skladno s pravilom TiKV, da `end_key` ni prazen.
- `KeyPrefix`: fizična predpona ključa, shranjena neposredno na skladu (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); zagotavlja `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` in `range`.
- `RootScope`: izolacijski obseg korena na ravni klasterja TiKV, ki vključuje `Default` (`"anydb"`), `Named` (ustvarjen z `named`; preverja, da ni prazen in ne vsebuje `'/'`) ter `Id(KeyspaceId)`.

### Numerični in podatkovni tipi

- `PgNumeric`: končna decimalna števila ter `NaN`, `Infinity` in `-Infinity`; razvrščanje sledi PostgreSQL; podpira razčlenjevanje, oblikovanje in približevanje z odstopanjem od nič.
- `SqlType`: vgrajene vrste PostgreSQL 19, neoznačene in široke razširitvene vrste (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), pa tudi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` in `clob` iz MariaDB in Oracle; `oid` / `from_oid` omogočata dvosmerno pretvorbo, razširitvene vrste pa vsebujejo tudi preslikave OID-ov za polja v obeh smereh.
- `OidMap`: izvorni OID-ji PostgreSQL in fiksni razširitveni obseg `EXT_BASE`.

### Model podatkov

- `Datum<'a>`: dekodiranje brez kopiranja za besedilo, niz bajtov in številčne vrednosti; vključuje tudi `Date` (število dni od začetka dobe Unix), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` in `Jsonb`.
- `OwnedDatum`: vsebuje besedilo, niz bajtov in vektor ter ga je mogoče znova posojiti kot `Datum`.
- Tip PostgreSQL `interval`, ki ga sestavljajo tri komponente – mesec, dan in mikrosekunde; mesec in dan sta časovni količini, ki temeljita na koledarju, ne pa vrednosti s fiksnim trajanjem.
- Vrstična struktura, ki v eni `SmallVec` neposredno vključuje 16 vrednosti.
- Vsebuje pomnilniška polja za stolpce s fikšno širino, bitno matriko praznih vrednosti in `SelVec` za izbiro aktivnih vrstic; `SelVec` podpira izbiro vseh vrstic in bitne maske.

### Časovna omejitev

- Pet kategorij časovnih omejitev – poizvedba, transakcija, neaktivnost znotraj transakcije, čakanje na ključavnico in neaktivnost seje. `sqlstate` in `message` ustrezata SQLSTATE-u in izvornemu besedilu sporočila v PostgreSQL 19; `is_fatal` razlikuje med `ERROR` in `FATAL`.
- Stroga zgornja meja, nastavljena na ravni organizacije, podatkovne zbirke ali vloge. `strict_multi_org` zagotavlja privzeto vrednost za ločevanje več organizacij; `0` pomeni, da na tej ravni ni omejitve. `validate_child` zavrne podrejene nastavitve, ki so manj stroge od nadrejene; `validate_explicit_set` zavrne vrednosti zunaj dovoljenega območja ter eksplicitno nastavljeno `0`, kadar nadrejena vrednost ni nič (za deditev uporabite `RESET`); `clamp_to` med izvajanjem zaoštri obstoječo nastavitev, da ustreza zgornji meji nadrejene ravni.
- Časovna omejitev, ki jo zahteva seja; `0` pomeni, da ni bila zahtevana nobena omejitev in da nobene neničelne zgornje meje ni mogoče zaobiti.
- `resolve` izbere najmanjšo neničelno vrednost med štirimi ravnmi – zahtevo seje, organizacijo, podatkovno zbirko in vlogo; `lock_ttl_cap_ms` določajo le zadnje tri ravni, brez globalne zgornje meje na ravni procesa.
- `resolve_conn_limit`: izbere najmanjšo veljavno zgornjo mejo števila povezav med ravnmi organizacije, podatkovne zbirke in vloge; `0` ali negativna vrednost pomeni, da na tej ravni ni omejitve oziroma da se omejitev dedi od nadrejene ravni. Če nobena od treh ravni nima nastavljene omejitve, se vrne `0`.
- Vsebuje tri skupine končnih časov `Instant` – za poizvedbo, transakcijo in ključavnico – ter zagotavlja `effective_deadline`, `remaining_ms`, `remaining_dur` in `expired_kind`. Ob sočasnosti ima časovna omejitev ključavnice prednost; časovna omejitev transakcije se sproži prva, saj je njena raven `FATAL`.

### Napake in pripomočki

- Razvrščanje napak. `sqlstate` ustreza SQLSTATE-u v PostgreSQL, `is_retryable` označuje, ali je konflikt mogoče ponoviti, `to_pg_diag` pa napako pretvori v diagnostične informacije za omrežno prenašanje.
- Preslikava polj `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz odgovora PostgreSQL v3 `ErrorResponse`; zagotavlja `with_detail`, `with_hint`, `with_position`, `with_object` ter konstruktorje za običajne scenarije napak.
- `pg_err`: 269 konstant SQLSTATE in 3.603 predloge sporočil o napakah, ki jih je `tool/pgErrSync.js` ustvaril na podlagi PostgreSQL 19; `lookup_errmsg_sqlstate` z ujemanjem literalnih odlomkov sporočil vrne SQLSTATE.
- `Result<T>`: sinonim za rezultat, ki vedno uporablja `Error`.
- `crc32`, `now_us`: beležita kontrolno vsoto ter grobo uro z mikrosekundno natančnostjo.
