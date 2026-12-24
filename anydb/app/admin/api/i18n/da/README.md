# AnyDB Organisationsadministrationsinterface

Opret forbindelse til administrations- og faktureringsdatabaserne via [hivk](https://docs.rs/hivk/). Plattformen konfigurerer beregningsgrupper; organisationsadministratorer tildeler databasebrugere til grupper, og finansprogrammer læser kun deres egen organisations forbrug.

Til forbindelseskonfiguration skal du bruge `hivk::Conf` direkte. `io_uring` er aktiveret som standard på Linux. For at lade applikationen vælge backenden skal du deaktivere bibliotekets standardfunktion og aktivere den påkrævede [hio](https://docs.rs/hio/)-backend i applikationen.

Organisationsnummeret her stammer fra den aktuelle AnyDB-kilde. Efterfølgende sites fra softwareleverandøren kan selvstændigt tildelle lokale organisationsnumre; backenden skal krydstjekke begge mod aktiveringskvitteringen. Brugere på et site kan tilhøre flere organisationer; projekter tilhører organisationer, og databaser tilhører projekter. Projektmedlemmer forespørger autoriserede projekter gennem base0 og besidder ikke legitimationsoplysninger på organisationsniveau.

## Vis forbrug for hver database i denne organisation

Læses efter UTC-kalendermåned. Eksemplet nedenfor angiver en skrivebeskyttet adgangskode via en miljøvariabel og opregner de registrerede databaser for organisation 42 i december 2026.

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

- `usage_page` starter fra cursor 0 og returnerer den næste cursor sammen med den aktuelle side data. Felterne er motor og database-ID, f.eks. `pg:1` og `valkey:1`. Felter kan optræde flere gange under iteration; fjern dubletter efter felt, og sum aldrig paginerede resultater direkte til fakturering.
- Brug `let query = scope.query("pg", 1);` til at angive motoren og databasenummeret. Kald `org.usage(query).await?` for at forespørge en enkelt database. Angiv `Scope.user` til `Some(7)` for at se de offentliggjorte oplysninger for bruger 7. Hvis databasen ikke er registreret, returneres `None`; hvis den er registreret, men afventer synkronisering, er den returnerede `Database.usage` `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` udfører en batchvis punktsøgning; der kan også overføres en iterator, der genererer forespørgsler. Læseren distribuerer anmodninger i `BATCH`-grupper. Resultaterne returneres i indtastningsrækkefølge, idet duplikater og tomme pladser for uregistrerede databaser bevares.
- `as_of_ms` er datagrænsen, `cpu_ns` er de kumulative beregningsnanosekunder for den aktuelle måned, `storage_byte` er de aktuelle logiske bytes, og `storage_byte_sec` er de kumulative byte-sekunder for den aktuelle måned. Lageret akkumuleres baseret på det faktiske forbrug over tid; den aktuelle kapacitet er kun til visning. CPU accepterer kun eksekveringstid; behandl ikke end-to-end-latens, herunder netværksventetid, som CPU.

## Platformen offentliggør øjebliksbilleder

Backenden opretter forbindelse til `usage::Publisher` med en dedikeret konto, der er begrænset til `usage:*`-nøgler i faktureringsdatabasen. De krævede kommandoer er `HGET`, `HSET`, `HSETNX`, `EVAL` og `EVALSHA`. Adgang til kontoens konfigurationsindstillinger gives separat til driftsprogrammet.

`publisher.publish(42, scope.query("pg", 1), &row).await?` accepterer en kumulativ værdi for en enkelt database. `Database { name, usage: None }` registrerer kun en manglende database og overskriver ikke eksisterende forbrug. Herefter overføres `Some(Usage { ... })` for at offentliggøre den målte værdi.

For det samme felt accepteres kun et nyere tidspunkt; forældede øjebliksbilleder og gentagne forsøg med identisk indhold returnerer `false`, og indholdsmodsigelser ved samme tidspunkt udløser en fejl. Offentliggørelse afvises, når den kumulative CPU eller byte-sekunder falder, eller når et eksisterende øjebliksbillede ikke kan afkodes. Den aktuelle kapacitet kan falde ved sletning. Oversigten og brugerdetaljerne er to perspektiver for forespørgsler og opkræves ikke dobbelt.

Backenden validerer heltal i Rust og bruger Lua til atomært at sammenligne og erstatte råindhold, hvilket forhindrer præcisionstab ved store heltal. Denne proces udføres kun i backenden. Kunderelationer og prissætning håndteres af websitetjenesten i [base0](https://atomgit.com/net3/base0); forretningsforespørgsler har ikke adgang til faktureringsdatabasen.

## Tjenester læser tidsgrænser for grupper

Platformen konfigurerer en dedikeret read-only-konto via `Admin::set_policy_password`. Tjenesterne bruger `PolicyReader::local` til at oprette forbindelse gennem en lokal sokkel; andre programmer kan overføre forbindelseskonfiguration til `PolicyReader::connect`.

`cpu_ms(Some((42, 7)))` anvender et enkelt read-only-script til at beregne snitmængden mellem organisation 42's autorisationer og bruger 7's valg og returnerer den største enkeltstående CPU-millisecondværdi blandt dem. Når snitmængden er tom, eller når `cpu_ms(None)` kaldes, anvendes gratisniveauet. Manglende konfiguration, ugyldige tidsgrænser og forbindelsesfejl udløser alle fejl. Denne konto kan ikke ændre grupperinger eller læse forbrugsdata.

## Administratorgrupper

- Brug `Admin::connect` til at oprette forbindelse til administrator-databasen. `init` opretter de første grupper; `set_group` justerer millisekunds budgettet pr. anmodning. `grant_group` og `revoke_group` aktiverer eller suspenderer de grupper, der kan tildeles en organisation.
- `set_org_password` konfigurerer gruppekontoen i administrator-databasen; `set_reader_password` konfigurerer read-only-kontoen i faktureringsdatabasen. Overfør henholdsvis en `hivk::Conf` og et ikke-tomt kodeord til hver forbindelse. Fjernforbindelser skal konfigurere `Conf::tls`. Implementeringer, der bruger adgangscontrolfiler, skal bevare privilegier efter enhver kontoudskiftning.
- `Org::connect` opretter forbindelse til administrator-databasen. `group_li` viser de grupper, der kan tildeles; `add_user_group` og `remove_user_group` ændrer valget. `user_group_li` returnerer snitmængden mellem valget og de bevilgede grupper. `user_cpu_ms` tager maksimumværdien blandt aktive grupper og falder tilbage på gratisgruppen, når ingen er aktive. Udfør kun forespørgsler ved login eller policyopdatering.
- Anmodere skal først validere organisations-, bruger- og databaseidentifikatorerne. Administratorkonti må aldrig gøres tilgængelige for almindelige loginbrugere, og efterfølgende kunder må ikke have leverandørens organisationsovergripende read-only-kodeord.
