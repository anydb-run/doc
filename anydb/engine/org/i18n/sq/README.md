# Direktori organizativ i AnyDB

Organizatat ndahen ndërmjet motorëve. Direktori i sistemit mapon burimet e besueshme dhe numrat e lidhjeve brenda tyre me numrat e organizatave. Burime të ndryshme mund të përdorin të njëjtin numër lidhjeje. Sistemet e biznesit ruajnë anëtarët, projektet dhe marrëdhëniet e tyre të pagesave.

## Gjendja e organizatës

`TiKvOrgStore::set_org_suspended` përditëson vetëm regjistrin kryesor të organizatës. Hyrja, pranimi i lidhjeve, lidhja e përdoruesve dhe hapja e bazave të të dhënave përdorin sërish `OrgMeta::check_engine`: fillimisht kontrollohet disponueshmëria e organizatës, më pas lejet e motorit. Gjatë rikthimit të organizatës, motorët dhe hyrjet e çaktivizuar veçmas ruhen. Përpjekjet e përsëritura për krijimin e organizatës nuk e rinisin gjendjen.

Çaktivizimi i një organizate shkruan vetëm një regjistrim; vendosjet e përsëritura nuk shkruajnë sërish. Pasi bërthama e punës merr ngjarjen e çaktivizimit, shqye lidhjet e vjetra sipas numrit të organizatës dhe vulës kohore të hyrjes së parë. Kur një lidhje e fjetur zgjohet, përdoret sërish ajo vula kohore. Çaktivizimi dhe rikthimi trajtohen veçmas edhe kur përfshihen në të njëjtin grup njoftimesh; një njoftim i vonuar për çaktivizim nuk duhet të shqye lidhjet që janë rikthyer dhe kanë rikonfirmuar identitetin. Kërkimet e zakonshme nuk kanë nevojë të kontrollojnë sërish direktorin e organizatave për këtë qëllim.

Kur komandat administrative kthejnë përgjigje, gjendja e organizatës është konfirmuar. Shqyrtimi i lidhjeve ndërmjet nyjeve mbetet i varur nga dorëzimi i njoftimeve. Politikat dhe llogaritë e leximit të përdorimit për instalimet e pavarura duhet të anulohen veçmas.

## Krijimi i bazave të të dhënave

`TiKvOrgStore::create_db` eliminon duplikimet sipas burimit, organizatës, hapësirës së emërtimit dhe numrit të biletës. Emri i shfaqur është unik sipas organizatës, hapësirës dhe motorit. Motori instalon burimet në mënyrë idempotente përmes `DbEngine`, ndërsa direktori i sistemit publikon në fund përdoruesin dhe hyrjen e dedikuar. Pas ndërprerjes, përdoren sërish të njëjtët parametra dhe vargu i verifikimit. Përsëritja e procesit nuk e rinisin fjalëkalimin dhe nuk rikthen lejet e anuluar.

Emri i bazës fizike të të dhënave dhe emri parazgjedhës i hyrjes përdorin formatin `db_<numri_i_bazës>`. Numri logjik i bazës së Valkey ndikon vetëm në diapazonin e çelësave brenda asaj baze; ndërrimi i bazës logjike nuk ndryshon organizatën, numrin e bazës apo përdoruesin e faturimit. Kërkimet e zakonshme të biznesit nuk i analizojnë burimet sipas emrit të shfaqur.

## Lidhja e dy hyrjeve me të njëjtin përdorues

Programi administrativ kryen fillimisht autorizimin, duke konfirmuar se të dyja hyrjet i përkasin organizatës aktuale. Në shembujt e mëposhtëm, përpara se të hapet lidhja, hyrja e Valkey lidhet me hyrjen ekzistuese të PostgreSQL. Shembullin e plotë shikoje në `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Kur kalohet `None`, hyrja e pandërritur merr një numër përdoruesi të ri. Kur kalohet hyrja burimore, burimi duhet të jetë tashmë i lidhur. Të dyja hyrjet duhet të lejojnë hyrjen. Lidhja e përsëritur kthen numrin origjinal, ndërsa ndryshimi i lidhjes te një përdorues tjetër do të dështojë.
- Kalo numrin e organizatës dhe `owner.get()` te biblioteka administrative. Numri i rolit është i vlefshëm vetëm brenda motorit; njësoia në emër ose numër nuk provon se i takon të njëjtit përdorues. Kur hyrjet e vjetra nuk janë të lidhura, përdoret vetëm grupi parazgjedhës.
- `TiKvOrgStore::bind_user` kthen numrin e përdoruesit dhe një timestamp opsional dërgese. Kur ka shkrime, duhet të pavlefësohet e kujtuara e hyrjeve. Kur operohet përmes `EngineCtx::bind_user` të pritësit PostgreSQL, njoftohen kujturat e regjistruara të hyrjeve. Sesionet e tashmë të hyra duhet të rimbesëdhënen për të marrë identitetin e ri.
- Numri i përdoruesit ruhet së bashku me regjistrin e hyrjes në TiKV. Në këtë fazë, lidhja kërkon thirrjen e ndërfaqes Rust. Politikat dhe përdorimi mund të qasen me `hivk` ose `valkey-cli`.
