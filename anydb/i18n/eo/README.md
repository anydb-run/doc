<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eo/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eo/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eo/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eo/mobile.24.svg" width="100%" alt="Klaku por provi AnyDB, multoprotokolan distribuitan datumbazon" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB estas distribuita multi-protokola datumbazaro tute verkita per Rust. Ĝi baziĝas sur la [TiKV](https://github.com/tikv/tikv) ŝlosilo-

Ĝi kunfusas plurajn protokolojn en unuigitan fundamenton de distribuita stoĝo, multutenteco kaj uz-kvanta mezurado, sen bezoni sendependajn amasojn por malsamaj injenoj. Ĝi subtenas glatan horizontalan etendebon, etendeblan ĝis skalo de dek-milionoj, kaj povas porti milionojn da malplenaj konektoj.

Krom funkcii kiel sendependa ĉefdatumbazaro, AnyDB povas ankaŭ esti rekta kopio de ekzistanta PostgreSQL (PG) aŭ Valkey (Redis) ĉefdatumbazaro, por malloka rezerv-kopio, nurlega analiza ŝarĝo kaj inkrementa transloko. La samaj kapabloj por MariaDB kaj Oracle restas en la voja plano.

## Protokola subteno

PostgreSQL kaj Valkey estas defaŭlte aktivigitaj sur la servilo, kaj povas esti adaptitaj laŭbezone per Cargo trajto-flagoj. MariaDB kaj Oracle ne apartenas al la defaŭlta trajto-aro, kaj postulas eksplicitan aktivigon. Ĉiu protokolo aŭskultas sendependan poŭton, kaj izolas sian propran ŝlosilspacon per konfigurebla antaŭsufikso, ebligante ke unu TiKV amaso gastigu plurajn AnyDB instancojn sen reciproka interrompo.

