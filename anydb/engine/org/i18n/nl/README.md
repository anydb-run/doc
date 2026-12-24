# AnyDB Organisatiedirectory

Organisaties worden gedeeld over engines heen. Het systeemregister mapt betrouwbare bronnen en de bindingnummers binnen die bronnen naar organisatienummers. Verschillende bronnen kunnen hetzelfde bindingnummer gebruiken. Zakensystemen behouden hun eigen leden, projecten en betaalkrelaties.

## Organisatiestatus

`TiKvOrgStore::set_org_suspended` werkt alleen de hoofdrecord van de organisatie bij. Aanmelden, verbindings-toegangscontrole, gebruikersbinding en databasisOpenening hergebruiken `OrgMeta::check_engine`: eerst de beschikbaarheid van de organisatie controleren, dan de enginebevoegdheden. Bij het herstellen van een organisatie blijven afzonderlijk gedeactiveerde engines en aanmeldingen behouden. Een herhaalde poging tot aanmaken van een organisatie zet de status niet terug.

Het suspenderen van een organisatie schrijft slechts één record; herhaalde instellingen schrijven niet. Nadat de werker het suspensie-evenement heeft ontvangen, verbreekt hij oude verbindingen op basis van het organisatienummer en de timestamp van de eerste toegangsverlening. Bivende verbindingen die worden gewekt, hergebruiken die timestamp. Suspending en herstellen worden afzonderlijk verwerkt, zelfs binnen dezelfde batch notities; een te late suspensienoticie mag verbindingen die na herstel zijn geherauthenticeerd niet verbreken. Normale queries hoeven hier geen organisatiedirectory voor te raadplegen.

Wanneer een beheercommando terugkeert, is de organisatiestatus al vastgelegd. Tussenknooppuntontkoppeling is nog steeds afhankelijk van de bezorging van notities. Onafhankelijk gedeploide beleid- en verbruik leesaccounts moeten apart worden ingetrokken.

## Database aanmaken

`TiKvOrgStore::create_db` deduceert op bron, organisatie, naamruimte en ticketnummer. De weergavenaam is uniek per organisatie, ruimte en engine. De engine installeert idempotent hulpbronnen via `DbEngine`; de systeemcatalogus publiceert als laatste de exclusieve gebruiker en aanmelding. Na een verbreekte verbinding worden dezelfde parameters en verificatietekenreeksen hergebruikt. Een herhaalpoging reset het wachtwoord niet en herstelt geen ingetrokken rechten.

Fysieke databasenaam en standaard aanmeldingsnaam volgen het patroon `db_<databasenummer>`. Het logische databasenummer van Valkey beïnvloedt alleen de sleutelbereik van deze database; het wisselen van logische database verandert noch de organisatie, het databasenummer noch de facturerende gebruiker. Gewone zakelijke queries lossen hulpbronnen niet op via weergavenaam.

## Zelfde gebruiker aan twee aanmeldingen koppelen

Het administratieprogramma authentificeert eerst en controleert dat beide aanmeldingen bij de huidige organisatie horen. Het onderstaande voorbeeld koppelt een Valkey-aanmelding aan een bestaande PostgreSQL-aanmelding vóór het openen van de verbinding. Zie `examples/bind_user.rs` voor een volledig voorbeeld.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Bij `None` krijgt de ongekoppelde aanmelding een nieuw gebruikersnummer. Bij een bronaanmelding moet de bron reeds gekoppeld zijn. Beide aanmeldingen moeten aanmelding toestaan. Een herhaalde koppeling geeft het oorspronkelijke nummer terug; herkoppeling aan een andere gebruiker slaagt niet.
- Geef het administratiedatabase het organisatienummer en `owner.get()` door. Rolnummers gelden alleen binnen de engine; een gelijke naam of nummer bewijst niet dat het om dezelfde gebruiker gaat. Een oudere ongekoppelde aanmelding gebruikt alleen de standaardgroep.
- `TiKvOrgStore::bind_user` retourneert het gebruikersnummer en een optionele commit-tijdstempel. Bij schrijfoperaties moet de aanmeldingcache geïnvaleerd worden. Een operatie via `EngineCtx::bind_user` van de PostgreSQL-host meldt geregistreerde aanmeldingcaches. Een ingelogde sessie moet zich herauthentifieren om een nieuwe identiteit te krijgen.
- Het gebruikersnummer wordt met het aanmeldingsrecord opgeslagen in TiKV. Op dit moment vereist koppelwerk het aanroepen van een Rust-interface. Beleid en verbruik zijn toegankelijk via `hivk` of `valkey-cli`.
