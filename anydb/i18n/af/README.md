<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/af/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/af/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/af/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/af/mobile.24.svg" width="100%" alt="Klik om AnyDB se multi-protokol gedistribueerde databasis te probeer" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB is 'n volledig in Rust ontwikkelde verspreide multi-protokol-databasis. Dit is gebaseer op [TiKV](https://github.com/tikv/tikv) sleutel

Dit integreer verskeie protokole op 'n verenigde verspreide stoor-, multi-tenant- en verbruiksmetingsfundament, sonder om onafhanklike klusters vir verskillende enjins te moet handhaaf. Dit ondersteun gladde horisontale skaling tot op skaal van tientjone miljoene en kan miljoene idle verbindings dra.

Besoens as 'n onafhanklike primêre databasis, kan AnyDB direk as 'n repliek gemonteer word op 'n bestaande PostgreSQL (PG) of Valkey (Redis) primêre databasis, vir offsite-backup, slegs-lees analise-aflossing en inkrementele migrasie. Gelykwaardige vermoëns vir MariaDB en Oracle is steeds op die roeteplan.

## Protokolondersteuning

PostgreSQL en Valkey is per verstek op die bedienerkant geaktiveer en kan op eis bygesny word deur Cargo-funksievlagte. MariaDB en Oracle behort nie tot die verstek-funksiestel nie; hulle moet ekspliesie geaktiveer word. Elke protokol luister op 'n onafhanklike port en isoleer sy eie sleutelspasie deur 'n konfigureerbare voorvoegsel, sodat 'n enkele TiKV-kluster verskeie AnyDB-instanties kan gasheer sonder mekaar te belemmer.

