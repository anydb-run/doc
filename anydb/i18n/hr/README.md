# AnyDB

AnyDB je distribuirana, višeprotokolna baza podataka potpuno napisana u jeziku Rust. Temeljena na pohrani ključ–vrijednost [TiKV](https://github.com/tikv/tikv) i bezbravnom raspoređivanju po jezgrama, trenutačno kao glavnu liniju nudi PostgreSQL (PG) i Valkey (Redis), uz kontinuirano jačanje zajedničke osnove za organizaciju, katalog, transakcije, indekse i prikupljanje smeća. Implementacije i testovi za MariaDB (MySQL) i Oracle (IvorySQL) zadržani su, ali su zadano onemogućeni te premješteni na plan razvoja.

Objedinjuje više protokola na jedinstvenoj distribuiranoj pohrani, višestukom zakupu i temelju za mjerenje potrošnje, čime se ukida potreba za održavanjem zasebnih klastera za različite mehanizme. Također podržava glatko horizontalno skaliranje do desetaka milijuna te može podnijeti milijune neaktivnih veza.

Osim rada kao samostalna primarna baza podataka, AnyDB se može izravno dodati kao replika postojeće primarne baze PostgreSQL (PG) ili Valkey (Redis) radi izvanmjestnog sigurnosnog kopiranja, rasterećenja analitike samo za čitanje i inkrementalne migracije. Iste mogućnosti za MariaDB i Oracle ostaju na planu razvoja.

## Podrška protokola

PostgreSQL i Valkey zadano su omogućeni na poslužitelju i mogu se selektivno ukloniti pomoću Cargoovih zastavica značajki. MariaDB i Oracle nisu dio zadanog skupa značajki te zahtijevaju izričito uključivanje. Svaki protokol sluša na zasebnom priključku i izolira vlastiti Keyspace pomoću konfigurabilnog prefiksa, što jednom TiKV klasteru omogućuje hostiranje više instanci AnyDB-a bez međusobnog ometanja.

| Protokol | Zadani priključak | Zastavica značajke | Zadano stanje | Područje kompatibilnosti i replikacije |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Omogućen | Protokol PostgreSQLa 19 i dvosmjerna logička replikacija putem `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Omogućen | Protokol Valkeyja 9.2 (zadano RESP2, uz nadogradnju na RESP3 putem `HELLO 3`), Lua 5.1/Funkcije (zadano RESP2, uz omogućivanje RESP3 putem `setresp(3)`) te `PSYNC2`/AOF replikacija |
| MariaDB(MySQL) | `3306` | `mariadb` | Onemogućen, plan razvoja | Protokol MariaDBa 11.8 i dvosmjerna Binlog replikacija |
| Oracle(IvorySQL) | `1521` | `oracle` | Onemogućen, plan razvoja | Semantika zasnovana na [IvorySQL-u](https://github.com/IvorySQL/IvorySQL), protokolu TNS i logičkim tokovima promjena |

End-to-end regresijski testovi koji obuhvaćaju kompatibilnost osnovnih radnih postupaka s aplikacijama otvorenog koda i alatima za upravljanje dostupni su u [compat](https://atomgit.com/anydb/compat).

## Replike i izvanmjestno sigurnosno kopiranje

Uzimanjem izvornog replikacijskog toka svakog protokola, AnyDB može sinkronizirati podatke kao replika bez izmjene postojećih primarnih baza podataka ili aplikacijskog koda:

- Sigurnosno kopiranje za oporavak nakon katastrofe izvan lokacije: pretplatite se na promjene iz primarne baze podataka u drugom podatkovnom centru i centralizirano ih pohranite u istom TiKV klasteru.
- Rasterećenje za isključivo čitanje i izvještavanje: obradujte upite za poslovanje koji se samo čitaju, statističke izvoze i povlačenje sigurnosnih kopija kako biste smanjili opterećenje izvorne primarne baze podataka.
- Sprječavanje dvosmjernih petlji i fazni prijelaz: upotrijebite identifikatore podrijetla transakcija za sprječavanje replikacijskih petlji, uz podršku za usporedbu dvostrukog upisa i probe prijelaza tijekom migracije.

## Višestruka zakupa i upravljanje

- Izolacija organizacija i baza podataka: podržava `u64` identifikatore organizacija i `u64` identifikatore baza podataka. Neaktivna organizacija troši samo oko 1 KB metapodataka i ne dodjeljuje joj se namjenski procesi ni prazne regije.
- Planiranje veza i dehidracija: implementira vezanje na pojedinačnu jezgru i mrežne petlje događaja bez zaključavanja koristeći [hio](https://crates.io/crates/hio). Stanje neaktivnih veza može se dehidrirati i privremeno spremiti kako bi se kontrolirala minimalna razina memorije.
- Upravljanje vremenskim ograničenjima na četiri razine: najmanja nenulta vrijednost među razinama organizacije, baze podataka, korisnika i sesije koristi se kao vremensko ograničenje, što pruža ujednačena ograničenja za spore upite i dugotrajne transakcije.
- Mjerenje uporabe i raspodjela troškova: pruža statistike u stvarnom vremenu o čitanjima i zapisima, računalnoj snazi i uporabi pohrane po organizaciji, bazi podataka i korisniku, što olakšava izgradnju sustava naplate za više organizacija.

## Kontejneri golemih razmjera i razdvajanje kineskih riječi

- Pohrana za stotine milijuna kontejnera: kontejneri Hash, Set, ZSet, List, Stream i Bitmap u Valkeyju (Redisu) dijele se na verzionirane podključeve i pohranjuju u TiKV-u. Veliki kontejneri brišu se preklopmom verzija u kombinaciji s asinkronim pozadinskim čišćenjem, dok se buđenja za blokirajuće redove pokreću strujama promjena i obavijestima između jezgara.
- Razdvajanje kineskih riječi i pretraživanje punog teksta: SQL pretraživanje punog teksta i Valkey Search koriste [mcut](https://crates.io/crates/mcut) za razdvajanje kineskih riječi te [lexf](https://crates.io/crates/lexf) za normalizaciju oblika riječi radi izrade invertnih indeksa.

## Plan razvoja: MariaDB i Oracle

Opseg isporuke vidljiv korisniku za ovu fazu obuhvaća PostgreSQL, Valkey i zajedničku osnovu. Protokoli, dijalekti, sustavni prikazi, replikacija i sklopovi za kompatibilnost za MariaDB i Oracle ostaju u spremištu i sustavu kontrole regresije, ali nisu dio zadane distribucije:

- Zadane značajke Cargoa za `app/srv` i `app/embed` sadržavaju samo `pg`, `valkey`, `builtin_all` i `pg_abi`; izgradnja MariaDB-a ili Oraclea zahtijeva izričitu značajku `mariadb` ili `oracle`.
- Konfiguracije kontejnera i lokalnog razvoja zadano postavljaju `mariadb.enabled` i `oracle.enabled` na `false`; namjenske integracijske konfiguracije mogu ih ponovno uključiti.
- Njihove kartice zadaća nalaze se u `issue/next/`, razvrstane prema sklopu kompatibilnosti, administraciji, replikaciji, aplikacijama iz ekosustava i performansama. Trenutačna glavna grana ne raspoređuje paralelne tokove za njih.
- `./test.sh` i `./sh/clippy.sh` i dalje koriste `--all-features`, pa postojeći testovi za oba mehanizma ostaju kontrolni mehanizam protiv regresije, a ne trenutačna meta za prihvaćanje.

Ponovno uključivanje zahtijeva ispraznjenje odgođenih zadataka prioriteta P0/P1 za PostgreSQL, Valkey i zajedničku osnovu, osiguranje najmanje jednog reproducibilnog puta prihvaćanja u stvarnoj aplikaciji te potvrdu da ponovno ne preuzimaju zajedničke izvršne ili protokolarne putanje.

## Struktura modula

| Direktorij | Odgovornosti |
| --- | --- |
| `core/` | Tipovi neovisni o protokolu, aritmetičko kodiranje, serializacija tupla i vektorizirana evaluacija izraza |
| `codec/` | Alati za binarno kodiranje i generiranje koda |
| `kv/` | Transportni sloj TiKV gRPC-a, upravljanje protokom, rukovatelji Keyspacea i koordinacija transakcija |
| `engine/` | Metapodaci kataloga, AutoID, indeksi, transakcijsko pohranjivanje, online DDL, particioniranje i pretraživanje punog teksta |
| `pg/` | Žičani protokol PostgreSQLa, mrežni ulaz, SPI, logička replikacija i poslužitelj |
| `sql/` | Parsiranje SQL-a, optimizator, generiranje planova izvršenja, sustavni prikazi, proceduralni jezici i okidači |
| `plugin/` | Ugrađeni dodaci za proširenja i adapteri za kompatibilnost s PG C ABI-jem |
| `app/` | Ugrađeno vrijeme izvršavanja, servisni demon i alati za naredbeni redak |
| `tests/` | Ocjene temeljne kompatibilnosti i testni slučajevi za provjeru od početka do kraja |

## Brzi početak s kontejnerima

Klonirajte zasebno [spremište za implementaciju kontejnera AnyDB](https://github.com/anydb-run/docker) kako biste jednim klikom pokrenuli demonstracijski klaster ili lokalno razvojno okruženje s ugrađenom konzolom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalni ključni klaster (trajno pohranjivanje podataka montirano na ./data/pd i ./data/tikv)
./up.js

# Ili pokrenite lokalno razvojno okruženje jednim klikom s pgAdmin 4 bez lozinke i konzolom phpMyAdmin
./dev.js
```

Za mreže u kontinentalnoj Kini možete umjesto toga upotrijebiti AtomGit URL `https://atomgit.com/anydb/docker.git`; za više informacija o mogućnostima konfiguracije i parametrima pogledajte [docker](https://atomgit.com/anydb/docker).

## Izrada i pokretanje

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Datoteke konfiguracije koriste format [NestedText](https://nestedtext.org/) i parsira ih [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: naziv Keyspacea za API v2.
- `auto_create_keyspace`: označava treba li PD automatski izraditi Keyspace ako ne postoji.
- `worker_core_cnt`: broj radnih jezgri. Za CDC i GC automatski se dodjeljuje još jedna infrastrukturna jezgra.
- `plain_listen`: adresa za preslušavanje nešifriranih usluga.
- `admin_listen`: adresa za preslušavanje sučelja za upravljanje i metrike praćenja.
- `default_org_timeout`: zadani predložak vremenskog ograničenja za novostvorene organizacije, u milisekundama (`0` znači da nema ograničenja).
- `tls_mode`: način sigurnosti prijenosa; podržani su `disabled`, `allow` i `require`.
- `tikv.pd_endpoint_li`: popis adresa čvorova PD-a odvojenih zarezima.

Za testiranja opterećenja i usporedne rezultate pogledajte [bench](https://atomgit.com/anydb/bench).
