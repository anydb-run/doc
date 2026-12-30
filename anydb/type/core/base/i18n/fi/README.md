# anydb_base

Yhteiset perustyyppit kaikkien anydb-kerrosten välillä: organisaatio- ja objektitunnistimet, käyttöoikeusbitit, avainvälit, versioleimasimet, PostgreSQL-numerotyyppit, nollakopiointinen `Datum`, sarakemuotoiset mikropatterit sekä yhtenäiset virheet.

Tämä moduuli riippuu ainoastaan moduulista `anydb_int` eikä sisällä I/O-operaatioita. Ylemmät moduulit käyttävät sitä kuvaamaan organisaatioeristystä, avaintilan rajoja, verkkosiirtotyyppejä sekä epäonnistumisseemantiikkaa.

`OwnedDatum`, `SqlDecimal` ja leimaustyyppit käytetään samanaikaisesti SQL-moottorissa, `core/tuple`-rivinkoodauksessa sekä `kv/tikv`-dekoodauspolussa. Tämän vuoksi korkean tarkkuuden desimaali- ja aikaan liittyvät riippuvuudet pysyvät jaettuna crate-tasolla, eikä niitä jaeta eri ominaisuuksiin SQL-dialektien mukaan.

## CPU:n mittaus pyyntökohtaisesti

`cpu::CpuMeter` lukee säie-CPU-kellon asynkronisen tehtävän alkaessa ja päättyessä. Keskeytetty aika, joka kuluu verkkoa tai lukkoja odotellessa, ei lasketa. Isännöityjen palvelujen oletusryhmässä yhden suorituksen CPU-aika on rajoitettu 1 sekuntiin.

`UsageSlice` on työsäieelle kerääjälle luovutettava kiinteän 128 tavun pituinen merkintä. `user_id` on autentikoinnin yhteydessä määritetty vakaa tietokantakäyttäjänumero, jossa nolla tarkoittaa määrittämätöntä. `cpu_ns` tallentaa säie-CPU:n nanosekunnit, jotka lasketaan yhteen käyttäjäkohtaisesti ja muunnetaan vasta sen jälkeen. Kirjautuneiden roolien ja mikrosekuntitarkkuudella laskettujen diagnostiikkalukujen käyttöä ei huomioida.

## Käyttöesimerkki

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisaatio 0 on varattu järjestelmähakemistolle; liiketoimintaorganisaatioiden on oltava nollasta poikkeavia.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Vasen pää suljettu, oikea pää avoin väli [prefix, strinc(prefix)); täysin 0xFF-arvoista koostuva etuliite voidaan laajentaa avaintilan loppuun.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-numerotyyppit tukevat NaN-arvoja sekä positiivista ja negatiivista ääretöntä.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sarakemuotoiset mikropatterit tallentavat kiinteäleveydellisiä sarakkeita ja käyttävät erillistä bittikarttaa tyhjien arvojen merkitsemiseen.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Käyttöliittymä

### Tunnistus ja käyttöoikeudet

- `OrgId`: organisaation tunnistin tyyppiä `u64`; `SYS` vastaa arvoa 0 ja on varattu järjestelmähakemistolle. `check_user` hylkää järjestelmäorganisaatiot.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: neljäntason nimikeavaruuden sekä hakemisto-objektien tunnisteet.
- `RoleScope`: roolin hallinta-alue — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tämä määrittely on ainutlaatuinen koko koodistossa; siinä on metodit `to_u8` / `from_u8` metatietojen koodausta ja dekoodausta varten.
- `StorageEpoch`: tallennusversion numero. `advance` mahdollistaa O(1)-leikkauksen ja eristää vanhentuneet tehtävät.
- `PrivFlag`: käyttöoikeusbitit, jotka vastaavat kohteita `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN`; tukee bittikohtaista käsittelyä sekä `ALL`-yhdistelmää.

### Tallennuskerrosten rakenne

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; lämpimän polun oletusarvo on `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`-toiminnon tasoitus- ja kirjoitusstrategia; `HOT_ONLY` on kustannukseton oletusarvo; `is_hot_only` ja `allows_write` ovat `const fn`; sekä `Cold` että `ReadOnly` hylkäävät kirjoitukset.

### Avainvälit