| Protokolo | Defaŭlta poŭto | Trajto-flago | Defaŭlta stato | Kongruemo kaj kopie-amo |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktivigita | PostgreSQL 19 protokolo kaj bidirekta logika kopiejo baze sur `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktivigita | Valkey 9.2 protokolo (defaŭlte RESP2, al RESP3 per `HELLO 3`), Lua 5.1/funkcioj (defaŭlte RESP2, RESP3 aktivigita per `setresp(3)`) kaj `PSYNC2`/AOF kopiejo |
| MariaDB(MySQL) | `3306` | `mariadb` | Malaktivigita, voja plano | MariaDB 13.2 protokolo kaj bidirekta Binlog kopiejo |
| Oracle(IvorySQL) | `1521` | `oracle` | Malaktivigita, voja plano | Semantiko, TNS protokolo kaj logika ŝanĝa fluo baze sur [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

Fin-ŝtelaj reĝesaj testoj kovrantaj la kongruemon kun malfermfontaj aplikoj kaj la kernaj administrilaj laborfluoj, vidu [compat](https://atomgit.com/anydb/compat).

## Kopioj kaj mallokaj rezerv-kopioj

Per la enfluigo de la genaj kopie-fluoj de ĉiu protokolo, AnyDB povas sinkronigi datumojn kiel kopio, sen modifi la ekzistantajn ĉefdatumbazarojn aŭ aplik-kodon:

- Malloka katastro-rezerv-kopio: aboni la ŝanĝojn de la supraj ĉefbazaroj trans datumcentroj, kaj kolektive perservivi ilin en la sama TiKV amaso.
- Nurlega kaj raporta ŝarĝa divido: trakti nurlegajn negocajn enketojn, statistikajn eksportojn kaj rezerv-kopiajn pendumojn, por redukti la ŝarĝon sur la fonta ĉefbazaro.
- Bidirekta cirkvita malebligo kaj etapiza tranĉo: uzi transakciajn font-identigilojn por malhelpi kopie-cirkvojn, subtenante duoblan-skrivan komparadon kaj tranĉ-ekzercojn dum la transloko.

## Multutenecon kaj gvidado

- Organiza kaj datumbazara izolo: subtenas `u64` organizajn identigilojn kaj `u64` datumbazarajn identigilojn. Malplena organizo konsumas nur ĉirkaŭ 1 KB metadatumojn, ne aldonas specialan fadenon aŭ malplenan Region.
- Konekta dispono kaj stato-eldeso: per [hio](https://crates.io/crates/hio) atingi po-neron ligan kaj senŝlosilan retan eventan cirklon. La stato de malplenaj konektoj povas esti eldesigita kaj suspendita, por teni la memoran bazon en racia gamo.
- Kvar-ranga tempolimita gvidado: preni la plej malgrandan nenulan valoron el la organizo-, datumbazara-, uzanta- kaj sesiaj niveloj kiel tempolimitan supran limon, aplikante unuigitan restriktadon al malrapidaj enketoj kaj longaj transakcioj.
- Uz-kvanta mezurado kaj kost-aldono: realtempe statistiki la leg-skriv-, komput- kaj stoĝ-uzon laŭ organizo, datumbazaro kaj uzanto, faciligante la konstruon de mult-organizan taksi-sistemon.

## Superskalaĵaj kontejnero kaj ĉina vortigo

- Dek-milionoj da kontejnera stoĝo: La Hash, Set, ZSet, List, Stream kaj Bitmap kontejnero en Valkey (Redis) estas dividitaj en versitajn subŝlosilojn kaj metitaj en TiKV. Grandaj kontejnero estas forigitaj per versio-ŝanĝo kun asinka fona purigo, dum la veka de blokaj vicoj estas movata de ŝanĝ-fluoj kaj inter-neraj avizoj.
- Ĉina vortigo kaj plenteksa serĉado: SQL plenteksa serĉado kaj Valkey Search ambaŭ uzas [mcut](https://crates.io/crates/mcut) por ĉina vortigo, kaj [lexf](https://crates.io/crates/lexf) por vorta form-normaligo por konstrui enversan indekson.

## Voja plano: MariaDB kaj Oracle

La uzanta liver-amo ĉi-faze inkluzivas PostgreSQL, Valkey kaj komunan bazajn komponentojn. La protokoloj, dialektoj, sistemaj vidkampo, kopiejo kaj kongruemeco de MariaDB kaj Oracle restas en la kod-baŭzo kaj reĝesa test-limigo, sed ne estas inkluditaj en la defaŭlta eldon-versio:

- La defaŭltaj Cargo trajtoj de `app/srv` kaj `app/embed` enhavas nur `pg`, `valkey`, `builtin_all` kaj `pg_abi`; konstrui MariaDB aŭ Oracle postulas eksplicitan aktivigon de la `mariadb` aŭ `oracle` trajto.
- Kontejneraj kaj lokaj disvolvaj konfiguracioj defaŭlte metas `mariadb.enabled` kaj `oracle.enabled` al `false`; specialaj integra konfiguracioj povas reaktivigi ilin.
- Kunrilataj task-kartoj troviĝas en la `issue/next/` dosieraro, grupigitaj laŭ kategorioj: kongruemeco, administrado, kopiejo, ekosistemaj aplikoj kaj rendimento. La nuna ĉef-brancho ankoraŭ ne asignis paralelan disvolvan vojon al ili.
- `./test.sh` kaj `./sh/clippy.sh` daŭre uzas `--all-features`, do la ekzistantaj testoj por ambaŭ injenoj daŭre funkcias kiel reĝesa test-limigo, ne kiel nuna akcepto-celo.

Por reaktivigi ilin, unue necesas fini la P0/P1 enbakajn taskojn de PostgreSQL, Valkey kaj komuna bazaj komponentoj, provi almenaŭ unu reprodukeblan realan aplik-akcept-vojon, kaj konfirmi ke ili ne denove okupos la komunan eksekut-ilon aŭ protokolan vojon.

## Modula strukturo

| Katalogo | Respondableco |
| --- | --- |
| `core/` | Protokol-nezorgaj tipoj, traka kodigo/dekodado, aritmetika kodigo, tupla serialigo, plenteksa baz-arkitekturo kaj vektoriza espruma valorigo |
| `net/` | Trans-protokola komuna retaj prumoj kaj aŭskult-ilo montado |
| `kv/` | TiKV gRPC transloka strato, kunprocesiloj, trafika kontrolo, Keyspace-pojnoj kaj transakcia koordino |
| `engine/` | Kataloga metadatumoj, AutoID, indeksoj, transakcia stoĝo, reta DDL, sekcioj, plenteksa serĉado, organiza katalogo, uz-kvanta mezurado kaj ŝanĝa kaptado |
| `sql/` | SQL-dialektoj, meza reprezentado, planoptimumigo, plenumilo, virtuala maŝino kaj gatililoj |
| `db/pg/` | Protokolo de PostgreSQL, analizado, ligado, reta aliro, motoro, sistemaj rigardiloj kaj logika kopiado |
| `db/valkey/` | Protokolo de Valkey, stokado, servilo, kopiado, vicoj, Lua, JSON kaj serĉado |
| `db/mariadb/`、`db/oracle/` | Protokoloj kaj realigoj de MariaDB kaj Oracle en la vojkarto |
| `plugin/` | Enkonstruitaj kromprogramoj kaj adaptantoj kongruaj kun PG C ABI |
| `app/` | Enkorpigita rultempo, servaj demonoj, administraj interfacoj kaj komandliniaj iloj |
| `dev/` | Testaj simuliloj kaj helpaj rultempoj por programado |
| `tests/` | Testokazoj por ĉefa kongruecavaliado kaj ekde-ĝis-fina validigo |

## Rapida komenco per ujoj

Kopiu la sendependan [ujo-deploit-repozitorion de AnyDB](https://github.com/anydb-run/docker), kaj per unu komando lanĉu demonstran klusteron aŭ lokan programadan medion kun enkonstruita kontrolpanelo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimuma kerna klustero (datenoj estas konstante konservataj en ./data/pd kaj ./data/tikv)
./up.js

# Aŭ lanĉu per unu-komanda loka programada medio, kiu inkluzivas senpaŝan pgAdmin 4 kaj phpMyAdmin-kontrolpanelojn
./dev.js
```

