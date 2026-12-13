# AnyDB

AnyDB je porazdeljena večprotokolna baza podatkov, napisana v čistem Rustu, zgrajena na ključno-vrednostnem pomnilniku [TiKV](https://github.com/tikv/tikv) in razporejanju brez zaklepanja na posameznem jedru, ki izvorno podpira štiri protokole: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) in Valkey(Redis).

Več protokolov združuje v enoten porazdeljeni pomnilnik ter skupno osnovo za večnajemništvo in merjenje porabe, s čimer se izogne vzdrževanju ločenih klasterjev za različne pogone; hkrati podpira gladko horizontalno razširjanje do več deset milijonov enot in upravljanje več milijonov neaktivnih povezav.

Poleg delovanja kot samostojna glavna baza lahko AnyDB neposredno priklopite kot podrejeno instanco obstoječe glavne baze PostgreSQL(PG), MariaDB(MySQL), Oracle ali Valkey(Redis) za oddaljeno varnostno kopiranje, razbremenitev z branjem za analitiko in postopno migracijo.

## Podpora protokolom

Strežnik privzeto omogoča vse protokole, ki jih je mogoče po potrebi omejiti s funkcijskimi zastavicami Cargo; vsak protokol posluša na ločenih vratih, njihovi Keyspace-i pa so ločeni po konfigurabilni predponi, zato lahko en sam klaster TiKV gosti več medsebojno neodvisnih instanc AnyDB.

| Protokol | Privzeta vrata | Funkcijska zastavica | Obseg združljivosti in replikacije |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokol PostgreSQL 19 in dvosmerna logična replikacija `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokol MariaDB 11.8 in dvosmerna replikacija Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Po vzoru semantike [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokola TNS in toka logičnih sprememb |
| Valkey(Redis) | `6379` | `valkey` | Protokol Valkey 9.2 (privzeto RESP2, podpora nadgradnji na RESP3 s `HELLO 3`), Lua 5.1/Function (privzeto RESP2, podpora omogočitvi RESP3 s `setresp(3)`) in replikacija `PSYNC2`/AOF |

Celoviti regresijski testi združljivosti glavnega toka z odprtokodnimi aplikacijami in upravljalnimi orodji so na [compat](https://atomgit.com/anydb/compat).

## Podrejene instance in oddaljeno varnostno kopiranje

S priklopom na izvorne replikacijske tokove posameznih protokolov lahko AnyDB kot podrejena instanca sinhronizira podatke, ne da bi bilo treba spreminjati obstoječo poslovno glavno bazo ali kodo aplikacije:

- Oddaljeno varnostno kopiranje za okrevanje po nesreči: naročanje na spremembe nadrejene glavne baze med podatkovnimi centri in njihovo centralizirano trajno shranjevanje v isti klaster TiKV.
- Razbremenitev samo za branje in poročanje: prevzemanje poslovnih poizvedb samo za branje, izvoza statistike in pridobivanja varnostnih kopij ter s tem zmanjšanje obremenitve izvorne glavne baze.
- Dvosmerna zaščita pred zankami in postopno preklapljanje: preprečevanje zankaste replikacije z oznako izvora transakcije ter podpora primerjavi dvojnega pisanja in vaji preklopa med migracijo.

## Večnajemništvo in upravljanje

- Izolacija najemnikov in baz podatkov: podpora identifikatorjem najemnikov na ravni `u64` in baz podatkov na ravni `u64`; neaktivni najemniki zavzamejo le približno 1 KB metapodatkov in jim niso dodeljene ločene niti ali prazni Region.
- Razporejanje in dehidracija povezav: na osnovi [hio](https://crates.io/crates/hio) sta izvedena vezava na posamezno jedro in omrežna zanka dogodkov brez zaklepanja, stanje neaktivnih povezav pa je mogoče dehidrirano parkirati za nadzor spodnje meje pomnilnika.
- Upravljanje časovnih omejitev na štirih ravneh: na štirih ravneh najemnika, baze podatkov, uporabnika in seje se kot zgornja meja časovne omejitve vzame najmanjša neničelna vrednost, s čimer se enotno omejujejo počasne poizvedbe in dolge transakcije.
- Obračunavanje po porabi: sprotno spremljanje porabe branja in pisanja, računanja ter shranjevanja po najemniku, bazi podatkov in uporabniku za lažjo vzpostavitev večnajemniškega obračunskega sistema.

## Množične zbirke in segmentacija kitajskega besedila

- Shranjevanje zbirk v obsegu sto milijonov: Hash, Set, ZSet, List, Stream in Bitmap v Valkey(Redis) so razdeljeni na različice podključev in shranjeni v TiKV; brisanje velikih zbirk se izvede s preklopom različice ob asinhronem čiščenju v ozadju, blokirne čakalne vrste pa se prebudijo s tokom sprememb in medjedrnim obveščanjem.
- Segmentacija kitajskega besedila in polnotekstovno iskanje: polnotekstovno iskanje v SQL in iskanje v Valkey skupaj uporabljata segmentacijo kitajskega besedila [mcut](https://crates.io/crates/mcut) in združevanje besednih oblik [lexf](https://crates.io/crates/lexf) za gradnjo obrnjenega indeksa.

## Struktura modulov

| Imenik | Odgovornost |
| --- | --- |
| `core/` | Protokolno neodvisne vrste, aritmetično kodiranje, serializacija tuplejev in vektorizirano vrednotenje izrazov |
| `codec/` | Orodja za binarno kodiranje in generiranje kode |
| `kv/` | Prenosna plast gRPC za TiKV, nadzor pretoka, ročice Keyspace in usklajevanje transakcij |
| `engine/` | Metapodatki imenikov, AutoID, indeksi, transakcijsko shranjevanje, spletni DDL, particije in polnotekstovno iskanje |
| `pg/` | Žični protokol PostgreSQL, omrežni dostop, SPI, logična replikacija in strežnik |
| `sql/` | Razčlenjevanje SQL, optimizator, generiranje načrtov izvajanja, sistemski pogledi, proceduralni jeziki in sprožilci |
| `plugin/` | Vgrajeni razširitveni vtičniki in prilagoditve za združljivost s PG C ABI |
| `app/` | Vgrajeni izvajalni čas, storitveni demoni in orodja ukazne vrstice |
| `tests/` | Ocenjevanje osnovne združljivosti in celoviti preizkusni primeri |

## Hitri zagon vsebnikov

Klonirajte neodvisni [repozitorij za razporeditev vsebnikov AnyDB](https://github.com/anydb-run/docker) in z enim klikom izkusite demonstracijski klaster ali lokalno razvojno okolje z vgrajeno nadzorno ploščo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalni demonstracijski klaster (trajno shranjevanje podatkov je priklopljeno v ./data/pd in ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ali pa zaženite lokalno enoklikno razvojno okolje z nadzorno ploščo pgAdmin brez gesla
cd dev && ./up.js
```

V omrežjih na Kitajskem lahko uporabite naslov AtomGit `https://atomgit.com/anydb/docker.git`; več informacij o konfiguraciji in parametrih najdete v [docker](https://atomgit.com/anydb/docker).

## Gradnja in zagon

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguracijska datoteka je v obliki [NestedText](https://nestedtext.org/) (razčlenjuje jo [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: ime Keyspace v API v2.
- `auto_create_keyspace`: ali naj se Keyspace ob odsotnosti samodejno ustvari prek PD.
- `worker_core_cnt`: število delovnih jeder; dodatno se samodejno dodeli 1 infrastrukturno jedro za CDC in GC.
- `plain_listen`: naslov poslušanja nešifrirane storitve.
- `admin_listen`: naslov poslušanja upravljalnega vmesnika in meritev nadzora.
- `default_tenant_timeout`: privzeta predloga časovne omejitve za nove najemnike (v milisekundah, `0` pomeni brez omejitve).
- `tls_mode`: način varnosti prenosa, podpira `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: z vejicami ločen seznam naslovov vozlišč PD.

Rezultati primerjalnih obremenitvenih testov so na [bench](https://atomgit.com/anydb/bench).
