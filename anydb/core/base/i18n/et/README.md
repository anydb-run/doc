# anydb_base

`anydb`-i kõigi kihtide ühised baastüübid: organisatsiooni- ja objektidentifikaatorid, õigusbiidid, võtmevahemikud, versiooni ajatemplid, PostgreSQL'i numbrilised tüübid, nullkoopiaga `Datum`, veergude mikropartiid ning ühtne veatöötlus.

See moodul sõltub ainult `anydb_int`-ist ega sisalda ühtegi I/O operatsiooni. Ülemised moodulid kasutavad seda organisatsioonilise isoleerimise, võtmeara piiride, võrguside tüüpide ja tõrkesemantika kirjeldamiseks.

Tüüpe `OwnedDatum`, `SqlDecimal` ja ajatempli kasutavad paralleelselt SQL-i mootor, `core/tuple` ridade kodeerimine ning `kv/tikv` dekodeerimisrada. Seetõttu jäävad suure täpsusega kümnendkomaarvude ja ajaga seotud sõltuvused crate'i tasemel jagatud ning neid ei jaota SQL-i dialektide kaupa eri funktsionaalsusteks.

## CPU mõõtmine päringute kaupa

`cpu::CpuMeter` loeb töökiire CPU-kella asünkroonse ülesande käivitamisel ja lõpetamisel. Võrgu või lukkude ootamise ajad ei lähe arveldusse. Majutatud teenuste vaikimisi rühma ühekordne CPU-ajapiirang on 1 sekund.

`UsageSlice` on 128-baidine fikseeritud kirje, mille töötuuma edastab kogujale. `user_id` on autentimisel määratud püsiv andmebaasi kasutajanumber; null tähendab, et kasutaja pole omistatud. `cpu_ns` salvestab töökiire CPU-nanosekundid, mis liidetakse kasutajate kaupa kokku ja teisendatakse seejärel. Sisselogitud rollid ja mikrosekundites mõõdetud diagnostikaloendused ei lähe arveldusse.

## Kasutusnäide

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisatsioon 0 on reserveeritud süsteemikataloogidele; äriorganisatsioon peab olema nullist erinev.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Vasakult kinnine ja paremalt avatud vahemik [prefix, strinc(prefix)); 0xFF eesliidet on võimalik laiendada kogu võtmeara lõpuni.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL'i numbrilised tüübid toetavad NaN-i ning positiivset ja negatiivset lõpmatust.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Veergude mikropartiid salvestavad fikseeritud laiusega veerge ja kasutavad tühiväärtuste registreerimiseks eraldi bitimaski.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Liides

### Identiteet ja õigused

- `OrgId`: `u64`-tüüpi organisatsiooniidentifikaator; `SYS` vastab väärtusele 0 ja on reserveeritud süsteemikataloogidele. `check_user` lükkab süsteemorganiseerimise tagasi.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: nelja taseme nimiruumi ja kataloogiobjektide identifikaatorid.
- `RoleScope`: rolli haldamisulatus — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. See määratlus on kogu koodibaasis unikaalne; pakutakse meetodeid `to_u8` / `from_u8` metaandmete kodeerimiseks ja dekodeerimiseks.
- `StorageEpoch`: salvestusversioon. `advance` võimaldab O(1) ajaga kärpida ja vananenud ülesanded isoleerida.
- `PrivFlag`: õigusbiidid vastavalt `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN`; toetatakse bititegelisi operatsioone ning kombinatsiooni `ALL`.

### Salvestuse kihistamine

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; soojal rajal on vaikimisi `Hot`.
- `TierWritePolicy`: `Luge ja kirjuta`, `Ainult lisamine`, `Ainult lugemine`.
- `TierPolicy`: `Copy`-i kihistamise ja kirjutamise poliitika; `HOT_ONLY` on nullkuluga vaikimiväärtus; `is_hot_only` ja `allows_write` on `const fn`; `Cold` ja `ReadOnly` keelavad mõlemad kirjutamise.

### Võtmevahemikud

