# anydb_cli

Az `anydb` az anydb egységes parancssori belépési pontja: egyszerre tiszta Rust nyelvű interaktív kliens a PostgreSQL v3-hoz és egy központi üzemeltési eszköz a szervezetek, adatbázisok, szerepkörök, replikáció és számlázás kezelésére. A bináris neve `anydb`, a crate neve `anydb_cli`, és szándékosan nem függ az `app/embed`-től, így az integrált motorral párhuzamosan is összeállítható.

A protokollréteg közvetlenül újrahasználja a [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) keretezését és TLS-közlekedését, valamint a [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) indítási csomagjait, a SCRAM-SHA-256-ot, a `RowDescription`- és a `DataRow`-kódolást/ dekódolást. A keyspace- és egészségellenőrzési parancsok a PD HTTP API v2-n keresztül érhetők el, és nem igényelik a TiKV-kliens futtatókörnyezetének elindítását.

## Funkciók

- Egy magos `hio` futtatókörnyezetben a kapcsolatok, a TLS és a PD HTTP-kérések mind a jelenlegi magon kerülnek feldolgozásra, szálak közötti megosztott állapottal.
- A `clap_args` kezeli a parancssori elemzést, és támogatja az automatikus `--version` / `--help` opciókat; minden alparancsnak saját,dedikált segédoldala van.
- A `serde_nt` olvassa a NestedText konfigurációt; a prioritás sorrend rögzített: parancssor > környezetváltozók > `.nt` > alapértelmezések.
- A hitelesítés támogatja a tiszta szöveget, az MD5-öt és az SCRAM-SHA-256-ot (RFC 5802 / 7677).
- A `--sslmode disable|allow|prefer|require|verify-ca|verify-full` és a `--no-tls` opciók szabályozzák a közlekedési biztonságot; a `--no-tls` rendelkezik a legmagasabb prioritással.
- Az eredményeket egységesen igazított táblázatban, CSV-ben vagy JSON-ban adjuk ki; JSON esetén az egész számok, lebegőpontos számok és logikai értékek megőrzik natív típusukat, míg minden egyéb érték karakterlánc formájában jelenik meg.
- Amikor a szerver `42501`-t ad vissza, a folyamat nem nulla kóddal kilép, és egy cselekvésre ösztönző HINT-üzenetet ír ki.

## Összeállítás és futtatás

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Közvetlenül is futtathatja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globális opciók

| Opció | Leírás |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd cím, alapértelmezett: `127.0.0.1` |
| `--port <PORT>` | Port, alapértelmezett: `5432` |
| `--user <USER>` | Bejelentkezési szerepkör, amely `role@org` formában is megadható |
| `--password <PASSWORD>` | Jelszó; ha nincs megadva, a `PGPASSWORD` változót olvassa be |
| `--database <DATABASE>` | Céladatbázis |
| `--org <ORG>` | Munkameneti szervezet; elsőbbséget élvez a `role@org`-ban szereplő szervezettel szemben |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-előtag, alapértelmezett: `anydb` |
| `--pd <PD>` | PD HTTP-cím, alapértelmezett: `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tiszta szöveg használatára kényszerít, figyelmen kívül hagyva az `sslmode` beállítást |
| `--format <FORMAT>` | `table`, `json`, `csv`; alapértelmezetten `table` |
| `--config <PATH>` | Egy `.nt` konfigurációs fájlt olvas be |

A kifejezetten megadott `--keyspace-prefix`-et az anydbd a `keyspace` indítási paraméterként kapja meg, és a `keyspace` / `doctor` alparancsok egyidejűleg használják a PD API v2 eléréséhez.

A bejelentkezési útvonalválasztás összhangban áll a `pg/server`-rel:

1. Az `--org` az `org` indítási paraméteren és az `options=-c org=...` beállításon keresztül kerül továbbításra.
2. Az `--user role@org` a összetett szerepnév közvetlenül a kiszolgálóhoz kerül továbbításra a feloldás érdekében.
3. A TLS SNI a `--host`-ot használja; ha egy tanúsítvány felülírja a `<org>.domain` konvenciót, a kiszolgáló a legbaloldali címkéből határozza meg az org-ot.

## Konfigurációs fájlok

NestedText-konfigurációs példa:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

A `default_org_timeout` csak akkor szolgál `statement_timeout` tartalék értéként, ha az `org create` / `org set-timeout` parancsokban nincs kifejezetten megadott időtúllépési paraméter. A parancssori eszköz nem állít globális abszolút felső határt; a hatékony korlát az org, adatbázis, szerep és munkamenet rétegekben szereplő nem nulla értékek közül a legkisebb.

## Alparancsok

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

A `-c` többször is megadható. Interaktív módban az utasítások `;` karakterrel zárulnak, a `\q`, `quit` vagy `exit` parancs pedig befejezi a munkamenetet. A `RowDescription` és a `DataRow` közvetlenül a protokollréteg által kerül feldolgozásra; a táblázatos mód összegyűjti a sorokat az oszlopszelesség kiszámításához; a CSV / JSON formátumok szintén támogatottak.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

A `load` alapértelmezés szerint csak betöltést végez; ha a keyspace nem létezik, adja hozzá a `--auto-create` kapcsolót egy `POST /pd/api/v2/keyspaces` kérés elküldéséhez. A `state` nem nulla kilépési kódot ad vissza, ha az állapot nem `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Az `org use` a `SET anydb.org` utasítást hajtja végre a jelenlegi munkamenetben, és a folyamat befejezése után nem marad meg; a későbbi parancsoknál kifejezetten meg kell adni a `--org acme` kapcsolót.

