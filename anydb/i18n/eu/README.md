# AnyDB

AnyDB Rust-ean osorik idatzitako anitz-protokolo banatutako datu-basea da, [TiKV](https://github.com/tikv/tikv) tekla-balio biltegiratzean eta nukle-bakoitzeko blokeo-gabe eskedutan oinarritua; PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) eta Valkey(Redis) lau protokolen jatorrizko konpatibiltasuna du.

Protokolo anitzak banatutako biltegiratze, anitz-sutenge eta neurtze oinarriz berean biltzen ditu, motor ezberdinentzat klastro bananduen mantentzea saihesten du; aldi berean, hamar milioi mailakako azpitik hedatu horizontal lasaia eta milioi mailako konexio inaktiboen kudeaketa eusten ditu.

Nagusi bakartu gisa funtzionatzeaz gain, AnyDB existitzen diren PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) nagusien erreplika gisa zuzenean muntatu daiteke, urruneko babes-kopia, irakurtze-sozio analisia deskargatzea eta migrazio progresiboa lortzeko.

## Protokolo-euskarria

Zerbitzarian protokolo guztiak defektuz gaituta daude, Cargo ezaugarri-aztergaiekin beharrezka edo ez egin daiteke; protokolo bakoitzak portu independentean entzuten du, eta konfiguragarri aurrezpen bidez bere Keyspace isolatzen du, beraz TiKV klastro bakarrak edozein interferentziarik gabeko AnyDB instantzia anitz jasoko ditu.

| Protokoloa | Portu lehenetsia | Ezaugarri-aztergaia | Konpatibiltasun eta erreplikazio-hesia |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokoloa eta `pgoutput` bi noransoko logika-erreplikazioa |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokoloa eta Binlog bi noransoko erreplikazioa |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantika, TNS protokoloa eta aldaketa-logika-fluxua |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokoloa (defektuz RESP2, `HELLO 3` RESP3-ra igoera eusten du), Lua 5.1/Function (defektuz RESP2, `setresp(3)` RESP3 gaitzeko) eta `PSYNC2`/AOF erreplikazioa |

