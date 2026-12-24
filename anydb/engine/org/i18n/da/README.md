# AnyDB-organisationskatalog

Organisationer deles på tværs af motorer. Systemkataloget kortligger betroede kilder og bindingsnumre i kilden til organisationsnumre. Forskellige kilder kan bruge samme bindingsnummer. Forretningsystemer bevarer deres egne medlemmer, projekter og betalingsrelationer.

## Organisationsstatus

`TiKvOrgStore::set_org_suspended` opdaterer kun organisationens hovedoptegnelse. Login, forbindelsesadgang, brugerbinding og databaseoprettelse genbruger `OrgMeta::check_engine`, hvor organisationens tilgængelighed først kontrolleres, derefter motorpermissionerne. Ved genopretning af organisationen bevares motorer og logins, der er deaktiveret enkeltvis. Genskabende af organisationsoprettelse nulstiller ikke statusen.

Deaktivering af en organisation skriver kun én optegnelse; gentagne indstillinger skrives ikke. Når arbejdsnoden modtager deaktiveringshændelsen, afbrydes gamle forbindelser baseret på organisationsnummer og tidstemplet for første adgang. Når slumrende forbindelser vågner, genbruges tidstemplet. Deaktivering og genopretning behandles adskilt, selv i samme notifikationstosamling. En forsinket deaktiveringsnotifikation må ikke afbryde forbindinger, der er genautentificeret efter genopretning. Almindelige forespørgsler kræver ikke eftersøgning i organisationskataloget.

Når administrationskommandoer returneres, er organisationsstatusen committet. Afbrydelse på tværs af noder er stadig afhængig af, at notifikationer leveres. Uafhængigt udrulne politikker og læsekonti for brugsdata skal fratrækes separat.

## Oprettelse af database

`TiKvOrgStore::create_db` fjerner duplikater baseret på kilde, organisation, navnerum og billetnummer. Visningsnavnet er unikt pr. organisation, rum og motor. Motorer installerer ressourcer idempotent via `DbEngine`, og systemkataloget publicerer til sidst dedikerede brugere og login. Efter afbrydelse genbruges identiske parametre og kontrolstreng. Genspilning nulstiller ikke adgangskoder eller gendanner fratråkte permissioner.

Fysiske databasenavne og standardloginnavne bruger `db_<databasenummer>`. Valkeys logiske databasenummer påvirker kun nøgleområdet for den pågældende database; skift af logisk database ændrer ikke organisation, databasenummer eller faktureringsbruger. Almindelige forretningsforespørgsler resolverer ikke ressourcer efter visningsnavn.

## Binding af samme bruger til to logins

Administrationsprogrammet autentifcerer først og bekræfter, at begge logins tilhører den nuværende organisation. Eksemplet nedenfor associerer Valkey-login med et eksisterende PostgreSQL-login, før forbindelsen åbnes. Se `examples/bind_user.rs` for et fuldstændigt eksempel.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ved indgivelse af `None` får ubundne logins et nyt brugernummer. Ved indgivelse af kilde-login skal kilde være bundet. Begge logins skal tillade login. Gentagen binding returnerer det oprindelige nummer; omlægning til en anden bruger vil mislykkes.
- Overlever organisationsnummer og `owner.get()` til administrativ database. Rolloge-ID er kun gyldigt inden for motoren; identiske navne eller ID'er beviser ikke, at det er samme bruger. Gamle logins, der ikke er bundet, bruger kun standardgruppen.
- `TiKvOrgStore::bind_user` returnerer brugernummer og valgfrit commit-tidstempel. Ved skrift skal logincachen.invalidate reses. Ved operationer gennem PostgreSQL-værten `EngineCtx::bind_user` notificeres registrerede logincaches. Indlogede sessioner skal reautentificeres for at opnå en ny identitet.
- Brugernummer bevarer sammen med loginoptegnelser i TiKV. I øjeblikket kræver binding et kald til Rust-grænsefladen. Politikker og brugsdata kan adkbes via `hivk` eller `valkey-cli`.
