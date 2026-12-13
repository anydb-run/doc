# AnyDB

AnyDB estas distribuita multaprotoza databazo skribita en pura Rust, konstruita sur la [TiKV](https://github.com/tikv/tikv) ŝlosvalora stokado kaj senbariera ĉiu-kerne disponado, kaj nate kompatas kvar protokolojn: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) kaj Valkey(Redis).

Ĝi kunfluas multajn protokolojn sur la saman distribuitan stokadon, multutenan kaj mezuran fundon, evitante apartajn amasojn por malsamaj inĝenoj; samtempe subtenas glatan horizontalan ampleksiĝon ĝis dek-milion-ŝkala grandeco kaj gastigon de milionoj da senaktivaj konektoj.

Krom funkcii kiel sendependa ĉefdatabazo, AnyDB ankaŭ povas rekta konekti kiel subdatabazo de ekzistantaj ĉefdatabazoj de PostgreSQL(PG), MariaDB(MySQL), Oracle kaj Valkey(Redis), por malproksima rezervkopiaĵo, nur-lega analiza disigo kaj graduala transloko.

## Protokola subteno

La servilo per defaŭlte ensŝaltas ĉiujn protokolojn, kiujn eblas adapti laŭ bezono per Cargo trajtŝaltiloj; ĉiu protokolo aŭskultas propran pordon kaj izolas sian Keyspace per konfigura prefikso, do unuopa TiKV amaso povas akomodi plurajn reciproke ne ĝenajn AnyDB-instantojn.

| Protokolo | Defaŭta pordo | Trajtŝaltilo | Kompateco kaj kopiado-ŝuko |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL-19-protokolo kaj `pgoutput` duaŝaj logika kopiado |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB-11.8-protokolo kaj Binlog duaŝaj kopiado |
| Oracle(IvorySQL) | `1521` | `oracle` | Referencanta la [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantikon, TNS-protokolon kaj logikan ŝanĝfluon |
| Valkey(Redis) | `6379` | `valkey` | Valkey-9.2-protokolo (per defaŭto RESP2, subtenante `HELLO 3` por ĝisalini al RESP3), Lua 5.1/Funkcioj (per defaŭto RESP2, subtenante `setresp(3)` por aktivigi RESP3) kaj `PSYNC2`/AOF kopiado |

Ĉef-flua kompateco kaj malfermitfontaj aplikoj, administrilaj iloj fin-al-fina rekurso-testoj troviĝas ĉe [compat](https://atomgit.com/anydb/compat).

## Subdatabazoj kaj malproksimaj rezervkopiaĵoj

Per la neologiaj kopi-ŝpoj de ĉiu protokolo, AnyDB povas kiel subdatabazo sinkronigi datumaĵojn, sen modifi ekzistantajn komercajn ĉefdatabazojn kaj aplikaĵ-kodon:

- Malproksima hazarda rezervkopiaĵo: transcentra abono de supraj ĉefdatabazaj ŝanĝoj, centra daŭrigo al la sama TiKV amaso.
- Nur-lega kaj raporta disigo: preni komercajn nur-legajn enketojn, statistikaĵajn ekportojn kaj rezervkopia-ŝovojn, malpremi la fontan ĉefdatabazon.
- Duaŝaja anti-ĉirklo kaj griza ŝovo: per transakcia fonta identigo eviti ĉirklajn kopiojn, subteni duoblan skribadon kaj ŝov-ekzercadon dum transloko.

## Multutenecon kaj gvidado

- Tenecon kaj datumbaza izolo: subtenas `u64`-ŝkalan tenecan kaj `u64`-ŝkalan datumbazan identigon; senakta teneco okupas nur ĉirkaŭ 1 KB da metadatumoj, ne aldonas sendependan fadenon aŭ malplenan Region.
- Konekta disponado kaj malsekigo: baze de [hio](https://crates.io/crates/hio) realizante ĉiu-kerne ligadon kaj senbarieran retprotokolan eventan cirkegon, senaktivaj konektaj statoj povas esti malsekigitaj kaj parkitaj por kontroli la memoran fundon.
- Kvarnivela temolimita gvidado: laŭ la kvar niveloj de teneco, databazo, uzanto kaj sesio preni la plej malgrandan ne-nulan valoron kiel temolimiton, unue restrikti malrapidajn enketojn kaj longajn transakciojn.
- Uzado-kontabiro: laŭ teneco, laŭ databazo, laŭ uzanto en reale tempre skrib-/leg-, komput- kaj stokado-uzadojn, por pli bone konstrui multutenan pagadon.

## Masivaj kontenejaj kaj ĉina vortigado

- Cent-milion-ŝkala konteniga stokado: sub Valkey(Redis) la Hash, Set, ZSet, List, Stream kaj Bitmap estas dividataj per versitaj subŝlosiloj kaj stokataj en TiKV; grandaj kontenaj forigoj okazas per versio-ŝovo kun fona nesinkrona purigo, blokaj vicoj vekiĝas per ŝanĝfluoj kaj inter-kernaj sciigoj.
- Ĉina vortigado kaj plenteksta serĉado: SQL-plenteksta serĉado kaj Valkey-serĉo komune uzas [mcut](https://crates.io/crates/mcut) ĉinan vortigadon kaj [lexf](https://crates.io/crates/lexf) vortradik-fusion por konstrui inversindikadon.

## Modula strukturo

| Katalogo | Respondableco |
| --- | --- |
| `core/` | Protokole ne-relecaj tipoj, aritmetika kodado, kopa seriligo kaj vektorizita esprimevali |
| `codec/` | Binara kodado kaj kodigo-generiloj |
| `kv/` | TiKV-gRPC transloka tavolo, flukontrolo, Keyspace-ŝlosilo kaj transakcia koordino |
| `engine/` | Kataloga metadatumoj, AutoID, indikoj, transakcia stokado, enlinia DDL, partigoj kaj plenteksta serĉado |
| `pg/` | PostgreSQL linia protokolo, reta aliro, SPI, logika kopiado kaj servilo |
| `sql/` | SQL-parsado, optimilo, ekzekut-plan-generado, sistemaj vidoj, proceza lingvo kaj trairoj |
| `plugin/` | Enkonstruitaj enplugoj kaj PG-C-ABI kompataj adaptigoj |
| `app/` | Enkonstruita ekzeka medio, serva daemonoj kaj komandililoj |
| `tests/` | Kerna kompateca takso kaj fin-al-fina kontrolaj kazoj |

## Rapida starto de la ujo

Klonu la sendependan [deponilon de AnyDB por ujo-deployado](https://github.com/anydb-run/docker), kaj per unu komando provu la demonstran klusteron aŭ la lokan evoluigan medion kun enkonstruita konzolo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimuma demonstra klusto (datumoj daŭripere montitaj ĉe ./data/pd kaj ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Aŭ startigu la lokan unu-komandon evoluigan medion kun senpasvorta pgAdmin-konzolo
cd dev && ./up.js
```

Por enlanda retaro, oni povas anstataŭe uzi la AtomGit-adreson `https://atomgit.com/anydb/docker.git`; pli da agordoj kaj klarigoj pri parametroj troviĝas en [docker](https://atomgit.com/anydb/docker).

## Konstrukto kaj ekzoko

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

La konfiguraciona dosiero uzas la [NestedText](https://nestedtext.org/) formaton (parsita per [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Nomo de API-v2-Keyspace.
- `auto_create_keyspace`: Ĉu aŭtomate krei per PD kiam Keyspace mankas.
- `worker_core_cnt`: Nombro de laboraj kerno, plus aŭtomate aldonata 1 baza infrastruktura kerno respondeca por CDC kaj GC.
- `plain_listen`: Adreso de la senŝifrita servila aŭskultado.
- `admin_listen`: Adreso de administrada kaj monitora indico-aŭskultado.
- `default_tenant_timeout`: Defaŭta temolimito ŝablono por novaj teneco (milisekundoj, `0` signifas neniu limo).
- `tls_mode`: Transloka sekureca reĝimo, subtenante `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Per komo dividita listo de PD-nodaj adresoj.

Por premitaj testoj kaj komparaj rezultoj vidu [bench](https://atomgit.com/anydb/bench).
