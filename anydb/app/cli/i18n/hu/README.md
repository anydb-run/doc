# anydb_cli

Az `anydb` az anydb egységes parancssori belépési pontja: egyszerre PostgreSQL v3-hoz készült tiszta Rust interaktív kliens, és szervezetek, adatbázisok, szerepkörök, replikáció és számlázás területén átfogó üzemeltető eszköz. A bináris neve `anydb`, a crate neve `anydb_cli`, és szándékosan elkerüli az `app/embed` függőséget, hogy párhuzamosan lehessen fordítani a beágyazott motorral.

A protokollréteg közvetlenül újrahasznosítja a [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) keretformátumát és TLS-kapcsolatát, valamint a [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) indulási csomagját, a SCRAM-SHA-256-ot, valamint a `RowDescription` és `DataRow` kódolását/dekódolását. A keyspace és egészségellenőrzési parancsok a PD HTTP API v2-en keresztül érhetők el, TiKV-kliens futtató környezet indítása nélkül.

## Funkciók

- Egymagos `hio` futtató környezetben a kapcsolatok, a TLS és a PD HTTP kérések mind a jelenlegi magon kerülnek feldolgozásra, és a szálak között nem osztoznak állapoton.
- A `clap_args` felel a parancssori elemzésért, és automatikusan biztosítja a `--version` / `--help` opciókat; minden alcsoportnak saját súgóoldala van.
- A `serde_nt` a NestedText konfiguráció beolvasására szolgál; a prioritás rögzített: parancssor > környezeti változó > `.nt` fájl > alapérték.
- A hitelesítés szöveges jelszót, MD5-öt és SCRAM-SHA-256-ot (RFC 5802 / 7677) támogat.
- A `--sslmode disable|allow|prefer|require|verify-ca|verify-full` és a `--no-tls` a tranzferbiztonság irányítására szolgál; a `--no-tls` prioritása a legmagasabb.
- Az eredményt egyenletes táblázatban, CSV-ben vagy JSON-ban adja ki; JSON-ban az egész számok, lebegőpontos számok és logikai értékek megőrzik natív típusukat, az összes többi érték szövként jelenik meg.
- Amikor a szerver `42501`-t ad vissza, a folyamat nem nulla kilépési kóddal fejezi be, és cselekvési javaslattal ellátott HINT üzenetet nyomtat ki.

## Összeállítás és futtatás

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Közvetlenül is lefuttathatja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globális opciók

| Opció | Leírás |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd cím, alapértelmezett: `127.0.0.1` |
| `--port <PORT>` | Port, alapértelmezett: `5432` |
| `--user <USER>` | Bejelentkezési szerepkör, `role@org` formában is megadható |
| `--password <PASSWORD>` | Jelszó; ha nincs megadva, a `PGPASSWORD` értéke kerül beolvasásra |
| `--database <DATABASE>` | Céladatbázis |
| `--org <ORG>` | Munkamenet szervezete; prioritása magasabb, mint a `role@org` szervezeteé |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace előtagja, alapértelmeztett: `anydb` |
| `--pd <PD>` | PD HTTP-cím, alapértelmezett: `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Szöveges (plaintext) tranzfer kényszerítése, az `sslmode` figyelmen kívül hagyásával |
| `--format <FORMAT>` | `table`, `json`, `csv`; alapértelmeztett: `table` |
| `--config <PATH>` | Egy `.nt` konfigurációs fájlt olvas be |

Az explicit módon megadott `--keyspace-prefix` `keyspace` indulási paraméereként kerül továbbításra az anydbd felé, és egyben a `keyspace` / `doctor` alcsoportok számára is szolgál a PD API v2 eléréséhez.

A bejelentkezési útválasztás megegyezik a `pg/server`-ével:

1. Az `--org` az `org` indulási paramétern és az `options=-c org=...` mezőn keresztül kerül továbbítva.
2. A `--user role@org` az összetett szerepnévet közvetlenül a szerverhez továbbítja az értelmezés céljából.
3. A TLS SNI a `--host`-ot használja; ha a tanúsítvány a `<org>.domain` konvenciót fedi le, a szerver a legbaloldali címkéből olvassa ki az org-ot.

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

A `default_org_timeout` csak akkor szolgál a `statement_timeout` mentési értékéül, ha az `org create` / `org set-timeout` nem ad meg explicit time-out paramétert. A CLI nem állít be globális merev felső korlátot; a ténylegesen érvényes korlát az org, adatbázis, szerepkör és munkamenet szintek közül a legalacsonyabb nem nulla érték.

## Alparancsok

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

A `-c` ismételhető. Interaktív módban az utasítások `;`-vel zárulnak, a `\q`, `quit` vagy `exit` befejezi a munkamenetet. A `RowDescription`-t és a `DataRow`-t a protokollréteg közvetlenül értelmezi; a táblázatos mód a sorokat összegyűjti az oszlopszélességek kiszámításához; a CSV / JSON formátumok szintén támogatottak.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

A `load` alapértelmezés szerint csak betöltési műveletet hajt végre; ha a keyspace nem létezik, a `--auto-create` opció hozzáadása `POST /pd/api/v2/keyspaces` kérést küld. Ha az állapot nem `ENABLED`, a `state` nem nulla kilépési kódot ad vissza.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Az `org use` a jelenlegi munkamenetben végrehajtja a `SET anydb.org`-ot, de ez a beállítás a folyamat kilépése után nem marad meg; a következő parancsoknak explicit módon `--org acme`-t kell továbbítaniuk.

A time-out paraméter `ms`, `s`, `m`, `h` és `d` utótagokat támogat, és `CREATE ORG ... WITH (...)` vagy `ALTER ORG ... SET (...)` utasításokat generál.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ha a `SET` meghaladja a jelenlegi szervezeti felső korlátot, vagy a szervezeten belüli felső korlátot `0`-ra állítják, a szerver `42501`-t ad vissza; a CLI változatlanul megjeleníti ezt a hibát, és javasolja, hogy csökkessék az értéket, vagy lépjenek kapcsolatba az `OrgAdmin`-nal. A `RESET` újra örökölteti a szervezeti felső korlátot az alsó szintekre.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

A szerepkörök a `SYS_META_ROLE`-ban (fizikai tábla 14) tárolódnak, szervezeti izolációval; azonos nevű szerepkör más szervezetben nem látható. A `--conn-limit` és a time-out felső korlát szintén a szervezeti felső korlát alá van rendelve.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

A `verify-sync` kulcskészlet-alapú lapozást hajt végre `ORDER BY <pk>` (vagyis `WHERE (pk...) > (last_pk...)`) segítségével, O(1) memóriában soronként folyamatosan számolva 256 bites determinisztikus XOF hash-et (`ihash`). Minden blokknál a sorszámat és a hash-értéket hasonlítja össze; az első eltérés megállapításakor a validált sorok számát jeleníti meg, és nem nulla kilépési kóddal tér vissza. A `--sslmode` / `--no-tls` mindkét végpontra érvényes.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` és `pg_billing_usage_daily` táblákra vonatkozó csak olvasható lekérdezések. Ha a globális formátum `table`, az `export` automatikusan CSV-re lépel vissza; `--format json` használatával JSON formátumban is exportálható.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sorban ellenőrzi a PD-verziót, az API v2 kulcstér-állapotát, a régiók számát, a Store-listát (ha a PD `slow_score`-t is biztosít, azt is ellenőrzi), valamint a PostgreSQL-port sima szövegű csatlakozását és az `SSLRequest` választ. Ha a PD, a TiKV (régiószám vagy Store-állapot) vagy a PostgreSQL próba sikertelen, illetve ha a kulcstér hiányzik vagy letiltott, a Store offline vagy eltemetett, vagy a `slow_score` értéke meghaladja az 1-et, a program nem nulla kilépési kódot ad vissza; a teljes diagnosztikai kimenet azonban továbbra is létrejön.

