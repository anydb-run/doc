# anydb_base

anydb-i kõigi kihtide ühine baastüüp: tenanti ja objektide identifikaatorid, õigusebitid, võtmevahemikud, versioonitemplid, PostgreSQL'i numbriväärtused, nullkopeerimisega `Datum`, veergupõhised mikropartiid ning ühtne veatöötlus.

See sõltub ainult moodulist `anydb_int` ega tee sisend-väljundtoiminguid. Ülemised kihid kasutavad seda tenanti isoleerimise, võtmearuumi piiride, veebitüüpide ja tõrkesemantika kirjeldamiseks.

`OwnedDatum`, `SqlDecimal` ja ajatemplitüüpe kasutavad üheaegselt nii SQL-mootor kui ka `core/tuple`-i reakodeerimine ning `kv/tikv` dekodeerimisrada. Seetõttu hoitakse suure täpsusega kümnendarvude ja aja sõltuvuste jagamine kogu kasti tasemel, ilma et omadusi SQL dialektide kaupa eristataks.

## Kasutamine

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 on reserveeritud süsteemikataloogile; äritenantide ID-d peavad olema nullist erinevad.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Poolavatud vahemik [prefix, strinc(prefix)); täielik 0xFF eesliide ulatub kogu võtmearuumi lõpuni.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric toetab NaN-i ning positiivset ja negatiivset lõpmatust.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Veergupõhised mikropartiid salvestavad fikseeritud laiusega veerge ja kasutavad tühiväärtuste registreerimiseks eraldi bitimaski.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Liidesed

### Identifikaatorid ja õigused

- `TenantId`: `u64`-tüüpi tenanti identifikaator; `SYS` on 0 ja reserveeritud süsteemikataloogile. `check_user` lükkab süsteemtenantid tagasi.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: nelja taseme nimiruumi ja kataloogiobjektide identifikaatorid (`ScopeId` kasutatakse Mode A jagatud mallide eesliiteisoleerimiseks ning `ColId` toimib ühtlasi Fory Tag ID-na).
- `RoleScope`: rolli halduslik ulatus — `ClusterSuperuser`, `TenantAdmin` ja `DatabaseScoped`. Need on kogu hoidla jaoks ainuke definitsioon ning `to_u8` / `from_u8` võimaldavad metaandmete kodeerimist ja dekodeerimist.
- `StorageEpoch`: salvestuse põlvkond; `advance` võimaldab O(1) ajaga vanade ülesannete kärpimist ja isoleerimist.
- `PrivFlag`: õigusebitid `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN`, mis toetavad bitiloogilisi operatsioone ning `ALL`-kombinatsiooni.

### Salvestuse kihistamine

- `StorageTier`: `Hot`, `Hybrid` ja `Cold`; soojas teekonnas kasutatakse vaikimisi `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` ja `ReadOnly`.
- `TierPolicy`: `Copy` kihistamise ja kirjutamise poliitika; `HOT_ONLY` on nullkulu vaikimiväärtus ning `is_hot_only` ja `allows_write` on `const fn`-id. `Cold` ja `ReadOnly` keelavad mõlemad kirjutamise.

### Võtmevahemikud

- `KeyBound`: kolm lõpppunkti — `Unbounded`, `Included` ja `Excluded`.
- `KeyRange`: poolavatud vahemik `[begin, end)`, mis pakub funktsioone `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: eesliidele vahetult järgnev väärtus; tühja eesliide või täieliku `0xFF` eesliide korral tagastatakse `None`.

### Versioonid ja võtmearuum

- `Tso`: TiKV PD poolt määratud 64-bitine monotoonne Timestamp Oracle (kõrgemad 46 bitti füüsilised millisekundid + madalamad 18 bitti loogiline loendur), mis pakub funktsioone `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: kontrollib TiKV API v2 24-bitist klasterkeyspace'i ID (ülemine piir `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix` tagastab 4 baidi `[b'x', b2, b1, b0]`; `api_v2_upper_bound` annab eksklusiivse ülempiiri, kus viimane keyspace tagastab `[b'y']`, et vastata TiKV-i reeglile, mille kohaselt `end_key` ei tohi olla tühi.
- `KeyPrefix`: sisemise hunniku salvestuse füüsiline võtmeeesliide (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), mis pakub funktsioone `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV-i klasteri tasemel olev juurisolatsioonidomeen, mis hõlmab `Default` (`"anydb"`), `Named` (konstrueeritakse `named` abil ning kontrollitakse, et nimi poleks tühi ega sisaldaks `'/'`) ja `Id(KeyspaceId)`.

### Numbriväärtused ja tüübid

- `PgNumeric`: lõplikud kümnendarvud koos `NaN`, `Infinity` ja `-Infinity`-ga; sorteerimine järgib PostgreSQL'i reegleid. Toetab analüüsimist, vormindamist ja poolkaugemale nullist ümardamist.
- `SqlType`: PostgreSQL 19 sisseehitatud tüübid, märgita ja suure bitilaiusega laiendustüübid (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) ning MariaDB ja Oracle'i `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. `oid` / `from_oid` tagavad kahepoolse kaardistamise ning laiendustüüpide puhul on olemas ka massiivide OID-de otse- ja tagasikaardistused.
- `OidMap`: PostgreSQL'i algupärased OID-d ja fikseeritud laiendusvahemik `EXT_BASE`.