Por retoj en kontinenta Ĉinio, anstataŭe uzu la AtomGit-adreson `https://atomgit.com/anydb/docker.git`; por pliaj informoj pri agordaj opcioj kaj parametroj, konsultu [docker](https://atomgit.com/anydb/docker).

## Konstrukto kaj ekzoko

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ruli testojn

Rulu `./test.sh` en la radika dosierujo de la repozitorio por aktivigi ĉiujn funkciojn, plenumi ordinarajn testojn kaj resumi malsukcesojn. Dum programado uzu `-p` por elekti paketojn kaj `--test` por elekti testgrupojn, evitante kompili nekoncernajn testojn. Fine oni povas aldoni fragmenton de testokazo.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

La testokazoj de Valkey pri permesoj, komandoj, reto, pipoj kaj stokado troviĝas respektive sub `access`, `command`, `network`, `pipeline` kaj `storage`. Aldonu novajn testokazojn al la koncerna dosierujo kaj registru la modulon en `main.rs`. Testoj bezonantaj sendependan ĝeneralan alokilon devas esti aparte kompilitaj.

La administra interfaco havas sendependan laborzonon; rulu `./app/admin/test.sh` por kontroli lokajn permesojn kaj legadon-skribadon de uzokvantoj. Aldonu `--all` por samtempe validigi veran malfermitan datumbazon, komputgrupojn kaj mezurajn procedurojn; antaŭe necesas konstrui `anydbd`.

### Agordoj

La agorddosieroj uzas la formaton [NestedText](https://nestedtext.org/) kaj estas analizataj per [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: la antaŭmetaĵo de la API v2-klavospaco komuna por ĉiuj motoroj.
- `node_id`: la tutmonde unika numero de la komputa nodo.
- `auto_create_keyspace`: ĉu, se la klavospaco ne ekzistas, ĝi estu aŭtomate kreita per PD.
- `worker_core_cnt`: la nombro de laboraj kernoj. La sistemo aŭtomate aldonos unu infrastrukturan kernon por CDC kaj GC.
- `admin_listen`: la aŭskulta adreso de la administra interfaco kaj monitoraj indikiloj.
- `default_org_timeout`: la defaŭlta limtempa ŝablono por nove kreitaj organizaĵoj, en milisekundoj
- `tls_mode`：Transmisa sekureca reĝimo; subtenas `disabled`, `allow` kaj `require`, kaj la du lastaj postulas samtempan agordon de `tls_cert` kaj `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`：Ĉiu motoro havas sendependan agordosekcion; `enabled` regas la ŝalton de aŭskultado, kaj `plain_listen` agordas la adreson por neĉifrita aŭskultado.
- `valkey.inline_value_max_byte`：Maksimuma limo por enlinia konservado de valoroj; super tiu limo la valoroj estas transdonitaj al la fragmentita vojo.
- `tikv.pd_endpoint_li`：Komato-separita listo de adresoj de PD-nodoj.

## Antaŭkompilataj eldonoj kaj interplatforma konstruado

Ĉiufoje kiam oni puŝas la etikedon `pg-v*`, la laborfluo paralele konstruas en Linux-kontejnero eldonpakaĵojn por ses celoj (Linux, macOS kaj Windows (MSVC)) (`anydb.pg-<os>-<arch>.tar.zst` kaj `SHA256SUMS.txt`), kaj publikigas ilin ĉe GitHub Releases.

Loka provkonstruado, verifiko kaj unuklaka eldona procezo:

```bash
# Loke per Docker kruccompili kaj kontroli ĉiujn celojn (defaŭlte uzante la bildfonton ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Antaŭrigardu aŭ plenumu la unuklakan eldonon (ĝisdatigu VERSION, komitu, etikedu kaj puŝu al GitHub per SSH)
./dist.js --dry-run
./dist.js
```

Stratigitaj mediovariabloj (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), tempigitaj bildĝisdatigoj kaj klarigoj pri laborfluo-skriptoj — vidu [Interplatforma eldono kaj daŭra integriĝo](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Por informoj pri rendimentaj strestestoj kaj komparaj rezultoj, konsultu [bench](https://atomgit.com/anydb/bench).
