# AnyDB Clàr nan Eacarraichean

Tha eagrarach air a roinn thar innleadairean. Mapaidh an clàr siostaim foinsichean earbsach agus àireamhan cothlamhaidh taobh a-staigh fonsaise gu àireamhan eacarraich. Faodaidh diofar fhoinsichean an aon àireamh chothlamhaidh a chleachdadh. Chumas siostaman gnothachais a' cumail ballrachd, pròiseactan, agus dàimhean pàighidh orra fhèin.

## Staid nan Eacarraichean

`TiKvOrgStore::set_org_suspended` ùraichas an teachdair phrìomh eacarraich a-mhàin. Roinneas logadh-a-steach, cur-ghabhail ceangail, cothlamhadh cleachdaiche is fosgladh baile-dàta `OrgMeta::check_engine`, a' dearbhadh gun eil an t-eagrarach ri fhaighinn an toiseach, an uair sin a' dearbhadh ceadan innleadaire. Nuair a thathar a' tilleadh eagrarach, chumaidh sin ann an innleadairean is logaichean-a-steach a chaidh a dhìonadh fa leth. Cha mhùch ath-iarraidh cruthachadh eagarraich an staid.

Nuair a thathar a' stad eagrarach, sgrìobhar aon teachdair a-mhàin; chan eil ath-ghnàthachadh a' sgrìobhadh. An dèidh don obair cuimsidh staid a ghlacadh, bristear ceanglaichean seann a rèir àireamh an eagarraich is mionaid an toiseach-ghabhail. Nuair a dhìonadh ceangal cadail, thathar a' leanas an aon mionaid. Chùm stad is tilleadh air an toirt aire fa leth eadhon san aon bhath-chuimse. Cha bu chòir cuimsidh staid mhaoch briseadh ceanglaichean a chaidh a dhearbhadh a-rithist an dèidh tilleadh. Cha dhèan faighneachd àbhaisteach seòladh air ais chun an chlàir eacarraichean airson an adhairt seo.

Nuair a tillidh am pròiseas maighdeonaireachd, thathar air staid an eagarraich a chur chun a chàirde. Tha briseadh ceangail eadar-nòd fhathast an urra ri lìbhrigeadh na cuimsidh. Feumaidh cunntasan leughaidh poileasaidh is caitheamhsa a chaidh a stèidheachadh fa leth a chur an null.

## Cruthachadh Bàillt Dàta

`TiKvOrgStore::create_db` dealaicheas a rèir foinsis, eagarraich, eadar-àit is àireamh tiogaide. Tha an t-ainm seallaidh uachdail a rèir eagarraich, eadar-àit, is innleadaire. Stàlaichidh an t-innleadaire goireasan tro `DbEngine` gun bhuaidh dhùblachaidh, agus puillidh an clàr siostaim cleachdaichean is logaichean-a-steach sònraichte mu dheireadh. An dèidh briseadh ceangail, thathar a' toirt a-steach a-rithist na cumraichean is sreangan dearbhaidh shìorraidh. Cha dhèan ath-luadh faidhe a phasgan a mhùchadh no ceadan a chaidh a chur an null a thilleadh.

Bidh an t-ainm fiosaigeach a' bhaillte is ainm loga-a-steach dìreach a' cleachdadh `db_<àireamh_baillte>`. Chan eil àireamh bhàillte loidsigeach Valkey a' bhuaidh ach air raon eilean a' bhaillte fhèin; chan atharraich sgaoileadh bàillte loidsigeach an t-eagrarach, àireamh a' bhaillte, no cleachdaiche cearnta. Cha dhiùnaich faighneachdan gnothachais àbhaisteach goireasan a rèir ainm seallaidh.

## A' Cothlamadh Dà Loga-a-steach ris an Aon Chleachdaiche

Dhearbhaichidh a' phrògram maighdeonaireachd an toiseach, a' dearbhadh gu bheil an dà loga-a-steach ceangailte ris an eagrarach làithich. Ann an an eisimpleir gu h-ìosal, cothlamaichear loga-a-steach Valkey ri loga-a-steach PostgreSQL a tha ann mu thràth, ron chur-ghabhail cheangail. Faodar eisimpleir shlàn a lorg ann an `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Nuair a chuirear `None` a-steach, gheibh loga-a-steach nach eil cothlamte fhathast àireamh chleachdaiche ùr. Nuair a chuirear loga-a-steach tùs a-steach, feumaidh an tùs a bhith cothlamte mu thràth. Feumaidh an dà loga-a-steach a bhith a' cur fàbhail air logadh-a-steach. Tillidh cothlamadh dùblachaidh an àireamh thùsail; cha bhi cothlamadh a' bhuaidh air cleachdaiche eile.
- Cuiridh tu àireamh an eagarraich is `owner.get()` ri baile maighdeonaireachd. Chan eil àireamh phàirt a bhuailteach ach taobh a-staigh innleadaire; chan urrainnear dearbhadh gu bheil iad ceangailte ris an aon chleachdaiche dìreach le ainm no àireamh chòrd. Mura bheil loga-a-steach seann cothlamte, thathar a' cleachdadh a' bhuidhinn dhìreach a-mhàin.
- `TiKvOrgStore::bind_user` tillidh àireamh chleachdaiche is mionaid churidh roghnach. Nuair a tha sgrìobhadh ann, feumaidh tu an càch loga-a-steach a dhìonadh. Nuair a thathar a' dèanamh oibris tro `EngineCtx::bind_user` is an èidsean PostgreSQL, thèid an càch loga-a-steach clàraichte a chur an cèill. Feumaidh seans loga a chur an null a-rithist gus dearbhadh ùr fhaighinn.
- Chumas àireamh chleachdaiche ris an teachdair loga-a-steach ann an TiKV. Aig an ìre làithich, feumaidh tu an eadar-aghaidh Rust a ghairm airson cothlamadh. Faodar poileasaidhean is caitheamhsa a ruighinn le `hivk` no `valkey-cli`.
