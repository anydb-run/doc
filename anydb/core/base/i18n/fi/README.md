# anydb_base

Perustason tyypit, joita jaetaan kaikilla anydb:n kerroksilla: organisaatio- ja objektidentifikaattorit, käyttöoikeusbitit, avainalueet, versiotiimisteemat, PostgreSQL-numerotyypit, nollakopiointinen `Datum`, sarakemuotoiset mikropaketit sekä yhtenäiset virheetyypit.

Se riippuu ainoastaan moduulista `anydb_int` eikä suorita I/O-toimintoja. Ylemmät kerrokset käyttävät sitä organisaatioiden eristyksen, avainavaruuden rajojen, siirtoformaattien ja virheiden semantiikan kuvaamiseen.

`OwnedDatum`, `SqlDecimal` ja aikaleimatyyppien tyyppejä käytetään samanaikaisesti SQL-moottorissa, `core/tuple`-rivikoodauksessa sekä `kv/tikv`-dekoodauspolussa. Suurtarkkuusdesimaalien ja ajan riippuvuudet säilytetään siksi jaettuina crate-tasolla, eikä niitä jaeta ominaisuuksiin SQL-dialektikohtaisesti.

## Käyttö

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisaatio 0 on varattu järjestelmäluettelolle; liiketoimintaorganisaatioiden arvon tulee olla nollasta poikkeava.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Puoliavoinen väli [prefix, strinc(prefix)); kaikkia 0xFF-arvoja sisältävä etuliite ulottuu avainavaruuden loppuun asti.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-numerotyyppi tukee NaN-arvoja sekä positiivista ja negatiivista ääretöntä.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sarakemuotoiset mikropaketit tallentavat kiinteäleveydisiä sarakkeita ja käyttävät erillistä bittikuvaa nollarvujen merkitsemiseen.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Käyttöliittymä

### Identiteetti ja käyttöoikeudet

- `OrgId`: `u64`-tyyppinen organisaation tunnus; `SYS` vastaa arvoa 0 ja on varattu järjestelmäluettelolle. `check_user` hylkää järjestelmäorganisaation.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: nelitasoinen nimikeavaruuden ja luetteloiden objektien tunnus (`ScopeId` tarjoaa Mode A -jaettujen mallien alkuosan eristyksen; `ColId` toimii myös Fory Tag -tunnuksena).
- `RoleScope`: roolin hallinnollinen laajuus — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Se on ainoa määritelmä koko repositoriossa; `to_u8` / `from_u8` tarjoavat metatietojen koodaus- ja dekoodaustoiminnot.
- `StorageEpoch`: tallennusgeneraatio. `advance`-toimintoa käytetään O(1)-leikkaamiseen sekä vanhentuneiden tehtävien eristämiseen.
- `PrivFlag`: käyttöoikeusbitit `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ja `MAINTAIN` -toiminnoille, tukien bittikohtaiset operaatiot ja `ALL`-yhdistelmän.

### Tallennuskerrosten rakenne

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; hot-reitti käyttää oletuksena `Hot`-tasoa.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`-toiminnon kerrostus- ja kirjoituskäytäntö; `HOT_ONLY` on nollakustannuksinen oletus; `is_hot_only` ja `allows_write` ovat `const fn`-funktioita; sekä `Cold` että `ReadOnly` torjuvat kirjoitukset.

### Avainalueet

