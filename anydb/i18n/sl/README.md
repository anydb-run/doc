# AnyDB

AnyDB je porazdeljena večprotokolna zbirka podatkov, napisana v celoti v Rustu. Temelji na shrambi ključ–vrednost [TiKV](https://github.com/tikv/tikv) in brez zaklepnem načrtovanju na ravni posameznega jedra. Trenutno kot glavno linijo ponuja PostgreSQL (PG) in Valkey (Redis), hkrati pa nenehno utrjuje skupno osnovo za organizacijo, katalog, transakcije, indekse in odstranjevanje neuporabnih podatkov. Implementaciji za MariaDB (MySQL) in Oracle (IvorySQL) ohranjata svoj kodo in testne primere, vendar sta privzeto onemogočeni in prestavljeni na načrt razvoja.

Več protokolov združuje na enotni osnovi porazdeljene shrambe, večnajemniške arhitekture in merjenja porabe, s čimer odpravi potrebo po vzdrževanju ločenih gruč za različne mehanizme. Podpira tudi gladko horizontalno skaliranje do več deset milijonov enot ter lahko gostuje več milijonov neaktivnih povezav.

Poleg delovanja kot samostojna primarna zbirka podatkov se lahko AnyDB neposredno priključi kot replika obstoječe primarne zbirke PostgreSQL (PG) ali Valkey (Redis) za varnostno kopiranje zunaj lokacije, razbremenitev bralnih analitičnih obremenitev in inkrementalno migracijo. Enake zmogljivosti za MariaDB in Oracle ostajajo na načrtu razvoja.

## Podpora protokolom

PostgreSQL in Valkey sta na strežniku privzeto omogočena ter ju je mogoče po izbiri omejiti s funkcionalnimi zastavicami Cargo. MariaDB in Oracle nista vključena v privzeto zbirko funkcij in ju je treba izrecno omogočiti. Vsak protokol posluša na ločenem pristanišču in svoj Keyspace izolira s konfigurabilno predpono, zato lahko ena sama gruča TiKV gostuje več primerkov AnyDB brez medsebojnega vplivanja.

| Protokol | Privzeto pristanišče | Funkcionalna zastavica | Privzeto stanje | Obseg združljivosti in replikacije |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Omogočeno | Protokol PostgreSQL 19 in dvosmerna logična replikacija prek `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Omogočeno | Protokol Valkey 9.2 (privzeto RESP2, z nadgradnjo na RESP3 prek `HELLO 3`), Lua 5.1/funkcije (privzeto RESP2, z omogočanjem RESP3 prek `setresp(3)`) ter replikacija `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Onemogočeno, na načrtu razvoja | Protokol MariaDB 11.8 in dvosmerna replikacija Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Onemogočeno, na načrtu razvoja | Semantika, ki temelji na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS in tokovi logičnih sprememb |

Celoviti regresijski testi, ki preverjajo združljivost ključnih delovnih tokov z odprtokodnimi aplikacijami in administrativnimi orodji, so na voljo v [compat](https://atomgit.com/anydb/compat).

## Replike in varnostno kopiranje zunaj lokacije

Z vnosom izvornega toka replikacije vsakega protokola lahko AnyDB sinhronizira podatke kot replika, ne da bi spreminjal obstoječe primarne podatkovne zbirke ali aplikacijsko kodo:

- Odstranjeno varnostno kopiranje za odpravljanje posledic nesreč: naročite se na spremembe iz zgornje primarne zbirke med podatkovnimi centri in jih centralno shranite v istem klasterju TiKV.
- Razbremenitev pri bralnem poslovanju in poročanju: obdelujte bralne poslovne poizvedbe, statistične izvoze in vlečenje varnostnih kopij, da zmanjšate obremenitev izvorne primarne zbirke.
- Preprečevanje dvosmernih zank in fazni prehod: uporabljajte identifikatorje izvora transakcij za preprečevanje zank pri replikaciji, s podporo za primerjave dvojne zapisovanja in vaje prehoda med migracijo.

## Večnajemništvo in upravljanje

- Izolacija organizacij in podatkovnih zbirk: podpira identifikatorje organizacij `u64` in identifikatorje podatkovnih zbirk `u64`. Neaktivna organizacija porabi le približno 1 KB metapodatkov in ji niso dodeljeni namenski vlakni ali prazne regije.
- Razporejanje povezav in dehidracija: implementira vezanje na posamezna jedra in brezključne omrežne zanke dogodkov z uporabo [hio](https://crates.io/crates/hio). Stanje neaktivnih povezav je mogoče dehidrirati in umakniti, da se ohrani nadzor nad minimalno porabo pomnilnika.
- Štirinivojsko upravljanje časovnih omejitev: najmanjša neničelna vrednost med nivoji organizacije, podatkovne zbirke, uporabnika in seje se uporabi kot časovna omejitev, s čimer se zagotovijo enotne omejitve za počasne poizvedbe in dolgotrajne transakcije.
- Izmeritev uporabe in razporejanje stroškov: zagotavlja statistične podatke v realnem času o branjih in zapisih ter uporabi računske moči in pomnilnika po organizaciji, podatkovni zbirki in uporabniku, kar olajša izdelavo večorganizacijskega sistema obračunavanja.

## Masovni vsebniki in ločevanje kitajskih besed

- Hramba za več sto milijonov vsebnikov: vsebniki Hash, Set, ZSet, List, Stream in Bitmap v Valkeyju (Redis) so razdeljeni na različico vezane podključe in shranjeni v TiKV. Veliki vsebniki se odstranjujejo prek preklopa različic v kombinaciji z asinhronim čiščenjem v ozadju, prebujanja blokirajočih čakalnih vrst pa se sprožajo s tokovi sprememb in medjedrskimi obvestili.
- Ločevanje kitajskih besed in polno besedilno iskanje: polno besedilno iskanje v SQL-ju in Valkey Search uporabljata [mcut](https://crates.io/crates/mcut) za ločevanje kitajskih besed ter [lexf](https://crates.io/crates/lexf) za normalizacijo oblik besed pri ustvarjanju obrnjenih indeksov.

## Načrt razvoja: MariaDB in Oracle

Obseg dostave, ki ga uporabniki vidijo v tej fazi, zajema PostgreSQL, Valkey in skupno osnovno infrastrukturo. Protokoli, dialekti, sistemski pogledi, replikacija in sklopi združljivosti za MariaDB in Oracle ostajajo v repozitoriju ter pod nadzorom regresijskega pregleda, vendar niso del privzete distribucije:

- Privzete funkcije Cargo v `app/srv` in `app/embed` vključujejo le `pg`, `valkey`, `builtin_all` in `pg_abi`; za izdelavo MariaDB ali Oracle je treba izrecno vključiti funkcijo `mariadb` oziroma `oracle`.
- Konfiguracije za vsebnike in lokalni razvoj privzeto nastavljata `mariadb.enabled` in `oracle.enabled` na `false`; namenske integracijske konfiguracije ju lahko znova vključijo.
- Njihove delovne kartice so v mapi `issue/next/`, razvrščene po sklopih združljivosti, upravljanju, replikaciji, aplikacijah v ekosistemu in zmogljivosti. Trenutna glavna veja zanje ne zagotavlja vzporednih razvojnih smeri.
- `./test.sh` in `./sh/clippy.sh` še naprej uporabljata `--all-features`, zato obstoječi testi za obe pogonski mehanizmi ostajajo regresijski nadzor, ne pa trenutni cilj sprejemanja.

Za njihovo ponovno vključitev je treba najprej odpraviti zaostanek P0/P1 pri PostgreSQL, Valkey in skupni osnovni infrastrukturi, zagotoviti vsaj eno ponovljivo pot sprejemanja za resnično aplikacijo ter potrditi, da znova ne prevzemata skupnih poti izvrševanja ali protokolov.

## Struktura modulov

| Imenik | Odgovornosti |
| --- | --- |
| `core/` | Protokolno neodvisne vrste, aritmetično kodiranje, serializacija tuplov in vektorizirana evalvacija izrazov |
| `codec/` | Orodja za binarno kodiranje in generiranje kode |
| `kv/` | Transportna plast TiKV gRPC, nadzor pretoka, ročice Keyspace in usklajevanje transakcij |
| `engine/` | Metapodatki kataloga, AutoID, indeksi, transakcijsko shranjevanje, spletni DDL, particioniranje in polnotekstovno iskanje |
| `pg/` | Omrežni protokol PostgreSQL, omrežni vhod, SPI, logična replikacija in strežnik |
| `sql/` | Razčlenjevanje SQL, optimizator, ustvarjanje načrtov izvrševanja, sistemski pogledi, proceduralni jeziki in sprožilci |
| `plugin/` | Vgrajeni vtiči za razširitve in prilagoditve za združljivost s C ABI PostgreSQL |
| `app/` | Vgrajeno izvajalno okolje, servisni demon in orodja za ukazno vrstico |
| `tests/` | Ocenjevanje temeljne združljivosti in celoviti preizkusi validacije |

## Hitri začetek z vsebniki

Klonirajte samostojni [repozitorij za uvedbo vsebnikov AnyDB](https://github.com/anydb-run/docker), da z enim klikom zaženete demonstracijsko gručo ali lokalno razvojno okolje z vgrajeno konzolo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalno jedrno omrežje (trajno shranjevanje podatkov je nameščeno v ./data/pd in ./data/tikv)
./up.js

# Ali pa zaženite lokalno razvojno okolje z enim klikom, ki vključuje pgAdmin 4 brez gesla in konzolo phpMyAdmin
./dev.js
```

Za omrežja na celinski Kitajski lahko namesto tega uporabite AtomGitov URL `https://atomgit.com/anydb/docker.git`; za več informacij o možnostih konfiguracije in parametrih glejte [docker](https://atomgit.com/anydb/docker).

## Izgradnja in zagon

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguracijske datoteke uporabljajo format [NestedText](https://nestedtext.org/) in jih analizira [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: ime Keyspace-a v API v2.
- `auto_create_keyspace`: ali je treba Keyspace samodejno ustvariti prek PD, če manjka.
- `worker_core_cnt`: število delovnih jeder. Za CDC in GC se samodejno dodeli še eno infrastrukturno jedro.
- `plain_listen`: naslov za poslušanje nešifriranih storitev.
- `admin_listen`: naslov za poslušanje administrativnega vmesnika in meritev spremljanja.
- `default_org_timeout`: privzeta časovna omejitev za novo ustvarjene organizacije v milisekundah (`0` pomeni, da omejitve ni).
- `tls_mode`: način varnosti prenosa; podpira `disabled`, `allow` in `require`.
- `tikv.pd_endpoint_li`: seznam naslovov vozlišč PD, ločenih z vejicami.

Za stresne teste zmogljivosti in primerjalne rezultate glejte [bench](https://atomgit.com/anydb/bench).
