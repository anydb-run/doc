# AnyDB

AnyDB danegehek belavkirî ya pir-protokol e ku bi Rust-a saf hatiye nivîsandin, li ser hilanîna kilîd-nirx a [TiKV](https://github.com/tikv/tikv) û plansazkirina bêqefl a her core hatiye avakirin, û bi awayekî xwezayî bi çar protokolên PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) û Valkey(Redis) re lihevhatî ye.

Ew gelek protokolan li ser heman bingeha hilanîna belavkirî, pir-kirayî û pîvandinê kom dike, da ku ji bo motorên cuda komik bi cuda neyên domandin; her wiha berfirehkirina horîzontal a nerm a di bin asta deh mîlyonan de û mêvandariya mîlyonan girêdanên bêkar piştgirî dike.

Ji bilî ku wek danegeha serekî ya serbixwe bixebite, AnyDB dikare rasterast wek replîka danegehên serekî yên heyî PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) were girêdan, ji bo paşvegirtina li cihê din, veqetandina analîza tenê-xwendinê û koçberiya gav bi gav.

## Piştgiriya protokolan

Li aliyê serverê bi xwerû hemû protokol têne çalak kirin, û bi guheztinên taybetmendiyê yên Cargo dikare li gorî hewcedariyê were kêm kirin; her protokol li porteke cuda guhdarî dike, û bi pêşgireke mîhengbar her Keyspace ji hev vediqetîne, ji ber vê yekê komek TiKV dikare gelek sazgehên AnyDB yên bê destwerdan hilgire.

| Protokol | Porta xwerû | Guheztina taybetmendiyê | Qada lihevhatinê û replîkasyonê |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokola PostgreSQL 19 û replîkasyona mentiqî ya du alî bi `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokola MariaDB 11.8 û replîkasyona du alî ya Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Li gorî semantîka [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokola TNS û herikîna guhertinên mentiqî |
| Valkey(Redis) | `6379` | `valkey` | Protokola Valkey 9.2 (bi xwerû RESP2, piştgiriya bilindkirina RESP3 bi `HELLO 3`), Lua 5.1/Function (bi xwerû RESP2, piştgiriya çalakkirina RESP3 bi `setresp(3)`) û replîkasyona `PSYNC2`/AOF |

Testên regresyona dawî-bi-dawî yên lihevhatina herikîna sereke û sepanên çavkaniya vekirî, amûrên aliyê rêveberiyê li [compat](https://atomgit.com/anydb/compat) in.

## Ji depoyê û yedekgirtina dûr

Bi saya têketina herikîna kopiyê ya xwerû ya protokolan, AnyDB dikare bêyî guhertina depoya sereke ya karûbarê heyî û koda sepandinê, wekî depoya alîkar daneyan hevaheng bike:

- Yedekgirtina vegera ji felaketan a dûr: guhertinên depoya sereke ya jorîn ji navbera navendên daneyan ve abone dike û wan bi awayekî navendî di heman komê TiKV de bi domdarî diparêze.
- Parvekirina xwendinê tenê û raporê: daxwazên xwendinê tenê yên karûbarê, derxistina statîstîkan û kişandina yedekan digire ser xwe, da ku zexta li ser depoya sereke ya çavkanî kêm bike.
- Parastina dualî ya dijî çerxê û veguhastina gav-bi-gav: bi nîşankirina çavkaniya tranzaksiyonan ji kopiyên çerxê diparêze û di dema koçkirinê de berawirdkirina nivîsandina dualî û manevrayên veguhastinê piştgirî dike.

## Pir-xwedî û rêveberî

- Veqetandina xwedî û daneygehê: nîşanderên xwedî yên asta `u64` û daneygehên asta `u64` piştgirî dike; xwediyên vala tenê nêzîkî 1 KB metadaneyan digirin, bêyî ku têl an Region-ên vala yên serbixwe veqetînin.
- Rêxistina girêdanê û hişkkirinê: li ser bingeha [hio](https://crates.io/crates/hio), girêdana her navendê û çerxa bûyerên torê ya bêqefl pêk tîne; rewşa girêdanên vala dikare were hişkkirin û rawestandin da ku asta bingehîn a bîrê were kontrolkirin.
- Rêveberiya dema derengiyê ya çar-astî: li gorî xwedî, daneygeh, bikarhêner û rûniştinê, nirxa herî biçûk a ne-sifir wekî sînorê dema derengiyê digire û daxwazên hêdî û tranzaksiyonên dirêj bi awayekî yekgirtî sînordar dike.
- Parvekirina hesabên bikaranînê: bikaranîna xwendin-nivîsandin, hesabkirin û depokirinê li gorî xwedî, daneygeh û bikarhêner di dema rastîn de statîstîk dike, da ku avakirina pergala hesabkirinê ya pir-xwedî hêsan bike.

## Konteynerên gelek û parvekirina peyvên Çînî

- Depokirina bi sedan milyon konteyneran: Hash, Set, ZSet, List, Stream û Bitmap di Valkey(Redis) de li gorî mifteyên jêrîn ên guhertoyî tên parçekirin û di TiKV de tên depokirin; jêbirina konteynerên mezin bi guhertina guhertoyan û paqijkirina paşve ya asînkron tê temamkirin, û rêzên astengkirî bi herikîna guhertinê û agahdarkirina navbera navendan tên hişyarkirin.
- Tokenîzasyona çînî û lêgerîna tevahî-nivîsê: Lêgerîna tevahî-nivîsê ya SQL û lêgerîna Valkey bi hev re tokenîzasyona çînî ya [mcut](https://crates.io/crates/mcut) û lematîzasyona [lexf](https://crates.io/crates/lexf) bikar tînin da ku îndeksa berevajî ava bikin.

## Struktura modûlê

| Peldank | Erk |
| --- | --- |
| `core/` | Cureyên bêprotokol, kodkirina arîtmetîk, serialîzasyona tuple û nirxandina îfadeya vektorî |
| `codec/` | Amûrên kodkirina binarî û hilberîna kodê |
| `kv/` | Qata veguhastinê ya TiKV gRPC, kontrola herikînê, destikên Keyspace û hevrêzkirina transaksiyonan |
| `engine/` | Metedata peldankan, AutoID, îndeks, hilanîna transaksiyonan, DDL-ya serhêl, dabeşkirin û lêgerîna tevahî-nivîsê |
| `pg/` | Protokola têl a PostgreSQL, gihîştina torê, SPI, dubarekirina mentiqî û aliyê serverê |
| `sql/` | Parsekirina SQL, optimîzker, hilberîna plana bicihanînê, dîmenên pergalê, zimanê prosedurî û trigger |
| `plugin/` | Pêvekên berfirehkirinê yên navxweyî û adaptera lihevhatinê ya PG C ABI |
| `app/` | Runtime-ya vehewandî, daemona xizmetê û amûrên rêzika fermanê |
| `tests/` | Testên nirxandina lihevhatina bingehîn û rastpêvajiya dawî-bi-dawî |

## Destpêkirina bilez a konteyneran

Tenê [depoya belavkirina konteynerên AnyDB](https://github.com/anydb-run/docker) a serbixwe klone bikin da ku bi yek klîkê komeke nîşandanê an jî hawîrdoreke pêşxistina herêmî ya bi konsola hundirîn biceribînin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Komeke nîşandanê ya herî kêm (daneyên mayînde li ./data/pd û ./data/tikv tên girêdan)
mkdir -p data/pd data/tikv && docker compose up -d

# An jî hawîrdoreke pêşxistina herêmî ya bi yek klîkê û konsola pgAdmin a bêşîfreyê dest pê bikin
cd dev && ./up.js
```

