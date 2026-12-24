# AnyDB Organisasjonskatalog

Organisasjoner deles på tvers av motorer. Systemkatalogen kartlegger pålitelige kilder og bindingsnumre innen hver kilde til organisasjonsnumre. Ulike kilder kan bruke samme bindingsnummer. Forretnings-systemer beholder sine egne medlems-, prosjekt- og betalingsrelasjoner.

## Organisasjonsstatus

`TiKvOrgStore::set_org_suspended` oppdaterer kun hovedposten for organisasjonen. Pålogging, tilkoblingstilhøring, brukerbinding og databaseopprettelse gjenbruker `OrgMeta::check_engine`, der organisasjonstilgjengelighet først kontrolleres, deretter motorautorisasjon. Ved gjenoppretting av organisasjonen beholdes separat deaktiverte motorer og pålogging. Gjentaking av organisasjonsopprettelse nullstiller ikke statusen.

Deaktivering av en organisasjon skriver kun én post, og gjentatte innstillinger skrives ikke. Arbeidskjernen bryter gamle tilkoblinger etter organisasjonsnummer og tidsstempel for første tilhøring etter å ha mottatt deaktiveringshendelsen. Ved vekking av hviletilkoblinger brukes samme tidsstempel. Deaktivering og gjenoppretting behandles separat selv i samme varslparti, og forsinkede deaktiveringsvarsler skal ikke koble fra tilkoblinger som er gjenautentisert etter gjenoppretting. Vanlige spørringer trenger ikke å slå opp i organisasjonskatalogen for dette.

Når administrasjonskommandoen returneres, er organisasjonsstatusen commit-t. Nodenettverks-koblingsbrudd er fortsatt avhengig av at varsler levers. Uavhengig utførte strategier og bruksleser-konti må revokes separat.

## Opprette database

`TiKvOrgStore::create_db` fjerner duplikater etter kilde, organisasjon, navnerom og billett-nummer. Visningsnavnet er unikt per organisasjon, rom og motor. Motoren installerer ressurser idempotent via `DbEngine`, og systemkatalogen publiserer til slutt dedikerte brukere og pålogging. Etter nedbryting gjenbrukes like parametre og kontrollstrenger. Gjenkjøring nullstiller ikke passord eller gjenoppretter revokede rettigheter.

Fysiske databasename og standard påloggingsnavn bruker `db_<databasenr>`. Valkeys logiske databasenummer påvirker kun nøkkelområdet for denne databaseen, og å skifte logisk database endrer ikke organisasjon, databasenummer eller fakturingsbruker. Vanlige forretnings-spørringer løser ikke ressurser etter visningsnavn.

## Binde to pålogginger til samme bruker

Administrasjonsprogrammet autentiserer først og bekrefter at begge påloggingene tilhører den gjeldende organisasjonen. I eksemplet nedenfor knutes Valkey-påloggingen til en eksisterende PostgreSQL-pålogging før tilkoblingen åpnes. Fullstendig eksempel finnes i `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ved å sende inn `None` får en ubundet pålogging et nytt brukernummer. Ved å sende inn en kilde-pålogging må kilden være bundet. Begge påloggingene må tillate pålogging. Gjentatt binding returnerer det opprinnelige nummeret, og å ombinde til en annen bruker vil feile.
- Overfør organisasjonsnummer og `owner.get()` til administrasjonsdatabaseen. Rullenummer er kun gyldig innenfor motoren, og identisk navn eller nummer beviser ikke at de tilhører samme bruker. Gamle ubundne pålogginger bruker kun standardgruppen.
- `TiKvOrgStore::bind_user` returnerer brukernummer og valgfritt committ-tidsstempel. Ved skriving må påloggingscache invalideres. Når det opereres via `EngineCtx::bind_user` på verten PostgreSQL, varsles registrerte påloggingscaches. Innloggede sesjoner må autentiseres på nytt for å motta ny identitet.
- Brukernummer lagres sammen med påloggingposten i TiKV. På nåværende tidspunkt krever binding at Rust-grensesnittet kalles. Strategier og bruksdata kan tilgås med `hivk` eller `valkey-cli`.
