<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/mobile.24.svg" width="100%" alt="Kliknite za poskusno uporabo AnyDB, večprotokolske distribuirane baze podatkov" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je večprotokolna baza podatkov, v celoti napisana v jeziku Rust, zgrajena na enotnem vmesniku za ključno-vrednostno shranjevanje, enojedrni deljeni pogonski okolju brez zaklepanja in lokalnem gostem shrambenem gonilniku.

Več protokolov združuje na skupni podlagi enotnega shrambenega gonilnika, večnajemniškega upravljanja in merjenja porabe, zato ni treba vzdrževati ločenih instanc za različne gonilnike. Podpira gladko razširjanje ter dehidracijo in zaustavitev milijonov prostih povezav.

Poleg samostojnega delovanja kot glavna zbirka podatkov se lahko AnyDB neposredno priklopi kot replika obstoječe glavne zbirke PostgreSQL (PG) ali Valkey (Redis) za oddaljeno varnostno kopiranje, razbremenitev z bralnimi analitičnimi obremenitvami in inkrementalno migracijo. Enake zmogljivosti za MariaDB in Oracle so še v načrtih.

## Podpora protokolom

PostgreSQL in Valkey sta privzeto omogočena na strežniku in se po potrebi prilagodita s znaki lastnosti Cargo. MariaDB in Oracle nista del privzetega nabora lastnosti, zato ju je treba izrecno omogočiti. Vsak protokol posluša na ločeni prtu in s predpono ključnega prostora loči svoje izključno podatkovno območje, kar omogoči, da ena sama instanca gosti več delovnih prostorov brez medsebojnega vpliva.

