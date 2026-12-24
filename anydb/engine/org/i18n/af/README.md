# AnyDB-organisasiedirektorie

Organisasies word oor enjins gedeel. Die stelseldirektorie koppel vertroude bronne en die bindingnommers binne 'n bron aan organisasienommers. Verskillende bronne kan dieselfde bindingnommer gebruik. Besiensisteme behou hul eie lede, projekte en betaalverhoudings.

## Organisasietoestand

`TiKvOrgStore::set_org_suspended` werk slegs die hooforganisasie-opname op. Aanmelding, verbindingstoelating, gebruikersbinding en databasisopening hergebruik `OrgMeta::check_engine`; eers word die organisasie se beskikbaarheid nagegaan, dan die enjinmagte. By herstel van 'n organisasie word afsonderlik onaktiveerde enjins en aanmeldings behou. 'n Herpoging om 'n organisasie te skep, stel die toestand nie terug nie.

Die onaktivering van 'n organisasie skryf slegs een opname; herhaalde instellings word nie geskryf nie. Nadat die werker die onaktiveringsgebeurtenis ontvang, word ou verbindings volgens die organisasienommer en die eerste-toelatings-tydstempel ontbreek. Slaapverbindinge gebruik daardie tydstempel wanneer hui gewek word. Onaktivering en herstel word selfs in dieselfde kennisgewingstog afsonderlik behandel; 'n lae onaktiveringskennis mag nie verbindings verbreek wat na herstel opnuut outentiseer is nie. Gewone navrae hoef nie na die organisasiedirektorie terug te gaan nie.

Wanneer administratiewe opdrae terugkeer, is die organisasietoestand reeds ingedi. Ontkoppel tussen knooppunte is steeds afhanklik van kennisgewingselewering. Onafhanklik verspreide beleid- en verbruik-leesrekeninge moet afsonderlik herroep word.

## Databasis skep

`TiKvOrgStore::create_db` verwyder duplikate volgens bron, organisasie, naamruimte en briefienommer. Die vertoonnaam is uniek per organisasie, ruimte en enjin. Die enjin installeer hulpbronne idempotent via `DbEngine`; die stelseldirektorie stel die finale eksklusiewe gebruiker en aanmelding vry. Na 'n ontkoppeling word dieselfde parameters en verifikatietring hergebruik. Herhaalwerk stel wagwoorde nie terug en herstel nie reeds herroepe magte nie.

Die fisiese databasisnaam en die verstelde aanmeldingsnaam gebruik `db_<databasisnommer>`. Valkey se logiese databasisnommer beïnvloed slegs die sleutelbereik van hierdie databasis; 'n omskakeling van die logiese databasis verander nie die organisasie, databasisnommer of faktureringsgebruiker nie. Gewone besigheidsnavrae ontleed hulpbronne nie volgens die vertoonnaam nie.

## Bind twee aanmeldings aan dieselfde gebruiker

Die administratiewe program outentiseer eers en bevestig dat beide aanmeldings by die huidige organisasie behoort. Die onderstaande voorbeeld koppel die Valkey-aanmelding aan die bestaande PostgreSQL-aanmelding voordat 'n verbinding oopgestel word. Volledige voorbeeld in `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Wanneer `None` oorgegee word, kry 'n ongebonde aanmelding 'n nuwe gebruikersnommer. Wanneer 'n bron-aanmelding oorgegee word, moet die bron reeds gebonde wees. Beide aanmeldings moet aanmelding toelaat. Herhalende binding gee die oorspronklike nommer terug; 'n omskakeling na 'n ander gebruiker sal misluk.
- Gee die organisasienommer en `owner.get()` aan die administratiewe databasis. Rolnommers is slegs binne 'n enjin geldig; dieselfde naam of nommer bewys nie dat hulle by dieselfde gebruiker behoort nie. Wanneer 'n oue aanmelding nie gebonde is nie, word slegs die verstelde groep gebruik.
- `TiKvOrgStore::bind_user` gee die gebruikersnommer en 'n opsionele instellingstydstempel terug. By skrywings moet die aanmeldingsbuffer ongeldig gemaak word. Operasies deur die PostgreSQL-gastheer se `EngineCtx::bind_user` kennisgee aan geregistreerde aanmeldingsbuffers. Aanmelde sessies moet opnuut outentiseer word om die nuwe identiteit te kry.
- Die gebruikersnommer word saam met die aanmeldingseie in TiKV gestor. Op hierdie stadium vereis 'n binding 'n Rust-koppelvlak-oproep. Beleid en verbruik is via `hivk` of `valkey-cli` toeganklik.
