# Director de organizații AnyDB

Organizațiile sunt partajate între motoare. Directorul de sistem mapă sursele încrezătoare și numerele de asociere din interiorul acestora pe numere de organizație. Surse diferite pot folosi același număr de asociere. Sistemele de afaceri își păstrează propriile relații de membri, proiecte și plăți.

## Starea organizației

`TiKvOrgStore::set_org_suspended` actualizează doar înregistrarea principală a organizației. Autentificarea, admiterea conexiunilor, asocierea utilizatorilor și deschiderea bazelor de date reutilizează `OrgMeta::check_engine`, verificând mai întâi disponibilitatea organizației, apoi permisiunile motorului. La reluarea organizației, motoarele și autentificările suspendate individual se păstrează. Reîncercarea creării organizației nu resetează starea.

Suspendarea unei organizații scrie o singură înregistrare; setarea repetată nu produce scriere. Worker-ul, primind evenimentul de suspendare, deconectează vechile conexiuni conform numărului de organizație și timestamp-ului primei accesări. Când conexiunile inactivate sunt reimate, se păstrează acel timestamp. Suspendarea și reluarea se procesează separat, chiar în același lot de notificări; o notificare de suspendare întârziată nu trebuie să deconecteze conexiunile reautentificate după reluare. Interogările obișnuite nu necesită consultarea directorului de organizații.

La returnarea comenzilor de administrare, starea organizației este deja commit-uită. Deconectarea între noduri rămâne dependentă de livrarea notificărilor. Conturile de citire a politicilor și a consumului din implementările independente trebuie revocate separat.

## Crearea bazei de date

`TiKvOrgStore::create_db` deduplică după sursă, organizație, spațiu de nume și număr de bilet. Numele de afișare este unic pe organizație, spațiu și motor. Motorul instalează idempotent resurse prin `DbEngine`, iar directorul de sistem publică ultimul utilizatorul dedicat și autentificarea. După o deconectare, se reutilizează aceleași parametri și șir de verificare. Redarea nu resetează parolele și nu restabilește permisiile revocate.

Numele fizic al bazei de date și numele implicit de autentificare adoptă forma `db_<număr_bază_date>`. Numărul logic al bazei de date din Valkey afectează doar intervalul de chei al acelei baze; comutarea bazei logice nu schimbă organizația, numărul bazei de date sau utilizatorul de facturare. Interogările de afaceri obișnuite nu rezolvă resursele după numele de afișare.

## Asocierea aceluiași utilizator la două autentificări

Programul de administrare autentică mai întâi, verificând că ambele autentificări aparțin organizației curente. Exemplul de mai jos asociază autentificarea Valkey cu autentificarea PostgreSQL existentă, înainte de deschiderea conexiunii. Pentru un exemplu complet, vedeți `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- La pasarea lui `None`, o autentificare neasociată primește un nou număr de utilizator. La pasarea autentificării de sursă, sursa trebuie deja asociată. Ambele autentificări trebuie să permită accesul. Asocierea repetată returnează numărul original; rearuncarea pe alt utilizator va eșua.
- Pentru baza de date de administrare, transmiteți numărul de organizație și `owner.get()`. Numărul de rol este valabil doar în interiorul motorului; un nume sau un număr identic nu poate confirma că aparțin aceluiași utilizator. Dacă autentificarea veche nu este asociată, se folosește doar grupul implicit.
- `TiKvOrgStore::bind_user` returnează numărul de utilizator și un timestamp opțional de commit. La orice scriere, este necesară invalidarea cache-ului de autentificare. La operarea prin `EngineCtx::bind_user` al gazdei PostgreSQL, cache-urile de autentificare înregistrate vor fi notificate. Sesiile deja autentificate necesită reautentificare pentru a obține noua identitate.
- Numărul de utilizator este stocat în TiKV împreună cu înregistrarea de autentificare. În prezent, asocierea necesită apelarea interfaței Rust. Politicile și consumul sunt accesibile prin `hivk` sau `valkey-cli`.
