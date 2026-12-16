# anydb_base

Ühised alustüübid, mida kasutatakse kõigis anydb kihtides: organisatsiooni- ja objektide identifikaatorid, õiguste bitid, võtme vahemikud, versioonitempid, PostgreSQL'i numeerilised väärtused, null-kopeerimise `Datum`, veergude mikropartiid ning ühendatud vead.

See sõltub ainult `anydb_int`-ist ega tee sisend-väljundtoiminguid. Ülemised kihid kasutavad seda organisatsiooni isoleerituse, võtmeruumi piiride, side tüüpide ja vea semantika kirjeldamiseks.

`OwnedDatum`, `SqlDecimal` ja ajatempli tüüpe kasutatakse samaaegselt SQL-mootoris, `core/tuple` rea kodeerimises ning `kv/tikv` deesenimistees. Seetõttu jäävad suure täpsusega kümnendarvude ja aja sõltuvused jagatud kasti tasemel ega jaotata SQL-i dialektide kaupa funktsioonideks.

## Kasutamine

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisatsioon 0 on reserveeritud süsteemikataloogile; äriorganisatsioonid peavad olema nullist erinevad.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Poolavatud vahemik [prefix, strinc(prefix)); kõigi 0xFF-dega eesliide ulatub võtmeruumi lõpuni.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL'i numeeriline tüüp toetab NaN-i ning positiivset ja negatiivset lõpmatust.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Veergude mikropartiid salvestavad fikseeritud laiusega veerge ja kasutavad nullide märgistamiseks eraldi bitikaarti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Liides

### Identiteet ja õigused

- `OrgId`: `u64`-tüüpi organisatsiooni identifikaator; `SYS` on 0 ja reserveeritud süsteemikataloogile. `check_user` lükkab süsteemorganisatsiooni tagasi.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: nelja taseme nimeruumi ja kataloogi objektide identifikaatorid (`ScopeId` tagab eesmise isoleerituse režiimi A jagatud mallidele; `ColId` toimib ka Fory märgi ID-na).
- `RoleScope`: rolli halduslaius — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. See on ainus määratlus kogu varustuses; `to_u8` / `from_u8` on saadaval metaandmete kodeerimiseks ja dekodeerimiseks.
- `StorageEpoch`: salvestuse generatsioon. `advance` kasutatakse O(1) kärpimiseks ja vananenud ülesannete isoleerimiseks.
- `PrivFlag`: õiguste bitid `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN` jaoks, koos biti tasemel operatsioonide ja `ALL` kombinatsiooni toetusega.

### Salvestuse kihistamine

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; kuum tee on vaikimisi `Hot`.
- `TierWritePolicy`: `Luge ja kirjuta`, `Ainult lisamine`, `Ainult lugemine`.
- `TierPolicy`: kihtide paigutamine ja kirjutamise poliitika `Copy` jaoks; `HOT_ONLY` on null-kuluga vaikimisi; `is_hot_only` ja `allows_write` on `const fn`; `Cold` või `ReadOnly` lükkavad mõlemad kirjutused tagasi.

### Võtmevahemikud