- `KeyBound`: kolme päätepistetyyppiä — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: puoliksi avoin väli `[begin, end)`; tarjoaa metodit `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ja `fingerprint`.
- `strinc`: etuliitteen välitön seuraaja; palauttaa `None`, jos etuliite on tyhjä tai koostuu pelkästään `0xFF`-tavoista.

### Versio ja avainavaruus

- `Tso`: TiKV PD:n allokeroima 64-bittinen monotoninen aikaleimaorakeli (46 korkeinta bittiä fysikaalista millisekuntia + 18 alinta bittiä looginen laskuri); tarjoaa metodit `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validoi TiKV API v2:n 24-bittisen klusterin avainavaruustunnuksen (yläraja `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` tuottaa 4 tavua `[b'x', b2, b1, b0]`; `api_v2_upper_bound` antaa eksklusiivisen ylärajan ja palauttaa `[b'y']` viimeiselle avainavaruudelle TiKV:n ei-tyhjän `end_key`-säännön mukaisesti.
- `KeyPrefix`: fysikaalinen avainetuliite inline-keekossa (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tarjoaa metodit `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ja `range`.
- `RootScope`: TiKV:n klusteritason juurisolatusalue, johon kuuluvat `Default` (`"anydb"`), `Named` (luodaan `named`-funktiolla; validoidaan niin, ettei se ole tyhjä eikä sisällä merkkiä `'/'`) ja `Id(KeyspaceId)`.

### Luvut ja tyypit

- `PgNumeric`: äärelliset desimaaliluvut sekä `NaN`, `Infinity` ja `-Infinity`; järjestys noudattaa PostgreSQLa; tukee muuntamista, muotoilua ja puoleen poispäin nollasta pyöristystä.
- `SqlType`: PostgreSQL 19:n sisäänrakennetut tyypit, merkitsemättömät ja laajennetut laajat tyypit (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), lisäksi MariaDB:n ja Oraclen `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` toteuttavat kaksisuuntaisen muuntamisen, ja laajennetut tyypit sisältävät myös eteen- ja taaksepäin suuntautuvat taulukko-OID-kuvaukset.
- `OidMap`: PostgreSQL:n natiivit OID-tunnukset ja kiinteä laajennusalue `EXT_BASE`.

### Datamalli

- `Datum<'a>`: lainaa tekstiä, bittimerkkijonoja ja numeerisia arvoja kopioimatta niitä nollakustannuksiseen dekoodaukseen; sisältää lisäksi `Date` (päivät Unix-ajanlaskun alusta), `Time` / `TimeTz` (mikrosekunnit), `Interval`, `Vector`, `Oid` ja `Jsonb`.
- `OwnedDatum`: omistaa tekstiä, bittimerkkijonoja ja vektoreita, ja sen voi lainata uudelleen `Datum`-tyyppisenä.
- `PgInterval`: PostgreSQLin `interval`-tyypin kolmiosainen esitys kuukausina, päivinä ja mikrosekunteina, joissa kuukaudet ja päivät ovat kalenteriperusteisia määriä eivätkä kiinteitä kestomääriä.
- `RowSlice<'a>`: Rivi, joka sisällyttää 16 arvoa `SmallVec`-tietorakenteeseen.
- `BatchChunk`: Kiinteäleveysinen sarakememuistin puskuri, null-bittikartta ja `SelVec` aktiivisten rivien valintaan; `SelVec` tukee kaikkien rivien valintaa ja bittimaskia.

### Aikakatkot

- `TimeoutKind`: Viisi aikakatkoryhmää: lausunto, transaktio, transaktiossa seisonta, lukituksen odotus ja istunnon seisonta. `sqlstate` ja `message` vastaavat PostgreSQL 19:n SQLSTATE-arvoa ja alkuperäistä viestitekstiä; `is_fatal` erottaa `ERROR`-virheet `FATAL`-virheistä.
- `TimeoutCeiling`: Organisaation, tietokannan tai käyttäjäroolin tasolla asetettu ehdoton yläraja. `strict_multi_org` määrittää oletusarvon usean organisaation eristykseen; `0` tarkoittaa, ettei kyseisellä tasolla ole rajoitusta. `validate_child` hylkää lapsitason asetuksen, jos se on vanhempaa tasoa löysempi; `validate_explicit_set` hylkää sekä alueen ulkopuoliset arvot että eksplisiittisen `0`-arvon, kun vanhempi taso ei ole nolla (käytä `RESET`-asetusta perimään); `clamp_to` kiristää olemassa olevia asetuksia ajonaikaisesti vanhemman tason ylärajaksi.
- `TimeoutCfg`: Istunnon pyytämä aikakatkuarvo; `0` tarkoittaa, ettei aikakatkua ole pyydetty eikä se voi ohittaa nollasta poikkeavaa ylärajaa.
- `EffectiveTimeout`: `resolve` valitsee pienimmän nollasta poikkeavan arvon neljästä tasosta: istunnon pyyntö, organisaatio, tietokanta ja käyttäjärooli; `lock_ttl_cap_ms` määräytyy ainoastaan kolmen jälkimmäisen tason perusteella ilman prosessikohtaista globaalia ylärajaa.
- `resolve_conn_limit`: Valitsee pienimmän tehokkaan yhteysrajan organisaation, tietokannan ja käyttäjäroolin tasoista; `0` tai negatiivinen arvo tarkoittaa kyseisellä tasolla rajoittamattomuutta tai perimistä. Jos mikään kolmesta tasosta ei aseta rajoitusta, palautetaan `0`.
- `TimeoutBudget`: Kolme `Instant`-tyypin aikarajojen joukkoa lausunnoille, transaktioille ja lukituksille; tarjoaa `effective_deadline`, `remaining_ms`, `remaining_dur` ja `expired_kind`. Tasapelin sattuessa lukitusten aikakatkut menevät etusijalle; transaktioiden aikakatkut tuodaan esiin ensimmäisinä, koska ne ovat `FATAL`-luokkaa.

### Virheet ja apuvälineet

- `Error`: Luokitellut virheet. `sqlstate` vastaa PostgreSQLin SQLSTATE-arvoa, `is_retryable` merkitsee uudelleenkokeiltavissa olevat ristiriidat ja `to_pg_diag` muuntaa virheen verkkoon lähetettäväksi diagnostiikkatietueeksi.
- `PgDiag`: Kartoittaa PostgreSQLin v3 `ErrorResponse`-rakenteen `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-kentät; tarjoaa `with_detail`, `with_hint`, `with_position`, `with_object` sekä konstruktorit yleisille virhetapauksille.
- `pg_err`: 269 SQLSTATE-vakioarvoa ja 3 603 virheviestin mallia, jotka on generoitu PostgreSQL 19:stä työkalulla `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` vertaa viestejä kirjaimellisten osien perusteella ja palauttaa SQLSTATE-koodin.
- `Result<T>`: Tuloksen alias, joka käyttää aina `Error`-tyyppiä.
- `crc32`, `now_us`: Tallentaa tietueiden tarkistussummat ja tarjoaa karkean rakeisuuden kello mikrosoluutin resoluutiolla.