| Protokol | Verstekport | Funksievlag | Verstekstatus | Kompatibiliteit en replikasie-omvang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Geaktiveer | PostgreSQL 19-protokol en tweerigting logiese replikasie gebaseer op `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Geaktiveer | Valkey 9.2-protokol (per verstek RESP2, opgegradeer na RESP3 deur `HELLO 3`), Lua 5.1/funksies (per verstek RESP2, RESP3 geaktiveer deur `setresp(3)`) en `PSYNC2`/AOF-replikasie |
| MariaDB(MySQL) | `3306` | `mariadb` | Gedeactiveer, roeteplan | MariaDB 13.2-protokol en tweerigting Binlog-replikasie |
| Oracle(IvorySQL) | `1521` | `oracle` | Gedeactiveer, roeteplan | Semantiek gebaseer op [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol en logiese veranderingstroom |

Uiteinde-na-uiteinde regressietesting wat kernwerkstroomkompatibiliteit met oopbronne-toepassings en bestuurstools dek; sien [compat](https://atomgit.com/anydb/compat) vir meer besonderhede.

## Repliek en offsite-backup

Deur die inheemse replikasiestrome van elke protokol te absorbeer, kan AnyDB data in repliekmodus sinkroniseer sonder om die bestaande primêre databasis of toepassingskode te wysig:

- Offsite-rampback-up: Abonneer op veranderinge by die stroomop primêre database oor datastamme heen en persist hulle sentraal na dieselfde TiKV-kluster.
- Slegs-lees- en beriglaa-afvloeistroom: Hanteer slegs-lees gesigsvrae, statistiese uitvoer en backup-ophaling om die laai op die bronprimêre database te verlig.
- Tweerigting lusvoorkom en gefaseerde oorhandiging: Maak gebruik van transaksiebronsidentifiseerders om replikasie-lusse te voorkom en ondersteun dubbelskryf-vergelyking en oorhandigings-oefeninge tydens migrasie.

## Multi-tenant en bestuur

- Organisasie- en databasis-isolering: Ondersteun `u64`-organisasie-identifiseerders en `u64`-databasis-identifiseerders. 'n Idle organisasie verbruik slegs ongeveer 1 KB metadata; geen toegewyde draede of leë Regions word toegewys nie.
- Verbindingsskedulering en toestand-dedehidrasie: Met behulp van [hio](https://crates.io/crates/hio) word per-kern-binding en sluitelose netwerk-gebeurtenislusse gehandhaaf. Idle verbindingsstato's kan gedehidreer en opgesom word om die geheuebasislyn binne redelike grense te hou.
- Vier-vlak tydelap-bestuur: Die kleinste nie-nul-waarde oor die organisasie-, databasis-, gebruiker- en sessievlakke word as die tydelap-bo-hpergrens gebruik, wat 'n vereinigde beperking op stadige vrae en lang transaksies plaas.
- Verbruiksmeting en koste-verdeling: Lees/skryf-, berekenings- en stoorverbruik word in regtydstatisiek bygebring per organisasie, databasis en gebruiker, wat die bou van 'n multi-organisasie-betasingsisteemoontlik maak.

## Ultra-skale konteneiers en Chinese woordsegmentasie

- Honderde miljoen konteneier-stoor: Hash, Set, ZSet, List, Stream en Bitmap-konteneiers in Valkey (Redis) word opgesny in versie-bepaalde sub-sleutels en in TiKV gestoor. Groot konteneiers word deur versieskakeling met asynkrone agtergrond-opruiming verwyder, en blokkerende reeks-ontwaking word deur veranderingstrome en kern-tussen-notifikasie aangedryf.
- Chinese woordsegmentasie en voltekstsoektog: SQL-voltekstsoektog en Valkey Search gebruik albei [mcut](https://crates.io/crates/mcut) vir Chinese woordsegmentasie en [lexf](https://crates.io/crates/lexf) vir woordvorm-normering om omgekeerde indekse op te bou.

## Roeteplan: MariaDB en Oracle

Die gebruikersgerigte leweringsofwang vir hierdie fase sluit PostgreSQL, Valkey en gedeelde fondamentkomponente in. Die protokole, dialekte, stelselaansigte, replikasie en kompatibiliteitssiete vir MariaDB en Oracle word steeds in die kodebasis en regressietesting-gange gehandhaaf, maar word nie in die verstek-uitgawe insluit nie:

- Die verstek-Cargo-funksies van `app/srv` en `app/embed` sluit slegs `pg`, `valkey`, `builtin_all` en `pg_abi` in; om MariaDB of Oracle op te bou, moet die `mariadb`- of `oracle`-funksie ekspliesie geaktiveer word.
- Konteneier- en plaaslike ontwikkelingskonfigurasies stel `mariadb.enabled` en `oracle.enabled` per verstek na `false`; gespesialiseerde integrasiekonfigurasies kan hulle hervestig.
- Die verbonke taakkaarte is in die `issue/next/`-gids, gegroep per kategorieë soos kompatibiliteitssiete, bestuur, replikasie, ekosisteetoepassings en prestatie. Die huidige hooflyn het nog nie parallelle ontwikkelingskanaale vir hulle toegewys nie.
- `./test.sh` en `./sh/clippy.sh` gebruik steeds `--all-features`, dus dien die bestaande toetse vir beide enjins nog as regressietesting-gange en nie as die huidige aanvaardingstogmerke nie.

Om hulle hervestig te moet, moet die P0/P1 opgesomde take vir PostgreSQL, Valkey en gedeelde fondamentkomponente eers voltooi word, minstens een reproduceerbare werklike toepassing-aanvaardingstogmoet verskaf word, en dit bevestig word dat hulle nie weer die gedeelde uittreier of protokolpanne sal beset nie.

## Modulêre struktuur

| Gids | Verantwoordelikheid |
| --- | --- |
| `core/` | Protokoelonafhanklike tipes, raam-kodeer/ontkodeer, aritiese kodering, touple-serialisering, voltekstfundamente en vektoriseerde uitdrukking-uitwaardering |
| `net/` | Oor-protokol-gedeelde netwerkprimitiwe en luisterassemblage |
| `kv/` | TiKV gRPC-oordraglaag, co-processors, strokkontrole, Keyspace-handvatsels en transaksie-koördinasie |
| `engine/` | Verstek-metadata, AutoID, indekse, transaksie-stoor, aanlyn DDL, partisionering, voltekstsoektog, organisasie-verse, verbruiksmeting en veranderingvang |
| `sql/` | SQL-dialekte, tussenvoorstelling, planoptimalisering, uitvoerder, virtuele masjien en snellers |
| `db/pg/` | PostgreSQL-protokol, ontleding, binding, netwerktoegang, enjin, stelsel-uitsigte en logiese replikasie |
| `db/valkey/` | Valkey-protokol, berging, bediener, replikasie, toue, Lua, JSON en soektogte |
| `db/mariadb/`、`db/oracle/` | MariaDB- en Oracle-protokolle en -implementasies in die padkaart |
| `plugin/` | Ingeboude uitbreidingsproppe en PG C ABI-versoenbare aanpassers |
| `app/` | Ingebedde draaityd, diensdemon, bestuurskoppelvlak en opdragreëlinstrumente |
| `dev/` | Toetsvervangings en ontwikkelingsondersteunende draaityd |
| `tests/` | Kernversoenbaarheidsevaluasies en end-tot-end-verifiëringstoetsgevalle |

## Vinnige begin met houere

Kloon die onafhanklike [AnyDB-houerverspreidingshulpbron](https://github.com/anydb-run/docker) om met een klik 'n demonstrasiekluster of 'n plaaslike ontwikkelingsomgewing met 'n ingeboude beheerkonsole te begin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimale kernkluster (data word aanhoudend aan ./data/pd en ./data/tikv gekoppel)
./up.js

# Of begin met die eenklik-plaaslike ontwikkelingsomgewing, wat pgAdmin 4 en phpMyAdmin-konsoles sonder wagwoord insluit
./dev.js
```