Ji bo torên navxweyî, hûn dikarin cihê wê navnîşana AtomGit `https://atomgit.com/anydb/docker.git` bi kar bînin; ji bo agahiyên zêdetir ên mîheng û parametran, binêrin [docker](https://atomgit.com/anydb/docker).

## Avakirin û Xebitandin

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfîgurasyon bi formata [NestedText](https://nestedtext.org/) tê bikaranîn (ji aliyê [serde_nt](https://crates.io/crates/serde_nt) ve tê parsekirin):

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

- `keyspace`: Navê Keyspace ya API v2.
- `auto_create_keyspace`: Ka dema Keyspace tune be bi PD bixweber were afirandin.
- `worker_core_cnt`: Hejmara navendên kar; wekî din 1 navenda bingehîn bixweber tê veqetandin ji bo CDC û GC.
- `plain_listen`: Adresa guhdarîkirina xizmeta nivîsa sade.
- `admin_listen`: Adresa guhdarîkirina aliyê rêveberiyê û pîvanên çavdêriyê.
- `default_tenant_timeout`: Şablona dema betalê ya standard a kirêkarên nû (mîlîçirke, `0` tê wateya bêsînor).
- `tls_mode`: Moda ewlehiya veguhastinê, `disabled`, `allow` û `require` piştgirî dike.
- `tikv.pd_endpoint_li`: Lîsteya adresên girêdanên PD yên bi vîrgul veqetandî.

Encamên ceribandina performansê û berawirdkirinê li [bench](https://atomgit.com/anydb/bench) bibînin.
