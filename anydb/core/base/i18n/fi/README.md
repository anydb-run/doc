# anydb_base

anydb:n kaikkien tasojen yhteiset perustyyppit: tenant- ja objektitunnisteet, käyttöoikeusbitit, avainväli, versiotunniste, PostgreSQL-numerot, nollakopiointiin perustuvat `Datum`-arvot, sarakemuotoiset mikroerät sekä yhtenäiset virheet.

Se riippuu ainoastaan moduulista `anydb_int` eikä suorita I/O-toimintoja. Ylemmät tasot käyttävät sitä tenant-eristämisen, avaintilan rajojen, online-tyyppien sekä epäonnistumisseemantiikan kuvaamiseen.

`OwnedDatum`, `SqlDecimal` sekä aikaleimatyyppi ovat samanaikaisesti SQL-moottorin, `core/tuple`-rivikoodauksen ja `kv/tikv`-dekoodauspolun käytössä, joten suuren tarkkuuden desimaalit ja ajasta riippuvat ominaisuudet säilyvät crate-tasolla jaettavina eikä niitä jaeta ominaisuuksina SQL-dialektien mukaan.

## Käyttö

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 on varattu järjestelmähakemistolle; liiketoimintatenantien on oltava nollasta poikkeavia.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Puoliavoin väli [prefix, strinc(prefix)); täysin 0xFF:stä koostuva etuliite ulottuu avaintilan loppuun asti.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric tukee NaN-arvoja sekä positiivista ja negatiivista ääretöntä.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sarakemuotoiset mikroerät tallentavat kiinteäleveyssarakkeita ja käyttävät erillistä bittikuvaa tyhjien arvojen merkitsemiseen.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Rajapinnat

### Tunnisteet ja käyttöoikeudet

- `TenantId`: `u64`-tyyppinen tenant-tunniste; `SYS` vastaa arvoa 0 ja on varattu järjestelmähakemistolle. `check_user` torjuu järjestelmätenantit.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId` ja `Oid`: nelitason nimennäköavaruuden ja hakemisto-objektien tunnisteet (`ScopeId` käytetään Mode A:n jaettujen mallien etuliite-eristykseen, ja `ColId` toimii samalla Fory Tag ID:nä).
- `RoleScope`: roolin hallinnollinen laajuus: `ClusterSuperuser`, `TenantAdmin` ja `DatabaseScoped`. Määritelmä on ainutlaatuinen koko varastossa, ja `to_u8` / `from_u8` palvelevat metatietojen koodausta ja dekoodausta.
- `StorageEpoch`: tallennuksen sukupolvi; `advance` käytetään O(1)-leikkaamiseen ja vanhojen tehtävien eristämiseen.
- `PrivFlag`: käyttöoikeusbitit `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN`. Ne tukevat bittikohtaisia operaatioita sekä `ALL`-yhdistelmää.

### Tallennuksen tasot

- `StorageTier`: `Hot`, `Hybrid` ja `Cold`; lämpimän polun oletusarvo on `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` ja `ReadOnly`.
- `TierPolicy`: kopioinnin taso- ja kirjoituskäytännöt; `HOT_ONLY` on kustannukseton oletusarvo, ja `is_hot_only` sekä `allows_write` ovat `const fn`-funktioita. Sekä `Cold` että `ReadOnly` torjuvat kirjoitukset.

### Avainvälit

- `KeyBound`: kolme päätepistetyyppiä: `Unbounded`, `Included` ja `Excluded`.
- `KeyRange`: puoliavoin väli `[begin, end)`, jolla ovat saatavilla `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: etuliitteen välitön seuraaja; tyhjästä etuliitteestä tai täysin `0xFF`:stä koostuvasta etuliitteestä palautetaan `None`.

### Versiot ja avaintila

- `Tso`: TiKV PD:n osoittama 64-bittinen monotoninen Timestamp Oracle (korkeat 46 bittiä fysikaalisia millisekunteja + matalat 18 bittiä loogista laskuria). Tarjoaa `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: tarkistaa TiKV API v2:n 24-bittisen klusterin keyspace-ID:n (yläraja `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix` tuottaa 4 tavun `[b'x', b2, b1, b0]`; `api_v2_upper_bound` antaa eksklusiivisen ylärajan, ja viimeisen keyspace-tunnuksen yhteydessä palautetaan `[b'y']` TiKV:n ei-tyhjän `end_key`-säännön mukaisesti.
- `KeyPrefix`: sisäiseen pinoon tallennettavan fyysisen avaimen etuliite (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), jolla ovat saatavilla `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV-klusterin tason juuri-eristysalue, johon kuuluvat `Default` (`"anydb"`), `Named` (rakennetaan nimellä ja tarkistetaan, ettei se ole tyhjä eikä sisällä merkkiä `'/'`) sekä `Id(KeyspaceId)`.

### Numerot ja tyypit

