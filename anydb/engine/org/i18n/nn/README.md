# AnyDB-organisasjonskatalog

Organisasjonar delast på tvers av motorar. Systemkatalogen kartlegg pålitelege kjelder og bindingsnummer innan kjeldene til organisasjonsnummer. Ulike kjelder kan bruke same bindingsnummer. Forretningssystema beheld sine eigne medlemer, prosjekt og betalingsrelasjonar.

## Organisasjonsstatus

`TiKvOrgStore::set_org_suspended` oppdaterer berre hovudposten for organisasjonen. Innlogging, tilgangskontroll for tilkoplingar, brukarbinding og opning av databasar nyttar `OrgMeta::check_engine`, som først kontrollerer om organisasjonen er tilgjengeleg og deretter motorrettane. Når ein organisasjon blir teken i bruk att, blir einskilt deaktiverte motorar og innloggingar haldne ved lag. Å prøve å opprette organisasjonen på nytt nullstiller ikkje statusen.

Å deaktivere ein organisasjon skriv berre éin post; gjentatte innstillingar blir ikkje skrivne. Når arbeidskjernen mottar ein deaktiveringshending, bryt han gamle tilkoplingar basert på organisasjonsnummeret og tidsstemplen for den første tilgangskontrollen. Når sovande tilkoplingar blir vekte, nyttar dei framleis denne tidsstemplen. Deaktivering og gjenoppretting blir handsama kvar for seg sjølv om dei inngår i same varselbunten. Eit forsinka deaktiveringvarsel skal ikkje bryte tilkoplingar som har vorte gjenoppretta og autentiserte på nytt. Vanlege førespurnader treng ikkje slå opp i organisasjonskatalogen for dette.

Når administrasjonskommandoen svarar, er organisasjonsstatusen allereie kommittert. Brudd på tilkoplingar mellom nodar er framleis avhengige av at varsla blir leverte. I sjølvstendige installasjonar må lesereknarar for strategiar og ressursforbruk revokastarast separat.

## Opprette database

`TiKvOrgStore::create_db` fjernar dupliseringar basert på kjelde, organisasjon, namnerom og billettnummer. Visingsnamnet er unikt innanfor organisasjon, rom og motor. Motoren installerer ressursane idempotent gjennom `DbEngine`, og systemkatalogen opprettar til slutt ein eigen brukar og innlogging. Ved avbrot blir same parametrar og valideringsstrengar nytta på nytt. Gjenteken køyring nullstiller ikkje passordet eller gjenoppretter tilbaketrekte rettigheiter.

Det fysiske databasesnamnet og standardinnloggingsnamnet nyttar `db_<databasesnummer>`. Det logiske databasesnummeret i Valkey påverkar berre nøkkelområdet i denne databasen. Å byte logisk database endrar ikkje organisasjon, databasesnummer eller fakturert brukar. Vanlege forretningsførespurnader tolkar ikkje ressursar ut frå visingsnamnet.

## Knytte to innloggingar til same brukar

Administrasjonsprogrammet autentiserer først og stadfestar at begge innloggingane høyrer til den gjeldande organisasjonen. I dømet nedanfor blir Valkey-innlogginga knytt til ei eksisterande PostgreSQL-innlogging før tilkoplinga blir opna. Sjå `examples/bind_user.rs` for eit fullstendig døme.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Når `None` blir sendt inn, får den ikkje-knytte innlogginga eit nytt brukarnummer. Når ein kjeldeinnlogging blir sendt inn, må kjelda allereie vere knytt. Begge innloggingane må ha innloggingsrett. Gjenteken binding returnerer det opphavlege nummeret, medan endring til ein annan brukar mislykkast.
- Send organisasjonsnummeret og `owner.get()` til administrasjonsdatabasen. Rollenummeret er berre gyldig innanfor motoren; same namn eller nummer bevis
- `TiKvOrgStore::bind_user` gir tilbake brukarnummer og eit valfritt innsendingstidsstempel. Ved skriving må innslogskachen bli ugyldig. Operasjonar via `EngineCtx::bind_user` hos PostgreSQL-verten varslar dei registrerte innslogskachane. Innslogssesjonar må autentifiserast på nytt for å få ei ny identitet.
- Brukarnummer lagrast i TiKV saman med innslogspostar. For tida må ein kalle Rust-grænseflata for å utføre binding. Politikk og brukstall er tilgjengelege via `hivk` eller `valkey-cli`.
