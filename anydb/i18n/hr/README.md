<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hr/mobile.24.svg" width="100%" alt="Kliknite za probu AnyDB distribuirane baze podataka s više protokola" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je distribuirana višeprotočna baza podataka pisana isključivo u jeziku Rust. Temelji se na [TiKV](https://github.com/tikv/tikv) ključu

Ujednuje više protokola na zajedničkoj osnovi distribuirane pohrane, multitenantskog usluživanja i mjerenja potrošnje, bez potrebe za održavanjem odvojenih klastera za različite pokretače. Podržava glatko horizontalno skaliranje do veličine od desetine milijuna te može prihvatiti milijune neaktivnih spoja.

Osim rada kao samostalna primarna baza podataka, AnyDB može se izravno priključiti kao replika postojeće primarne baze PostgreSQL (PG) ili Valkey (Redis) za geo-distribuirano sigurnosno kopiranje, raspodjelu analitičkih upita samo za čitanje te inkrementalno migriranje. Jednake mogućnosti za MariaDB i Oracle još su na putnoj karti.

## Podrška protokola

PostgreSQL i Valkey po zadani ponašanju su omogućeni na poslužiteljskoj strani i mogu se po potrebi odrezati putem Cargo značajki. MariaDB i Oracle nisu dio zadane skupine značajki i moraju se izričito uključiti. Svaki protokol posluje na zasebnom portu, a njegova izdvojena prostornost ključeva izolira se pomaću konfigurabilnog prefiksa, čime jedan TiKV klaster može posluživati više instanci AnyDB bez međusobnog ometanja.

