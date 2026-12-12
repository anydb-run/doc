# anydb_cli

Az `anydb` az anydb egységes parancssori belépési pontja: egyszerre tiszta Rust nyelven megvalósított, interaktív PostgreSQL v3-kliens, valamint a bérlők, adatbázisok, szerepkörök, replikáció és számlázás egységes üzemeltetési eszköze. A bináris neve `anydb`, a crate neve `anydb_cli`; szándékosan nem függ az `app/embed`-től, így az embedded motorral párhuzamosan is összeállítható.

A protokollréteg közvetlenül újrahasználja a [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) keretezés- és TLS-közvetítési mechanizmusát, valamint a [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) indítási csomagját, a SCRAM-SHA-256-ot, továbbá a `RowDescription` és `DataRow` kódolását-dekódolását. A keyspace és az ellenőrzési parancsok a PD HTTP API v2-n keresztül érhetők el, így nem szükséges elindítani a TiKV-kliens futtatókörnyezetét.

## Főbb jellemzők

- Az egymagos `hio` futtatókörnyezetben a kapcsolatok, a TLS és a PD HTTP-kérések mind az aktuális magon belül zajlanak, nincs szálak közötti állapotmegosztás.
- A `clap_args` felelős a parancssor elemzéséért, és támogatja az automatikus `--version` / `--help` megjelenítését; minden alparancsnak külön súgóoldala van.
- A `serde_nt` betölti a NestedText-konfigurációt; a prioritási sorrend rögzített: parancssor > környezeti változó > `.nt` > alapértelmezett érték.
- A hitelesítés támogatja a cleartext, az MD5 és a SCRAM-SHA-256 (RFC 5802 / 7677) módszereket.
- Az `--sslmode disable|allow|prefer|require|verify-ca|verify-full` és az `--no-tls` vezérli a közlekedésbiztonságot; az `--no-tls` rendelkezik a legmagasabb prioritással.
- Az eredmények egységesen rendezett táblázatként, CSV-ként vagy JSON-ként kerülnek kiadásra; a JSON-ban az egész számok, a lebegőpontos számok és a logikai értékek megőrzik eredeti típusukat, a többit karakterláncként adják ki.
- Ha a szerver `42501` kódot ad vissza, a folyamat nem nulla kilépési kóddal zárul, és kezelhető HINT-jezt jelenít meg.

## Összeállítás és futtatás

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Közvetlenül is futtatható:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globális opciók

| Opció | Leírás |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd címe, alapértelmezés: `127.0.0.1` |
| `--port <PORT>` | Port, alapértelmezés: `5432` |
| `--user <USER>` | Bejelentkezési szerepkör; megadható `role@tenant` formában is |
| `--password <PASSWORD>` | Jelszó; ha nincs megadva, a `PGPASSWORD`-t olvassa be |
| `--database <DATABASE>` | Céladatbázis |
| `--tenant <TENANT>` | Munkamenet-bérlő; elsőbbséget élvez a `role@tenant` bérlőjével szemben |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-előtag, alapértelmezés: `anydb` |
| `--pd <PD>` | PD HTTP-cím, alapértelmezés: `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Kényszeresen tisztaszöveges, az `sslmode` figyelmen kívül hagyásával |
| `--format <FORMAT>` | `table`, `json`, `csv`, alapértelmezés: `table` |
| `--config <PATH>` | `.nt` konfigurációs fájl betöltése |

A kifejezetten megadott `--keyspace-prefix` értéket indítási paraméterként, `keyspace` néven továbbítja az anydbd számára, és az `keyspace` / `doctor` alparancsok is használhatják a PD API v2 eléréséhez.

A bejelentkezési útválasztás összhangban van a `pg/server`-rel:

1. A `--tenant` értéke az `tenant` indítási paraméterrel és az `options=-c tenant=...` beállítással kerül továbbításra.
2. A `--user role@tenant` közvetlenül a szervernek adja át az összetett szerepkörnevet annak értelmezésére.
3. A TLS SNI-hez a `--host` értéke szolgál; ha a tanúsítványt a `<tenant>.domain` konvenció szerint felülírják, a szerver a legbalra eső címerészt használja a bérlő azonosítására.

## Konfigurációs fájl

NestedText-konfigurációs példa:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

A `default_tenant_timeout` csak akkor szolgál `statement_timeout`-ként tartalékérték, ha a `tenant create` / `tenant set-timeout` parancsnál kifejezetten nem adnak meg időtúllépési paramétert. A CLI nem vezet be globális merev felső határt; a végső korlátot a bérlő, az adatbázis, a szerepkör és a munkamenet négy szintjéről vett nem nulla értékek közül a legkisebb határozza meg.

## Alparancsok

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

A `-c` többször is megadható. Interaktív módban a `;` zárja a nyilatkozatokat, a `\q`, `quit` vagy `exit` pedig kilépést eredményez. A `RowDescription` és `DataRow` közvetlenül a protokollréteg által kerül feldolgozásra; a táblázatos mód összegyűjti a sorokat az oszlopszélességek kiszámításához, a CSV- és JSON-kimenetnél is támogatott.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

A `load` alapértelmezés szerint csak betölt; ha a cél nem létezik, az `--auto-create` hozzáadásával `POST /pd/api/v2/keyspaces` kérést hajt végre. Ha az állapot nem `ENABLED`, a `state` nem nulla kilépési kódot ad vissza.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

A `tenant use` az aktuális munkamenetben végrehajtja a `SET anydb.tenant` parancsot, de a folyamat kilépése után az érték nem marad meg; a további parancsoknál kifejezetten adja meg a `--tenant acme` opciót.

Az időtúllépési paraméterek támogatják a `ms`, `s`, `m`, `h` és `d` utótagokat, és `CREATE TENANT ... WITH (...)` vagy `ALTER TENANT ... SET (...)` utasításokat generálnak.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ha a `SET` meghaladja az aktuális bérlő felső határát, vagy a bérlőn belüli felső határt `0`-ra állítja, a szerver `42501` kódot ad vissza; a CLI változatlanul jeleníti meg, és arra kéri a felhasználót, hogy csökkentse az értéket, vagy vegye fel a kapcsolatot a `TenantAdmin`-nal. A `RESET` visszaadja az alsóbb szinteknek a bérlő felső határának öröklését.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

A szerepkörök a `SYS_META_ROLE` táblában (fizikai tábla 14) tárolódnak, és bérlőnként vannak elkülönítve; az azonos nevű szerepkörök a többi bérlő számára nem láthatók. A `--conn-limit` és az időtúllépési korlátok szintén alá vannak vetve a bérlő által megszabott felső határoknak.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

A `verify-sync` az `ORDER BY <pk>` alapján végez kulcsalapú lapozást (`WHERE (pk...) > (last_pk...)`), soronként folyamatosan kiszámítja a 256 bites determinisztikus XOF-üzenetkód-összeget (`ihash`), memóriaigénye O(1). Minden blokkban összehasonlítja a sorok számát és az üzenetkód-összeget; az első eltérésnél kiírja az ellenőrzött sorok számát, és nullától eltérő kilépési kóddal tér vissza. A `--sslmode` / `--no-tls` mindkét végpontra együttesen érvényes.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Csakolvasásos lekérdezések: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` és `pg_billing_usage_daily`. Ha az `export` globális formátuma `table`, automatikusan CSV-re vált; JSON exportáláshoz a `--format json` opció használható.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sorrendben ellenőrzi a PD-verziót, az API v2 keyspace-állapotát, a régiók számát, a tárolók listáját (a `slow_score` értéket is beleértve, ha a PD biztosítja), valamint a PostgreSQL-port sima szöveges elérhetőségét és az `SSLRequest` választ. Ha a PD, a TiKV (régiók száma vagy tárolóállapota) vagy a PostgreSQL vizsgálata sikertelen, illetve ha a keyspace hiányzik vagy nincs engedélyezve, egy tároló offline vagy tombolt állapotban van, vagy a `slow_score` értéke meghaladja az 1-et, nullától eltérő kilépési kód kerül visszaadásra; a teljes diagnosztikai eredmény továbbra is kiírásra kerül.

