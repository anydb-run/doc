# AnyDB szervezeti katalógus

A szervezetek motorok között megosztottak. A rendszerkatalógus a megbízható forrásokat és a forráson belüli kötésszámokat szervezeti számra téríti. Különböző források ugyanazt a kötésszámot használhatják. Az üzleti rendszerek saját tagjaikat, projekteiket és fizetési kapcsolataikat megőrzik.

## Szervezeti állapot

A `TiKvOrgStore::set_org_suspended` csak a szervezeti főbejegyzést frissíti. A bejelentkezés, a kapcsolatengedélyezés, a felhasználói kötés és az adatbázisnyitás a `OrgMeta::check_engine`-t használja újra: először a szervezet elérhetőségét, majd a motorjogosultságokat ellenőrzi. A szervezet visszaállításakor a külön letiltott motorok és bejelentkezések megőrzésre kerülnek. A szervezetlétrehozás újrapróbálása nem állítja vissza az állapotot.

A szervezet letiltása egyetlen bejegyzést ír; a duplikált beállítás nem kerül rögzítésre. A munkafolyamat a letiltási esemény feldolgozása után a szervezeti szám és az első engedélyezés időbélye alapján megszakítja a meglévő kapcsolatokat. Az alvó kapcsolatok felébresztésekor ugyanazt az időbélyt használják. A letiltást és a visszaállítást még ugyanabban az értesítési adathalmazban is külön kezelik; a késlekedő letiltási értesítés nem szakíthatja meg a visszaállítást követően újból hitelesített kapcsolatokat. A szokásos lekérdezésekhez nem szükséges a szervezeti katalógus újbóli felkeresése.

Az adminisztrációs parancs visszatérésekor a szervezeti állapot már beküldve van. A csomópontok közötti szakszabás továbbra is az értesítés elérésétől függ. A külön üzemeltetett szabályokat és a felhasználási volumenolvasói fiókokat külön kell felmondani.

## Adatbázis létrehozása

A `TiKvOrgStore::create_db` forrás-, szervezet-, névterület- és jegyszám-alapú duplikáció-elhárítást végez. A megjelenített név szervezeti-, területi- és motorbelszinten egyedi. A motor a `DbEngine`-en keresztül idempotensen telepíti az erőforrásokat, a rendszerkatalógus pedig végül megjelenteti a dedikált felhasználót és bejelentkezést. A megszakítás után azonos paramétereket és ellenőrzőszöveget használnak újra. A lejátszás nem nullázza a jelszót, és nem állít vissza visszavont jogosultságot.

A fizikai adatbázisnév és az alapértelmezett bejelentkezési név a `db_<adatbázisszám>` formátumot követi. A Valkey logikai adatbázisszáma kizárólag az adott adatbázis kulcskört befolyásolja; a logikai adatbázisváltás nem módosítja a szervezetet, az adatbázisszámot vagy a számlázott felhasználót. A szokásos üzleti lekérdezések nem a megjelenített név alapján oldanak fel erőforrást.

## Ugyanaz a felhasználó két bejelentkezéshez kötése

Az adminisztrációs program először hitelesít, és ellenőrzi, hogy mindkét bejelentkezés a jelenlegi szervezethez tartozik. Az alábbi példa a kapcsolat megnyitása előtt a Valkey-bejelentkezést egy meglévő PostgreSQL-bejelentkezéshez köti. A teljes példa a `examples/bind_user.rs` fájlban található.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ha `None`-t adunk meg, a kötetlen bejelentkezés új felhasználói számot kap. Ha forrásbejelentkezést adunk meg, a forrásnak már kötni kell lennie. Mindkét bejelentkezésnek engedélyezve kell lennie. A duplikált kötés az eredeti számot adja vissza; a másik felhasználóra való átkötés sikertelen.
- Az adminisztrációs adatbázisnak a szervezeti számot és az `owner.get()`-et adjuk át. A rollszám csak a motoron belül érvényes; az azonos név vagy szám nem bizonyítja, hogy ugyanazt a felhasználót jelöli. Ha a régebbi bejelentkezés nem köttetett, csak az alapértelmezett csoportot használja.
- A `TiKvOrgStore::bind_user` felhasználói számot és opcionális beküldési időbélyt ad vissza. Írás esetén a bejelentkezési puffer érvénytelenítése szükséges. PostgreSQL-gazda által végzett `EngineCtx::bind_user` műveletkor a regisztrált bejelentkezési puffereket értesíti. A már bejelentkezett munkameneteknek újból hitelesíteniük kell magukat, hogy az új azonosítót megszerezze.
- A felhasználói szám a bejelentkezési bejegyzésekkel együtt a TiKV-ban tárolódik. Jelenleg a kötéshez Rust-interfész hívása szükséges. A szabályok és a felhasználási volumen a `hivk` vagy a `valkey-cli` segítségével érhető el.
