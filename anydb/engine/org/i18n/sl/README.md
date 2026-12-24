# Katalog organizacij AnyDB

Organizacije so skupne med mehanizmi. Sistemski katalog preslika zaupanja vredne vire in identifikatorje povezav znotraj izvira v identifikatorje organizacij. Različni viri lahko uporabljajo iste identifikatorje povezav. Poslovni sistemi ohranijo lastne člane, projekte in odnose glede plačil.

## Stanje organizacije

`TiKvOrgStore::set_org_suspended` posodobi samo glavni zapis organizacije. Prijava, dostop prek povezav, povezovanje uporabnikov in odpiranje baz ponovno uporabijo `OrgMeta::check_engine`: najprej se preveri, ali je organizacija na voljo, nato pa dovoljenja mehanizma. Ob obnovitvi organizacije se ohranijo ločeno onemogočeni mehanizmi in prijave. Ponovni poskus ustvarjanja organizacije ne ponastavi njenega stanja.

Onemogočitev organizacije zapiše samo en zapis; ponovna nastavitev ne povzroči novega zapisa. Ko delovno jedro prejme dogodek o onemogočanju, prekine stare povezave na podlagi identifikatorja organizacije in časovnega žiga prvega dostopa. Ob prebujanju mirovanja se uporabi isti časovni žig. Onemogočanje in obnovitev se obravnavata ločeno tudi v istem sklopu obvestil; zakasnelo obvestilo o onemogočanju ne sme prekiniti povezave, ki je bila obnovljena in znova overjena. Običajne poizvedbe zaradi tega ne potrebujejo ponovnega iskanja v katalogu organizacij.

Ko upravljalni ukaz vrne rezultat, je stanje organizacije že potrjeno. Prekinitve povezav med vozlišči so še vedno odvisne od dostave obvestil. Pravila in račune za merjenje porabe pri samostojni namestitvi je treba preklicati ločeno.

## Ustvarjanje podatkovne zbirke

`TiKvOrgStore::create_db` prepreči podvajanje glede na vir, organizacijo, prostor imen in številko vozovnice. Prikazno ime je edinstveno glede na organizacijo, prostor in mehanizem. Mehanizem z `DbEngine` idempotentno namesti vire, sistemski katalog pa nazadnje objavi namenski uporabnik in prijavné podatke. Po prekinitvi se ponovno uporabijo isti parametri in kontrolni niz. Ponovna izvedba ne ponastavi gesla niti ne obnovi že preklicanih dovoljenj.

Fizično ime podatkovne zbirke in privzeto prijavno ime imata obliko `db_<št_zbirke>`. Logična številka zbirke v Valkeyju vpliva samo na obseg ključev v tej zbirki; preklop med logičnimi zbirkami ne spremeni organizacije, številke zbirke ali uporabnika, ki se mu obračunava poraba. Običajne poslovne poizvedbe virov ne razčlenjujejo na podlagi prikaznega imena.

## Povezovanje dveh prijav z istim uporabnikom

Upravljalni program najprej preveri pooblastila in potrdi, da obe prijavi pripadata trenutni organizaciji. V spodnjem primeru se prijava v Valkey pred odprtjem povezave poveže z že obstoječo prijavo v PostgreSQL. Celoten primer je v `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Če se prenese `None`, nepovezana prijava dobi novo številko uporabnika. Če se prenese prijava iz vira, mora biti ta vir že povezan. Obe prijavi morata imeti dovoljenje za prijavo. Ponovno povezovanje vrne prvotno številko; sprememba povezave na drugega uporabnika ne uspe.
- Upravljalni zbirki prenesite identifikator organizacije in `owner.get()`. Številka vloge velja samo znotraj mehanizma; enako ime ali številka ne dokazujeta, da gre za istega uporabnika. Ko stara prijava še ni povezana, se uporabi samo privzeta skupina.
- `TiKvOrgStore::bind_user` vrne številko uporabnika in neobvezni časovni žig potrditve. Ob zapisih je treba izprazniti predpomnilnik prijav. Operacija `EngineCtx::bind_user` prek gostitelja PostgreSQL obvesti registrirane predpomnilnike prijav. Prijavljene seje se morajo znova overiti, da pridobijo novo identiteto.
- Številka uporabnika se skupaj s podatki o prijavi shrani v TiKV. Trenutno je za povezovanje treba klicati vmesnik Rust. Pravila in podatke o porabi je mogoče dostopati prek `hivk` ali `valkey-cli`.
