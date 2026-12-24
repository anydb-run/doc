# Kataloga Rêxistina AnyDB

Rêxistin di navbera motoran de hevpar e. Kataloga sîstemê çavkaniyên bawerbar û hejmarên girêdanê yên di nav çavkaniyê de vediguherîne hejmarên rêxistina. Çavkaniyên cuda dikarin heman hejmara girêdanê bi kar bînin. Sîstemên karîgeriyê xwedî endam, proje û têkiliyên parastina xwe dimînin.

## Rewşa Rêxistinê

`TiKvOrgStore::set_org_suspended` tena tomarê sereke yê rêxistina nûdiye. Navxistin, destûra girêdanê, girêdana bikarhêner û vekirina datagihanê `OrgMeta::check_engine` carinan bi kar tînin; berî hemûyan rewşa erêkiriya rêxistina tê kontrolkirin, piştre destûra motorê. Dema rêxistin tê vegerandin, motor û navxistinên ku bi awayekî cuda hatine baskirin di rewşa xwe de dimînin. Hewldana dubare çêkirina rêxistinê rewşê nû nake.

Baskirina rêxistinekê tena yek tomar dinivîse; danîna dubare nayê nivîsîn. Dema kar agahdariya baskirinê wergire, girêdanên kevn li gorî hejmara rêxistinê û nîşana dema destûra yekem tê qetandin. Dema girêdanên razanê vegerin, heman nîşana demê tê bikaranîn. Baskirin û vegerandin, her çî di heman grûpa agahdarîyan de bin, ji hev cuda tên meşandin; agahdariya baskirinê ya dereng digihêje nayê ku girêdanên ku piştî vegerandinê dîsa hatin naskirin qet bike. Pirsên normal ji bo vê yekê vegerûna kataloga rêxistina pêwîst nîne.

Dema fermanda birêvebirinê vegerise, rewşa rêxistinê hate pêkanîn. Qetandina di navbera belavan de hîn jî li ser bigihîştina agahdarîyê ye. Hesabên xwendina polîtîka û karûbarê yên ku bi awayekî serbixwe tên sazkirin divê bi awayekî cuda bên betal.

## Çêkirina Datagihanê

`TiKvOrgStore::create_db` li gorî çavkanî, rêxistin, navxala nav û hejmara bîletê dubare ji hev vediqetîne. Navê nîşandinê li gorî rêxistin, valahî û motorê tena yek e. Motor bi rêya `DbEngine` bi awayekî idempotent çavkaniyan saz dike; kataloga sîstemê di dawiyê de bikarhêner û navxistina taybet weşandiye. Piştî qetandina têlê, heman parametre û zincîra kontrolê carinan tên bikaranîn. Lîstina dubare şifreyê nû nake an destûrên betalkirî vegerîne.

Navên fîzîkî yên datagihanê û navê navxistina binerast `db_<hejmara datagihanê>` bikar tînin. Hejmara datagihanê lojîkî ya Valkey tena qada karan vê datagihanê bandor dike; guhartina datagihanê lojîkî rêxistin, hejmara datagihanê an bikarhênerê parastinê nugguherîne. Pirsên karîgeriyê yên normal bi navê nîşandinê çavkaniyê nediçine ber.

## Girandina Du Navxistinan bo Heman Bikarhêner

Bernameya birêvebirinê berî hemûyan nasnameyê piştrast dike û kontrol dike ku her du navxistin ji heman rêxistina niha in. Mînak jêrîn berî vekirina têlê, navxistina Valkey bi navxistina PostgreSQL a mayî ve girêdide. Mînaka tevahî li `examples/bind_user.rs` heye.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Dema `None` were dayîn, navxistina negirêdayî hejmara bikarhênera nû digire. Dema navxistina çavkanî were dayîn, çavkanî divê ji berê girêdayî be. Her du navxistin divê destûra navxistinê hebe. Girandina dubare hejmara orînal vedigerîne; guhertina girêdanê bo bikarhênerê din serkeftin nake.
- Bo datagihanê birêvebirinê hejmara rêxistinê û `owner.get()` tê derbas kirin. Hejmara role tena di nav motora de derbasî ye; heman nav an hejmar nîşan nade ku ew ji heman bikarhêner e. Dema navxistina kevn negirêdayî be, tena komê binerast tê bikaranîn.
- `TiKvOrgStore::bind_user` hejmara bikarhêner û nîşana dema birêzkirinê (heke hebe) vedigerîne. Dema nivîsîn hebe, dîma-navxistin divê bê betal kirin. Dema li ser `EngineCtx::bind_user` a xebata PostgreSQL were xwestin, dîma-navxistinên tomardar hatin agahdar kirin. Guncana navxistî ya niha divê naskirina xwe nû bike da ku naskirina nû bibe.
- Hejmara bikarhêner bi tomarên navxistinê ve li TiKV tê parastin. Di vê qonaxê de, girêdan hewlê bixwazin API ya Rust were xwestin. Polîtîka û karûbar bi `hivk` an `valkey-cli` ve têne gihîştin.
