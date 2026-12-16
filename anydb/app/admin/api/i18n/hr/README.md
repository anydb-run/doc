# Sučelje za upravljanje organizacijama AnyDB

Povežite se s bazama podataka za upravljanje i naplatu putem [hivk](https://docs.rs/hivk/). Platforma konfigurira računalne skupine; administratori organizacije dodjeljuju korisnike baza podataka skupinama, a financijski programi čitaju samo podatke o korištenju vlastite organizacije.

Za konfiguraciju veze izravno upotrijebite `hivk::Conf`. `io_uring` je zadano omogućen na sustavu Linux. Da biste omogućili aplikaciji da odabere pozadinski sustav, onemogućite zadanu značajku ove biblioteke i u aplikaciji omogućite potreban pozadinski sustav [hio](https://docs.rs/hio/).

Broj organizacije ovdje potječe iz trenutačnog izvora AnyDB. Posrednički sustavi dobavljača softvera mogu samostalno dodjeljivati lokalne brojeve organizacija; pozadinski sustav mora provjeriti oba broja u odnosu na potvrdu o aktivaciji. Korisnici pojedinačnih sustava mogu pripadati više organizacija; projekti pripadaju organizacijama, a baze podataka projektima. Članovi projekta pretražuju odobrene projekte putem base0 i ne posjeduju vjerodajnice na razini organizacije.

## Pregled korištenja svake baze podataka u ovoj organizaciji

Podaci se čitaju po kalendaru mjesecu UTC. Donji primjer putem varijable okruženja zadaje lozinku samo za čitanje i popisuje registrirane baze podataka za organizaciju 42 u prosincu 2026.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` počinje od kursora 0 i vraća sljedeći kursor zajedno s trenutačnom stranicom podataka. Polja su mehanizam i ID baze podataka, primjerice `pg:1` i `valkey:1`. Tijekom iteracije polja se mogu ponavljati; uklonite duplikate prema polju i nikada izravno ne zbrajajte rezultate podijeljene po stranicama radi naplate.
- Koristite `let query = scope.query("pg", 1);` za navođenje mehanizma i broja baze podataka. Pozovite `org.usage(query).await?` za upit jedne baze podataka. Postavite `Scope.user` na `Some(7)` kako biste pregledali objavljene pojedinosti za korisnika 7. Ako baza podataka nije registrirana, vraća se `None`; ako je registrirana, ali još čeka sinhronizaciju, vraćena vrijednost `Database.usage` iznosi `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` izvodi grupno upitavanje pojedinačnih točaka; može se proslijediti i iterator koji generira upite. Čitač raspoređuje zahtjeve u grupama veličine `BATCH`. Rezultati se vraćaju redoslijedom unosa, uz očuvanje duplikata i praznih mjesta za neregistrirane baze podataka.
- `as_of_ms` označava vremensku granicu podataka, `cpu_ns` ukupno vrijeme izračunavanja u nanosekundama tijekom tekućeg mjeseca, `storage_byte` trenutačnu količinu logičkih bajtova, a `storage_byte_sec` ukupne bajt-sekunde tijekom tekućeg mjeseca. Pohrana se akumulira na temelju stvarne uporabe tijekom vremena; trenutačni kapacitet služi samo prikazu. CPU prihvaća samo vrijeme izvršavanja; krajnju do kraja latenciju koja uključuje čekanje mreže nemojte obračunavati kao CPU.

## Platforma objavljuje snimke stanja

Pozadinski sustav povezuje se s `usage::Publisher` putem namjenskog računa ograničenog na ključeve `usage:*` u bazi podataka za naplatu. Potrebne naredbe su `HGET`, `HSET`, `HSETNX`, `EVAL` i `EVALSHA`. Privilegije za konfiguraciju računa zasebno se dodjeljuju operativnom programu.

`publisher.publish(42, scope.query("pg", 1), &row).await?` prihvaća kumulativnu vrijednost za jednu bazu podataka. `Database { name, usage: None }` samo registrira nepostojeću bazu podataka i ne zamjenjuje postojeću uporabu. Nakon toga proslijedite `Some(Usage { ... })` kako biste objavili izmjerenu vrijednost.

Za isto polje prihvaća se samo noviji `as-of` vremenski žig; zastarjele snimke stanja i ponovni pokušaji s identičnim sadržajem vraćaju `false`, a sukobi sadržaja pri istom vremenskom žigu izazivaju pogrešku. Objavljivanje se odbija kada se kumulativni CPU ili bajt-sekunde smanje ili kada se postojeća snimka stanja ne može dekodirati. Trenutačni kapacitet može se smanjiti brisanjem. Pregled i pojedinosti korisnika dvije su perspektive upita i ne naplaćuju se dvostruko.

Pozadinski sustav provjerava cijele brojeve u Rustu te pomoću Lua atomski uspoređuje i zamjenjuje sirovi sadržaj, čime se sprječava gubitak preciznosti kod velikih cijelih brojeva. Taj se postupak izvodi samo u pozadinskom sustavu. Odnose s klijentima i cjenovne modele obrađuje servis stranice u [base0](https://atomgit.com/net3/base0); poslovni upiti nemaju pristup bazi podataka za naplatu.

## Servisi čitaju vremenska ograničenja grupe

Platforma konfigurira namjenski račun samo za čitanje putem `Admin::set_policy_password`. Servisi koriste `PolicyReader::local` za povezivanje putem lokalnog soketa; drugi programi mogu proslijediti konfiguraciju veze funkciji `PolicyReader::connect`.

`cpu_ms(Some((42, 7)))` koristi jedan skript za samočitavanje za izračunavanje presjeka ovlasti organizacije 42 i odabira korisnika 7 te vraća najveću pojedinačnu vrijednost CPU milisekundi među njima. Kada je presjek prazan ili kada se pozove `cpu_ms(None)`, koristi se besplatna razina. Nedostatak konfiguracije, nevaljani vremenski limiti i neuspjesi veze svi izazivaju pogreške. Ovaj račun ne može mijenjati grupiranja niti čitati podatke o korištenju.

## Administrativne grupe

- Koristite `Admin::connect` za povezivanje s administrativnom bazom podataka. `init` popunjava početne grupe; `set_group` prilagođava proračun milisekundi po zahtjevu. `grant_group` i `revoke_group` omogućuju ili obustavljaju grupe koje se mogu dodijeliti organizaciji.
- `set_org_password` konfigurira grupni račun na administrativnoj bazi podataka; `set_reader_password` konfigurira račun za samočitavanje na bazi podataka za naplatu. Svakom povezivanju priproslijedite `hivk::Conf` i nepraznu lozinku. Udaljene veze trebaju konfigurirati `Conf::tls`. Postavke koje koriste datoteke za kontrolu pristupa moraju trajno spremiti privilegije nakon svake promjene računa.
- `Org::connect` povezuje se s administrativnom bazom podataka. `group_li` izlistava grupe koje se mogu dodijeliti; `add_user_group` i `remove_user_group` mijenjaju odabir. `user_group_li` vraća presjek odabira i dodjela. `user_cpu_ms` uzima najveću vrijednost među aktivnim grupama, a kada nijedna nije aktivna, prelazi na besplatnu grupu. Upite izvršavajte samo pri prijavi ili osvježavanju politike.
- Pozivatelji prvo moraju provjeriti identifikatore organizacije, korisnika i baze podataka. Administrativni računi nikada se ne smiju izlagati običnim korisnicima pri prijavi, a kupci u doljem toku ne smiju posjedovati lozinku za samočitavanje na razini organizacije dobavljača.
