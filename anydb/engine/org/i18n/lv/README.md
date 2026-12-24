# AnyDB organizāciju direktorija

Organizācijas ir kopīgas visiem dzinulim. Sistēmas direktorija uzticamos avotus un avota iekšējos piesaistes numurus attēlo uz organizācijas numuriem. Dažādi avoti var izmantot vienus un tos pašus piesaistes numurus. Biznesa sistēmas saglabā savus locekļus, projektus un apmaksas sakarības.

## Organizācijas statuss

`TiKvOrgStore::set_org_suspended` atjauno tikai organizācijas galveno ierakstu. Pieteikšanās, savienojuma piekļuve, lietotāja piesaiste un datubāzes izveide atkārtoti izmanto `OrgMeta::check_engine` – vispirms tiek pārbaudīta organizācijas pieejamība, tad dzinuli piekļuves tiesības. Atgriežot organizāciju darbībā, saglabā atsevišķi aizliegtos dzinulus un pieteikšanās. Organizācijas izveides atkārtošana nemaina statusu.

Organizācijas apturēšanā tiek ierakstīts tikai viens ieraksts; atkārtota iestatīšana netiek ierakstīta. Kad darbnes process saņem apturēšanas notikumu, vecie savienojumi tiek pārtraukti, balstoties uz organizācijas numuru un sākotnējās piekļuves laika zīmeli. Miegojoša savienojuma modināšanas laikā tiek izmantots tas pats laika zīmels. Apturēšanu un atjaunošanu pat vienā paziņojumu partijā apstrādā atsevišķi – novēlotam apturēšanas paziņojumam nav jāpārtrauc savienojumi, kas pēc atjaunošanas ir atkārtoti autentificēti. Parasti vaicājumiem nav nepieciešama atpakaļskatīšanās organizācijas direktorijā.

Kad administratīvā komanda atgriežas, organizācijas statuss ir reģistrēts. Starpzīmju savienojumu pārtraukšana joprojām ir atkarīga no paziņojuma piegādes. Neatkarīgi izvietoto politiku un lietojuma lasīšanas konti ir jāatceļ atsevišķi.

## Datubāzes izveide

`TiKvOrgStore::create_db` dublikātu likvidēšana pēc avota, organizācijas, nosaukuma telpas un tiketa numura. Attēlošanas nosaukums ir unikāls organizācijā, telpā un dzinulī. Dzinulis ar `DbEngine` idempoti uzstāda resursus; sistēmas direktorija beigās publicē veltīto lietotāju un pieteikšanos. Savienojuma pārtraukšanas gadījumā tiek atkārtoti izmantoti tie paši parametri un validācijas virkne. Atkārtota izpilde neatceļ paroli un neatjauno atceltas tiesības.

Fiziskais datubāzes nosaukums un noklusējuma pieteikšanās nosaukums izmanto formātu `db_<datubāzes_numurs>`. Valkey loģiskais datubāzes numurs ietekmē tikai šīs datubāzes atslēgu diapazonu; loģiskās datubāzes pārslēgšana nemaina organizāciju, datubāzes numuru vai apmaksas lietotāju. Parasti biznesa vaicājumi resursus neinterpretē pēc attēlošanas nosaukuma.

## Viena lietotāja piesaiste divām pieteikšanās

Administratīvā programma vispirms veic autentifikāciju, apstiprinot, ka abas pieteikšanās pieder pašreizējai organizācijai. Nākajā piemērā, pirms savienojuma atvēršanas, Valkey pieteikšanās tiek saistīta ar esošo PostgreSQL pieteikšanos. Pilnu piemēru skatiet `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Pādot `None`, nesasaistītajai pieteikšanās tiek piešķirts jauns lietotāja numurs. Pādot avota pieteikšanos, avotam ir jābūt jau saistītai. Abām pieteikšanās ir jābūt atļautām. Atkārtota piesaiste atgriež sākotnējo numuru, piesaiste citam lietotājam beidzas ar kļūdu.
- Administratīvajai datubāzei tiek pārsūtīts organizācijas numurs un `owner.get()`. Lomas numurs ir derīgs tikai dzinulī – identisks nosaukums vai numurs nenozīmē, ka runā par to pašu lietotāju. Nepiesaistītai vecai pieteikšanās tiek izmantota tikai noklusēšanas grupa.
- `TiKvOrgStore::bind_user` atgriež lietotāja numuru un fakultatīvu reģistrācijas laika zīmeli. Rakstīšanas darbā jāpadara pieteikšanās kešatmiņa bezdarbīga. Operējot caur PostgreSQL vietnes `EngineCtx::bind_user`, tiek paziņots reģistrētajām pieteikšanās kešatmiņām. Jau pieslēgtai sesijai ir jāatjauno autentifikācija, lai iegūtu jauno identitāti.
- Lietotāja numurs tiek saglabāts TiKV kopā ar pieteikšanās ierakstu. Šobrīd piesaistei ir jāizsauc Rust saskarne. Politika un lietojums ir pieejami ar `hivk` vai `valkey-cli`.
