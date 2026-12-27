<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknite za preizkus AnyDB, večprotokolske porazdeljene zbirke podatkov" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je večprotokolska zbirka podatkov, v celoti napisana v Rustu, ki temelji na poenotenem vmesniku za shranjevanje ključ–vrednost, enojedrnem skupnem okolju za izvajanje brez zaklepanja ter lokalnem skladiščnem pogonu z visoko gostoto.

Integrira več protokolov na enotnem skladiščnem pogonu, v arhitekturi z več najemniki in temelju za merjenje porabe, s čimer odpravi potrebo po vzdrževanju ločenih primerkov za različne pogone. Podpira gladko skaliranje ter zamrznitve in sproščanje milijonov neaktivnih povezav.

Poleg delovanja kot samostojna primarna zbirka podatkov lahko AnyDB neposredno namestim kot repliko obstoječe primarne zbirke PostgreSQL (PG) ali Valkey (Redis) za varnostno kopiranje zunaj lokacije, razbremenitev analitičnih poizvedb v načinu samo za branje ter inkrementalno migracijo. Enakovredne zmogljivosti za MariaDB in Oracle so še v načrtu.

## Podpora protokolom

PostgreSQL in Valkey sta na strežniku privzeto omogočena in ju po potrebi lahko odstranimo prek značk funkcij Cargo. MariaDB in Oracle nista del privzete zbirke funkcij in ju je treba izrecno omogočiti. Vsak protokol posluša na svojem pristanišču in s predponami prostora ključev izolira svoj namenski razpon podatkov, tako da lahko en primerek gosti več delovnih prostorov brez medsebojnega vplivanja.

