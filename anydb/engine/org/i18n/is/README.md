# AnyDB félagssafn

Félag er deilt yfir alla hreyfilla. Kerfissafnið kemur trúverðugum upplýsingaheimildum og tenginúmerum innan upplýsingaheimilda við félaganúmer til. Ólíkar upplýsingaheimildir geta notað sömu tenginúmer. Atvinnukerfi halda sínum meðlimum, verkefnum og greiðslusamböndum.

## Stöðu félags

`TiKvOrgStore::set_org_suspended` uppfærir aðeins aðalgrein félags. Innskráning, tengingaauðkenning, notendatenging og geymsluskurð endurnyta `OrgMeta::check_engine`; fyrst er staðgæslu félags kannað, síðan réttindi hreyfils. Við uppgagnun félags eru einingarsiglaðir hreyfill og innskráningar varðveittar. Endurtekning stofunar félags breytir ekki stöðu.

Óvirkun félags skrir aðeins eina grein; endurtekin stilling skrir ekki. Vinnandi, þegar það tekur við óvirkunarbýrði, brýtur gömlum tengingum samkvæmt félaganúmeri og frumstimpli fyrsta aðgangs. Svefnatengingar nota sömu stimpla við vekjur. Óvirkun og uppgagnun eru meðhöndluð aðskildar jafnvel í sömu tilkynningarlotu; seint óvirkunartilkynning á ekki að brýta tengingar sem endurstaðfærðar eru eftir uppgagnun. Venjulegar spurningar þurfa ekki að skoða félagssafn fyrir þetta.

Þegar stjórnunarbúð hætta, er félagsstaða samþykkt. Tengingaöskurð milli hnúta treystir áfram á tilkynningum sem berast. Sjálfstæðar skipaðar stefnur og notkunarskráningar þurfa að endurskráast fyrir sig.

## Stofnun gagnageymslu

`TiKvOrgStore::create_db` eyðir tvífaldum greinagögnum samkvæmt upplýsingaheimild, félagi, nafnrými og skiltunúmeri. Sýningarnafn er einstakt per félag, svæði og hreyfill. Hreyfill setur ídepóttlega upp auðlindir með `DbEngine`; kerfissafnið birtir loks eigin notendur og innskráningar. Eftir tengingarskili endurnytjast sömu stillingar og staðfestunarröð. Endurtekning endurstilla ekki lykilorð né endurheimta afsalleg réttindi.

Raunhátta geymslunafn og sjálfgefin innskráningsnafn nota `db_<geymslanúmer>`. Rafrænt geymslanúmer Valkey takmarkar aðeins lykilsvæði þessarar geymslu; skipti á rafrænni geymslu breytir ekki félagi, geymslanúmeri eða útfærslu notenda. Venjulegar atvinnuspurningar leysa ekki úr á línum auðlindir með sýningarnafni.

## Tengja tvo innskráninga við sama notenda

Stjórnunarforrit skrefaðkennir fyrst og staðfestir að báðar innskráningar tilheyri núverandi félagi. Dæmið hér að neðan, áður en tenging er opnuð, tengir Valkey-innskráningu við tilverandi PostgreSQL-innskráningu. Gagnvært dæmi er í `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Þegar `None` er send, fær ótengd innskráning nýtt notendanúmer. Þegar upplýsingaheimilda innskráning er send, verður upplýsingaheimild að hafa verið tengd. Báðar innskráningar verða að leyfa innskráningu. Endurtekin tenging skilar upprunalegu númeri; endurtenging að annan notenda misskilist.
- Sendið félagsnúmer og `owner.get()` í stjórnunargagnageymslu. Hlutnúmer eru eingönum gild innan hreyfils; samsömu nafni eða númeri staðfir ekki að um söma notanda sé að gera. Þegar eldri innskráning er ótengd er aðeins sjálfgefinn hópur notaður.
- `TiKvOrgStore::bind_user` skilar notendanúmeri og valfrjálsum samþykktartimpla. Þegar skrifað er þarf að ógilda innskráningarvistskrá. Þegar starfað er með `EngineCtx::bind_user` gegnum PostgreSQL hýsi, eru skráðar innskráningarvistskrár upplýstar. Innskráðir seðlar þurfa að endurauðkenna sig til að fá nýja auðkenningu.
- Notendanúmer eru geymd í TiKV með innskráningargreiningu. Á þessu stigi krefst tenging að Rust skilgreining sé kölluð. Stefnur og notkun geta verið aðgengilega með `hivk` eða `valkey-cli`.
