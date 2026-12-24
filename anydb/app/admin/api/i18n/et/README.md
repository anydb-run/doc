# AnyDB organisatsiooni haldusliides

Ühendage haldus- ja arvelendusandmebaasidega kaudu [hivk](https://docs.rs/hivk/). Vormundus seab arvutusgrupid; organisatsiooni administraatorid määravad andmebaasi kasutajad gruppidesse ja finantsprogrammid loevad ainult oma organisatsiooni kasutust.

Ühenduse konfigureerimiseks kasutage otse `hivk::Conf`. `io_uring` on Linuxis vaikimisi lubatud. Et rakendus saaks taandosa valida, keelake selle raamatukogu vaikefunktsioon ja lubage rakenduses vajalik [hio](https://docs.rs/hio/) taandosa.

Siin organisatsiooni number pärjestub praegusest AnyDB allikast. Tarkvaravendaja allvoolu saidid saavad iseseisvalt määrata lokaalseid organisatsiooninumbreid; taandosa peab mõlemad ristikontrollima aktiveerimiskvitungi vastu. Saidi kasutajad saavad liituda mitme organisatsiooniga; projektid kuuluvad organisatsioonidesse ja andmebaasid projektidesse. Projekti liikmed päritavad volitatud projekte läbi base0 ega hoiesta organisatsioonitaseme volituskirju.

## Vaadake selle organisatsiooni iga andmebaasi kasutust

Lugeb UTC kalendrikuud kaupa. Allpool olev näide varustab lugemisparooli keskkonnamuuduja kaudu ja loetleb organisatsiooni 42 registreeritud andmebaasid detsembris 2026.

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

- `usage_page` alustab kursorilt 0 ja tagastab järgmise kursori koos käesoleva andmelehega. Väljad on mootor ja andmebaasi ID, nt `pg:1` ja `valkey:1`. Väljad võivad iteratsiooni käigus korrata; eemaldage dubleerimine välja kaupa ja ärge kunagi summeeritage lehekülvi tulemusi otse arvelendamiseks.
- Kasutage `let query = scope.query("pg", 1);`, et määratleda mootor ja andmebaasi number. Kutsub `org.usage(query).await?` ühe andmebaasi pärimiseks. Määrake `Scope.user` väärtuseks `Some(7)`, et vaadata avaldatud üksikasju kasutaja 7 jaoks. Kui andmebaas ei ole registreeritud, tagastatakse `None`; kui see on registreeritud, aga ootab sünkroniseerimist, on tagastatav `Database.usage` väärtus `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` teeb partii punktpäringu; edastada saab ka iteratoreid, mis annavad tagasi päringuid. Lugeja edastab päringud `BATCH` gruppides. Tulemused tagastatakse sisendjärjekorras, säilitades duplikaadid ja tühja koha registreerimata andmebaaside jaoks.
- `as_of_ms` on andmete lõikuaeg, `cpu_ns` on käesoleva kuu kumulatiivsed arvutusnanosekundid, `storage_byte` on hetkeseis loogilistes baitides ja `storage_byte_sec` on käesoleva kuu kumulatiivsed baitsekundid. Salvestusruum koguneb aja jooksul vastavalt tegelikule kasutamisele; hetkeseisuvõimekus on ainult kuvamiseks. CPU arvestab ainult tööaega; äärmus-punkti latentsust, sealhulgas võrgu ootusaega, ei tohiks käsitella CPU-kuluna.

## Platform avaldab hetkepildid

Tahaosa ühendub `usage::Publisher`-iga spetsiaalse konto kaudu, mis on piiratud arvelusandmebaasi `usage:*` võtmetega. Nõutud käsud on `HGET`, `HSET`, `HSETNX`, `EVAL` ja `EVALSHA`. Konto seadistamise volitused antakse operatsiooniprogrammile eraldi.

`publisher.publish(42, scope.query("pg", 1), &row).await?` võtab vastu kumulatiivse väärtuse ühe andmebaasi jaoks. `Database { name, usage: None }` registreerib ainult puuduva andmebaasi ja ei asenda olemasolevat kasutust. Seejärel edastage `Some(Usage { ... })`, et avaldada mõõdetud väärtus.

Sama välja korral aktsepteeritakse ainult uuem as-of ajamärk; vananenud hetkepildid ja uuesti proovimised identsa sisuga naasevad `false`, sisukonfliktid sama ajamärgi korral tekitavad vea. Avaldamine lükatakse tagasi, kui kumulatiivne CPU või baitsekundid vähenevad, või kui olemasolevat hetkepilti ei saa dekodeerida. Hetkeseisuvõimekus võib väheneda andmete kustutamisel. Ülevaade ja kasutaja detail on kaks päringu perspektiivi ning neid ei arvestata kaks korda.

Tahaosa valideerib täisarvud Rustis ja kasutab Luat toorsisu aatomiliseks võrdlemiseks ja asendamiseks, vältides täpsuse kaotust suurte täisarvude korral. See protsess toimib ainult tagaosas. Kliendisuhete ja hinnastamise eest hoolitseb [base0](https://atomgit.com/net3/base0) veebisaidi teenus; äripäringud ei pöördü arvelusandmebaasi poole.

## Teenused loevad grupi ajalimiite

Platform seadistab spetsiaalse ainultlugemise konto `Admin::set_policy_password` kaudu. Teenused kasutavad `PolicyReader::local` lokaalse soketi kaudu ühendumiseks; teised programmid saavad edastada ühenduse seadistuse `PolicyReader::connect`ile.

`cpu_ms(Some((42, 7)))` kasutab ühte ainult-lugemisega skripti, et arvutada organisatsiooni 42 volituste ja kasutaja 7 valikute ühisosa ning tagastada nendest suurima ühe CPU-millisekundilise väärtuse. Kui ühisosa on tühi või kutsutakse välja `cpu_ms(None)`, kasutatakse tasuta tasemet. Puuduv konfiguratsioon, kehtetud ajapiirangud ja ühendusvead põhjustavad kõik vea. See konto ei saa muuta rühmitusi ega lugeda kasutusandmeid.

## Administratiivirühmad

- Kasutage `Admin::connect`-i, et ühendada administratiivse andmebaasiga. `init` täidab esialgsed rühmad; `set_group` kohandab päringu kohta millisekundilist eelarvet. `grant_group` ja `revoke_group` lubavad või peatavad organisatsioonile määratavad rühmad.
- `set_org_password` seadistab rühmakonto administratiivses andmebaasis; `set_reader_password` seadistab ainult-lugemisega konto arveldusandmebaasis. Iga ühenduse jaoks edastage vastavalt `hivk::Conf` ja mittetühi parool. Kaugühendused peaksid seadistama `Conf::tls`. Juurdepääsu kontrollifailide kasutavad rakendused peavad säilitama õigused pärast iga kontomuudatust.
- `Org::connect` ühendab administratiivse andmebaasiga. `group_li` loetleb määratavad rühmad; `add_user_group` ja `remove_user_group` muudavad valikut. `user_group_li` tagastab valiku ja volituste ühisosa. `user_cpu_ms` võtab aktiivsetest rühmadest maksimaalse väärtuse ning kui ükski rühm pole aktiivne, kasutatakse tasuta rühma. Tehke päring ainult sisselogimisel või poliitika värskendamisel.
- Kutsujad peavad esmalt valideerima organisatsiooni, kasutaja ja andmebaasi identifikaatorid. Administratiivikontosid ei tohi mingil juhul näidata tavalistele sisselogimiskasutajatele, ning allvoolu klientidel ei tohi olla tarnija organisatsioonikohast ainult-lugemisega parooli.