| Protokol | Zadani port | Značajka | Zadano stanje | Kompatibilnost i opseg replikacije |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Omogućeno | Protokol PostgreSQL 19 i dvosmjerna logička replikacija temeljena na `pgoutput`-u |
| Valkey(Redis) | `6379` | `valkey` | Omogućeno | Protokol Valkey 9.2 (zadano RESP2, nadogradnja na RESP3 putem `HELLO 3`), Lua 5.1/funkcije (zadano RESP2, RESP3 se uključuje putem `setresp(3)`) te replikacija `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Onemogućeno, putna karta | Protokol MariaDB 13.2 i dvosmjerna Binlog replikacija |
| Oracle(IvorySQL) | `1521` | `oracle` | Onemogućeno, putna karta | Semantika temeljena na [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokol i logički tok promjena |

Krajište do kraja regresijska testiranja kompatibilnosti s ključnim radnim tijekovima otvorenog softvera i upravljačkih alata, vidi [compat](https://atomgit.com/anydb/compat).

## Replike i geo-distribuirano sigurnosno kopiranje

Primanjem izvornih tokova replikacije pojedinih protokola, AnyDB može sinkronizirati podatke kao replika, bez izmjena postojećih primarnih baza podataka ili aplikacijskog koda:

- Geo-distribuirano sigurnosno kopiranje: pretplata na promjene primarne baze u drugom podatničnom centru i centralizirano trajno spremanje u isti TiKV klaster.
- Raspodjela opterećenja samo za čitanje i izvještavanje: obrada poslovnih upita samo za čitanje, izvoz statistika i preuzimanje sigurnosnih kopija, čime se smanjuje opterećenje izvorne primarne baze.
- Sprječavanje dvosmjernih petlji i fazno prebacivanje: korištenje identifikatora izvora transakcije za sprječavanje petlji replikacije, s podrškom za usporedbu dvostrukog pisanja i vježbe prebacivanja tijekom migracije.

## Multi-tenancy i upravljanje

- Izolacija organizacija i baza podataka: podrška za `u64` identifikatore organizacije i `u64` identifikatore baze podataka. Neaktivna organizacija troši otprilike 1 KB metapodataka, bez dodjeljivanja posvećenih niti ili praznih Regiona.
- Određivanje spoja i dehidratacija stanja: pomoću [hio](https://crates.io/crates/hio) ostvaruje se vezanje po jezgru i bespogodna mrežna event petlja. Stanje neaktivnih spoja može se dehidrirati i suspendirati kako bi se osnovna razina memorije održala u razumnom rasponu.
- Četiri razine upravljanja istekom vremena: najmanja nenulta vrijednost na razinama organizacije, baze podataka, korisnika i sesije koristi se kao gornja granica isteka vremena, čime se postavlja jedinstveno ograničenje za spore upite i duge transakcije.
- Mjerenje potrošnje i raspodjela troškova: praćenje čitanja, pisanja, računarske obrade i pohrane u stvarnom vremenu po organizaciji, bazi podataka i korisniku, za izgradnju sustava naplate za više organizacija.

## Veliki kontejneri i kineska segmentacija

- Pohrana stotina milijuna kontejnera: Hash, Set, ZSet, List, Stream i Bitmap kontejneri u Valkey (Redis) razbijaju se na verzionirane potključeve i spremaju u TiKV. Uklanjanje velikih kontejnera odvija se prebacivanjem verzije uz asinkrono pozadinsko čišćenje, a buđenje blokiranih redova vođeno je iz tokova promjena i međujezgrenih obavijesti.
- Kineska segmentacija i pretraga punog teksta: SQL pretraga punog teksta i Valkey Search koriste [mcut](https://crates.io/crates/mcut) za kinesku segmentaciju te [lexf](https://crates.io/crates/lexf) za leksikalnu normalizaciju radi izgradnje inverznog indeksa.

## Putna karta: MariaDB i Oracle

Obseg isporuke korisnicima u ovoj fazi obuhvaća PostgreSQL, Valkey i zajedničke osnovne komponente. Protokoli, dijalekti, sustavni pogledi, replikacija i skupovi kompatibilnosti za MariaDB i Oracle još su zadržani u skladištu koda i vratima regresijskog testiranja, ali nisu uključeni u zadanu inačicu:

- Zadane Cargo značajke za `app/srv` i `app/embed` obuhvaćaju samo `pg`, `valkey`, `builtin_all` i `pg_abi`; izgradnja MariaDB ili Oracle zahtijeva izričito uključivanje značajke `mariadb` ili `oracle`.
- Kontejnerska i lokalna razvojna konfiguracija zadano postavlja `mariadb.enabled` i `oracle.enabled` na `false`; specijalizirane integracijske konfiguracije ih mogu ponovno uključiti.
- Povezane kartice zadataka nalaze se u direktoriju `issue/next/`, grupirane po kategorijama: skupovi kompatibilnosti, upravljanje, replikacija, ekološke aplikacije i performanse. Trenutna glavna linija još im ne dodjeljuje paralelne razvojne kanale.
- `./test.sh` i `./sh/clippy.sh` i dalje koriste `--all-features`, stoga postojeća testiranja za oba pokretača i dalje služe kao vratila regresijskog testiranja, a ne kao trenutni ciljevi prihvaćanja.

Za ponovno uključivanje najprije je potrebno završiti P0/P1 odgođene zadatke za PostgreSQL, Valkey i zajedničke osnovne komponente, osigurati barem jednu reproducibilnu stvarnu putku prihvaćanja aplikacije te potvrditi da se neće ponovno hvatati zajedničkog izvršitelja ni protokolskih putova.

## Struktura modula

| Katalog | Nadležnost |
| --- | --- |
| `core/` | Tipovi nezavisni od protokola, kriptografija i dekodiranje okvira, aritmetičko kodiranje, serijska izrada trojki, osnovna struktura punog teksta i vektorizirano izračunavanje izraza |
| `net/` | Zajedničke mrežne primitive i sastavljanje slušatelja između protokola |
| `kv/` | TiKV gRPC sloj prijenosa, koprosori, kontrola protoka, ručke prostornosti ključeva i usklađivanje transakcija |
| `engine/` | Metapodaci kataloga, AutoID, indeksi, pohrana transakcija, online DDL, particioniranje, pretraga punog teksta, kataloz organizacija, mjerenje potrošnje i uhvaćanje promjena |
| `sql/` | SQL dijalekti, međureprezentacija, optimizacija planova, izvršavač, virtualni stroj i okidači |
| `db/pg/` | PostgreSQL protokol, parsiranje, vezivanje, mrežni pristup, mehanizam, sustavni prikazi i logička replikacija |
| `db/valkey/` | Valkey protokol, pohrana, poslužitelj, replikacija, redovi, Lua, JSON i pretraživanje |
| `db/mariadb/`、`db/oracle/` | MariaDB i Oracle protokoli te njihove implementacije iz roadmapa |
| `plugin/` | Ugrađeni prošireni moduli i adapteri kompatibilni s PG C ABI-jem |
| `app/` | Ugrađeni runtime, demonski procesi servisa, upravljačko sučelje i alati za naredbeni redak |
| `dev/` | Testni stubovi i razvojno pomoćno vrijeme izvršavanja |
| `tests/` | Testni slučajevi za procjenu temeljne kompatibilnosti i provjere od kraja do kraja |

## Brzi početak s kontejnerima

Klonirajte odvojeno [spremište za kontejnersku implementaciju AnyDB-ja](https://github.com/anydb-run/docker) kako biste jednom naredbom pokrenuli demonstracijski klaster ili lokalno razvojno okruženje s ugrađenom konzolom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalni temeljni klaster (trajna pohrana podataka u ./data/pd i ./data/tikv)
./up.js

# Ili pokretanje kroz lokalno razvojno okruženje jednim korakom, koje uključuje konzole pgAdmin 4 i phpMyAdmin bez lozinke
./dev.js
```