## TLS-szel kapcsolatos tudnivalók

- `disable`: Kizárólag sima szövegű `StartupMessage` küldése.
- `allow`: Először sima szövegű `StartupMessage` küldése; ha a szerver elutasítja (pl. `28000` kóddal válaszol), újracsatlakozás, majd TLS-re válás `SSLRequest` segítségével. A libpq viselkedésével megegyezik.
- `prefer`: Először `SSLRequest` küldése; ha a szerver elfogadja, TLS-re vál, ha elutasítja vagy a kézfogás sikertelen, sima szövegű csatlakozásra lépel vissza.
- `require`: Kötelező a TLS-re válás, de a tanúsítványokat nem ellenőrzi (a libpq jelentéstartalmával megegyezően).
- `verify-ca`: A tanúsítványlánc ellenőrzése, a gazdanév ellenőrzése nélkül; `verify-full`: A tanúsítványlánc és a gazdanév együttes ellenőrzése. Először az `SSL_CERT_FILE` fájlból olvassa be a gyökértanúsítványt; ha nem található, sorban megpróbálja a rendszer általános tanúsítványcsomagjait (Debian, RHEL, Alpine és egyéb elérési utak), végül az `SSL_CERT_DIR` könyvtárra lépel vissza.

## Ismert korlátozások

- A `repl slot-status` a `pg_replication_slots` táblában szereplő nyers LSN-t ad ki; a `pgoutput` és a TiKV `ResolvedTs` végponttól végpontig terjedő késleltetésének méréséhez közvetlen csatlakozás szükséges a TiKV/CDC futtatókörnyezethez, ezt a CLI azonban nem hozza létre.
- A `doctor` a PD-ről, a kulcstérről, a régiók összszámáról, a Store-egészségről (beleértve a PD által biztosított `slow_score`-t) és a PG-port elérhetőségéről ad jelentést; a táblaszintű régióeloszlás és a forrópont-észlelés további PD-statisztikai interfészeket igényel.

## Tesztek

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Tesztelés lefedettsége:

- `clap_args` elemzés, `serde_nt` konfigurációs prioritás, `--sslmode` / `--no-tls`, valamint `role@org` célformátum.
- SQL-generálás, időtartam-elemzés, JSON/CSV-formázás és hash-alapú blokkosítás logikája.
- A `pg/net` meghallgatóra épülő, könnyű PG Wire szimulált válaszadó: támogatja a sima szövegű és a SCRAM-SHA-256 hitelesítést, a `shell -c` parancsot, a `billing current` lekérdezést, az `org create` DDL-utak közvetítésének ellenőrzését, valamint a `42501` hiba közvetítését.
- `sslmode=allow` esetén a sima szövegű csatlakozás `28000` hibával történő elutasítása után újracsatlakozás és TLS-re válás történik; még `hash_page` hiba esetén is újra felhasználható a csatlakozás.
- PD- és PG-végpontok szimulálása annak ellenőrzésére, hogy a `doctor` nem nulla kilépési kódot ad-e vissza, ha egy Store offline vagy túlterhelt, hiányzik a régiószám, vagy az igényelt TLS-t elutasítják.