- PostgreSQL (`pg`, privzeto omogočen, privzeto pristanišče `5432`): protokol PostgreSQL 19 in dvosmerna logična replikacija na osnovi `pgoutput`.
- Valkey (`valkey`, privzeto omogočen, privzeto pristanišče `6379`): protokol Valkey 9.2 (privzeto RESP2, nadgrajen na RESP3 prek `HELLO 3`), Lua 5.1/funkcije (privzeto RESP2, RESP3 omogočen prek `setresp(3)`) ter replikacija `PSYNC2`/AOF.
- MariaDB (`mariadb`, privzeto onemogočen, v načrtu, privzeto pristanišče `3306`): protokol MariaDB 13.2 in dvosmerna replikacija Binlog.
- Oracle (`oracle`, privzeto onemogočen, v načrtu, privzeto pristanišče `1521`): semantika na osnovi [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS in tokovi logičnih sprememb.

Regresijski testi od začetka do konca, ki zajemajo združljivost z osnovnimi delovnimi tokovi odprtokodnih aplikacij in orodij za upravljanje; podrobnosti so na voljo v [compat](https://atomgit.com/anydb/compat).

## Replikacija in varnostno kopiranje na oddaljeno lokacijo

S prejemanjem izvornih replikacijskih tokov vsakega protokola lahko AnyDB sinhronizira podatke kot replika, ne da bi pri tem spreminjal obstoječe primarne podatkovne zbirke ali kodo aplikacij:

- Varnostno kopiranje za obnovitev po katastrofi med podatkovnimi centri: naročite se na spremembe v nadrejenih primarnih podatkovnih zbirkah v različnih podatkovnih centrih in jih trajno shranite v poenoteno shrambo ključ–vrednost.
- Razbremenitev branja in poročanja: obravnavajte samobralne poslovne poizvedbe, izvoze statistike in pridobivanje varnostnih kopij, da zmanjšate obremenitev izvornega primarnega sistema.
- Preprečevanje dvosmernih zank in postopna preusmeritev: z identifikatorji izvora transakcij preprečujte replikacijske zanke ter podpirajte primerjavo dvojnega vpisa in preizkuse preusmeritve med migracijo.

## Večnajemništvo in upravljanje

- Ločevanje organizacij in podatkovnih zbirk: podpira identifikatorje organizacij `u64` in identifikatorje podatkovnih zbirk `u64`. Nedejavna organizacija porabi približno 1 KB metapodatkov in ne dodeljuje namenskih niti ali aren.
- Razporejanje povezav in dehidracija stanja: vezava na posamezna jedra in brezključne zanke omrežnih dogodkov so izvedene prek [hio](https://crates.io/crates/hio). Stanje nedejavnih povezav je mogoče dehidrirati in začasno ustaviti, da osnovna poraba pomnilnika ostane v razumnih mejah.
- Upravljanje časovnih omejitev na štirih ravneh: najmanjša neničelna vrednost med ravnmi organizacije, podatkovne zbirke, uporabnika in seje velja za zgornjo mejo časovne omejitve ter enotno omejuje počasne poizvedbe in dolgotrajne transakcije.
- Merjenje uporabe in razporejanje stroškov: uporaba branja in pisanja, računske moči ter shranjevanja se v realnem času spremlja po organizaciji, podatkovni zbirki in uporabniku, kar olajša obračunske sisteme za več organizacij.

## Izjemno veliki vsebniki in segmentacija kitajskih besed

- Shranjevanje vsebnikov v obsegu več sto milijonov elementov: vsebniki Hash, Set, ZSet, List, Stream in Bitmap v Valkeyju (Redis) se razčlenijo na podključe z različicami in shranijo v shrambo ključ–vrednost. Veliki vsebniki se brišejo s preklapljanjem različic v kombinaciji z asinhronim čiščenjem v ozadju, prebujanja blokiranih čakalnih vrst pa sprožajo tokovi sprememb in medjedrska obvestila.
- Segmentacija kitajskih besed in polno besedilno iskanje: tako polno besedilno iskanje SQL kot Valkey Search uporabljata [mcut](https://crates.io/crates/mcut) za segmentacijo kitajskih besed in [lexf](https://crates.io/crates/lexf) za lematizacijo pri gradnji obrnjenih indeksov.

## Načrt razvoja: MariaDB in Oracle

Obseg dostave, ki je vidljiv uporabnikom, v tej fazi vključuje PostgreSQL, Valkey in skupno infrastrukturo. Protokoli, dialekti, sistemski pogledi, replikacija in sklopi združljivosti za MariaDB in Oracle ostajajo v izvorni kodi ter v mejnikih regresijskih testov, vendar niso vključeni v privzeto porazdelitev:

- Privzete funkcije Cargo za `app/srv` in `app/embed` vključujejo le `pg`, `valkey`, `builtin_all` in `pg_abi`; za izdelavo MariaDB ali Oracle je treba izrecno omogočiti funkcijo `mariadb` oziroma `oracle`.
- Konfiguracije za razvoj v vsebnikih in lokalno privzeto nastavljajo `mariadb.enabled` in `oracle.enabled` na `false`; namenski profili za integracijo ju lahko znova omogočijo.
- Sorodne kartice nalog se nahajajo pod `issue/next/`, razvrščene po kategorijah, kot so sklopi združljivosti, upravljanje, replikacija, aplikacije v ekosistemu in zmogljivost. Na trenutni glavni razvojni veji zanje niso dodeljene nobene vzporedne razvojne smeri.
- `./test.sh` in `./sh/clippy.sh` še vedno uporabljata `--all-features`, zato obstoječi testi za obe pogonski mehaniki ostajajo mejniki regresijskih testov, ne pa sedanja merila sprejetja.

Če jih želite znova omogočiti, morate najprej zaključiti elemente iz prioritete P0/P1 za PostgreSQL, Valkey in skupno infrastrukturo, zagotoviti vsaj eno ponovljivo pot sprejetja v resnični aplikaciji ter potrditi, da se ne bodo znova pomerjala za skupne izvrševalce ali protokolske poti.

## Struktura modulov

- `core/`: Protokolno neodvisne primitivne vrste, aritmetična kodiranje, serializacija tuplov, infrastruktura za iskanje po polnem besedilu in vektorizirana evalvacija izrazov.
- `net/`: Skupne omrežne primitive in sestavljanje poslušalnikov med protokoli.
- `kv/`: Poenoten vmesnik za shranjevanje (`spi`), kompaktni formati, lokalni pogonski mehanizem LSM, transakcije MVCC, usmerjanje po drobcih, RPC in asinhrona stiskanje.
- `engine/`: Metapodatki kataloga, AutoID, indeksi, transakcijsko shranjevanje, spletno DDL, razdeljevanje, iskanje po polnem besedilu, imenik organizacije, merjenje uporabe in zajem podatkov o spremembah.
- `sql/`: Dialekti SQL, vmesna predstavitev, optimizacija načrtov, izvrševalec, navidezni stroj in sprožilci.
- `db/pg/`: Protokol PostgreSQL, razčlenjevanje, vezanje, dostop do omrežja, pogonski mehanizem, sistemski pogledi in logična replikacija.
- `db/valkey/`: Protokol Valkey, shranjevanje, strežnik, replikacija, vrste, Lua, JSON in iskanje.
- `db/mariadb/`, `db/oracle/`: Protokol in implementaciji MariaDB ter Oracle sta vključena v razvojno načrtovanje.
- `plugin/`: Vgrajeni vtičniki za razširitve in prilagoditve, združljive s C ABI-jem PG.
- `app/`: Vgrajeno izvajalno okolje, demoni storitev, upravljalni vmesniki in orodja za ukazno vrstico.
- Testne predloge in razvojna pomožna izvajalna okolja.
- `tests/`: Osnovni primeri testov za ocenjevanje združljivosti in celovito preverjanje od začetka do konca.

## Hiter začetek s kontejnerji

Klonirajte samostojno [skladišče za uvedbo kontejnerja AnyDB](https://github.com/anydb-run/docker), da z enim ukazom zaženete lokalno enovozliščno okolje ali vgrajeno konzolo za razvoj:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalna enovozliščna storitev (podatki se shranijo v ./data/anydb)
./up.js

# Ali pa zaženite lokalno razvojno okolje z enim klikom, ki vključuje konzole pgAdmin 4, phpMyAdmin in DbGate brez gesel
./dev.js
```

Za omrežja na celinski Kitajski lahko namesto tega uporabite naslov AtomGit `https://atomgit.com/anydb/docker.git`; več informacij o možnostih konfiguracije in parametrih najdete v [docker](https://atomgit.com/anydb/docker).

## Izgradnja in zagon

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Zaženi teste

V korenu skladišča zaženite `./test.sh`, da omogočite vse funkcije, izvedete običajne teste in povzamete neuspehe. Med razvojem uporabite `-p` za izbiro paketov in `--test` za izbiro skupin testov, s čimer se izognete prevajanju nepovezanih testov. Na konec lahko dodate tudi delček imena testnega primera.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testni primeri Valkeyja za dovoljenja, ukaze, omrežje, cevovode in shranjevanje so v imenikih `access`, `command`, `network`, `pipeline` oziroma `storage`. Nove testne primere postavite v ustrezen imenik in modul registrirajte v `main.rs`. Testi, ki zahtevajo neodvisen globalni dodeljevalnik, morajo biti prevedeni ločeno.

Vmesnik za upravljanje ima lastno delovno okolje; zaženite `./app/admin/test.sh`, da preverite lokalna dovoljenja ter branje in zapisovanje podatkov. Če dodate `--all`, se preverijo tudi dejansko ustvarjanje podatkovnih baz, izračunske skupine in delovni postopki merjenja, vendar morate najprej zgraditi `anydbd`.

### Konfiguracija

Konfiguracijske datoteke uporabljajo format [NestedText](https://nestedtext.org/) in jih analizira [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Predpona prostora ključev, ki jo delijo vsi pogoni.
- `node_id`: Globalno edinstven identifikator vozlišča.
- `auto_create_keyspace`: Ali naj se prostor ključev samodejno ustvari, če ne obstaja.
- `worker_core_cnt`: Število delovnih jeder. Sistem samodejno dodeli dodatno infrastrukturno jedro za CDC in GC.
- `admin_listen`: Naslov poslušanja vmesnika za upravljanje in meritev spremljanja.
- `default_org_timeout`: Privzeta predloga časovne omejitve za novo ustvarjene organizacije v milisekundah (`0` pomeni neomejeno).
- `tls_mode`: Način varnosti prenosa; podpira `disabled`, `allow` in `require`, pri čemer zadnja dva zahtevata konfigurirana tako `tls_cert` kot `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Samostojni konfiguracijski razdelki za posamezne mehanizme; `enabled` določa, ali je poslušalec omogočen, `plain_listen` pa konfigurira naslov za poslušanje v nešifrirani obliki.
- `valkey.inline_value_max_byte`: Največja velikost vrednosti, ki se vključijo neposredno; vrednosti, ki presegajo to mejo, se shranijo po deljeni poti.

## Vnaprej sestavljene izdaje in večplatformske gradnje

Vsakič, ko je potisnjena oznaka `pg-v*`, delovni postopek v kontejnerju Linux sočasno sestavi izdajne pakete za šest ciljev v sistemih Linux, macOS in Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` in `SHA256SUMS.txt`) ter jih objavi v GitHub Releases.

Lokalni postopek preizkusne gradnje, preverjanja in izdaje z enim klikom:

```bash
# Lokalno navzkrižno prevedite in preverite vse cilje z Dockerjem (privzeto uporablja zrcalni vir ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Predogled ali izvedba izdaje z enim klikom (posodobite VERSION, naredite commit, dodajte oznako in potisnite na GitHub prek SSH)
./dist.js --dry-run
./dist.js
```

Za večplastne spremenljivke okolja (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), načrtovane posodobitve slik in dokumentacijo skriptov delovnega postopka glejte [Večplatformska izdaja in neprekinjena integracija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Za rezultate obremenitvenih testov in primerjav zmogljivosti glejte [bench](https://atomgit.com/anydb/bench).
