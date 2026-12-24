# AnyDB-organisationskatalog

Organisationsdata delas mellan motorer. Systemkatalogen kartlägger trovärdiga källor och bindningsnumren inom varje källa till organisationsnummer. Olika källor kan använda samma bindningsnummer. Affärsystem behåller sina egna medlemskap, projekt och betalningsrelationer.

## Organisationsstatus

`TiKvOrgStore::set_org_suspended` uppdaterar endast organisationshuvudposten. Inloggning, anslutningstillträde, användarbundning och databasepning återanvänder `OrgMeta::check_engine` – först kontrolleras organisationsstatus, sedan motortillträde. När en organisation återställs bevaras separat inaktiverade motorer och inloggningar. Återförsök vid organisationskapning återställer inte statusen.

Inaktivering av en organisation skriver endast en post; upprepade inställningar skrivs inte. När arbetskärnan mottar inaktiverings-evenemanget avbryts befintliga anslutningar baserat på organisationsnummer och tidsstämpeln från första tillträdet. Vilande anslutningar som vaknar använder samma tidsstämpel. Inaktivering och återställning hanteras åtskilt även om de ingår i samma meddelandeparti; sena inaktiveringsmeddelanden får inte avbryta anslutningar som om-autentiserats efter återställningen. Vanliga förfrågningar behöver inte slå upp organisationskatalogen för detta ändamål.

När en administrativ kommando returnerar har organisationsstatusen redan registrerats. Avbrott mellan noder beror fortfarande på att meddelanden levereras. Separat utplacerade policy- och mätdatakonton för läsning behöver återkallas individuellt.

## Databasekapning

`TiKvOrgStore::create_db` avduplicerar utifrån källa, organisation, namnrymd och biljettnummer. Visningsnamn är unikt per organisation, utrymme och motor. Motorn installerar resurser idempotent via `DbEngine`, och systemkatalogen publicerar till sist dedikerade användare och inloggningar. Vid avbrott återanvänder man samma parametrar och kontrollsträng. Återspelning återställer varken lösenord eller inaktiverade behörigheter.

Fysiska databasnämn och standardinloggningsnamn använder formatet `db_<databasnummer>`. Valkeys logiska databasnummer påverkar endast nyckelområdet för den aktuella databasen; att växla logisk database påverkar varken organisation, databasnummer eller faktureringsanvändare. Vanliga affärsförfrågningar löser inte resurser efter visningsnamn.

## Binda två inloggningar till samma användare

Administrationsprogrammet verifierar först och bekräftar att båda inloggningarna tillhör den aktuella organisationen. Exemplet nedan kopplar en Valkey-inloggning till en befintlig PostgreSQL-inloggning innan anslutningen öppnas. Se `examples/bind_user.rs` för ett komplett exempel.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- När `None` skickas får en obunden inloggning ett nytt användarnummer. När en källinloggning skickas måste källan redan vara bunden. Båda inloggningarna måste tillåtas inloggning. Uppreppad bindning returnerar det ursprungliga numret; att ombinda till en annan användare misslyckas.
- Överlämna organisationsnummer och `owner.get()` till administrationsdatabasen. Rollnummer gäller endast inom motorn; samma namn eller nummer bevisar inte att det rör sig om samma användare. Om en gammal inloggning är obunden används endast standardgruppen.
- `TiKvOrgStore::bind_user` returnerar användarnumret och en valfri transaktionsstämpel. Vid skrivning måste inloggningscachen invalideras. När operationer utförs via värdens `EngineCtx::bind_user` i PostgreSQL underrättas registrerade inloggningscacher. Inloggade sessioner måste autentiseras om för att få en ny identitet.
- Användarnumret lagras i TiKV tillsammans med inloggningsposten. För närvarande kräver bindning anrop av Rust-gränssnittet. Policyer och mätdata kan åtkommas via `hivk` eller `valkey-cli`.