- `KeyBound`: kolm lõpppunkti tüüpi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: poolavatud vahemik `[begin, end)`; pakutakse `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: eesliide otse järgnev väärtus; tühja või 0xFF eesliide tagastab `None`.

### Versioon ja võtmepiirkond

- `Tso`: TiKV PD poolt määratud 64-bitine monotoonselt kasvav ajatempli orakkel (46 kõrgemat bitti füüsilised millisekundid + 18 madalamat bitti loogiline loendur); pakutakse `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: TiKV API v2 jaoks kontrollitav 24-bitine klasteri võtmeara ID (ülemine piir `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` tagastab 4 baidi `[b'x', b2, b1, b0]`; `api_v2_upper_bound` tagastab eksklusiivse ülemise piiri, viimane võtmeara tagastab `[b'y']`, et vastata TiKV-i reeglile, mille kohaselt `end_key` ei tohi olla tühi.
- `KeyPrefix`: hunnikus sisseehitatud füüsiline võtmeeesliide (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pakutakse `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV-i klasteritasandi juureisolatsioonivahemik, mis hõlmab `Default` (`"anydb"`), `Named` (konstrueeritakse `named`-iga; kontrollitakse, et nimi poleks tühi ega sisaldaks `'/'`) ja `Id(KeyspaceId)`.

### Arvud ja tüübid

- `PgNumeric`: lõplikud kümnendkomaarvud ning `NaN`, `Infinity` ja `-Infinity`; sorteerimine järgib PostgreSQL'i; toetatakse analüüsimist, vormindamist ja nullist kaugemale suunatud ümardamist.
- `SqlType`: PostgreSQL 19 sisseehitatud tüübid, allkirjastamata ja laiad laiendustüübid (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) ning MariaDB ja Oracle'i `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` võimaldavad kahepoolselt teisendada ning laiendustüübid kannavad ka otse- ja tagurpidi massiivi OID-kaardistusi.
- `OidMap`: PostgreSQL'i kohalikud OID-d ja fikseeritud laiendusvahemik `EXT_BASE`.

### Andmemudel

- `Datum<'a>`: võimaldab laenatud teksti, mäluplokkide ja arvuliste väärtuste nullkopeerimisega dekodeerimist; hõlmab lisaks `Date` (päevade arv alates Unixi ajast), `Time` / `TimeTz` (mikrosekundid), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omab teksti, mäluplokke ja vektoreid; neid saab uuesti laenata kui `Datum`.
- PostgreSQL `interval` tüüp, mida esindavad kolm komponenti – kuud, päevad ja mikrosekundid – millest kuud ja päevad on kalendripõhised ajavahemikud, mitte kindla kestusega arvud.
- Ridastruktuur, mis sisaldab `SmallVec`-is otse 16 väärtust.
- Sisaldab fikseeritud laiusega veergude puhvreid, nullbitikaarti ja aktiivsete ridade valimiseks mõeldud `SelVec`-i; `SelVec` toetab kõigi ridade valimist ja bitimaski.

### Aegumisaeg

- Viis ajapiirangute kategooriat – päring, transaktioon, seisak transaktioonis, lukkootmine ja seansi seisak. `sqlstate` ja `message` vastavad PostgreSQL 19 SQLSTATE-le ja algsele sõnumitekstile; `is_fatal` eristab `ERROR`-it ja `FATAL`-i.
- Organisatsiooni, andmebaasi või rolli tasemel kehtestatud range ülempiir. `strict_multi_org` määrab mitmeorganisatsioonilise isoleerimise vaikimisi väärtuse; `0` tähendab, et sellel tasemel piirangut ei ole. `validate_child` lükkab tagasi lapse taseme seaded, mis on vanemast leebemad; `validate_explicit_set` lükkab tagasi vahemikust väljaspool jäävad väärtused ning vanemtaseme nullist erineva väärtuse korral selgesõnaliselt seatud `0`-u (pärimiseks kasuta `RESET`); `clamp_to` karmistab käitamisel olemasolevaid seadeid, et need vastaksid vanemtaseme ülempiirile.
- Seansi poolt taotletud ajapiirang; `0` tähendab, et taotlust ei tehtud, ja ühtegi nullist erinevat ülempiiri ei saa ületada.
- `resolve` valib seansi taotluse, organisatsiooni, andmebaasi ja rolli neljast tasemest väikseima nullist erineva väärtuse; `lock_ttl_cap_ms` määratakse ainult viimase kolme taseme järgi, protsessitasemel üldist ülempiiri ei ole.
- `resolve_conn_limit`: valib organisatsiooni, andmebaasi ja rolli tasemelt väikseima kehtiva ühenduste arvu ülempiiri; `0` või negatiivne väärtus tähendab, et sellel tasemel piirangut ei ole või päritakse vanemtasemelt. Kui ühelki kolmest tasemest piirangut pole, tagastatakse `0`.
- Sisaldab kolme `Instant` tähtaega – päringu, transaktiooni ja lukustamise jaoks – ning pakub `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`. Võrdselisel juhul eelistatakse lukkootmise ajapiirangut; transaktiooni ajapiirang aktiveerub esimesena, kuna selle tõsisedus on `FATAL`.

### Vead ja abivahendid

- Klassifitseeritud viga. `sqlstate` vastab PostgreSQL SQLSTATE-le, `is_retryable` tähistab uuesti katkestatavat konflikti, `to_pg_diag` teisendab selle võrguülekande diagnostikateabeks.
- Kaardistab PostgreSQL v3 `ErrorResponse` väljad `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; pakub `with_detail`, `with_hint`, `with_position`, `with_object` ning konstruktorid levinud veascenariumide jaoks.
- `pg_err`: `tool/pgErrSync.js` abil PostgreSQL 19-st genereeritud 269 SQLSTATE konstanti ja 3 603 veasõnumi malli; `lookup_errmsg_sqlstate` sobitab veasõnumeid tekstiliste lõikude järgi ning tagastab SQLSTATE.
- `Result<T>`: tulemuse alias, mis kasutab alati `Error`-i.
- `crc32`, `now_us`: kontrollsumma ja mikrosekundide täpsusega jämeda granulaarsusega kell.
