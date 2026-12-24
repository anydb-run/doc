# Catalóg Eagraíochta AnyDB

Roinn eagraíochtaí trasna innse. Léimíonn an catalóg córais na foinse iontaofa agus na huimhreacha ceangail laistigh de fhoinse go huimhreacha eagraíochta. Is féidir le foinse éagsúla an uimhir cheangail chéanna a úsáid. Coinneoidh córais ghnotha a mballra féin, a thascanna agus a gcaidrimí íocaíochta.

## Stádas Eagraíochta

Nuashonaighonn `TiKvOrgStore::set_org_suspended` príomh-thaifeach na heagraíochta amháin. Athúsáideann logáil isteach, admháil cheangail, ceangal úsáideoir agus cruthú bunachar `OrgMeta::check_engine`, ag seiceáil ar fáil na heagraíochta ar dtús ansin ceadaíochtaí an innse. Coinneoidh innse agus logáin a cuireadh ar lár go hiomlán ag athchúrsaíocht eagraíochta. Ní athshocraíonn iarracht athchruthú eagraíochta an stádas.

Nuair a chuirtear eagraíocht ar fionraí, scríobhtar taifeach amháin; ní scríobhtar suasghabháil arís. Tar éis d'oibreoir an t-imeacht fionraithe a aithint, brisear sean-cheangalt de réir uimhir na heagraíochta agus dearbhán ama an chéad admháil. Ar an mbeiréal, coinneoidh ceangal caidreamhach an dearbhán ama céanna. Glanfar fionraí agus athchúrsaíocht ar leith fiú i mbáirt chéanna; níor cheart go mbrisfeadh fógra fionraithe moillithe ceangalt atá athchomhshocraí tar éis athchúrsaíochta. Ní ghlacfadh iarratais ginearálta riacht an chomhpháirt dhealaicta a sheiceáil arís.

Nuair a fhilleann ordar bainistíochta, tá stádas na heagraíochta seolta. Braitheann athbhriseadh trasna-nód fós ar fhógra a bhronnadh. Caithfidh cuntas léite polasaithe agus úsáide a bhíonn suiteáilte go neamhspleách a bheith ar lár go hiomlán.

## Cruthú Bunachair

Déanann `TiKvOrgStore::create_db` díomhú de réir foinse, eagraíochta, spás ainmne agus uimhir taca. Is uathúil an t-ainm taispeána de réir eagraíochta, spáis agus innse. Cuirtear acmhainní isteach go hiomlán ag an innse trí `DbEngine`, agus slánódar úsáideoirí agus logáin ar leas ag an gcatalóg córais go deireach. Tar éis athbhriseadh, athúsáidfear na hairíanna agus an sreang sheiceála chéanna. Ní athshocraíonn athchur pasfhocal ná ní chuirfear ceadanna a cuireadh ar lár ar fáil arís.

Úsáidtear `db_<uimhir_bunachair>` mar ainm fisiciúil na bunachair agus mar ainm logáin réamhshocraithe. Ní imbhuaileann uimhir bhunachair lógach Valkey ach raon eochracha na bunachair seo; ní athraíonn athrú bunachair lógaigh eagraíocht, uimhir bhunachair nó úsáideoir cuntasú. Ní réitíonn iarratais ghnóth ginearálta acmhainní de réir ainm taispeána.

## Ceangal dhá logáin leis an úsáideoir céanna

Déanfaidh an clár bainistíochta comhsholáthairt ar dtús, ag deimhniú go bhfuil an dá logáin ag an eagraíocht reatha. Sa sampla thíos, ceanglaítear logáin Valkey le logáin PostgreSQL atá ann cheana sula n-osclaítear ceangal. Féach ar an sampla iomlán i `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Nuair a chuirtear `None` isteach, faigheann logáin gan cheangal uimhir úsáideoir nua. Nuair a chuirtear logáin bhunaidh isteach, ní mór don bhunús a bheith ceangailte cheana. Caithfeadh an dá logáin logáil a ligean. Fillear an uimhir bhunaidh le ceangal inathchúrsáilte; teipefidh ceangal ar úsáideoir eile.
- Cuir an uimhir eagraíochta agus `owner.get()` in iontas don bhunachar bainistíochta. Níl uimhir ról bailí ach laistigh d'innse; ní dhéanann ainm nó uimhir chéanna cruthúnas go bhfuil siad ag an úsáideoir céanna. Nuair nach ceangailtear logáin shean, úsáidfear an ghrúp réamhshocraithe amháin.
- Fillear uimhir úsáideoir agus dearbhán ama roghnach leis an gcur i gcrích ó `TiKvOrgStore::bind_user`. Nuair a bhíonn scríobhán ann, caithfear an taca logála a dhíchur. Ag oibriú tríd an óstach PostgreSQL, `EngineCtx::bind_user`, tuifear ar chnuasacha logála a chláraíodh. Caithfidh seisiún logáilte athchomhshocraíocht a dhéanamh chun aitheantas nua a fháil.
- Sábháiltear uimhir úsáideoir le taifeach logála i TiKV. Ag an láimhse seo, teastaíonn comhéagair Rust a ghlaoigh le ceangal. Is féidir polasaithe agus úsáid a theagmháil trí `hivk` nó `valkey-cli`.