Fluxu nagusiko konpatibiltasuna eta kode ireneko aplikazioen, kudeaketa-zeramenduen muturatutako itzulera-testak [compat](https://atomgit.com/anydb/compat) kokapenean daude.

## Erreplikak eta urruneko babes-kopiak

Protokolo bakoitzeko jatorrizko erreplikazio-fluxuak baliatuz, AnyDB dagokion negozio nagusiak eta aplikazio-kodea aldatu gabe erreplika gisa datuak sinkronizatu ditzake:

- Urruneko kalerako babes-kopia: datu-gelatzetik gora-nagusiaren aldaketak har ditzakete, eta TiKV klastro berean perzistezen dira.
- Irakurtze-sozio eta taulen deskarga: negozio irakurtze-sozioak, estatistika esportazioa eta babes-kopia eramatea jasan ditzakete, iturri nagusiaren presioa murriztuz.
- Bi noransoko ziklo-errepikazio prebentzioa eta gris-migrazioa: transakzio iturriaren identifikazioarekin ziklo-errepikazioa saihesten du, eta migrazioan bi-eko idazketaren konparazioa eta aldaketa-auleketaen euskarria ematen du.

## Anitz-sutengea eta gobernantza

- Sutengeen eta datu-basen isolamendua: `u64` mailako sutengetako eta `u64` mailako datu-baseen identifikazioa eusten die; sutenge inaktiboak 1 KB metadatu baino ez dute erabiltzen, hileta independenteari edo huts Regioni ez zaie banatzen.
- Konexioen eskeduta eta deshidratazioa: [hio](https://crates.io/crates/hio) oinarritzat hartuta, nukle-bindea eta blokeo-gabe saregintza gertaera-zikloa lortzen da; konexio inaktiboen egoera deshidratatu eta aparkatu daiteke memoria behe-muga kontrolatzeko.
- Lau mailako denbora-muga gobernantza: sutengea, datu-basea, erabiltzailea, saioa lau mailan gutxenezko balio nozeroa denbora-muga goi-muga gisa hartzen da, zalantezko galderak eta transakzio luzeak modu bateratuan murriztuz.
- Erabilera zereginak: sutengearen, datu-basearen, erabiltzailearen arabera irakurketa-idazketa, kalkulu eta biltegiratze erabilera denbora errealean estatistika egiten da, anitz-sutengetako ordainketa-sistema eraikitzea erraztuz.

## Kantitate handiko kontenaileak eta txinatar hitz-banakatzea

- Miliardo mailako kontenaile biltegiratzea: Valkey(Redis) pean Hash, Set, ZSet, List, Stream, Bitmap bertsio-subtekletan banatuta TiKV-n gordetzen dira; kontenaile handien ezabatzea bertsio-aldaketarekin atzeko asinkrono garbiketa osatzen da; blokeatutako ilarak aldaketa-fluxuak eta nukle arteko jakinarazpenak erabiliz esna dezakete.
- Txinatar hitz-banakatzea eta testu oso bilaketa: SQL testu oso bilaketa eta Valkey bilaketak [mcut](https://crates.io/crates/mcut) txinatar hitz-banakatzea eta [lexf](https://crates.io/crates/lexf) hitz-forma baturak partekatzen dituz berriztako erreminta bat eraikitzeko.

## Moduluen egitura

| Direktorioa | Zeregina |
| --- | --- |
| `core/` | Protokolotik independenteak diren motak, aritmetika kodeak, tarte serializazioa eta bektoreztatutako adierazpen balioak |
| `codec/` | Bitar kodeak eta kode-eraketako tresnak |
| `kv/` | TiKV gRPC transferentzia-geroa, fluxu kontrola, Keyspace euskarriak eta transakzio koordenazioa |
| `engine/` | Katalogu metadatuak, AutoID, erremintak, transakzio biltegiratzea, linean DDL, partizioak eta testu oso bilaketa |
| `pg/` | PostgreSQL lerro-protokoloa, sarea sarbidea, SPI, logika-erreplikazioa eta zerbitzaria |
| `sql/` | SQL analisia, optimizatzailea, exekuzio-planaren sortzea, sistemaren ikuspegia, prozesu hizkuntza eta trigerak |
| `plugin/` | Barruko zabaltze pluginak eta PG C ABI konpatibilitate egokitzea |
| `app/` | Barruko exekuzio-denbora, zerbitzu mezu-prozesuak eta komando-lerro tresnak |
| `tests/` | Lehenetsitako konpatibiltasun-ebaluazioak eta muturatutako egiaztapen-erabilketak |

## Ontziaren abiarazpen azkarra

Klonatu [AnyDB ontzi-deploy biltegia](https://github.com/anydb-run/docker) independentea, eta berehala esperimentatu erakustalde-kluster batekin edo barruko kontsola duen tokiko garapen-ingurune batekin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Erakustalde-kluster minimoa (datuen iraunkortasuna ./data/pd eta ./data/tikv muntaketa-puntuetan)
mkdir -p data/pd data/tikv && docker compose up -d

# Edo abiarazi tokiko garapen-ingurune bat, pasahitzik gabeko pgAdmin kontsola duen, klik bakar batean
cd dev && ./up.js
```

Txinako barneko sareetan, AtomGit helbidea erabil daiteke: `https://atomgit.com/anydb/docker.git`; konfigurazio- eta parametro deskribapen gehiagorako, ikus [docker](https://atomgit.com/anydb/docker).

## Eraikuntza eta exekuzioa

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurazio-fitxategiak [NestedText](https://nestedtext.org/) formatua erabiltzen du ([serde_nt](https://crates.io/crates/serde_nt) parseatzen duena):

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

- `keyspace`: API v2 Keyspace izena.
- `auto_create_keyspace`: Keyspace falta denean PD bidez automatikoki sortu edo ez.
- `worker_core_cnt`: lan nukle kopurua, gainera automatikoki 1 nukle oinarrizkoa banatzen da CDC eta GC erantzukizunak betetzeko.
- `plain_listen`: testu garbi zerbitzu entzute helbidea.
- `admin_listen`: kudeaketa eta monitoring indize entzute helbidea.
- `default_tenant_timeout`: sutenge berriarentzako lehenetsitako denbora-muga txantakia (milisegundotan, `0` ez-mugiketa adierazten du).
- `tls_mode`: transferentzia segurtasun modua, `disabled`, `allow`, `require` eusten die.
- `tikv.pd_endpoint_li`: komaz bereizita dauden PD nodo helbideen zerrenda.

Prestazio-erasoa eta konparazio emaitzak [bench](https://atomgit.com/anydb/bench) ikus ditzakezu.
