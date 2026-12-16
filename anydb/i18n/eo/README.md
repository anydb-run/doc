# AnyDB

AnyDB estas disigita, multoprotokola datumobazo skribita tute en Rust. Bazita sur la [TiKV](https://github.com/tikv/tikv) ŝlos-vorta stokilo kaj senŝlosa po-kerna planado, ĝi nuntempe liveras PostgreSQL (PG) kaj Valkey (Redis) kiel la ĉeflinion, dum daŭre fortigante la komunan fondon de organizaĵo, katalogo, transakcio, indico, kaj ŝvelko-eksterigo. MariaDB (MySQL) kaj Oracle (IvorySQL) tenas siajn implementojn kaj testojn sed estas malebligitaj defaŭlte kaj translokigitaj al la vojpado.

Ĝi konsolidas multajn protokolojn sur ununura disigita stokilo, multutana kaj mezuradebleca fundamento, forigante la bezonon de apartaj amasaroj por malsamaj motoroj. Ĝi ankaŭ subtenas glatan horizontalan skaladon ĝis la dekmilionoj-skalon kaj povas gastigi milionojn da senaktivaj konektoj.

Krom funkcii kiel memstara ĉefa datumbazo, AnyDB povas esti rekte aldonita kiel repliko de ekzistanta ĉefa datumbazo PostgreSQL (PG) aŭ Valkey (Redis) por eksterloka sekurkopiado, senŝarĝigo de nur-legaj analizoj, kaj ioma migrado. La samaj kapabloj por MariaDB kaj Oracle restas en la vojkarto.

## Protokola Subteno

PostgreSQL kaj Valkey estas defaŭlte aktivigitaj sur la servilo kaj povas esti selekte forigitaj per Cargo-funkciaj flagoj. MariaDB kaj Oracle ne apartenas al la defaŭlta funkcia aro kaj postulas eksplícitan enmilitadon. Ĉiu protokolo aŭskultas sur aparta haveno kaj izolas sian propran Ŝlosilspacon per agordebla prefikso, permesante al unu TiKV-amaso gastigi plurajn AnyDB-instancojn sen interfero.

| Protokolo | Defaŭlta Haveno | Funkcia Flag | Defaŭlta Stato | Kompatibileco kaj Amplekso de Reploko |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktivigita | PostgreSQL 19 protokolo kaj ambaŭdirekta logika reploko per `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktivigita | Valkey 9.2 protokolo (RESP2 defaŭlte, kun RESP3-aldonigo per `HELLO 3`), Lua 5.1/Funkcio (RESP2 defaŭlte, kun RESP3 aktivigita per `setresp(3)`), kaj `PSYNC2`/AOF-reploko |
| MariaDB(MySQL) | `3306` | `mariadb` | Malaktivigita, vojkarto | MariaDB 11.8 protokolo kaj ambaŭdirekta Binlog-reploko |
| Oracle(IvorySQL) | `1521` | `oracle` | Malaktivigita, vojkarto | Semantiko bazita sur [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokolo kaj logikaj ŝanĝfluoj |

Ekstremfinaj regresaj testoj, kiuj kovras la kompatibilecon de la kerna labormaniero kun malfermfontaj aplikoj kaj administrilaj iloj, disponeblas en [compat](https://atomgit.com/anydb/compat).

## Repliko kaj Eksterloka Sekurkopiado

Per enĝesto de la nativa replika fluo de ĉiu protokolo, AnyDB povas sinkronigi datumojn kiel repliko, sen modifi ekzistantajn primarajn datumbazojn aŭ aplikan kodon:

- Eksterloka katastrofa resaniĝa sekurkopiado: abonu ŝanĝojn de supra primara datumbazaro trans datumcentroj kaj persiste konservu ilin centre en la sama TiKV-amaso.
- Nur-lega kaj raportoda ŝarĝodeĵaro: traktu nur-legajn komercajn demandojn, statistikajn eksportojn kaj sekurkopiajn eltirojn por redukti la ŝarĝon sur la fonta primara datumbazaro.
- Duflanka buopreventado kaj etapiga transigo: uzu transakciajn devenoidentigilojn por preventi replikajn buojn, kun subteno por duobla-skriboj komparado kaj transigaj provoj dum la migrado.

## Plurtenanteco kaj administrado

- Organiza kaj datumbazara izolado: subtenas `u64`-ajn organizajn identigilojn kaj `u64`-ajn datumbazajn identigilojn. Senaktiva organizaĵo konsumas nur proksimume 1 KB de metadatumoj kaj ne ricevas dediĉitajn fadenon aŭ malplenajn Regionojn.
- Koneksa horarado kaj senhidratiĝo: efektivigas per-kernan fiksadon kaj senŝlosilajn retajn eventociklojn per [hio](https://crates.io/crates/hio). La stato de senaktivaj konektoj povas esti senhidratiĝita kaj parkigita por teni la minimuman memortavolonombron sub kontrolo.
- Kvarnivela tempolima administrado: la plej malgranda ne-nula valoro tra la niveloj de organizaĵo, datumbazaro, uzanto kaj sesio estas uzata kiel la tempolimo, provizante unuformajn limigojn por malrapidaj demandoj kaj longdaŭraj transakcioj.
- Uzmezurado kaj kostalokado: provizas realtempajn statistikojn pri legoj kaj skriboj, komputado kaj stokado laŭ organizaĵo, datumbazaro kaj uzanto, faciligante la konstruon de plurorganiza faktursistemo.

## Masivecaj ujoj kaj ĉina vortosegmentado

- Stokado por centoj da milionoj da ujoj: Hash-, Set-, ZSet-, List-, Stream- kaj Bitmap-ujoj en Valkey (Redis) estas dividitaj en versiecajn subŝlosilojn kaj konservitaj en TiKV. Grandaj ujoj estas forigitaj per versia ŝanĝo kombinita kun asinkrona fona purigado, dum vekiĝoj por blokaj vicoj estas pilotitaj de ŝanĝofluoj kaj interkernaj sciigoj.
- Ĉina vortosegmentado kaj plenteksta serĉado: SQL-plenteksta serĉado kaj Valkey Search ambaŭ uzas [mcut](https://crates.io/crates/mcut) por ĉinan vortosegmentadon kaj [lexf](https://crates.io/crates/lexf) por normaligo de vortformoj por konstrui inversajn indeksojn.

## Vojaĝmapo: MariaDB kaj Oracle

La uzantvidebla livera amplekso por ĉi tiu fazo estas PostgreSQL, Valkey kaj la komuna fundamento. La protokolaj, dialektaj, sistemrigardaj, replikaj kaj kongruaj testaroj de MariaDB kaj Oracle restas en la deponejo kaj ĉe la regresia kontrolpunto, sed ili ne apartenas al la defaŭlta distribuado:

- La defaŭltaj Cargo-funkcioj de `app/srv` kaj `app/embed` enhavas nur `pg`, `valkey`, `builtin_all` kaj `pg_abi`; la konstruo de MariaDB aŭ Oracle postulas eksplicitan `mariadb`- aŭ `oracle`-funkcion.
- Kontejnaj kaj lokaj evoluigaj agordoj defaŭlte metas `mariadb.enabled` kaj `oracle.enabled` al `false`; dediĉitaj integraj agordoj povas reŝalti ilin.
- Iliaj taskokartoj troviĝas sub `issue/next/`, grupigitaj laŭ kongrua testaro, administrado, replikado, ekosistemaj aplikoj kaj rendimento. La nuna ĉefa linio ne asignas samtemparajn laborvojojn por ili.
- `./test.sh` kaj `./sh/clippy.sh` plu uzas `--all-features`, do la ekzistantaj testoj por ambaŭ motoroj restas regresia kontrolpunto anstataŭ nuna akcepta celo.

La reŝalto postulas malplenigi la P0/P1-akumon de PostgreSQL, Valkey kaj la komuna fundamento, provizi almenaŭ unu ripeteblan akceptan vojon per reala aplikaĵo, kaj konfirmi, ke ili ne denove prenas la komunan plenuman aŭ protokolan vojon.

## Modula strukturo

| Direktorio | Respondas pri |
| --- | --- |
| `core/` | Protokolo-neŭtralaj tipoj, aritmetika kodado, tuple-serialigo kaj vektorigita esprimuma pruigo |
| `codec/` | Binara kodado kaj kodo-generaj iloj |
| `kv/` | TiKV-gRPC-transporta tavolo, fluokontrolo, Keyspace-traktantoj kaj transakcia kunordigo |
| `engine/` | Katalogaj metadatoj, AutoID, indeksoj, transakcia stokado, retempa DDL, partigo kaj
| `pg/` | PostgreSQL kabloprotokolo, reta eniro, SPI, logika replikado, kaj servilo |
| `sql/` | SQL-analizo, optimumigilo, ĝenerado de plenumplanoj, sistemaj rigardoj, proceduraj lingvoj, kaj trigeroj |
| `plugin/` | Enkonstruitaj kromprogramoj kaj adaptantoj por kongrueco kun la PG C ABI |
| `app/` | Enkorpigita plenumanta medio, serva demono, kaj komandliniaj iloj |
| `tests/` | Kernaj kongruec-ekzamenoj kaj de-fino-ĝis-fino kontrolaj testkazoj |

## Rapida Ekstelo per Konteinedoj

Klono la memstaran [konteneran deploja-repozitorion de AnyDB](https://github.com/anydb-run/docker) por lanĉi demonstraĵan klusteron aŭ lokan evoluan medion kun enkonstruita konzolo per unu klako:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimuma kerna klustro (datuma persisto montita ĉe ./data/pd kaj ./data/tikv)
./up.js

# Aŭ lanĉu la unuklakan lokan evoluigan medion kun senpasa pgAdmin 4 kaj phpMyAdmin-konzolo
./dev.js
```

Por retoj en la ĉeftero de Ĉinio, vi povas uzi la AtomGit-adreson `https://atomgit.com/anydb/docker.git` anstataŭe; vidu [docker](https://atomgit.com/anydb/docker) por pliaj informoj pri agordaj opcioj kaj parametroj.

## Konstruado kaj funkciigo

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Agordaj dosieroj uzas la formaton [NestedText](https://nestedtext.org/) kaj estas analizataj per [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Nomo de la API v2-Ŝlosilspaco.
- `auto_create_keyspace`: Ĉu aŭtomate krei la Ŝlosilspacon per PD, se ĝi mankas.
- `worker_core_cnt`: Nombro de laboristaj kernoj. Unu kroma infrastruktura kerno estas aŭtomate asignita por CDC kaj GC.
- `plain_listen`: Aŭskulta adreso por neĉifritaj servoj.
- `admin_listen`: Aŭskulta adreso por la administra interfaco kaj monitoraj mezuroj.
- `default_org_timeout`: Defaŭlta tempolimito-ŝablono por nove kreitaj organizaĵoj, en milisekundoj (`0` signifas sen limo).
- `tls_mode`: Maniero de transporta sekureco; subtenas `disabled`, `allow`, kaj `require`.
- `tikv.pd_endpoint_li`: Per komoj apartigita listo de adresoj de PD-nodoj.

Vidu [bench](https://atomgit.com/anydb/bench) por rendimentaj streĉtestoj kaj komparaj rezultoj.
