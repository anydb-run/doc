# AnyDB Organizacijski direktorij

Organizacije su zajedničke za različite engineove. Sustavski direktorij preslikava pouzdane izvore i vezne brojeve unutar izvora u organizacijske brojeve. Različiti izvori mogu koristiti iste vezne brojeve. Poslovni sustavi zadržavaju vlastite članove, projekte i odnose plaćanja.

## Status organizacije

`TiKvOrgStore::set_org_suspended` ažurira samo glavni zapis organizacije. Prijave, dopust spajanja, vezivanje korisnika i otvaranje baze podataka koriste `OrgMeta::check_engine`, prvo provjeravaju dostupnost organizacije, zatim ovlasti enginea. Pri oporavku organizacije zadržavaju se pojedinačno onemogućeni engineovi i prijave. Ponovno pokušavanje stvaranja organizacije ne poništava status.

Zaustavljanje organizacije zapisuje samo jedan zapis; ponovno postavljanje ne zapisuje ništa. Radni čvor nakon primanja događaja zaustavljanja prekida stare veze prema organizacijskom broju i vremenskoj oznaci prvog dopuštenja. Kad se umećana veza probudi, koristi se ista vremenska oznaka. Zaustavljanje i oporavak obrađuju se odvojeno čak i unutar iste serije obavijesti; kašnjena obavijest o zaustavljanju ne smije prekinuti veze koje su se ponovno autenticirale nakon oporavka. Obični upiti ne zahtijevaju pretraživanje organizacijskog direktorija radi toga.

Kada administrativna naredba završi, status organizacije je već zabilježen. Prekidanje veze između čvorova i dalje ovisi o isporuci obavijesti. Računi za čitanje politika i potrošnje koji su nezavisno razmješteni zahtijevaju zasebno opozivanje.

## Stvaranje baze podataka

`TiKvOrgStore::create_db` odstranjuje duplikate prema izvoru, organizaciji, prostoru imena i broju upute. Prikazno ime jedinstveno je po organizaciji, prostoru i engineu. Engine putem `DbEngine` idempotentno instalira resurse, a sustavski direktorij na kraju objavljuje posvećenog korisnika i prijavu. Nakon prekida veze, isti parametri i kontrolni niz se ponovno koriste. Ponovno reprodukcijom se ne poništavaju lozinke niti se vraćaju opozivene ovlasti.

Fizičko ime baze podataka i zadano ime prijave koriste `db_<broj_baze>`. Logički broj baze u Valkeyu utječe samo na raspon ključeva te baze; prebacivanje logičke baze ne mijenja organizaciju, broj baze ni korisnika za naplatu. Obični poslovni upiti ne rješavaju resurse prema prikaznom imenu.

## Vezivanje istog korisnika na dvije prijave

Administrativni program prvo izvršava provjeru ovlasti, potvrđujući da obje prijave pripadaju trenutnoj organizaciji. U primjeru dolje, Valkey prijava se povezuje s postojećom PostgreSQL prijavom prije otvaranja veze. Pun primjer vidi u `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ako se proslijedi `None`, nevezana prijava dobiva novi korisnički broj. Ako se proslijedi izvorna prijava, izvor mora biti već vezan. Obje prijave moraju dopuštati prijavu. Ponovno vezivanje vraća izvorni broj; promjena vezivanja na drugog korisnika završava neuspjehom.
- Administrativnoj bazi podataka proslijedite organizacijski broj i `owner.get()`. Broj uloge vrijedi samo unutar enginea; isti naziv ili broj ne dokazuje da riječ je o istom korisniku. Ako stara prijava nije vezana, koristi se samo zadana skupina.
- `TiKvOrgStore::bind_user` vraća korisnički broj i neobaveznu vremensku oznaku zapisa. Ako postoji pisanje, keš prijava se mora poništiti. Operacija putem `EngineCtx::bind_user` na PostgreSQL poslužitelju obavijestit će registrirane keševe prijava. Postojeća prijavljena sesija mora se ponovno autenticirati kako bi dobila novi identitet.
- Korisnički broj sprema se uz zapis prijave u TiKV. Trenutačno vezivanje zahtijeva poziv Rust sučelja. Politikama i potrošnjom se može pristupiti putem `hivk` ili `valkey-cli`.
