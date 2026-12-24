# AnyDB organisatsioonikataloog

Organisatsioonid on jagatud mitme mootori vahel. Süsteemikataloog kaardistab usaldusväärsed allikad ja allikasisesed sidenumbrid organisatsiooninumbriteks. Erinevad allikad võivad kasutada sama sidenumbrit. Ärisüsteemid säilitavad oma liikmed, projektid ja maksesuhted.

## Organisatsiooni olek

`TiKvOrgStore::set_org_suspended` uuendab ainult organisatsiooni põhirekkit. Sisselogimine, ühenduse lubamine, kasutaja sidumine ja andmebaasi avamine taaskasutavad `OrgMeta::check_engine`i, kontrollides esmalt organisatsiooni kättesaadavust ja seejärel mootori lubasid. Organisatsiooni taastamisel säilitatakse eraldi keelatud mootorid ja sisselogimised. Organisatsiooni loomise korduskatse ei reseti olekuid.

Organisatsiooni peatamine kirjutab ainult ühe kirje; korduv seadistamisel ei kirjutata midagi. Töötlemistuuma peatamissündmuse vastuvõtmisel katkestatakse vanad ühendused organisatsiooni numbri ja esialgse lubamise ajandmärgi põhjal. Uinumisse läinud ühenduste ärkamisel kasutatakse sama ajandmärki. Peatamine ja taastamine töötlemakse eraldi isegi samas teavituste partis; hilinenud peatamise teavitus ei tohi katkestada taastamise järel uuesti autentitud ühendusi. Tüüpilised päringud ei vaja selles organisatsioonikataloogi järelvaatamist.

Halduskäsu tagasipöördumisel on organisatsiooni olek esitatud. Sõlmidevaheline ühenduse katkestamine sõltub endiselt teavituse kätte jõudmisest. Sõltumatult paigaldatud poliitikad ja tarbimise lugemiskaunid tuleb eraldi tühistada.

## Andmebaasi loomine

`TiKvOrgStore::create_db` eemaldab duplikaadid allika, organisatsiooni, nimetiru ja piletinumbri järgi. Kuvanimi on ainulaadne organisatsiooni, ruumi ja mootori järgi. Mootor paigaldab ressursse idempotentselt `DbEngine` kaudu; süsteemikataloog avaldab lõpuks spetsiaalse kasutaja ja sisselogimise. Ühenduse katkemisel taaskasutatakse samu parameetreid ja kontrolljridu. Uuesti esitamine ei reseti parooli ega taasta tühistatud lubasid.

Füüsiline andmebaasinimi ja vaikesisselogimise nimi kasutavad kujundit `db_<andmebaasinumber>`. Valkey loogiline andmebaasinumber mõjutab ainult käesoleva andmebaasi võtmeulatust; loogilise andmebaasi vahetamine ei muuda organisatsiooni, andmebaasinumbrit ega arveluskasutajat. Tüüpilised äripäringud ei lahuta ressursse kuvanimi järgi.

## Sama kasutaja sidumine kahele sisselogimisele

Haldusrakendus autentib esmalt, kinnitades, et mõlemad sisselogimised kuuluvad kehtivasse organisatsiooni. Allpool toodud näites seotakse Valkey sisselogimine olemasoleva PostgreSQL sisselogimisega enne ühenduse avamist. Täpne näide leiub `examples/bind_user.rs`-ist.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Kui sisestada `None`, saab sidumata sisselogimine uue kasutajanimbru. Kui sisestada allikas-sisselogimine, peab allikas olema juba seotud. Mõlemal sisselogimisel peab olema sisselogimise luba. Korduv sidumine tagastab algse numbri; sidumine teise kasutajaga ebaõnnestub.
- Halduse andmebaasile edastatakse organisatsiooni number ja `owner.get()`. Rooli number on kehtiv ainult mootori sees; samanimeline või samamõõtu number ei kinnita sama kasutaja kuulumist. Kui vanad sisselogimised pole seotud, kasutatakse ainult vaikese rühma.
- `TiKvOrgStore::bind_user` tagastab kasutajanimbru ja valikulise esitamise ajandmärgi. Kirjutamisel tuleb sisselogimiste vahemälu kehtetuks kuulutada. PostgreSQL'i hosti kaudu `EngineCtx::bind_user` kasutamisel teavitatakse registreeritud sisselogimiste vahemälusid. Juba sisse logitud sessioon peab uuesti autentuma, et saada uus ident.
- Kasutajanimber salvestatakse sisselogimise kirjega TiKV-s. Praeguseks peab sidumiseks kasutama Rusti liidesi. Poliitikate ja tarbimise juurde pääseb `hivk` või `valkey-cli` abil.