Za mreže u kontinentalnoj Kini možete umjesto toga upotrijebiti AtomGit adresu `https://atomgit.com/anydb/docker.git`; za dodatne informacije o opcijama konfiguracije i parametrima pogledajte [docker](https://atomgit.com/anydb/docker).

## Izgradnja i pokretanje

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Pokretanje testova

U korijenskom direktoriju spremišta pokrenite `./test.sh` kako biste omogućili sve funkcije, izvršili uobičajene testove i saželi neuspjele stavke. Tijekom razvoja upotrijebite `-p` za odabir paketa i `--test` za odabir skupine testova kako biste izbjegli kompajliranje nepovezanih testova. Na kraju možete dodati dio s nazivom testnog slučaja.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testni slučajevi za Valkeyjeva ovlaštenja, naredbe, mrežu, cjevovode i pohranu nalaze se u direktorijima `access`, `command`, `network`, `pipeline` i `storage`. Nove testne slučajeve stavite u odgovarajući direktorij i registrirajte modul u `main.rs`. Testovi kojima je potreban zaseban globalni dodjeljivač moraju se kompajlirati odvojeno.

Upravljačko sučelje ima zaseban radni prostor; pokrenite `./app/admin/test.sh` kako biste provjerili lokalna ovlaštenja te čitanje i zapisivanje podataka o potrošnji. Dodajte `--all` kako biste istodobno provjerili stvarno otvaranje baze, računalne skupine i postupke mjerenja; prije toga morate izgraditi `anydbd`.

### Konfiguracija

Datoteke konfiguracije koriste format [NestedText](https://nestedtext.org/) i parsira ih [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefiks prostora ključeva za API v2, zajednički za sve mehanizme.
- `node_id`: globalno jedinstveni broj računalnog čvora.
- `auto_create_keyspace`: određuje hoće li se PD automatski pobrinuti za izradu prostora ključeva ako on ne postoji.
- `worker_core_cnt`: broj radnih jezgri. Sustav će automatski dodatno dodijeliti jednu infrastrukturnu jezgru za CDC i GC.
- `admin_listen`: adresa osluškivanja upravljačkog sučelja i metrika praćenja.
- `default_org_timeout`: zadani predložak vremenskog ograničenja za novostvorene organizacije, u milisekundama (`0` označava neograničeno vrijeme).
- `tls_mode`: način sigurnog prijenosa; podržani su `disabled`, `allow` i `require`, pri čemu posljednja dva zahtijevaju istodobnu konfiguraciju `tls_cert` i `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: zasebni odjeljci konfiguracije za svaki mehanizam; `enabled` upravlja uključivanjem ili isključivanjem osluškivanja, a `plain_listen` definira adresu za nešifrirano osluškivanje.
- `valkey.inline_value_max_byte`: gornja granica za inline pohranu vrijednosti; vrijednosti koje je premašuju premještaju se u putanju s blokovima.
- `tikv.pd_endpoint_li`: popis adresa PD čvorova odvojenih zarezima.

## Prekompirana objava i izgradnja za više platformi

Svaki put kad se pošalje oznaka `pg-v*`, tijek rada u Linux kontejneru istovremeno izrađuje šest ciljeva za objavu – Linux, macOS i Windows (MSVC) – (`anydb.pg-<os>-<arch>.tar.zst` i `SHA256SUMS.txt`) te ih objavljuje na GitHub Releases.

Lokalna probna izgradnja, provjera i postupak objave jednim klikom:

```bash
# Lokalno križno kompajliranje putem Dockera s provjerom svih ciljeva (zadano se koristi zrcalo iz ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pregled ili izvršavanje objave jednim klikom (ažuriranje VERSION, commit, tag i push na GitHub putem SSH-a)
./dist.js --dry-run
./dist.js
```

Za objašnjenja o slojenim varijablama okruženja (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), planiranom ažuriranju slika i skriptama tijeka rada, pogledajte [Objava za više platformi i kontinuirana integracija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Za rezultate testova opterećenja i usporedbe pogledajte [bench](https://atomgit.com/anydb/bench).