### Andmemudel

- `Datum<'a>`: laenab teksti, baidimassiive ja numbriväärtusi ning dekodeerib need nullkopeerimisega; lisaks on olemas `Date` (Unixi ajastu päevad), `Time` / `TimeTz` (mikrosekundid), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omab teksti, baidimassiive ja vektoreid ning suudab need uuesti laenata `Datum`-ina.
- `PgInterval`: PostgreSQL'i `interval`-i kolmeosaline esitus kuude, päevade ja mikrosekunditena; kuud ja päevad on kalendriühikud, mitte fikseeritud ajavahemikud.
- `RowSlice<'a>`: `SmallVec`-i sisseehitatud rida, mis mahutab 16 väärtust.
- `BatchChunk`: fikseeritud laiusega veergude puhver, nullide bitimask ja `SelVec` aktiivsete ridade valik; `SelVec` toetab kõigi valimist ning bitimaski.

### Aegumistähtajad

- `TimeoutKind`: viis aegumistüüpi – päring, transaksioon, transaksioonisises seisak, lukku ootamine ja seansi seisak; `sqlstate` ja `message` vastavad PostgreSQL 19 SQLSTATE-ile ja algtekstile, `is_fatal` eristab `ERROR`-i `FATAL`-ist.
- `TimeoutCeiling`: üürniku, andmebaasi või rolli tasemel kehtestatud range ülempiir; `strict_multi_tenant` määrab mitmeüürnikulise isoleerimise vaiketal; `0` tähendab, et sellel tasemel piirangut ei kehti. `validate_child` lükkab tagasi alamtaseme konfiguratsiooni, mis on vanemtasemest leebem; `validate_explicit_set` lükkab vanemtaseme nullist erineva väärtuse korral tagasi nii ülempiiri ületavaid väärtusi kui ka väljendatud `0`-d (selle asemel kasuta `RESET`-i pärimiseks); `clamp_to` karmistab tööajal olemasolevat konfiguratsiooni vanemtaseme kohaselt.
- `TimeoutCfg`: seansi poolt taotletud aegumistähtaeg; `0` tähendab, et taotlust ei esitatud, ning see ei saa ületada ühtegi nullist erinevat ülempiiri.
- `EffectiveTimeout`: `resolve` võtab seansi taotluse ning üürniku, andmebaasi ja rolli nelja taseme väikseima nullist erineva väärtuse; `lock_ttl_cap_ms` sõltub ainult viimasest kolmest tasemest, protsessitasemel globaalset ülempiiri ei ole.
- `resolve_conn_limit`: võtab üürniku, andmebaasi ja rolli kolmest tasemest väikseima kehtiva ühenduste ülempiiri; `0` ja negatiivsed väärtused tähendavad, et sellel tasemel piirangut ei ole või päritakse see vanemtasemelt; kui ükski kolmest tasemest ülempiiri ei sea, tagastatakse `0`.
- `TimeoutBudget`: päringule, transaksioonile ja lukule omased `Instant`-i lõpptähtajad; pakub `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`; viimase minuti korral eelistatakse lukku, transaksiooni aegumine teavitatakse `FATAL`-i tõttu esimesena.

### Vead ja tööriistad

- `Error`: klassifitseeritud vead; `sqlstate` kaardistab PostgreSQL SQLSTATE-i, `is_retryable` märgib taaskatsetatavaid konflikte, `to_pg_diag` teisendab veebipõhiseks diagnoosiks.
- `PgDiag`: kaardistab PostgreSQL v3 `ErrorResponse` väljad `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ning pakub `with_detail`, `with_hint`, `with_position`, `with_object` ja sagedaste vigade konstruktoreid.
- `pg_err`: `tool/pgErrSync.js`-i abil PostgreSQL 19-st genereeritud 269 SQLSTATE konstanti ja 3603 veateadisabloonit; `lookup_errmsg_sqlstate` otsib sõnumitest kirjeldavaid fragmente ja tagastab SQLSTATE-i.
- `Result<T>`: tulemuse alias, mis kasutab alati `Error`-it.
- `crc32`, `now_us`: kontrollsumma registreerimine ja jämeda granulaarsusega mikrosekundiline kell.
