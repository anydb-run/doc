# anydbd

`anydbd` je servisni demon za anydb: na `N` delovnih jedrih veže poslušalnik PostgreSQL, samostojno jedro Infra pa nosi catalog CDC, GC in obračunavanje ter obenem zagotavlja Prometheusov upravljalni vmesnik.

Namenjen je scenarijem, v katerih je treba na eni napravi ali v vsebniku poganjati storitve, združljive s PostgreSQL, za več organizacij. Vsako delovno jedro je vezano na lastni poslušalec `SO_REUSEPORT`, brez osrednjega razporejevalnika; vsaka seja pripada samo enemu jedru.

Zagon resničnega klasterja poteka prek `server::run_topology`: `anydb::run_topology` vzpostavi topologijo z `N + 1` vezavami (jedro Infra + delovna jedra), pri čemer je vsako delovno jedro vezano na lastni poslušalec, prvo delovno jedro pa hkrati skrbi za upravljalni vmesnik.

Ko so hkrati omogočene funkcionalnosti več pogonskih mehanizmov, se isto delovno jedro poleg vezave poslušalca PostgreSQL po opisu `EngineModuleSpi` veže na privzeta vrata preostalih mehanizmov (MariaDB `3306`, Oracle `1521`, Valkey `6379`); vsi protokoli delijo isto zanko dogodkov `hio`. Obdelavo protokolov mehanizmov, ki niso PostgreSQL, pozneje prevzamem vsaki svoj servisni crate; trenutna sestava je odgovorna za poslušanje, število delovnih jeder in elegantno izklop.

Funkcionalnost `pg` hkrati omogoči Wire storitev in upravni konec; kadar so omogočene samo `mariadb`, `oracle` ali `valkey`, `serve` veže le privzeta vrata ustreznega mehanizma, upravni konec pa ni na voljo. Vsaka posamezna funkcionalnost se lahko samostojno kompilira, ne da bi privabila nepovezane protokolske zbirke.

## Upravljanje organizacij in izračunske skupine