Az időkorlát-paraméterek az `ms`, `s`, `m`, `h` és `d` utótagokat támogatják, `CREATE ORG ... WITH (...)` vagy `ALTER ORG ... SET (...)` utasítás generálásával.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Amikor a `SET` meghaladja a jelenlegi org-korlátot, vagy egy org-on belüli korlátot `0`-ra állít, a szerver `42501` hibakódot ad vissza; a CLI változatlanul jeleníti meg, és javasolja az érték csökkentését vagy az `OrgAdmin` megkeresését. A `RESET` hatására az alsó réteg újra örököli az org-korlátot.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

A szerepeket a `SYS_META_ROLE` táblában (fizikai tábla 14) tárolják, org-onként elkülönítve; az azonos nevű szerep más org-okban láthatatlan. A `--conn-limit` és az időkorlát-felső határok szintén az org felső határa által korlátozottak.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

A `verify-sync` kulcskészlet-alapú lapozást végez `ORDER BY <pk>` révén (`WHERE (pk...) > (last_pk...)`), 256 bites determinisztikus XOF-összeget (`ihash`) számolva soronként streaming-módban, O(1) memóriával. Minden blokknál összehasonlítja a sorok számát és az összegt; az első eltérés esetén kiírja az ellenőrzött sorok számát, és nem nulla kilépési kódot ad vissza. A `--sslmode` / `--no-tls` mindkét végpontra egyidejűleg érvényes.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Csak-olvasású lekérdezések a `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` és `pg_billing_usage_daily` nézetekre. Az `export` automatikusan CSV-re tér vissza, ha a globális formátum `table`; JSON formátumban történő exportáláshoz a `--format json` opciót használja.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sorrendben ellenőrzi a PD verzióját, az API v2 keyspace-állapotát, a régiók számát, a tárolók listáját (beleértve a `slow_score` értékét is, ha a PD biztosítja), valamint a tisztaszöveges csatlakozást és az `SSLRequest` válaszát a PostgreSQL-porton. Nem nulla kilépési kódot ad vissza, ha a PD, a TiKV (régiók száma vagy tárolóállapot) vagy a PostgreSQL-tesztek sikertelenek, illetve ha egy keyspace hiányzik vagy letiltott, egy tároló offline vagy eltávolításra került, vagy a `slow_score` meghaladja az 1-et; a teljes diagnosztikai kimenet ilyenkor is megjelenik.

## TLS-megjegyzések

- `disable`: Kizárólag tisztaszöveges `StartupMessage`-t küld.
- `allow`: Először tisztaszöveges `StartupMessage`-t küld; ha a szerver elutasítja (pl. `28000` hibakóddal), újra csatlakozik, majd `SSLRequest` segítségével TLS-re vált. A libpq viselkedésével összhangban.
- `prefer`: Először `SSLRequest`-et küld; ha a szerver elfogadja, TLS-re vált, ha elutasítja, vagy a kézfogás sikertelen, tisztaszöveges kapcsolatra áll vissza.
- `require`: A TLS-re váltás kötelező, a tanúsítványt azonban nem ellenőrzi (a libpq szemantikájával összhangban).
- `verify-ca`: A tanúsítványláncot ellenőrzi, a gazdanévét azonban nem; `verify-full`: mind a láncot, mind a gazdanévét ellenőrzi. A gyökér-tanúsítványt először az `SSL_CERT_FILE` environment-változóból olvassa be; ha ez nem elérhető, sorra vizsgálja a rendszeres tanúsítványtárolókat (Debian, RHEL, Alpine és egyéb elérési utak), végül pedig az `SSL_CERT_DIR` könyvtárra tér vissza.

## Ismert korlátozások

- A `repl slot-status` a `pg_replication_slots` nyers LSN-értékét adja vissza; a `pgoutput` és a TiKV `ResolvedTs` végponttól végpontig terjedő késleltetésének meghatározásához közvetlen kapcsolat szükséges a TiKV/CDC futtatókörnyezethez, amelyet ez a CLI nem létesít.
- A `doctor` jelentést készít a PD-ről, a keyspace-ekről, a régiók összlétszámáról, a tárolók állapotáról (beleértve a PD által közölt `slow_score` értékét is), valamint a PG-port elérhetőségéről; az egyes táblák régióeloszlásához és a forrópontok észleléséhez további PD-statisztikai interfészek szükségesek.

## Tesztek

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Tesztfedés:

- `clap_args`-feldolgozás, `serde_nt` konfigurációs prioritás, `--sslmode` / `--no-tls`, valamint a `role@org` célformázás.
- SQL-generálás, időtartam-feldolgozás, JSON/CSV-formázás és hash-kockás felosztás logikája.
- Egy könnyű, `pg/net`-hallgatóra épülő mock PG Wire-válaszadó: tisztaszöveges és SCRAM-SHA-256 hitelesítés, `shell -c`, `billing current`, `org create` DDL-átvezetés-ellenőrzés, valamint `42501` átjátszás.
- `sslmode=allow` esetén tisztaszöveges kapcsolat elutasítása után `28000` hibakóddal újra csatlakozik, majd TLS-re vált; a kapcsolat egy `hash_page` hiba után is újra felhasználható marad.
- Szimulálja a PD- és PG-végpontokat annak ellenőrzésére, hogy a `doctor` nem nulla kilépési kódot ad-e vissza, amikor egy Store offline vagy túlterhelt, a régiók száma hiányzik, vagy elutasítják a szükséges TLS-t.
