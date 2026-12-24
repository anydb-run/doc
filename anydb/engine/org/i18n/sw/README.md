# Rejista ya Shirika ya AnyDB

Shirika hushirikiwa kati ya injini. Rejista ya mifumo hupima chanzo kilichothibitishwa na namba ya kuunganisha ndani ya chanzo kwenye namba ya shirika. Chanzo tofauti kinaweza kutumia namba ileile ya kuunganisha. Mifumo ya biashara huweka uhusiano wake wa wanachama, miradi, na malipo.

## Hali ya Shirika

`TiKvOrgStore::set_org_suspended` hurekadia rekodi kuu ya shirika pekee. Kuingia, kuingizwa kwa muungano, kuunganisha mtumiaji na kufungua hifadhidata hutumia upya `OrgMeta::check_engine`; kwanza kuthibitisha inatumikivu ya shirika, kisha kuthibitisha ruhusa ya injini. Wakati wa kurejesha shirika, injini na kuingia zilizozuiliwa kipepeo hazibadilishwi. Jaribio tena la kuunda shirika halirekadia hali.

Kuzuisha shirika huweka rekodi moja pekee; upakaji upya hataandikwa. Baada ya kazi kupokea tukio la kuzuisha, muungano wa kale hukatwa kwa namba ya shirika na alama ya wakati ya kuingizwa kwa kwanza. Muungano uliosimama unapowaka hutumia alama hiyo ya wakati. Kuzuisha na kurejesha hata kimsingi wa habari moja huchakatwa pekee; habari ya kuzuisha iliyochelea haihakati muungano uliothibitishwa upya baada ya kurejesha. Utafutaji wa kawaida hahitaji kurejea kwenye rejista ya shirika kwa nia hii.

Amri ya usimamizi inaporudi, hali ya shirika imewasilishwa. Ukatili kati ya nodi bado hutegemea uwasilishaji wa habari. Kadi za kusoma za sheria na matumizi zilizotawazwa zisimamizi zinatakiwa kuziwatiliwa pekee.

## Kuunda Hifadhidata

`TiKvOrgStore::create_db` hutoa tofauti kwa chanzo, shirika, nafasi ya jina na namba ya tiki. Jina la kuonyesha ni pekee kwa shirika, nafasi, na injini. Injini hufunga rasilimali kwa njia ya `DbEngine` kwa kila kutumia; rejista ya mifumo mwisho hutoa mtumiaji na kuingia maalum. Baada ya kukatwa, mipaka ileile na msnano wa ushahidi hutumia upya. Kufikisha upya haisasishi nenosiri wala kurejesha ruhusa iliyotilika.

Jina la kifizikia la hifadhidata na jina la msingi la kuingia hutumia `db_<namba ya hifadhidata>`. Namba ya kielelezo cha hifadhidata ya Valkey huathiri tu mpaka wa kizungu cha hifadhidata hii; kubadilisha hifadhidata ya kielelezo haiathiri shirika, namba ya hifadhidata wala mtumiaji wa malipo. Utafutaji wa kawaida wa biashara hufafanua rasilimali si kwa jina la kuonyesha.

## Kuunganisha Kuingia Mbili Mtumiaji Mmoja

Programu ya usimamizi kwanza huthibitisha, kuthibitisha kuingia viwili vyote vimekuwa shirika la sasa. Mfano hapa chini, kabla ya kufungua muungano, huunganisha kuingia cha Valkey na kuingia cha PostgreSQL kilicho po. Mfano kamili uone kwenye `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ikifanywa `None`, kuingia chosirashimi hupata namba mpya ya mtumiaji. Ikifanyia kuingia cha chanzo, chanzo lazima iwe imeshirishwa. Kuingia viwili vyote lazima virejevishe kuingia. Kuunganisha upya hurudisha namba ya awali; kubadilisha kuunganisha mtumiaji mwingine hushindikana.
- Pakia namba ya shirika na `owner.get()` kwa hifadhidata ya usimamizi. Namba ya jukumu haina maana ndani ya injini tu; jina wala namba sawa haisingi kuwa mtumiaji mmoja. Ikiwa kuingia cha zamani chashirishwi, kikundi cha msingi kinatumika tu.
- `TiKvOrgStore::bind_user` hurudisha namba ya mtumiaji na alama ya wakati ya wasilishaji inayowezekana. Ikiwa kuna kuandika, kumbukumbu ya kuingia haitakiwi kuendelea. Mchakato wa `EngineCtx::bind_user` kupitia mwenyeji wa PostgreSQL hujua kumbukumbu za kuingia zilizorejisitriwa. Tazamo imeshiriki lazima iuthibitishwe upya ili kupata kitambulisho kipya.
- Namba ya mtumiaji huwekwa na rekodi ya kuingia kwenye TiKV. Awamu hii kuunganisha hahitaji kupita kuingili la Rust. Sheria na matumizi yanaweza kufikia kwa `hivk` au `valkey-cli`.