Pri namenski namestitvi lahko nastavite `ANYDB_VALKEY_PLANE=sys`, da omogočite dostop do imenika organizacij, ali `usage`, da omogočite poizvedbe o porabi lastne organizacije. Obe funkciji se namestita ločeno in uporabljata neodvisna prostora ključev ter poverilnice. Ob zagonu je treba navesti `ANYDB_VALKEY_PASSWORD`. Če namen ni nastavljen, običajni poslušalci teh ukazov ne ponujajo. Z `SELECT` ni mogoče preklopiti namena. Podrobnosti so na voljo v [upravljalnem vmesniku](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Status deaktivirane organizacije se shrani v sistemski prostor ključev. Ko sta imenik PostgreSQL in sistemski imenik ločena, se delovna vozlišča dodatno naročijo na metapodatke organizacij in jih obnovijo glede na lastno napredovanje. Valkey ponovno uporablja tok sistemskih sprememb. Po oddaji deaktivacije vozlišča zaprejo stare povezave šele, ko prejmejo obvestilo. Upravljalne račune in račune za branje porabe, nameščene ločeno, je treba zasebne pravice umakniti posebej.

Prototip uporablja nove formate zapisov za organizacije in podatkovne zbirke. Pri preklopu različic se uporabi prazen prostor ključev, izračunske skupine in dovoljenja računov pa se ponovno inicializirajo. Storitev starih podatkov ne migrira samodejno.

Če sta hkrati nastavljeni `ANYDB_POLICY_SOCKET` in `ANYDB_POLICY_PASSWORD`, lahko delovna jedra PostgreSQL in Valkey prek lokalnih vtičnic berejo upravljalno knjižnico. Najprej prek `anydb_admin::AdminExt::set_policy_password` omogočite račun samo za branje storitve. Če manjka katera koli spremenljivka ali je prazna, se pojavi napaka. Če nobena ni nastavljena, se uporabi lokalna privzeta skupina, časovna omejitev CPU-ja za eno zahtevo pa znaša 1 sekundo.

Vsako delovno jedro uporablja časovno omejitev predpomnilnika za organizacije in vezane uporabnike. Nevezani uporabniki pripadajo skupini samo za branje 1. Platforma s številskimi oznakami skupin konfigurira hash `group`, računi organizacij pa so samo za branje. Ob prvem branju se sočasne zahteve združijo; ob zadetku predpomnilnika ni treba čakati na upravljalno knjižnico. Pri aktivnih uporabnikih se po 2,5 sekunde polnega predpomnilnika sproži osveževanje v ozadju, po 5 sekundah pa je treba pridobiti novo vrednost. Pri neaktivnih uporabnikih se samodejno izpraševanje ne sproži.

Branje iz skupine vključuje čakalno vrsto z največ 2 sekundama čakanja, pri čemer čakalni čas ne šteje v CPU-čas storitve. Če ni veljavne politike, se izvedba zavrne, PostgreSQL pa prekliče odprte transakcije. Že začetne zahteve nadaljujejo z prvotnim proračunom. Konfiguracija skupine ne spremeni dovoljenj knjižnice ali zgodovinske porabe.

## Lastni vtičniki

`ServerApp` privzeto naloži vse vgrajene razširitve, omogočene za trenutno funkcionalnost, nanje pa je mogoče dodati tudi lastne razširitve. Brezstanjske vtičnike ob zagonu samodejno namesti `with_auto_plugin`, `with_plugin` pa le registrira razširitev in čaka na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Vtiči, ki hranijo notranje jedrsko stanje, kot sta `Rc` in `Cell`, uporabljajo `with_plugin_factory` ali `with_auto_plugin_factory`; tovarniška zaprta funkcija se prenese med jedri, same instance vtičev pa ne zahtevajo `Send` – vsako delovno jedro jih ponovno ustvari:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Celoten primer je na voljo v `examples/custom_plugin.rs`.

Neželene vgrajene razširitve lahko odstranite v `Cargo.toml`, pri čemer ohranite potrebne funkcionalnosti pogonskega mehanizma:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Vključene so le tiste razširitve iz `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` in `hstore`, ki so omogočene; neomogočene razširitve in njihove odvisnosti se ne vključijo v binarno datoteko.

## Izgradnja in zagon

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Najprej zaženite PD in TiKV. Naslov PD-ja določite prek `--pd-endpoint-li` ali konfiguracijske datoteke. Storitev prek PD-ja razčleni prostor ključev in se poveže s TiKV-om; ob prvi ustvaritvi prostora ključev je treba omogočiti `--auto-create-keyspace`.

Proces ustavite s `SIGTERM` ali `SIGINT`: storitev ne sprejema novih povezav, proste povezave pa se po prejemu `FATAL 57P01` zaprejo; še aktivne seje čakajo največ `--shutdown-grace-ms`, po poteku časa pa se prek žetona prekinitve izvede povratek in sprostitev virov.

`/metrics` merilnik `anydb_conn{state="active"|"idle"}` se črpa iz posameznih `ServerStat` in odraža trenutno število sej ter zadržanih povezav, ne pa število izvedenih stavkov.

### Razvojna izdelava

V delovnem imeniku sta razvojni in testni izdelavi `anydb_srv` omogočena optimizacija prve stopnje, ki ohranja razprte napovedi za debugiranje in izjeme. Tako se zmanjša tabela razprte zanke pri izdelavi celotnega protokola in se prepreči prekoračitev območja premikov formata kompaktne razprte zanke sistema macOS.

Strežnik lahko izdelate z `cargo build -p anydb_srv --all-features --bin anydbd`, nato pa z `size -m target/debug/anydbd` preverite velikost `__eh_frame`.

## Ukazna vrstica

- `--config <PATH>`: naloži konfiguracijsko datoteko `.nt`.
- `--keyspace <NAME>`: ime keyspace za API v2, privzeto `anydb`.
- `--keyspace-id <24-BIT>`: eksplicitni identifikator keyspace.
- `--auto-create-keyspace <true|false>`: če keyspace ne obstaja, se ustvari prek PD API v2, privzeto je omogočeno; eksplicitna vrednost `false` nadomesti privzeto nastavitev.
- `--worker-core-cnt <N>`: število delovnih jeder za SQL; poleg njih je na voljo še 1 infrastrukturno jedro.
- `--pin-cpu-li <0,2,4>`: ekspliciten seznam vezav na CPU.
- `--default-org-timeout <MS>`: predloga obdobja ustvarjanja za `CREATE ORG`; privzeta vrednost `0` pomeni neomejeno.
- `--tls-mode <disabled|allow|require>`: način varnosti prenosa; eksplicitna nastavitev `disabled` se zaradi certifikatov ne spremeni v `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: strežnikov certifikat in zasebni ključ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: naslova za poslušanje nešifriranih oziroma ločenih TLS povezav; oba sta hkrati aktivna.
- `--admin-listen <ADDR>`: naslov upravljalnega vmesnika, privzeto `127.0.0.1:9187`.
- `--pg-port <PORT>`: port v imenu lokalne datoteke vtičnice.
- `--uds-dir <DIR>`: imenik lokalnih vtičnic; po nastavitvi se dodatno posluša `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: časovni rok za postopni izklop, privzeto `30000`.
- `--grpc-compression <none|gzip>` ter `--grpc-gzip-level`, `--grpc-compress-min-byte` in `--grpc-max-decode-byte`: stiskanje gRPC v TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` in `--autoid-ttl-ms`: predpomnilnik AutoID.
- `--pd-endpoint-li <A,B>`: naslovi PD, ločeni z vejicami.

Prioriteta je fiksno določena kot: ukazna vrstica > datoteka `.nt` > privzeta vrednost.

## Konfiguracijska datoteka

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Obe sta na voljo: `autoid.max_entries` in `autoid.max_entry`; oba sta enakovredna.

`default_org_timeout` vpliva le na predlogo obdobja ustvarjanja, kadar `CREATE ORG` ne določi omejitve izrecno; ne gre za strogo zgornjo mejo med izvajanjem.

## Masovno zapisovanje porabe

`usage.flush_interval_ms` določa interval, s katerim ozadje zapisuje porabo v TiKV; privzeto znaša 60 sekund. Poizvedbe v realnem času preverjajo časovne omejitve CPU-ja glede na izračunsko skupino. Obe nastavitvi sta neodvisni.

Poslovna knjižnica sešteva nanosekunde CPU-ja po stabilnih številkah uporabnikov, neidentificirane uporabnike pa prikaže v ločenem stolpcu. Shramba se izračuna na podlagi lokalne neto spremembe posameznih procesov; vsako minuto se preveri, ali se je porast ali upad dosegel 128 MB, preostanek pa se odda ob polni uri po UTC. Imenik organizacij in posebna knjižnica za poizvedbe o porabi nista povezana s čakalno vrsto obračunavanja. Diagnostične statistike, ki jih upravljalni vmesnik prikaže glede na vlogo, se ne zapisujejo več v knjižnico obračunavanja.

En zbiralec združi prirastke posameznih organizacij in začne meriti čas po prejemu prvega zapisa. Neprekinjene poizvedbe ne odložijo oddaje. Ko ni dejavnosti, se poraba ne zapisuje v podatkovno zbirko; vsako vozlišče vsakega pogonskega sistema posodobi in odda napredek le ob polni uri. Ko število čakajočih zapisov doseže polovico zmogljivosti, ob izrecnem osveževanju ali ob normalnem izklopu se poskusi oddati predčasno. Eno osveževanje se glede na ciljni prostor ključev razdeli na bloke; ob neuspehu se poskus ponovi z isto številko sklopa.

Storitev PostgreSQL z enim ciklom dogodkov vsakih 10 sekund ob srčnem utripu zbira prirastke in preverja, ali je potekel rok. Pri privzeti nastavitvi lahko prirastek, ki je ravno zamudil srčni utrip, začne biti zapisan šele po približno 70 sekundah. Večjedrna storitev ob prejemu prirastka zbudi zbiralec.

Ob izklopu večjedrne storitve PostgreSQL počaka, da delovna jedra zaključijo delo in sprejmejo preostale prirastke. Valkey pred poslušanjem poslovnih zahtev počaka, da se zapisovalci registrirajo; ob normalnem izklopu čaka največ 1 sekundo, da izprazni vrsto. Če časovna omejitev potekla, poskusi še vedno oddati že prejeta podatka in ohrani status izostanka poročanja. Nenaden izhod procesa lahko povzroči izgubo še neoddanih prirastkov. Krajši interval zmanjša časovno okno tveganja med normalnim delovanjem, vendar poveča število zapisov.

## Objavljanje porabe po posameznih knjižnicah

Zaupanja vredno ozadje pokliče `server::ledger::publish_database` in mu preda shrambo porabe poslovnega prostora ključev, povezavo s knjižnico obračunavanja, potrdilo o odprtju knjižnice, preverjeno prek imenika, ter `end_hour`. Vsako knjižnico obdela ena naloga objavljanja v časovnem zaporedju. Običajne poizvedbe se ne povezujejo s knjižnico obračunavanja.

- `end_hour` je zadnja ura, ki ni vključena v statistiko. Podatki se seštevajo po koledarskem mesecu UTC, prvi dan naslednjega meseca ob polnoči pa se uporabi za zaključek prejšnjega meseca.
- Napredek vozlišč se samodejno bere iz posnetka TiKV-ja poslovnega pogonskega sistema. Pri usklajevanju sodelujejo vozlišča v postopku registracije, aktivna vozlišča in vozlišča z izostankom poročanja. Objavljanje se zavrne, če je končni rok zahteve poznejši od časa potrditve najpočasnejšega vozlišča. Težave odpravite s `TiKvUsageStore::source_progress`. Samodejno razporejanje v ozadju in popravljanje izostankov poročanja še nista vključena.
- Tudi neaktivni privzeti uporabniki ohranijo ničelno vrednost. Nepridružena poraba je navedena v ločenem stolpcu z oznako uporabniške številke 0. Celoviti podatki in podrobnosti o knjižnici izvirata iz istega branja, zato jih ni mogoče obračunati dvakrat. Ob neuspehu objavljanja se najprej poskusi ponoviti isti sklop.

V korenu skladišča zaženite `./app/admin/test.sh --ledger`. Potrebna so Dockerjeva testna slika, `valkey-server` in `valkey-cli`. Z `VALKEY_SERVER` lahko določite pot do programa. Skripta zažene začasni TiKV in Valkey ter preveri ponovno predvajanje med dvema vozliščema, zmogljivost čez mesečne mejice, zavrnitev zaradi manjkajočih poročil in poizvedbe samo za branje; ob zaključku vse skupaj počisti. Če določite `ANYDB_TEST_PD`, se ponovno uporabi zunanje testno okolje in v njem ostanejo testni podatki.

## Preverjanje pozadnega čiščenja v Valkeyju

Zaženite `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` in preverite, ali se po ponovnem zagonu počistijo zastarele naloge, ali se po doseganju zgornje meje v vsakem krogu takoj nadaljuje in ali se v prostem času ustavi skeniranje. Manjši obseg podatkov se izbriše ključ za ključem, večji obseg pa se lahko počisti s združevanjem. Test preveri čakalno vrsto za čiščenje; števila obravdanih nalog oziroma porabljenega prostora ni mogoče izračunati iz števila celotnih brisanj.

## Upravljalni vmesnik

- `GET /healthz`: preverjanje pripravljenosti, vrne `ok`.
- `GET /livez`: preverjanje delovanja, vrne `ok`.
- `GET /metrics`: besedilni izpis za Prometheus, ki vključuje število povezav, zamik TSO, TiKV `slow_score`, zamik CDC, obračunavanje in pisanje, povratki paging/bucket, reševanje zaklepov, ponovni poskusi Regionov in zamik replikacije. Število povezav in število zahtevkov izvirata iz realnočasnih števcev delovnih jeder in se takoj po poizvedbi spremeni.

Vsaka povezava z upravljalnim vmesnikom se obdeluje v ločeni nalogi. Branje glave zahtevka ima časovno omejitev, število sočasnih povezav je omejeno in počasni odjemalci ne blokirajo `/metrics`, `/healthz` ali `/livez`.

## Omrežje in jedro

Slušalka omogoči `SO_REUSEPORT` in `TCP_DEFER_ACCEPT` ter za povezave nastavi keep-alive ter `TCP_USER_TIMEOUT` po najboljših močeh. Zanaša se izključno na samodejno prilagajanje sysctl parametrov `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, ne omejuje `SO_RCVBUF` in s tem prepreči izklop samodejnega prilagajanja sprejemnega okna.