- `KeyBound`: kolme päätytyyppiä — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: puoliksi avoin väli `[begin, end)`; metodit `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: etuliitteen välitön seuraaja; tyhjästä etuliitteestä tai täysin `0FF`-arvoista koostuvasta etuliitteestä palautetaan `None`.

### Versio ja avainavaruus

- `Tso`: TiKV PD:n osoittama 64-bittinen monotonisesti kasvava aikaleimaennustin (46 yläbittiä edustaa fysikaalista millisekuntia ja 18 alabittiä loogista laskuria); metodit `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: TiKV API v2:n 24-bittisen klusterin avaintilan tunnistimen tarkistus (yläraja `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` tuottaa 4 tavua `[b'x', b2, b1, b0]`; `api_v2_upper_bound` palauttaa suljetun ylärajan, ja viimeisestä avaintilasta palautetaan `[b'y']` TiKV:n säännön mukaisesti, jossa `end_key` ei saa olla tyhjä.
- `KeyPrefix`: pinossa inline-tallennettava fysikaalinen avainetuliite (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); metodit `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV-klusterin tason juuri-eristysalue, joka sisältää `Default` (`"anydb"`), `Named` (luodaan metodilla `named`; tarkistetaan, ettei arvo ole tyhjä eikä sisällä merkkiä `'/'`) sekä `Id(KeyspaceId)`.

### Luvut ja tyypit

- `PgNumeric`: äärelliset desimaaliluvut sekä `NaN`, `Infinity` ja `-Infinity`; järjestys noudattaa PostgreSQLiä; tukee analysointia, muotoilua ja puoliksi loitosta nollaan pyöristämistä.
- `SqlType`: PostgreSQL 19:n sisäänrakennetut tyypit sekä merkitsemättömät ja laajennetut tyypit (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), sekä MariaDB:n ja Oraclen tyypit `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`; `oid` / `from_oid` mahdollistavat kaksisuuntaisen muuntamisen, ja laajennetut tyypit sisältävät myös eteen- ja taaksepäin osoittavat taulukko-OID-kartat.
- `OidMap`: PostgreSQL:n alkuperäiset OID-tunnisteet sekä kiinteä laajennusalue `EXT_BASE`.

### Datamalli

- `Datum<'a>`: toteuttaa nollakopiointipohjaisen dekoodauksen lainattujen tekstien, bittijonojen ja numeeristen arvojen avulla; sisältää myös `Date` (päivien lukumäärä Unix-ajanlaskun alusta), `Time` / `TimeTz` (mikrosekunteina), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omistaa tekstejä, bittijonoja ja vektoreita, joita voidaan uudelleen lainata `Datum`-tyyppisinä.
- PostgreSQL-tyyppi `interval`, joka koostuu kolmesta osasta: kuukausista, päivistä ja mikrosekunneista. Kuukaudet ja päivät ovat kalenteriin perustuvia aika-alkioita, eivät kiinteän keston numeerisia arvoja.
- Rivirakenne, joka sisällyttää suoraan 16 arvoa `SmallVec`-tietorakenteeseen.
- Sisältää kiinteän leveyden sarakkeiden puskurin, null-arvojen bittimaskin sekä aktiivisten rivien valintaan tarkoitetun `SelVec`:in. `SelVec` tukee kaikkien rivien valintaa ja bittimaskien käyttöä.

### Aikakatkot

- Viisi aikakatkaisuluokkaa: lause, transaktio, transaktion sisäinen joutilaanaolo, lukon odotus ja istunnon joutilaanaolo. `sqlstate` ja `message` vastaavat PostgreSQL 19:n SQLSTATE-arvoa ja alkuperäistä viestitekstiä; `is_fatal` erottaa `ERROR`-tilanteet `FATAL`-tilanteista.
- Organisaatio-, tietokanta- tai roolitasolla asetettava ehdoton yläraja. `strict_multi_org` tarjoaa oletusarvon usean organisaation eristämiseen; `0` tarkoittaa, ettei kyseisellä tasolla ole rajoitusta. `validate_child` hylkää emotasoa väljemmät alitason asetukset; `validate_explicit_set` hylkää sallitun alueen ulkopuoliset arvot sekä emotasolla nollasta poikkeavan arvon ollessa kyseessä nollan eksplisiittisen asettamisen (perimistä varten käytä `RESET`-komentoa); `clamp_to` kiristää ajonaikaisesti nykyisiä asetuksiin vastaamaan emotason ylärajaa.
- Istunnon pyytämä aikakatkaisuarvo; `0` tarkoittaa, ettei aikakatkaisua ole pyydetty, eikä nollasta poikkeavia ylärajoja voida ohittaa.
- `resolve` valikoi istunnon pyynnön, organisaation, tietokannan ja roolin neljästä tasosta pienimmän nollasta poikkeavan arvon; `lock_ttl_cap_ms` määräytyy ainoastaan kolmelta jälkimmäiseltä tasolta, eikä sille aseteta prosessikohtaista globaalia ylärajaa.
- `resolve_conn_limit`: valikoi organisaation, tietokannan ja roolin tasoilta pienin voimassa oleva yhteyksien enimmäismäärä; `0` tai negatiivinen arvo tarkoittaa, ettei kyseisellä tasolla ole rajoitusta tai että raja periytyy ematasolta. Jos millään kolmesta tasosta ei ole asetettu rajoitusta, palautetaan `0`.
- Sisältää kolme `Instant`-tyypin päättymisajan ryhmää: lauseet, transaktiot ja lukot. Tarjoaa metodit `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`. Samanaikaisissa päällekkäisyyksissä lukon aikakatkaisu menee etusijalle; transaktion aikakatkaisu laukeaa ensin, koska sen taso on `FATAL`.

### Virheet ja apuvälineet

- Luokiteltu virhe. `sqlstate` vastaa PostgreSQL SQLSTATE-arvoa, `is_retryable` merkitsee uudelleen yritettävissä olevaa ristiriitaa, ja `to_pg_diag` muuntaa tiedot verkon kautta lähetettäväksi diagnostiikkatiedoksi.
- Kartoittaa PostgreSQL v3:n `ErrorResponse`-rakenteen `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-kentät. Tarjoaa metodit `with_detail`, `with_hint`, `with_position`, `with_object` sekä konstruktorit yleisille virhetilanteille.
- `pg_err`: `tool/pgErrSync.js`-työkalun PostgreSQL 19:stä generoimat 269 SQLSTATE-vakiota ja 3 603 virheviestipohjaa; `lookup_errmsg_sqlstate` etsii viestejä kirjaimellisten fragmenttien perusteella ja palauttaa vastaavan SQLSTATE-arvon.
- `Result<T>`: tyyppialias tulokselle, joka käyttää aina `Error`-tyyppiä.
- `crc32`, `now_us`: tallentavat tarkistussummia sekä karkean, mikrosekuntien tarkkuuden omaavan kellon.
