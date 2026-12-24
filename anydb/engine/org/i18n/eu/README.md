# AnyDB erakundeen direktorioa

Erakundeak motorren artean partekatzen dira. Sistemako direktorioak iturri fidagarriak eta iturri bakoitzeko lotura-zenbakiak erakunde-zenbakiekin lotzen ditu. Iturri desberdinek lotura-zenbaki bera erabil dezakete. Negozio-sistemek beren kideak, proiektuak eta ordainketa-harremanak gordetzen dituzte.

## Erakundearen egoera

`TiKvOrgStore::set_org_suspended` funtzioak erakundearen erregistro nagusia bakarrik eguneratzen du. Saioa hasteko, konexioetarako sarbidea, erabiltzaileen lotura eta datu-baseak irekitzeko prozesuek `OrgMeta::check_engine` berrerabiltzen dute: lehenik erakundea erabilgarri dagoen egiaztatzen dute, eta ondoren motorrako baimenak. Erakundea suspertzean, bereizita desaktibatutako motorrak eta saio-hasteko baimenak mantentzen dira. Erakundea sortzeko saioa berrabiarazteak ez du egoera berrezartzen.

Erakunde bat desaktibatzean erregistro bakarra idazten da; berriro konfiguratu ezean, ez da ezer idazten. Lan-nukleoak desaktibazio-gertaera jasotzean, lotura zaharrak erakunde-zenbakiaren eta lehen sarbidearen denbora-markaren arabera eten egiten ditu. Lotura loetan daudenak esnatzean, denbora-marka bera erabiltzen dute. Desaktibazioa eta suspapena notifikazio-batean etorrita ere, bereizita tratatzen dira; berandu iritsitako desaktibazio-notifikazio batek ez ditu suspertu ondoren berriro autentifikatutako loturak eten behar. Ohiko kontsultek ez dute erakundeen direktorioa berrikusi behar horretarako.

Kudeaketa-aginduak itzultzean, erakundearen egoera dagoeneko konfirmatuta dago. Nodoen arteko lotura-etena oraindik notifikazioak helaraztean oinarritzen da. Banakako instalazioetako politikei eta kontsumo-irakurketa-kontuei bereizita baliogabetu behar zaie.

## Datu-basea sortzea

`TiKvOrgStore::create_db` funtzioak biderikgabeak kentzen ditu iturriaren, erakundearen, izen-espazioren eta txartel-zenbakiaren arabera. Erakuspen-izena erakundearen, espazioaren eta motorraren arabera bakarra da. Motorrek baliabideak `DbEngine` bidez modu idempotentean instalatzen dituzte, eta sistemako direktorioak azkenik erabiltzaile eta saio-hasteko baimen esklusiboak argitaratzen ditu. Konexioa etenda dagoenean, parametro eta egiaztapen-kate berak berrerabiltzen dira. Berrabiarazteak ez du pasahitza berrezartzen, ezta baliogabetutako baimenak suspertzen ere.

Datu-base fisikoaren izenak eta lehenetsitako saio-hasteko izenak `db_<datu-base-zenbakia>` formatua erabiltzen dute. Valkeyren datu-base logikoen zenbakiek datu-base horretako giltza-eremua soilik eragiten dute; datu-base logiko bat aldatzeak ez du erakundea, datu-basearen zenbakia edo fakturatzeko erabiltzailea aldatzen. Ohiko negozio-kontsultek ez dituzte baliabideak erakuspen-izenaren arabera deskonposatzen.

## Bi saio-hasteko baimen erabiltzaile bati lotzea

Kudeaketa-programak lehenik autentifikatzen ditu bi saio-hasteko baimenak, biak egungo erakundekoa direla egiaztatzeko. Hurrengo adibidean, konexioa ireki aurretik, Valkeyrako saio-hasteko baimena dagoeneko existitzen den PostgreSQLko saio-hasteko baimenarekin lotzen da. Adibide osoa `examples/bind_user.rs` fitxategian dago.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- `None` transmititzean, lotu gabeko saio-hasteko baimenak erabiltzaile-zenbaki berria lortzen du. Iturriko saio-hasteko baimen bat transmititzean, iturria aurretik lotuta egon behar da. Bi saio-hasteko baimenek saioa hasteko baimena izan behar dute. Berriro lotzeak jatorrizko zenbakia itzultzen du; beste erabiltzaile batera aldatzeak huts egiten du.
- Kudeaketa-datu-baseari erakunde-zenbakia eta `owner.get()` eman behar zaizkio. Rol-zenbakiek motorraren barruan soilik dute balioa; izen edo zenbaki bera izateak ez du frogatzen erabiltzaile bera direnik. Saio-hasteko baimen zaharrak lotuta ez daudenean, talde lehenetsia baino ez da erabiltzen.
- `TiKvOrgStore::bind_user` funtzioak erabiltzaile-zenbakia eta, aukeran, konfirmazioaren denbora-marka itzultzen ditu. Idazketarik badago, saio-hasteko baimenen cachea baliogabetu behar da. PostgreSQLko ostalariaren `EngineCtx::bind_user` operazioa egitean, erregistratutako saio-hasteko baimenen cachea jakinarazten da. Saioa hasita duten sesioek berriro autentifikatu behar dute identitate berria lortzeko.
- Erabiltzaile-zenbakiak TiKVn gordetzen dira saio-hasteko erregistroekin batera. Oraingoz, lotura Rusteko interfazea deituz egin behar da. Politikei eta kontsumoari `hivk` edo `valkey-cli` bidez sar daiteke.