- `KeyBound`: kolm lõpp-punkti tüüpi — `piiramatud`, `sisaldatud`, `välja jäetud`.
- `KeyRange`: poolavatud vahemik `[begin, end)`; pakub `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: eesliite vahetu järgnev; tagastab `None` tühja eesliite või kõigi `0xFF` eesliite korral.

### Versioon ja võtmepiirkond

- `Tso`: 64-bitine monotoonne ajastuse orakel, mille eraldab TiKV PD (46 kõrgemad füüsilise millisekundi bitid + 18 madalamad loogilise loenduri bitid); pakub `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: kontrollib 24-bitist klasteri võtmepiirkonna ID-d TiKV API v2 jaoks (ülemine piir `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` tagastab 4 baiti `[b'x', b2, b1, b0]`; `api_v2_upper_bound` annab eksklusiivse ülemise piiri, tagastades `[b'y']` viimase võtmepiirkonna jaoks, mis vastab TiKV-i mitte-tühja `end_key` reeglile.
- `KeyPrefix`: füüsiline võtme eesliide sisemises virnas (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pakub `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV-i klaster-tasemel juurisolatsiooni ulatus, mis sisaldab `Default` (`"anydb"`), `Named` (loobutakse `named` abil; kontrollitud mitte-tühjaks ja vabaks `'/'`-st) ja `Id(KeyspaceId)`.

### Arvud ja tüübid

- `PgNumeric`: lõplikud kümnendkohad pluss `NaN`, `Infinity`, `-Infinity`; järjestus järgib PostgreSQL'i; toetab analüüsimist, vormindamist ja pool-kaugelt-nullist ümardamist.
- `SqlType`: PostgreSQL 19 sisseehitatud tüübid, märgita ja laiad laiendatud tüübid (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), lisaks MariaDB ja Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` on kahe suunaline, ja laiendatud tüübid kannavad ka edasi/ tagasi vektor-OID-i kaardistusi.
- `OidMap`: PostgreSQL-i loominguline OID ja kindel laienduse vahemik `EXT_BASE`.

### Andmemudel

- `Datum<'a>`: laenab teksti, baidijooni ja arvulisi väärtusi null-kopeerimise dekodeerimiseks; sisaldab ka `Date` (päevad Unixi ajastust), `Time` / `TimeTz` (mikrosekundid), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omab teksti, baidijooni ja vektoreid ning võib uuesti laenata kui `Datum`.
- `PgInterval`: PostgreSQL `interval`i kolmeosaline esitus kuude, päevade ja mikrosekunditena, kus kuud ja päevad on kalendripõhised suurused, mitte kindlaksmääratud kestused.
- `RowSlice<'a>`: Rida, mis mahutab 16 väärtust otse `SmallVec`i.
- `BatchChunk`: Fikseeritud laiusega veergupuhver, nullide bitikaart ja `SelVec` aktiivsete ridade valimiseks; `SelVec` toetab kõigi valimist ja bitimaski.

### Aegumisaeg

- `TimeoutKind`: Viis aegumise kategooriat – lause, transaksioon, transaksioonis passivus, lukkude ootamine ja seansi passivus. `sqlstate` ja `message` vastavad PostgreSQL 19 SQLSTATE-ile ja algsele sõnumile; `is_fatal` eristab `ERROR`i `FATAL`ist.
- `TimeoutCeiling`: Organisatsiooni, andmebaasi või rolli tasemel kehtestatud range piirang. `strict_multi_org` määrab multi-org isoleerimise vaikeseaded; `0` tähendab, et sel tasemel piirangut ei ole. `validate_child` lükkab tagasi lapse taseme seadistuse, kui see on vanema omast leebem; `validate_explicit_set` lükkab tagasi nii vahemikuvälised väärtused kui ka selgesõnalise `0`, kui vanem on nullist erinev (pärimiseks kasutage `RESET`i); `clamp_to` karmistab käivitamise ajal olemasolevaid seadistusi vanema piirangule vastavaks.
- `TimeoutCfg`: Seansi taotletud aegumisaeg; `0` tähendab, et seda ei ole taotletud, ega saa ületada ühtegi nullist erinevat piirangut.
- `EffectiveTimeout`: `resolve` valib väikseima nullist erineva väärtuse neljast tasemest – seansi taotlusest, organisatsioonist, andmebaasist ja rollist; `lock_ttl_cap_ms` määratakse üksnes viimase kolme taseme põhjal, ilma protsessitasemel üldise piiranguta.
- `resolve_conn_limit`: Valib väikseima efektiivse ühenduste piirangu organisatsiooni, andmebaasi ja rolli tasemete seast; `0` või negatiivne väärtus tähendab, et sel tasemel piirangut ei ole või see pärib vanemalt tasemelt. Kui ükski kolmest tasemest piirangut ei sea, tagastatakse `0`.
- `TimeoutBudget`: Kolm `Instant`i tähtaegade komplekti lausetele, transaksioonidele ja lukkudele, mis pakuvad `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`. Võrdse väärtuse korral eelistatakse lukkude aegumisaegu; transaksioonide aegumised tuuakse esile esimesena, kuna need on `FATAL`.

### Vead ja abivahendid

- `Error`: Kategooriatesse jaotatud vead. `sqlstate` vastab PostgreSQL SQLSTATE-ile, `is_retryable` märgib taaskatsetatavaid konflikte ning `to_pg_diag` teisendab need võrgusaatmiseks diagnostiliseks teateks.
- `PgDiag`: Kaardistab PostgreSQL v3 `ErrorResponse` väljad `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; pakub `with_detail`, `with_hint`, `with_position`, `with_object` ning konstruktereid levinud veajuhtumite jaoks.
- `pg_err`: 269 SQLSTATE konstantid ja 3,603 veateabe mustrit, mis on genereeritud PostgreSQL 19-st tööriista `tool/pgErrSync.js` abil; `lookup_errmsg_sqlstate` sobib sõnumeid täpsete fragmentide järgi ja tagastab SQLSTATE'i.
- `Result<T>`: Tulemuse alias, mis kasutab alati `Error`i.
- `crc32`, `now_us`: Salvesta kontrollsummad ja julgema lahutusega kell mikrosekundite resolutsiooniga.
