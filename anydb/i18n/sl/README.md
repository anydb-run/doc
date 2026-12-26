<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sl/mobile.24.svg" width="100%" alt="Kliknite in preizkusite AnyDB, večprotokolno porazdeljeno podatkovno bazo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je porazdeljena večprotokolarna zbirka podatkov, v celoti napisana v Rustu. Temelji na ključevni zbirki [TiKV](https://github.com/tikv/tikv)

V enotno porazdeljeno shrambo, večnajemniško okolje in merjenje porabe združuje več protokolov, zato ni treba vzdrževati ločenih klasterjev za različne pogone. Podpira gladko horizontalno razširjanje, se lahko razširi na več deset milijonov elementov in obvlada več milijonov neaktivnih povezav.

Poleg samostojnega delovanja kot glavna zbirka podatkov se lahko AnyDB neposredno priklopi kot replika obstoječe glavne zbirke PostgreSQL (PG) ali Valkey (Redis) za oddaljeno varnostno kopiranje, razbremenitev z bralnimi analitičnimi obremenitvami in inkrementalno migracijo. Enake zmogljivosti za MariaDB in Oracle so še v načrtih.

## Podpora protokolom

PostgreSQL in Valkey sta privzeto omogočena na strežniški strani, po potrebi pa ju je mogoče odstraniti s Cargojevimi značkami funkcij. MariaDB in Oracle nista vključena v privzeto množico funkcij in ju je treba omogočiti izrecno. Vsak protokol posluša na ločenem vratu in prek konfigurabilne predpone izolira svoj prostor ključev, zato lahko en sam klaster TiKV gosti več primerkov AnyDB, ki ne posegajo drug drugemu v delo.

| Protokol | Privzeta vrata | Značka funkcije | Privzeto stanje | Združljivost in obseg replikacije |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Omogočeno | Protokol PostgreSQL 19 ter dvosmerna logična replikacija na osnovi `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Omogočeno | Protokol Valkey 9.2 (privzeto RESP2, z `HELLO 3` nadgrajen na RESP3), Lua 5.1/funkcije (privzeto RESP2, z `setresp(3)` omogočen RESP3) ter `PSYNC2`/replikacija AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Onemogočeno, v načrtih | Protokol MariaDB 13.2 ter dvosmerna replikacija Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Onemogočeno, v načrtih | Semantika na osnovi [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS in logični tok sprememb |

Celovite regresijske preizkuse združljivosti z osnovnimi delovnimi tokovi odprtih aplikacij in orodij za upravljanje najdete v [compat](https://atomgit.com/anydb/compat).

## Replike in oddaljena varnostna kopiranja

Z zajemanjem izvornih replikacijskih tokov posameznih protokolov lahko AnyDB sinhronizira podatke kot replika, ne da bi bilo treba spreminjati obstoječo glavno zbirko podatkov ali aplikacijsko kodo:

- Oddaljeno varnostno kopiranje za okrevanje po nesrečah: naroči se na spremembe glavne zbirke podatkov v drugem podatkovnem centru in jih centralizirano trajno shrani v isti klaster TiKV.
- Razbremenitev z bralnimi obremenitvami in poročili: obdeluje bralne poslovne poizvedbe, izvoze statističnih podatkov in pridobivanja varnostnih kopij ter tako zmanjšuje obremenitev izvorne glavne zbirke.
- Preprečevanje dvosmernih zank in postopne preklopitve: s pomočjo identifikatorjev izvora transakcij preprečuje replikacijske zanke ter podpira primerjavo dvojnega zapisovanja in vaje preklopitve med migracijo.

## Večnajemništvo in upravljanje

- Ločevanje organizacij in zbirk podatkov: podpira identifikatorje organizacij in zbirk podatkov tipa `u64`. Neaktivne organizacije porabijo le približno 1 KB metapodatkov in jim niso dodeljene posebne nitke ali prazne regije.
- Uravnavanje povezav in desikacija stanja: s pomočjo [hio](https://crates.io/crates/hio) omogoča vezavo na posamezna jedra in brezključno zanko omrežnih dogodkov. Stanje neaktivnih povezav je mogoče desikirati in zaustaviti, da se osnovna poraba pomnilnika ohrani na sprejemljivi ravni.
- Upravljanje časovnih omejitev na štirih ravneh: kot zgornjo mejo časovne omejitve uporabi najmanjšo neničelno vrednost na ravni organizacije, zbirke podatkov, uporabnika in seje ter tako enotno omejuje počasne poizvedbe in dolgotrajne transakcije.
- Merjenje porabe in razdeljevanje stroškov: v realnem času beleži porabo branja, pisanja, izračunov in shranjevanja po organizacijah, zbirkah podatkov in uporabnikih, kar olajša izdelavo večorganizacijskega obračunskega sistema.

## Izjemno veliki vsebniki in kitajsko razčlenjevanje besedila

- Shranjevanje več sto milijonov vsebnikov: vsebniki Hash, Set, ZSet, List, Stream in Bitmap v Valkeyju (Redis) se razdelijo na podključe z različicami in shranijo v TiKV. Veliki vsebniki se odstranijo prek preklopa različic v kombinaciji z asinhronim čiščenjem v ozadju, prebujanje čakalnih vrst pa poganjajo tokovi sprememb in medjedrne objave.
- Kitajsko razčlenjevanje besedila in polno besedilno iskanje: tako polno besedilno iskanje v SQL kot Valkey Search uporabljata [mcut](https://crates.io/crates/mcut) za kitajsko razčlenjevanje besedila in [lexf](https://crates.io/crates/lexf) za normalizacijo oblik besed ter tako ustvarjata invertni indeks.

## Načrti: MariaDB in Oracle

V tej fazi so uporabnikom na voljo PostgreSQL, Valkey in skupne osnovne komponente. Protokoli, dialekti, sistemski pogledi, replikacija in sklopi združljivosti za MariaDB in Oracle so še vedno vključeni v repozitorij in zaščitne preizkuse regresije, vendar niso del privzete različice:

- Privzete Cargojeve funkcije v `app/srv` in `app/embed` vključujejo le `pg`, `valkey`, `builtin_all` in `pg_abi`; za izdelavo MariaDB ali Oracle je treba izrecno omogočiti funkcijo `mariadb` oziroma `oracle`.
- Privzete nastavitve za vsebnike in lokalni razvoj nastavljata `mariadb.enabled` in `oracle.enabled` na `false`; posebne integracijske nastavitve ju lahko znova omogočijo.
- Ustrezne delovne kartice so v imeniku `issue/next/` in so razvrščene po kategorijah, kot so sklopi združljivosti, upravljanje, replikacija, aplikacije v ekosistemu in zmogljivost. Glavni razvojni veji za zdaj ni dodeljenega vzporednega razvojnega kanala zanje.
- `./test.sh` in `./sh/clippy.sh` še vedno uporabljata `--all-features`, zato obstoječi preizkusi za oba pogona ostajajo zaščitni regresijski preizkusi, ne pa trenutni cilji sprejema.

Če ju želite znova omogočiti, morate najprej dokončati zaostale naloge P0/P1 za PostgreSQL, Valkey in skupne osnovne komponente, zagotoviti vsaj en reproducibilen pot sprejema iz resnične aplikacije ter potrditi, da ne bosta ponovno zasedala skupnih izvrševalcev ali protokolarnih poti.

## Struktura modulov

| Imenik | Odgovornost |
| --- | --- |
| `core/` | Protokolno neodvisne vrste, kodiranje in dekodiranje okvirjev, aritmetično kodiranje, serializacija tuplejev, osnovne strukture za polno besedilno iskanje in vektorizirana ovrednotitev izrazov |
| `net/` | Medprotokolarno skupne omrežne primitive in sestavljanje poslušalnikov |
| `kv/` | Prenosna plast TiKV gRPC, koprocesorji, nadzor pretoka, ročice Keyspace in usklajevanje transakcij |
| `engine/` | Metapodatki imenikov, AutoID, indeksi, transakcijska shramba, DDL v živo, particije, polno besedilno iskanje, imeniki organizacij, merjenje porabe in zajemanje sprememb |
| `sql/` | SQL nareki, vmesna predstavitev, optimizacija načrta, izvajalnik, virtualni stroj in sproževalci |
| `db/pg/` | Protokol PostgreSQL, razčleščanje, vezanje, omrežni dostop, pogon, sistemski pogledi in logična replikacija |
| `db/valkey/` | Valkey protokol, shranjevanje, strežnik, replikacija, vrste, Lua, JSON in iskanje |
| `db/mariadb/`, `db/oracle/` | Protokol in implementacije MariaDB ter Oracle v razvojnem načrtu |
| `plugin/` | Vgrajeni razširitveni vtičniki in kompatibilni adapterji za PG C ABI |
| `app/` | Vgrajeno okolje za izvajanje, storitveni démoni, vmesnik za upravljanje in orodja vrstice ukazov |
| `dev/` | Testni nadomestki in razvojna pomožna okolja za izvajanje |
| `tests/` | Testni primeri za ocenjevanje jedrske usklajenosti in preverjanje od konca do konca |

## Hitri začetek s kontejnerji

Klonirajte samostojno [skladišče za razporeditev AnyDB kontejnerjev](https://github.com/anydb-run/docker) in z enim klikom zaženite demonstracijsko sklopo ali lokalno razvojno okolje s vgrajenim nadzornim oknom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Najmanjša jedrska sklopa (podatki trajno shranjeni v ./data/pd in ./data/tikv)
./up.js

# ali zaženite z enoklikovim lokalnim razvojnim okoljem, ki vsebuje pgAdmin 4 in phpMyAdmin nadzorna okna brez gesla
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Skupni prefiks prostora imen API v2 za vse pogone.
- `node_id`: Globalno edinstvena številka izračunskega vozla.
- `auto_create_keyspace`: Ali se prostor imen samodejno ustvari prek PD, če ne obstaja.
- `worker_core_cnt`: Število delovnih jedrov. Sistem samodejno dodeli dodatno jedro za infrastrukturo za CDC in GC.
- `admin_listen`: Naslov poslušanja za upraviteljski vmesnik in metrike spremljanja.
- `default_org_timeout`: Privzeti časovni okvir za novo ustvarjene organizacije, v milisekundah (`0` pomeni neomejeno).
- `tls_mode`: Način varnosti prenosa; podpira `disabled`, `allow` in `require`, pri slednjih dveh pa je treba hkrati nastaviti `tls_cert` in `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Samostojni konfiguračni oddelki za vsak pogon; `enabled` upravlja vklop/izklop poslušanja, `plain_listen` nastavi naslov za netesrirano poslušanje.
- `valkey.inline_value_max_byte`: Zgornja meja za vgrajeno shranjevanje vrednosti; nad njo se preusmeri v bločni način.
- `tikv.pd_endpoint_li`: Z vejico ločen seznam naslovov PD vozlov.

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