## TLS-magyarázat

- `disable`: Csak sima szöveges `StartupMessage` kerül küldésre.
- `allow`: Először sima szöveges `StartupMessage` kerül küldésre; ha a szerver elutasítja (pl. `28000` hibakóddal), újracsatlakozás után az `SSLRequest` segítségével TLS-re vált. A libpq viselkedésével megegyezik.
- `prefer`: Először `SSLRequest` kerül küldésre; ha a szerver elfogadja, TLS-re vált, elutasítás vagy TLS-alku-sikertelenség esetén pedig visszatér a sima szöveghez.
- `require`: TLS-re váltás kötelező, a tanúsítvány ellenőrzése nélkül (a libpq jelentéstartalmával összhangban).
- `verify-ca`: A tanúsítványlánc ellenőrzése, a gazdanév ellenőrzése nélkül; `verify-full`: A tanúsítványlánc és a gazdanév együttes ellenőrzése. A gyökértanúsítványok betöltésekor elsődleges az `SSL_CERT_FILE`; ha ez nincs megadva, sorra ellenőrizhetők a rendszeres bundle-útvonalak (Debian, RHEL, Alpine stb.), végül az `SSL_CERT_DIR` könyvtárra esik a háttérbe.

## Ismert korlátok

- A `repl slot-status` a `pg_replication_slots` eredeti LSN-értékét adja vissza; a `pgoutput` végpontok közötti késleltetéséhez és a TiKV `ResolvedTs` értékéhez közvetlen kapcsolat szükséges a TiKV/CDC futtatókörnyezethez, amelyet ez a CLI nem hoz létre.
- A `doctor` tájékoztatást ad a PD-ről, a keyspace-ről, a régiók összszámáról, a tárolók állapotáról (a PD által közzétett `slow_score` értéket is beleértve) és a PG-port elérhetőségéről; az egyes táblák régióeloszlásához és forró pontjainak azonosításához további PD-statisztikai interfészek szükségesek.

## Tesztelés

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

A tesztek lefedettsége:

- `clap_args` elemzése, `serde_nt` konfigurációs prioritásai, `--sslmode` / `--no-tls` és `role@tenant` célformázása.
- SQL-generálás, időtartam-értelmezés, JSON/CSV-formázás és a hash-blokkolás logikája.
- `pg/net` figyelővel épített könnyű mock PG Wire-válaszoló: sima szöveges és SCRAM-SHA-256 hitelesítés, `shell -c`, `billing current` és `tenant create` DDL szó szerinti ellenőrzése, valamint a `42501` áttovábbítása.
- `sslmode=allow` esetén a sima szöveges kapcsolatot `28000` hiba miatti elutasítása után újracsatlakozás és TLS-re váltás következik be; a `hash_page` hiba esetén a kapcsolat továbbra is újrahasználható.
- PD- és PG-végpontok szimulálása annak ellenőrzésére, hogy offline vagy nagy terhelésű tároló, hiányzó régiószám, illetve elutasított kötelező TLS esetén a `doctor` nullától eltérő kilépési kódot ad vissza.
