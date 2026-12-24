# AnyDB organizacijų katalogas

Organizacijos bendrinamos tarp variklių. Sistemos katalogas patikimus šaltinius ir šaltinyje esančius prisiūgimo numerius atvaizduoja organizacijos numeriams. Skirtingi šaltiniai gali naudoti tuos pačius prisiūgimo numerius. Verslo sistemos išlaiko savo narius, projektus ir mokėjimo ryšius.

## Organizacijos būsena

`TiKvOrgStore::set_org_suspended` atnaujinama tik organizacijos pagrindinis įrašas. Prisijungimas, ryšių leidimas, naudotojo prisiūgimas ir DB kūrimas vėlina `OrgMeta::check_engine` – pirmiausia tikrinama, ar organizacija pasiekima, o tada variklio teisės. Atkūrus organizaciją, išlaikomi atskirai neįgalinti varikliai ir prisijungimai. Organizacijos kūrimo pakartojimas neperrašys būsenos.

Sustabdžius organizaciją, užrašomas tik vienas įrašas, kartotinis nustatymas neįrašomas. Darbininkui gavus sustabdymo įvykį, pagal organizacijos numerį ir pirmojo leidimo laiko žymą atjunkami seni ryšiai. Prabudus miegantiems ryšiams, naudojamas tas pats laiko žymas. Nustojimas ir atkūrimas, net toje pačioje pranešimų partijoje, apdorojami atskirai – vėluojantis sustabdymo pranešimas neturėtų atjungti ryšių, kurie vėl patvirtinti po atkūrimo. Paprastosioms užklausoms nereikia dėl to grįžti į organizacijų katalogą.

Admin komandoms grįžus, organizacijos būsena jau pateikta. Tarp mazgų atjungimas vis tiek priklauso nuo pranešimų pristatymo. Atskirai išdėstytos politikos ir naudojimo skaitymo paskyros turi būti atskirai atšauktos.

## Duomenų bazės kūrimas

`TiKvOrgStore::create_db` pašalina dubliavimą pagal šaltinį, organizaciją, pavyadinį ir bilieto numerį. Rodomas vardas vienas organizacijos, erdvės ir variklis. Variklis per `DbEngine` idempentiškai įrengia išteklius, sistemos katalogas pabaigoje paskelbia specializuotą vartotoją ir prisijungimą. Po ryšio nutraukimo naudojami tie patys parametrai ir patvirtinimo eilutė. Atkartojimas neatnaujiną slaptažodžio ir neatkuria atšauktų teisių.

Fizinis DB vardas ir numatytas prisijungimo vardas – `db_<DB numeris>`. Valkey loginis DB numeris įtakoja tik šios DB raktų diapazoną; keičiant loginę DB nekyla organizacija, DB numeris ar apmokėjimo naudotojas. Paprasti verslo užklausai išteklių neatpažįsta pagal rodomą vardą.

## Tas pats naudotojas prisiūgiamas prie dviejų prisijungimų

Admin programa pirmiausia atlieka tapatybės patvirtinimą ir įsitikina, kad abu prisijungimai priklauso dabartinei organizacijai. Žemiau pavyzdys atveriant ryšį Valkey prisijungimą susieja su esamu PostgreSQL prisijungimu. Pilnas pavyzdys – `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Pateikiant `None`, neprisiūgtas prisijungimas g naują naudotojo numerį. Pateikus šaltinio prisijungimą, šaltinis turi būti jau prisiūgtas. Abu prisijungimai turi leisti prisijungimą. Pakartotinis prisiūgimas grąžina pradinį numerį, kaitalimas į kitą naudotoją nepavyks.
- Admin DB perduodami organizacijos numeris ir `owner.get()`. Rolės numeris galioja tik variklio viduje; vienodas vardas ar numeris nepateisina, kad tai tas pats naudotojas. Seniems prisijungimams, kai prisiūgimas nepanaudotas, naudojama tik numatytoji grupė.
- `TiKvOrgStore::bind_user` grąžina naudotojo numerį ir pasirinktinį pateikimo laiko žymą. Rašant turi neįgalinti prisijungimų kešę. Per PostgreSQL prieglobį vykdoma `EngineCtx::bind_user` operacija praneša registruotoms prisijungimų kešėms. Prisijungusioms sesijoms reikia vėl patvirtinti tapatybę, kad gautume naują tapatybę.
- Naudotojo numeris išsaugomas kartu su prisijungimo įrašu TiKV. Dabartinėje etape prisiūgimui reikia kvietimo Rust sąsaja. Politikos ir naudojimo prieiga – per `hivk` arba `valkey-cli`.
