# AnyDB Organiza Katalogo

Organizoj estas kompartigitaj inter enĝenoj. La sistema katalogo mapas fidecajn fontojn kaj lig-numerojn ene de fonto al organiz-numeroj. Malsamaj fontoj povas uzi samajn lig-numerojn. Biznaj sistemaj gardas siajn membrojn, projektojn kaj pagan rilatojn.

## Organiza Stato

`TiKvOrgStore::set_org_suspended` nur ĝustigas la ĉefan registron de la organizo. La enskribo, konekta permeso, uzanta ligado kaj la kreado de bazaro reuzas `OrgMeta::check_engine`, kiu unue kontrolas la disponeblecon de la organizo, poste la enĝenajn permesojn. Dum la restarigo de organizo, la aparte malaktivitaj enĝenoj kaj eniroj estas konservitaj. Ripeto de la organiz-kreado ne nuligas la staton.

La suspendado de organizo skribas nur unu registron; ripeta agordo ne enmetas. Post kiam la labor-kerno ricevas la suspend-eventon, ĝi tuj kiras la malnovajn konektojn laŭ la organiz-numero kaj la tempomarko de la unua permeso. Dormantaj konektoj, kiam vekitaj, plu uzas tiun tempomarkon. Suspendado kaj restarigo, eĉ ene de sama sciigo-partio, estas aparte trakitaj; malfrua suspend-sciigo ne devas kirigi la reautentigitajn konektojn post restarigo. Ordinara demando ne bezonas retroki la organiz-katalogon por tio.

Kiam administraj komandoj revenas, la organiza stato jam estas submetita. La internodaj kirigoj plu dependas de la livero de sciigoj. Neindpende deployitaj strategioj kaj kontoj por lego de uz-kvanto bezonas apartan revokadon.

## Kreado de Databazo

`TiKvOrgStore::create_db` fortekas laŭ fonto, organizo, nomspaco kaj bileto-numero. La videbla nomo estas unika laŭ organizo, spaco kaj enĝeno. La enĝeno idempotene instalas rimedojn per `DbEngine`, kaj la sistema katalogo fine publikigas la apartajn uzantojn kaj enirojn. Post konekta pereo, oni reuzas samajn parametrojn kaj kontrol-serion. Replado ne nuligas pasvortojn aŭ restauras revokitajn permesojn.

La fizika bazara nomo kaj defaŭlta enira nomo uzas `db_<baz-nnumero>`. La logika baz-nnumero de Valkey influas nur la ŝlosilgamon de tiu bazaro; ŝanĝo de la logika baz-nnumero ne ŝanĝas la organizon, baz-nnumeron aŭ pagan uzanton. Ordinara bizna demando ne rezervas rimedojn per videbla nomo.

## Ligi Saman Uzanton al Du Eniroj

La administrila programo unue autorizigas, konfirmante ke ambaŭ eniroj apartenas al la nuna organizo. La suba ekzemplo, antaŭ malfermo de konekto, ligas la Valkey-eniron al la ekzistanta PostgreSQL-eniro. Plena ekzemplo troviĝas en `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Kiam oni transdonas `None`, neigitaj eniroj akiras novan uzant-numeron. Kiam oni transdonas fontan eniron, la fonto jam devas esti ligita. Ambaŭ eniroj devas permesi eniron. Ripeta ligado revenas la originan numeron; ŝanĝado al alia uzanto fiaskos.
- Al la administranta bazaro oni transdonas la organiz-numeron kaj `owner.get()`. La rola numero validas nur ene de la enĝeno; sama nomo aŭ numero ne pruvas apartenon al sama uzanto. Se la malnova eniro ne estas ligita, oni uzas nur la defaŭltan grupon.
- `TiKvOrgStore::bind_user` revenas la uzant-numeron kaj eblean submitegan tempomarkon. Se skribo estas necesa, la enira kaŝmemo devas esti nuligita. Agado per `EngineCtx::bind_user` tra la gastiganta PostgreSQL sciigos la registritajn enir-kaŝmemojn. Jam enskrivitaj sesioj bezonas reenkontruli sin por akiri novan identecon.
- La uzant-numero estas konservita kun la enira registraro en TiKV. Nuntempe la ligado postulas vokon de la Rust-interfaces. Strategioj kaj uz-kvanto estas alireblaj per `hivk` aŭ `valkey-cli`.
