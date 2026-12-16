# AnyDB

AnyDB bingeha daneyên belavkirî, pir-protokolek e ku bi tevahî bi Rust hatiye nivîsandin. Li ser bingeha depoya key-value ya [TiKV](https://github.com/tikv/tikv) û planerina bêqeflê ya her navendê hatiye avakirin, niha PostgreSQL (PG) û Valkey (Redis) wekî rêza sereke pêşkêş dike, di heman demê de bingeha hevpar a organîzasyonê, katalogê, tranzaksiyonê, indeksê û berhevkirina çopê hişk dike. MariaDB (MySQL) û Oracle (IvorySQL) implementasyon û testên xwe diparêzin, lê bi awayekî xwezayî neçalak in û hatine veguhastin ber bi rêbernameya pêşerojê ve.

Ew protokolekên pir li ser bingeha yekem a depoya belavkirî, pir-tenantî û pîvanê yek dike, û pêdiviya parastina komekên cuda ji bo motorên cuda radibe. Herwiha pêşveçûna asoyî ya heta pîvana dehan milyonî piştgirî dike û dikare milyonên girêdanên bêkar biparêze.

Ji bilî ku wekî bingeha daneyên sereke ya serbixwe dixebite, AnyDB dikare rasterast wekî replîkayek ji bingeha daneyên sereke ya PostgreSQL (PG) an Valkey (Redis) ya hebûyî were girêdan ji bo paşveçûna derveyî, kêmkirina barê analîzên tenê-xwendinê, û veguhastina pêşveçûnî. Heman kapasîteyên ji bo MariaDB û Oracle hîn jî di rêbernameya pêşerojê de ne.

## Piştgiriya Protokolê

PostgreSQL û Valkey bi awayekî xwezayî li ser serverê çalak in û dikarin bi awayekî hilbijartî bi rêya nîşanên taybetmendiya Cargo were kêmkirin. MariaDB û Oracle ne beşek ji seta taybetmendiya xwezayî ne û pêdivî bi hilbijartina eşkere heye. Her protokol li ser portekî cuda guhdarî dike û Keyspace-a xwe bi rêya pêşnişanekî ku dikare were guhertin veqetîne, ku dihêle komek TiKV yekîneyên AnyDB yên pir bêyî têkiliyê biparêze.

| Protokol | Porta Xwezayî | Nîşana Taybetmendî | Dewleta Xwezayî | Girêdayîbûn û Pêvajoya Repîkasyonê |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Çalak | Protokolê PostgreSQL 19 û repîkasyona lojîkî ya du-aliyî bi rêya `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Çalak | Protokolê Valkey 9.2 (bi awayekî xwezayî RESP2, bi bilindkirina RESP3 bi rêya `HELLO 3`), Lua 5.1/Fonksiyon (bi awayekî xwezayî RESP2, bi rêya `setresp(3)`), û repîkasyona `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Neçalak, rêbernameya pêşerojê | Protokolê MariaDB 11.8 û repîkasyona Binlog a du-aliyî |
| Oracle(IvorySQL) | `1521` | `oracle` | Neçalak, rêbernameya pêşerojê | Semantîk li ser bingeha [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokolê TNS, û herikînên guhertinê yên lojîkî |

Testên regresyonê yên ji destpêkê heta dawiyê ku girêdayîbûna karûbarên sereke bi sepanên çavkaniya vekirî û amûrên rêveberiyê re digirin, di [compat](https://atomgit.com/anydb/compat) de berdest in.

## Replîka û Paşveçûna Derveyî

Bi vebirina herikîna replîkasyona xwerû ya her protokolekê, AnyDB dikare daneyan wek replîkek hevaheng bike, bêyî guhertina bingehdaneyên sereke yên heyî an jî koda sepandinê:

- Yedekkirina vegera ji felaketê li derveyî cihê kar: ji guhertinên serekeyekî jorîn li navbera navendên daneyan abone bibin û wan bi awayekî navendî di heman koma TiKV de biparêzin.
- Kêmkirina barê xwendinê tenê û raporkirinê: pirsên bazirganî yên tenê-xwendin, derxistinên statîstîkî û kişandina yedekan bi rê ve bibin da ku barê li ser serekeya çavkanî kêm bibe.
- Rêgirtina çerxên dualî û veguhastina gav-bi-gav: nasnameyên çavkaniyên tranzaksiyonan bi kar bînin da ku çerxên replîkasyonê rê bigirin, bi piştgirî ji bo berawirdkirina nivîsandina dualî û manevrayên veguhastinê di dema koçkirinê de.

## Pir-Meşrifî û Rêveberî

- Vejiyandina rêxistin û daneyan: nasnameyên rêxistinê yên `u64` û nasnameyên daneyan ên `u64` piştgirî dike. Rêxistineke bêkar tenê nêzîkî 1 KB metadaneyan dixwe û ji bo wê têlên taybet an herêmên vala nayên veqetandin.
- Planlana girêdanê û hişkkirina rewşê: girêdana li ser her navendê û çerxên bûyerên torê yên bêqefl bi [hio](https://crates.io/crates/hio) pêk tîne. Rewşa girêdanên bêkar dikare were hişkkirin û rawestandin da ku asta bingehîn a bîranînê di bin kontrolê de bimîne.
- Rêveberiya dema bendê ya çar-astî: nirxa herî biçûk a ne-sifir di navbera astên rêxistin, daneyan, bikarhêner û rûniştinê de wek sînorê dema bendê tê bikaranîn, ku ji bo pirsên hêdî û tranzaksiyonên dirêj sînorên yekreng peyda dike.
- Pîvandina bikaranînê û veqetandina lêçûnê: statîstîkên dema rastîn li ser xwendin û nivîsandin, hesabkirin û bikaranîna depokirinê li gorî rêxistin, daneyan û bikarhêner peyda dike, ku avakirina pergaleke hesabkirinê ya pir-rêxistinî hêsan dike.

## Konteynerên Pîvana Mezin û Parçekirina Peyvên Çînî

- Depokirina bi sedan milyon konteyneran: konteynerên Hash, Set, ZSet, List, Stream û Bitmap di Valkey (Redis) de tên parçekirin bo kîlên jêrîn ên guhertoyî û di TiKV de tên depokirin. Konteynerên mezin bi guhertina guhertoyan bi hevrebiya paqijkirina paşerojê ya asînkron tên jêbirin, dema ku hişyarkirinên ji bo rêzên astengker bi herikînên guhertinê û agahdariyên navnavendî tên ajotin.
- Parçekirina peyvên çînî û lêgerîna tevahî-tekstê: lêgerîna tevahî-tekstê ya SQL û Valkey Search her du jî ji bo parçekirina peyvên çînî [mcut](https://crates.io/crates/mcut) û ji bo normalîzekirina formên peyvan [lexf](https://crates.io/crates/lexf) bi kar tînin da ku indeksên berevajî ava bikin.

## Nexşeya Rê: MariaDB û Oracle

Qada belavkirina ku ji hêla bikarhêner ve tê dîtin di vê qonaxê de PostgreSQL, Valkey û bingeha hevpar e. Komeleyên protokola, lehçeya, dîtina pergalê, dubarekirin û lihevhatina MariaDB û Oracle di depoyê û deriyê paşveçûnê de dimînin, lê ew ne beşek ji belavkirina standard in:

- Handlên standard ên Cargo yên `app/srv` û `app/embed` tenê `pg`, `valkey`, `builtin_all` û `pg_abi` dihewînin; avakirina MariaDB an Oracle pêdivî bi handeleke eşkere ya `mariadb` an `oracle` heye.
- Konfîgurasyonên konteynerê û pêşxistina herêmî bi standard `mariadb.enabled` û `oracle.enabled` wekî `false` datînin; konfîgurasyonên entegrekirinê yên taybet dikarin wan dîsa çalak bikin.
- Kartên karê wan di bin `issue/next/` de ne, li gorî komeleya lihevhatinê, rêveberî, dubarekirin, sepanên ekosîstemê û performansê hatine komkirin. Xeta sereke ya niha ji bo wan şerîtan hevdem belav nake.
- `./test.sh` û `./sh/clippy.sh` hîn jî `--all-features` bi kar tînin, ji ber vê yekê ceribandinên heyî yên her du motoran wekî deriyekî bê-paşveçûn dimînin, ne wekî hedefeke pejirandina niha.

Ji bo dîsa çalak kirina wan, divê paşmayiya P0/P1 ya PostgreSQL, Valkey û bingeha hevpar were paqijkirin, herî kêm rêyek pejirandina sepana rastîn a ku dikare were dubarekirin were peyda kirin, û piştrastkirin ku ew dîsa rêyên exekûtorê hevpar an protokolê dagir nakin.

## Avahiya Modulan

| Peldank | Berpirsiyarî |
| --- | --- |
| `core/` | Tîpên ji protokolê serbixwe, kodkirina hesabî, serialîzasyona tupleyan û nirxandina îfadeyên vektorîzekirî |
| `codec/` | Amûrên kodkirina bînarî û hilberîna kodê |
| `kv/` | Qata veguhastina gRPC ya TiKV, kontrola herikînê, desteyên Keyspace û hevahengkirina danûstandinan |
| `engine/` | Metadaya katalogê, AutoID, indeks, depokirina danûstandinî, DDL-ya serhêl, parçekirin û lêgerîna tevahî ya tekstê |
| `pg/` | Protokola têlê ya PostgreSQL, têketina torê, SPI, dubarekirina mentiqî û server |
| `sql/` | Şîrovekirina SQL, optimîzer, hilberîna plana pêkanînê, dîtina pergalê, zimanên prosedural û tetikker |
| `plugin/` | Pêvekên berfirehkirinê yên hundirîn û adaptörên lihevhatinê yên PG C ABI |
| `app/` | Rûtbûna hundirîn, daemona xizmetê û amûrên xeta fermanê |
| `tests/` | Nirxandinên lihevhatina bingehîn û rewşên ceribandinê yên pejirandina serê-serê |

## Destpêka Bi Lez bi Konteyneran

Depoya [AnyDB container deployment repository](https://github.com/anydb-run/docker) a serbixwe klone bikin da ku bi yek klikê klusterekî nîşandanê an jî jîngeheke pêşxistina herêmî bi konsola hundirîn

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klastera bingehîn a herî kêm (parastina daneyan li ./data/pd û ./data/tikv hatiye girêdan)
./up.js

# An jî jîngeha pêşxistina herêmî ya bi yek-klikê bi pgAdmin 4-ê bêşîfre û konsola phpMyAdmin veke
./dev.js
```

Ji bo torên li Çîna Sereke, hûn dikarin li şûna wê URL-ya AtomGit `https://atomgit.com/anydb/docker.git` bi kar bînin; ji bo agahiyên zêdetir derbarê vebijarkên sazkirinê û parametreyan de, binêre [docker](https://atomgit.com/anydb/docker).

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

Failên sazkirinê formata [NestedText](https://nestedtext.org/) bi kar tînin û ji aliyê [serde_nt](https://crates.io/crates/serde_nt) ve tên xwendin:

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

- `keyspace`: Navê Keyspace-ê yê API v2.
- `auto_create_keyspace`: Ma heke Keyspace tune be, divê bi rêya PD-ê bixweber were afirandin an na.
- `worker_core_cnt`: Hejmara navendên karkeran. Yek navenda zêde ya alîkarî ji bo CDC û GC-ê bixweber tê veqetandin.
- `plain_listen`: Adresa guhdarîkirinê ji bo xizmetên nivîsa sade.
- `admin_listen`: Adresa guhdarîkirinê ji bo navrûya rêveberiyê û pîvanên çavdêriyê.
- `default_org_timeout`: Şablona dema bendê ya standard ji bo organîzasyonên nûçêkirî, bi mîlîçirkeyan (`0` tê wateya bê sînor).
- `tls_mode`: Modê ewlehiya veguhastinê; `disabled`, `allow` û `require` piştgirî dike.
- `tikv.pd_endpoint_li`: Lîsteya bi koma veqetandî ya adresên girêdanên PD-ê.

Ji bo ceribandinên zextê yên performansê û encamên berawirdkirinê, binêre [bench](https://atomgit.com/anydb/bench).