Vir netwerke in die Chinese vasteland kan die AtomGit-adres `https://atomgit.com/anydb/docker.git` as alternatief gebruik word; vir meer inligting oor konfigurasie-opsies en parameters, raadpleeg [docker](https://atomgit.com/anydb/docker).

## Bou en uitvoering

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Toetse uitvoer

Voer `./test.sh` in die hulpbron se wortelkatalogus uit om alle funksies in te skakel, gewone toetse uit te voer en mislukte items op te som. Gebruik tydens ontwikkeling `-p` om pakkette en `--test` om toetsgroepe te kies, sodat onrelevante toetse nie gekompileer word nie. Voeg aan die einde 'n fragment met die toetsgeval se naam by indien nodig.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey se toestemmings-, opdrag-, netwerk-, pyplyn- en bergingstoetsgevalle is onderskeidelik onder `access`, `command`, `network`, `pipeline` en `storage`. Voeg nuwe toetsgevalle by die toepaslike katalogus en registreer die module in `main.rs`. Toetse wat 'n onafhanklike globale toewysingsprogram benodig, moet afsonderlik gekompileer word.

Die bestuurskoppelvlak het 'n onafhanklike werkruimte; voer `./app/admin/test.sh` uit om plaaslike toestemmings en lees-/skryfgebruik te kontroleer. Voeg `--all` by om ook werklike databasisopenings, berekeningsgroepe en metingsverrigtings te verifieer; `anydbd` moet vooraf gebou word.

### Konfigurasie

Die konfigurasielêer gebruik die [NestedText](https://nestedtext.org/)-formaat en word deur [serde_nt](https://crates.io/crates/serde_nt) ontleed:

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

- `keyspace_prefix`: Die API v2-sleutelruimtevoorvoegsel wat deur alle enjins gedeel word.
- `node_id`: 'n Globaal unieke identifikasienommer vir die berekeningsknooppunt.
- `auto_create_keyspace`: Of die sleutelruimte outomaties deur PD geskep word indien dit nie bestaan nie.
- `worker_core_cnt`: Die aantal werkkerns. Die stelsel sal outomaties 'n ekstra infrastruktuurkern vir CDC en GC toeskryf.
- `admin_listen`: Die luisteradres vir die bestuurskoppelvlak en moniteringsmetrieke.
- `default_org_timeout`: Die verstek-oortydsskema vir nuut geskepte organisasies, in millisekondes (`0` beteken geen beperking nie).
- `tls_mode`: Die oordragveiligheidsmodus; `disabled`, `allow` en `require` word ondersteun. Die laaste twee vereis dat sowel `tls_cert` as `tls_key` gekonfigureer word.
- `pg`, `mariadb`, `oracle`, `valkey`: Onafhanklike konfigurasieafdelings per enjin; `enabled` beheer die luisterskakelaar, en `plain_listen` konfigureer die klare-tekst-luisteradres.
- `valkey.inline_value_max_byte`: Die limiet vir inlyn-bergings van waardes; waardes wat hierdie limiet oorskry, word na die geblokkeerde pad verskuif.
- `tikv.pd_endpoint_li`: 'n Komma-geskeerde lys van PD-knooppuntadresse.

## Voorgemikte vrystellings en kruisplatformbou

Elke keer wanneer `pg-v*`-merke ingedien word, bou die werkstroom gelyktydig in Linux-konteiners vrystellingspakkette vir ses teikens op Linux, macOS en Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` en `SHA256SUMS.txt`) en stel hulle op GitHub Releases vrystel.

Lokale voorskouprosesse vir bou, verifikasie en eenklikvrystelling:

```bash
# Plaaslike Docker-kruiskompilering en verifikasie van alle teikens (standaard gebruik die ci/env/local.env-beeldbron)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Voorskou of voer 'n eenklikvrystelling uit (werk VERSION by, dien in, voeg 'n merk by en stuur via SSH na GitHub)
./dist.js --dry-run
./dist.js
```

Vir gelaagde omgewingsvariabels (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), gereelde beeldopdaterings en verduidelikings oor werkstroomskripsies, sien [Kruisplatformvrystelling en deurlopende integrasie](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Vir inligting oor prestasiebelastingtoetse en vergelykende resultate, raadpleeg [bench](https://atomgit.com/anydb/bench).