- `PgNumeric`: äärellinen desimaaliluku sekä `NaN`, `Infinity` ja `-Infinity`. Järjestys noudattaa PostgreSQLia, ja tuki kattaa jäsennyksen, muotoilun sekä puoliksi nollasta poispäin tapahtuvan pyöristyksen.
- `SqlType`: PostgreSQL 19:n sisäänrakennetut tyypit sekä merkitsemättömät ja suuren tarkkuuden laajennustyypit (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), lisäksi MariaDB:n ja Oracle:n `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. `oid` / `from_oid` tarjoavat kaksisuuntaisen kartoituksen, ja laajennustyypeille on saatavilla sekä positiivinen että käänteinen taulukko-OID-kartoitus.
- `OidMap`: PostgreSQL:n alkuperäiset OID:t sekä kiinteä laajennusalue `EXT_BASE`.

### Datamalli

- `Datum<'a>`: lainaa tekstiä, tavujonoja ja numeroita nollakopiointidekoodauksella. Lisäksi saatavilla ovat `Date` (Unix-ajanlaskun päivämäärä), `Time` / `TimeTz` (mikrosekunnit), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omistaa tekstiä, tavujonoja ja vektoreita sekä voi lainata niitä uudelleen `Datum`-arvoina.
- `PgInterval`: PostgreSQLin `interval`-tyypin kolmiosainen esitys: kuukaudet, päivät ja mikrosekunnit. Kuukaudet ja päivät ovat kalenterimääräisiä eikä niitä tulkita kiinteiksi ajanjaksoiksi.
- `RowSlice<'a>`: `SmallVec`:n rivi, joka sisältää 16 arvoa suorana muistissa.
- `BatchChunk`: vakioleveydellinen sarakkepuskuri, null-biittimaski ja `SelVec`-aktiivisten rivien valinta; `SelVec` tukee kaikkien rivien valintaa ja biittimaskia.

### Aikakatkot

- `TimeoutKind`: viisi aikakatkotyyppiä: lause, transaktio, transaktion sisäinen joutilaanaolo, lukon odotus ja istunnon joutilaanaolo. `sqlstate` ja `message` vastaavat PostgreSQL 19:n SQLSTATE-arvoa ja alkuperäistä virhetekstiä, ja `is_fatal` erottaa `ERROR`- ja `FATAL`-tapahtumat toisistaan.
- `TimeoutCeiling`: vuokralaisen, tietokannan tai käyttäjäroolin tasolla asetettu ehdoton yläraja. `strict_multi_tenant` määrittää oletusarvon monivuokralaisisolulle; `0` tarkoittaa, ettei kyseisellä tasolla ole rajoitusta. `validate_child` hylkää vanhemman tason rajoitusta väljemmän alimman tason määrityksen, ja `validate_explicit_set` hylkää vanhemman tason ollessa nollasta poikkeava sekä rajat ylittävät arvot että eksplisiittisen `0`-arvon (sen sijaan käytetään `RESET`-perintää). `clamp_to` kiristää olemassa olevaa määritystä ajonaikaisesti vanhemman tason mukaisesti.
- `TimeoutCfg`: istunnon pyytämät aikakatkot. `0` tarkoittaa, ettei aikakatkua ole pyydetty, eikä sitä voida ohittaa, jos mikään yläraja on nollasta poikkeava.
- `EffectiveTimeout`: `resolve` valitsee istunnon pyynnön sekä vuokralaisen, tietokannan ja käyttäjäroolin yhteensä neljän tason pienimmän nollasta poikkeavan arvon. `lock_ttl_cap_ms` määräytyy ainoastaan kolmen jälkimmäisen tason perusteella, eikä prosessitasolla ole yleistä ylärajaa.
- `resolve_conn_limit`: valitsee vuokralaisen, tietokannan ja käyttäjäroolin kolmen tason pienimmän voimassa olevan yhteysrajan. `0` ja negatiiviset arvot tarkoittavat, ettei kyseisellä tasolla ole rajoitusta tai että raja periytyy. Jos mikään kolmesta tasosta ei aseta rajoitusta, palautetaan `0`.
- `TimeoutBudget`: lauseen, transaktion ja lukon kolmen `Instant`-päättymisajan ryhmä. Se tarjoaa `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`. Tasatilanteessa lukko saa etusijan, ja transaktion aikakatkosta ilmoitetaan ensin, koska se on `FATAL`.

### Virheet ja työkalut

- `Error`: luokiteltu virhe. `sqlstate` vastaa PostgreSQL SQLSTATE-arvoa, `is_retryable` merkitsee uudelleenprosoitettavaa ristiriitaa ja `to_pg_diag` muuntaa virheen verkkodiagnostiikkatietueeksi.
- `PgDiag`: kartoittaa PostgreSQL v3:n `ErrorResponse`-viestin `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-kentät. Tarjoaa `with_detail`, `with_hint`, `with_position`, `with_object` sekä usein esiintyvien virheiden rakentajat.
- `pg_err`: `tool/pgErrSync.js`-työkalun PostgreSQL 19:stä generoimat 269 SQLSTATE-vakiota ja 3 603 virhepohjaa. `lookup_errmsg_sqlstate` etsii viestejä kirjaimellisten osien perusteella ja palauttaa vastaavan SQLSTATE-arvon.
- `Result<T>`: tulosalias, joka käyttää aina `Error`-tyyppiä.
- `crc32` ja `now_us`: tallennusten validointi ja karkean resoluution mikrosekuntikello.