- PostgreSQL (`pg`, privzeto omogočeno, privzeta vrata `5432`): protokol PostgreSQL 19 in dvosmerno logično replaciranje na podlagi `pgoutput`.
- Valkey (`valkey`, privzeto omogočeno, privzeta vrata `6379`): protokol Valkey 9.2 (privzeto RESP2, nadgradnja do RESP3 s `HELLO 3`), Lua 5.1/funkcije (privzeto RESP2, omogočanje RESP3 s `setresp(3)`) ter replaciranje `PSYNC2`/AOF.
- MariaDB (`mariadb`, privzeto onemogočeno, na razvojnem načrtu, privzeta vrata `3306`): protokol MariaDB 13.2 in dvosmerno replaciranje Binlog.
- Oracle (`oracle`, privzeto onemogočeno, na razvojnem načrtu, privzeta vrata `1521`): semantika na podlagi [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS in logični tok sprememb.

Celovite regresijske preizkuse združljivosti z osnovnimi delovnimi tokovi odprtih aplikacij in orodij za upravljanje najdete v [compat](https://atomgit.com/anydb/compat).

## Replike in oddaljena varnostna kopiranja

Z zajemanjem izvornih replikacijskih tokov posameznih protokolov lahko AnyDB sinhronizira podatke kot replika, ne da bi bilo treba spreminjati obstoječo glavno zbirko podatkov ali aplikacijsko kodo:

- Oddaljeno rezervno kopiranje za obnovo: naročanje na spremembe zgornjega nadrejnega vozlišča med podatkovnimi središči in njihovo trajno shranjevanje v enotnem ključno-vrednostnem shranjevalniku.
- Razbremenitev z bralnimi obremenitvami in poročili: obdeluje bralne poslovne poizvedbe, izvoze statističnih podatkov in pridobivanja varnostnih kopij ter tako zmanjšuje obremenitev izvorne glavne zbirke.
- Preprečevanje dvosmernih zank in postopne preklopitve: s pomočjo identifikatorjev izvora transakcij preprečuje replikacijske zanke ter podpira primerjavo dvojnega zapisovanja in vaje preklopitve med migracijo.

## Večnajemništvo in upravljanje

- Izolacija organizacij in baz podatkov: podprta sta identifikator organizacije `u64` in identifikator baze podatkov `u64`. Prosta organizacija porabi le približno 1 KB metapodatkov in ne zahteva dodelitve izločene nitve ali praznega območja.
- Uravnavanje povezav in desikacija stanja: s pomočjo [hio](https://crates.io/crates/hio) omogoča vezavo na posamezna jedra in brezključno zanko omrežnih dogodkov. Stanje neaktivnih povezav je mogoče desikirati in zaustaviti, da se osnovna poraba pomnilnika ohrani na sprejemljivi ravni.
- Upravljanje časovnih omejitev na štirih ravneh: kot zgornjo mejo časovne omejitve uporabi najmanjšo neničelno vrednost na ravni organizacije, zbirke podatkov, uporabnika in seje ter tako enotno omejuje počasne poizvedbe in dolgotrajne transakcije.
- Merjenje porabe in razdeljevanje stroškov: v realnem času beleži porabo branja, pisanja, izračunov in shranjevanja po organizacijah, zbirkah podatkov in uporabnikih, kar olajša izdelavo večorganizacijskega obračunskega sistema.

## Izjemno veliki vsebniki in kitajsko razčlenjevanje besedila

- Posodkovno shranjevanje v obsegu sto milijonov: posodki Hash, Set, ZSet, List, Stream in Bitmap v Valkey (Redis) se razdelijo v verzionirane podključe in shranijo v ključno-vrednostni shranjevalnik. Velike posodke se izbrišejo s preklopom verzije v kombinaciji z asinhronim ozadjskim čiščenjem, prebujanje zaklenjenih vrst pa poganja tok sprememb in medjedrska obvestila.
- Kitajsko razčlenjevanje besedila in polno besedilno iskanje: tako polno besedilno iskanje v SQL kot Valkey Search uporabljata [mcut](https://crates.io/crates/mcut) za kitajsko razčlenjevanje besedila in [lexf](https://crates.io/crates/lexf) za normalizacijo oblik besed ter tako ustvarjata invertni indeks.

## Načrti: MariaDB in Oracle

V tej fazi so uporabnikom na voljo PostgreSQL, Valkey in skupne osnovne komponente. Protokoli, dialekti, sistemski pogledi, replikacija in sklopi združljivosti za MariaDB in Oracle so še vedno vključeni v repozitorij in zaščitne preizkuse regresije, vendar niso del privzete različice:

- Privzete Cargojeve funkcije v `app/srv` in `app/embed` vključujejo le `pg`, `valkey`, `builtin_all` in `pg_abi`; za izdelavo MariaDB ali Oracle je treba izrecno omogočiti funkcijo `mariadb` oziroma `oracle`.
- Privzete nastavitve za vsebnike in lokalni razvoj nastavljata `mariadb.enabled` in `oracle.enabled` na `false`; posebne integracijske nastavitve ju lahko znova omogočijo.
- Ustrezne delovne kartice so v imeniku `issue/next/` in so razvrščene po kategorijah, kot so sklopi združljivosti, upravljanje, replikacija, aplikacije v ekosistemu in zmogljivost. Glavni razvojni veji za zdaj ni dodeljenega vzporednega razvojnega kanala zanje.
- `./test.sh` in `./sh/clippy.sh` še vedno uporabljata `--all-features`, zato obstoječi preizkusi za oba pogona ostajajo zaščitni regresijski preizkusi, ne pa trenutni cilji sprejema.

Če ju želite znova omogočiti, morate najprej dokončati zaostale naloge P0/P1 za PostgreSQL, Valkey in skupne osnovne komponente, zagotoviti vsaj en reproducibilen pot sprejema iz resnične aplikacije ter potrditi, da ne bosta ponovno zasedala skupnih izvrševalcev ali protokolarnih poti.

## Struktura modulov

- `core/`: protokolsko neodvisni osnovni tipi, aritmetično kodiranje, serionalizacija n-terij, osnovna struktura za iskanje po celotnem besedilu in vektorska evalvacija izrazov.
- `net/`: skupni mrežni primitivi med protokoli in sestavljanje poslušalcev.
- `kv/`: enoten shrambeni vmesnik (`spi`), zaprte oblike, lokalni LSM gonilec, MVCC transakcije, usmerjanje po rezinah, RPC in asinhrono stiskanje.
- `engine/`: metapodatki imenika, AutoID, kazalniki, shranjevanje transakcij, online DDL, particioniranje, iskanje po celotnem besedilu, imenik organizacij, merjenje porabe in ujezanje sprememb.
- `sql/`: SQL narečja, vmesne predstavitve, optimizacija načrtov, izvajalci, virtualni stroji in sprožilci.
- `db/pg/`: protokol PostgreSQL, razlaga, vezanje, mrežni dostop, gonilec, sistemski pogledi in logično replaciranje.
- `db/valkey/`: protokol Valkey, shranjevanje, strežnik, replaciranje, vrste, Lua, JSON in iskanje.
- `db/mariadb/`, `db/oracle/`: protokola in izvedbi MariaDB in Oracle na razvojnem načrtu.
- `plugin/`: vgrajeni razširitveni vtičniki in adapter za skladnost s PG C ABI.
- `app/`: vgrajeno pogonsko okolje, strežni ostani, upravljalni vmesniki in orodje za ukazovrstico.
- `dev/`: testni dvojni in pogonsko okolje za razvojno podporo.
- `tests/`: testni primeri za oceno jedrne skladnosti in preverjanja od konca do konca.

## Hitri začetek s kontejnerji

Klonirajte samostojno [skladbišče za posodkovno razporejanje AnyDB](https://github.com/anydb-run/docker), da z enim klikom zaženete razvojno okolje lokalnega enojedrskega vozlišča ali z vgrajenim nadzornim odsekom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Najmanjša enojedrčna storitev (podatki za trajno shranjevanje so nameščeni v ./data/anydb)
./up.js

# ali zagon lokalnega razvojnega okolja z enim klikom, ki vsebuje nadzorne odseke pgAdmin 4, phpMyAdmin in DbGate brez gesla
./dev.js
```

Za omrežja v celinskem Kitajiji lahko uporabite naslov AtomGit `https://atomgit.com/anydb/docker.git`; za dodatne informacije o možnostih nastavitve in parametrih glejte [docker](https://atomgit.com/anydb/docker).

## Gradnja in zagon

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Zagon testov

V korenski mapi skladišča izvedite `./test.sh`, da omogočite vse funkcije, izvedete običajne teste in povzamete neuspele postopke. Med razvojem za izbiro paketa uporabite `-p`, za izbiro testne skupine `--test`, da se izognete kompilaciji nepovezanih testov. Na koncu lahko dodate fragment imena primerov.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Primeri za Valkeyjeva pooblastila, ukaze, omrežje, cevovode in shranjevanje so pod `access`, `command`, `network`, `pipeline` in `storage`. Nove primere dodajte v ustrezno mapo in registrirajte modul v `main.rs`. Testi, ki zahtevajo neodvisnega globalnega razdeljevalnika, se ločeno kompilirajo.

Vmesnik za upravljanje ima ločeno delovno okolje; izvedite `./app/admin/test.sh`, da preverite lokalna pooblastila in branje/zapisovanje porabe. Z `--all` hkrati preverite resnično odpiranje baz, izračunske skupine in merilni tok – predhodno je treba zgraditi `anydbd`.

### Nastavitev

Konfiguračne datoteke uporabljajo format [NestedText](https://nestedtext.org/), razčlešča pa jih [serde_nt](https://crates.io/crates/serde_nt):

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
```

- `keyspace_prefix`: predpona ključnega prostora, skupna za vse gonilnike.
- `node_id`: globalno edinstvena številka vozlišča.
- `auto_create_keyspace`: ali se ključni prostor samodejno ustvari, če ne obstaja.
- `worker_core_cnt`: Število delovnih jedrov. Sistem samodejno dodeli dodatno jedro za infrastrukturo za CDC in GC.
- `admin_listen`: Naslov poslušanja za upraviteljski vmesnik in metrike spremljanja.
- `default_org_timeout`: Privzeti časovni okvir za novo ustvarjene organizacije, v milisekundah (`0` pomeni neomejeno).
- `tls_mode`: Način varnosti prenosa; podpira `disabled`, `allow` in `require`, pri slednjih dveh pa je treba hkrati nastaviti `tls_cert` in `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Samostojni konfiguračni oddelki za vsak pogon; `enabled` upravlja vklop/izklop poslušanja, `plain_listen` nastavi naslov za netesrirano poslušanje.
- `valkey.inline_value_max_byte`: Zgornja meja za vgrajeno shranjevanje vrednosti; nad njo se preusmeri v bločni način.

## Predkompilacijska izdaja in večplatformna gradnja

Ob vsakem potiskanju oznake `pg-v*` delovni tok vzporedno v vsebniku Linux zgradi izdajne pakete za šest ciljev Linux, macOS in Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` in `SHA256SUMS.txt`) ter jih objavi v GitHub Releases.

Lokalni postopek predogleda gradnje, preverjanja in izdaje z enim klikom:

```bash
# Lokalno navzkrižno prevajanje z Dockerjem in preverjanje vseh ciljev (privzeto se uporablja zrcalni vir ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Predogled ali izvedba izdaje z enim klikom (posodobitev VERSION, potrditev, označitev in potiskanje v GitHub prek SSH)
./dist.js --dry-run
./dist.js
```

Opis slojevitih spremenljivk okolja (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), periodičnih posodobitev slik in skriptov delovnega toka najdete v [Večplatformna izdaja in neprekinjena integracija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Za rezultate testov obremenitve in primerjav glejte [bench](https://atomgit.com/anydb/bench).
