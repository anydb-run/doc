# anydbd

`anydbd` je servisni demon sustava anydb: na `N` radnih jezgri veže PostgreSQL poslušnik, dok zasebna Infra jezgra obavlja catalog CDC, GC i obračun, a istodobno pruža i Prometheus upravljački kraj.

Namijenjen je scenarijima u kojima je potrebno pokretati PostgreSQL-kompatibilne usluge za više organizacija na jednom stroju ili u kontejneru. Svaka radna jezgra povezana je s vlastitim `SO_REUSEPORT`-ovim čuvarom, bez središnjeg raspoređivača; svaka sesija pripada samo jednoj jezgri.

Pokretanje stvarnog klastera odvija se putem `server::run_topology`: `anydb::run_topology` uspostavlja topologiju s `N + 1` veza (Infra jezgra + radne jezgre), pri čemu je svaka radna jezgra povezana s vlastitim čuvarom, a prva radna jezgra istodobno prihvaća upravljački klijent.

Kada se istodobno omogući više značajki mehanizama, ista radna jezgra, osim veza PostgreSQL poslužnika, prema deskriptoru `EngineModuleSpi` veže i zadane priključke za ostale mehanizme (MariaDB `3306`, Oracle `1521`, Valkey `6379`), pri čemu svi protokoli dijele isti `hio` ciklus događaja. Obradu protokola mehanizama koji nisu PostgreSQL poslije preuzimaju njihovi vlastiti servisni crateovi; trenutačna konfiguracija zadužena je za posluživanje, broj radnih jezgri i uredno gašenje.

Značajka `pg` istodobno omogućuje Wire servis i upravljački kraj; kada se omogući samo `mariadb`, `oracle` ili `valkey`, `serve` veže isključivo zadani priključak odgovarajućeg mehanizma, a upravljački kraj nije dostupan. Svaka pojedinačna značajka može se samostalno kompilirati, bez uključivanja nepovezanih protokolnih hrpova.

## Upravljanje organizacijama i računalne grupe

U namjenskom postavljanju postavljanjem `ANYDB_VALKEY_PLANE=sys` omogućuje se pristup katalogu organizacija, a postavljanjem `usage` omogućuje se upit potrošnje vlastite organizacije. Ova dva slučaja postavljaju se zasebno, uz neovisne prostore ključeva i vjerodajnice. Pri pokretanju obvezno je navesti `ANYDB_VALKEY_PASSWORD`. Ako namjena nije postavljena, obični čuvari ne pružaju te naredbe. `SELECT` ne može promijeniti namjenu. Više informacija potražite u [upravljačkom sučelju](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Status deaktivacije organizacije pohranjuje se u sistemskom prostoru ključeva. Kada su PostgreSQL-ov i sistemski katalog odvojeni, radni čvorovi dodatno se pretplaćuju na metapodatke organizacija i obnavljaju pretplatu u skladu s vlastitim napretkom. Valkey ponovno koristi tok sistemskih promjena. Nakon što se deaktivacija potvrdi, svaki čvor zatvara stare veze tek nakon primitka obavijesti. Upravljački račun i račun za čitanje potrošnje postavljeni zasebno moraju se dodatno lišiti ovlasti.

Prototip koristi nove formate zapisa za organizacije i baze podataka. Pri prelasku na novu verziju upotrebljava se prazan prostor ključeva, a računalne grupe i ovlasti računa ponovno se inicijaliziraju. Usluga ne migrira automatski stare podatke.

Istodobno postavite `ANYDB_POLICY_SOCKET` i `ANYDB_POLICY_PASSWORD` kako bi radne jezgre PostgreSQLa i Valkeyja čitale upravljačku bazu putem lokalnih utakmica. Najprije omogućite račun s ovlastima samo za čitanje za uslugu pomoću `anydb_admin::AdminExt::set_policy_password`. Nedostatak ili prazna vrijednost neke od varijabli dovest će do pogreške. Ako nijedna nije postavljena, upotrebljava se lokalna zadana grupa, a vremensko ograničenje CPU-a za pojedinačan zahtjev iznosi 1 sekundu.

Svaka radna jezgra predmemorira vremenska ograničenja prema organizaciji i povezanim korisnicima. Korisnici bez veze koriste grupu za čitanje 1. Platforma pomoću broja grupe konfigurira `group` hash, a računi organizacija imaju ovlasti samo za čitanje. Pri prvom čitanju paralelni zahtjevi se grupiraju, a ako podaci postoje u predmemoriji, nije potrebno čekati upravljačku bazu. Aktivni korisnici pokreću pozadinsko ažuriranje nakon 2,5 sekunde starosti predmemorije, a nakon 5 sekundi nužno je dobiti novu vrijednost. Neaktivni korisnici ne pokreću periodično provjeravanje.

Čitanje grupe uključuje čekanje u redu do najviše 2 sekunde, a to se vrijeme ne računa u CPU potrošnju usluge. Ako ne postoji valjana politika, izvršavanje se odbija, a PostgreSQL poništava otvorene transakcije. Već započeti zahtjevi nastavljaju upotrebljavati prvotni proračun. Konfiguriranje grupe ne mijenja ovlasti baze ni povijesnu potrošnju.

## Prilagođeni dodaci

`ServerApp` zadanom učitava sve ugrađene proširenja omogućena trenutačnom značajkom, a na njih se mogu dodati i prilagođena proširenja. Bezstanje dodaci automatski se instaliraju pri pokretanju putem `with_auto_plugin`, dok `with_plugin` samo registrira proširenje i čeka naredbu `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Primjer prilagođenog proširenja")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Dodaci koji drže stanje unutar jezgre, poput `Rc` ili `Cell`, koriste `with_plugin_factory` ili `with_auto_plugin_factory`. Tvornička se lambda prenosi među jezgrama, a sama instanca dodatka ne mora implementirati `Send` jer je svaka radna jezgra ponovno izgrađuje:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Potpuni primjer nalazi se u `examples/custom_plugin.rs`.

Nepotrebna ugrađena proširenja mogu se izostaviti u `Cargo.toml`, uz zadržavanje potrebnih značajki mehanizama:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

U binarnu datoteku uključuju se samo ona proširenja iz `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore` koja su omogućena; onemogućena proširenja i njihove ovisnosti neće biti uključene.

## Izrada i pokretanje

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Najprije pokrenite PD i TiKV. Adresu PD-a navedite putem `--pd-endpoint-li` ili konfiguracijske datoteke. Usluga putem PD-a razrješava prostor ključeva i povezuje se s TiKV-om; pri prvom stvaranju prostora ključeva potrebno je uključiti `--auto-create-keyspace`.

Proces se zaustavlja signalom `SIGTERM` ili `SIGINT`: servis prestaje primati nove veze, a neaktivne veze zatvaraju se nakon što prime `FATAL 57P01`; aktivne sesije čekaju najviše `--shutdown-grace-ms`, a nakon isteka roka poništavaju se putem tokena prekida i oslobađaju resursi.

Vrijednosti `anydb_conn{state="active"|"idle"}` na `/metrics` preuzimaju se iz pojedinačnih `ServerStat` i odražavaju trenutačni broj sesija i zadržanih veza, a ne broj izvršenih naredbi.

### Izgradnja za debugiranje

U radnom području razvojne i testne izgradnje `anydb_srv` uključuju optimizaciju prve razine, uz zadržavanje debugerskih tvrdnji i proširivanja iznimaka. Time se smanjuje tablica proširenja steka u izgradnji s punim protokolom i izbjegava prekoračenje raspona pomaka kompaktnog formata proširivanja na macOS-u.

Server se može izgraditi naredbom `cargo build -p anydb_srv --all-features --bin anydbd`, a zatim izvršiti `size -m target/debug/anydbd` kako biste provjerili veličinu `__eh_frame`.

## Komandna linija

- `--config <PATH>`: čita datoteku konfiguracije `.nt`.
- `--keyspace <NAME>`: naziv keyspacea za API v2, zadan je `anydb`.
- `--keyspace-id <24-BIT>`: eksplicitni identifikator keyspacea.
- `--auto-create-keyspace <true|false>`: ako keyspace ne postoji, stvara se putem PD API v2; zadan je `true`, a eksplicitno `false` nadjačava zadanu vrijednost.
- `--worker-core-cnt <N>`: broj SQL radnih jezgri; dodatno postoji 1 Infra jezgra.
- `--pin-cpu-li <0,2,4>`: eksplicitni popis CPU-ova za vezanje.
- `--default-org-timeout <MS>`: predložak razdoblja izrade za `CREATE ORG`; zadana vrijednost `0` označava neograničeno razdoblje.
- `--tls-mode <disabled|allow|require>`: način sigurnog prijenosa; eksplicitno `disabled` neće se zbog certifikata preinačiti u `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serverov certifikat i privatni ključ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresa za posluživanje bez šifriranja odnosno zasebni TLS poslušnik; obje su istodobno aktivne.
- `--admin-listen <ADDR>`: adresa upravljačkog kraja, zadan je `127.0.0.1:9187`.
- `--pg-port <PORT>`: priključak u nazivu lokalne umetnute datoteke.
- `--uds-dir <DIR>`: direktorij lokalnih umetnutih datoteka; nakon postavljanja dodatno se posluškuje `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: razdoblje opraštanja pri gašenju, zadan je `30000`.
- `--grpc-compression <none|gzip>` te `--grpc-gzip-level`, `--grpc-compress-min-byte` i `--grpc-max-decode-byte`: kompresija TiKV gRPC-a.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` i `--autoid-ttl-ms`: predmemorija AutoID-a.
- `--pd-endpoint-li <A,B>`: zarezom odvojeni adresi PD-a.

Prioritet je fiksan: naredbeni redak > datoteka `.nt` > ugrađene zadane vrijednosti.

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

`autoid.max_entries` i `autoid.max_entry` oba su dostupna i ekvivalentna.

`default_org_timeout` utječe samo na predložak razdoblja izrade kada `CREATE ORG` ne navodi eksplicitno ograničenje; nije strogo vremensko ograničenje tijekom rada.

## Masovno upisivanje potrošnje

`usage.flush_interval_ms` kontrolira razmak između pozadinskih upisa potrošnje u TiKV, a zadano iznosi 60 sekundi. Upiti tijekom rada provjeravaju vremenska ograničenja CPU-a u stvarnom vremenu po računalnoj grupi. Te su dvije postavke neovisne.

Uslužna baza podataka sažima nanosekunde CPU-a po procesima prema stabilnim brojevima korisnika, a korisnike koje nije moguće prepoznati izdvaja u zasebnu stavku. Pohrana se izračunava na temelju lokalne neto promjene svakog procesa; jednom u minuti provjerava se je li povećanje ili smanjenje dostiglo 128 MB, a preostali iznos šalje se u točno sat vremena po UTC-u. Katalog organizacija i posebna baza za upite potrošnje nisu povezani s redom za naplatu. Dijagnostičke statistike koje upravljačko sučelje prikazuje prema ulogama više se ne upisuju u bazu za naplatu.

Isti kolektor spaja priraste svih organizacija i počinje računati vrijeme nakon primitka prvog zapisa. Kontinuirani upiti ne odgađaju slanje. Kada nema aktivnosti, potrošnja se ne upisuje u bazu podataka; svaki čvor svakog mehanizma ažurira i šalje napredak samo u točno sat vremena. Ako broj stavki za upis doseže polovicu kapaciteta, pri eksplicitnom ažuriranju ili normalnom gašenju pokušava se izvršiti prijevremeno slanje. Jedno ažuriranje dijeli se na blokove prema ciljnom prostoru ključeva; u slučaju neuspjeha ponovno se pokušava upotrijebivši isti broj serije.

PostgreSQL-ova usluga s jednim ciklusom događaja svake 10 sekundi prikuplja priraste uz srčane signale i provjerava jesu li dostigli rok. Uz zadane postavke, prirast koji je upravo propustio srčani signal možda će morati čekati približno 70 sekundi prije nego što se počne upisivati. Usluga s više jezgri budi kolektor čim primi prirast.

Prilikom gašenja PostgreSQLa s više jezgri čeka se da radne jezgre dovrše posao i prime preostale priraste. Valkey prije pokretanja upravljačkog čuvara čeka da se kraj za upis registrira; pri normalnom gašenju čeka najviše 1 sekundu kako bi ispraznio red. Ako vrijeme istekne, i dalje se pokušavaju poslati već primljeni podaci, a status izostanka izvješća ostaje. Neispravan izlazak procesa može dovesti do gubitka neposlanih prirasta. Skraćenje razmaka može smanjiti prozor rizika tijekom normalnog rada, ali povećava i broj upisa.

## Objavljivanje potrošnje po bazi podataka

Pouzdana pozadinska usluga poziva `server::ledger::publish_database` i prenosi spremište potrošnje usluga, vezu s bazom za naplatu, potvrdu o otvaranju baze provjerenu putem kataloga te `end_hour`. Svaku bazu obrađuje jedna zadaća objavljivanja, redom prema vremenu. Obični upiti se ne povezuju s bazom za naplatu.

- `end_hour` označava posljednji sat koji se ne uključuje u statistiku. Podaci se zbrajaju prema kalendarskom mjesecu po UTC-u, a prvi dan sljedećeg mjeseca u ponoć zaključava se prethodni mjesec.
- Napredak čvorova automatski se čita iz snimaka TiKV-a usluga. Pri provjeri sudjeluju čvorovi u registraciji, aktivni čvorovi i čvorovi s izostankom izvješća. Objavljivanje se odbija ako krajnji rok zahtjeva nadmašuje vrijeme potvrde najsporijeg čvora. Problem možete otkriti pomoću `TiKvUsageStore::source_progress`. Automatsko raspoređivanje u pozadini i ispravljanje izostanka izvješća još nisu integrirani.
- Zadanom korisniku čak i kada je neaktivan ostaje vrijednost nula. Nepridružena potrošnja izdvaja se u zasebnu stavku s brojem korisnika nula. Ukupan iznos za cijelu bazu i detaljni podaci potječu iz istog čitanja, pa se ne mogu dvostruko obračunati. U slučaju neuspjeha objavljivanja najprije se pokušava ponoviti ista serija.

U korijenskom direktoriju spremišta pokrenite `./app/admin/test.sh --ledger`. Potrebni su testni Docker imidž, `valkey-server` i `valkey-cli`. Putanju do programa možete navesti pomoću `VALKEY_SERVER`. Skripta pokreće privremene instanse TiKV-a i Valkeyja te provjerava reprodukciju na dva čvora, kapacitet pri prijelazu mjeseca, odbijanje izostavljenih izvještaja i upite u načinu samo za čitanje, a nakon završetka čisti resurse. Nавođenje `ANYDB_TEST_PD` rezultira ponovnim korištenjem vanjskog testnog klastera te zadržavanjem testnih podataka u njemu.

## Provjera pozadinskog čišćenja u Valkeyju

Pokrenite `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` te provjerite mogu li se nakupljeni zadaci nakon ponovnog pokretanja u potpunosti ukloniti, može li se svaka iteracija odmah nastaviti nakon dosezanja gornje granice i može li se skeniranje zaustaviti tijekom neaktivnosti. Podaci u malom opsegu brišu se po ključu, a podaci u velikom opsegu mogu se grupno obrisati. Test provjerava red predviđen za čišćenje: broj obrađenih zadataka ni količina pohranjenih podataka ne smiju se izračunavati na temelju broja ponavljanja brisanja cijelog segmenta.

## Administrativna strana

- `GET /healthz`: provjera spremnosti, vraća `ok`.
- `GET /livez`: provjera živosti, vraća `ok`.
- `GET /metrics`: Prometheusov tekstualni format koji obuhvaća broj veza, TSO kašnjenje, TiKV `slow_score`, CDC kašnjenje, flush obračuna, povratni mehanizam za paging/bucket, razrješavanje zaključavanja, ponovne pokušaje za Region i kašnjenje replikacije. Broj veza i brojači zahtjeva dolaze iz brojača radnih jezgri u stvarnom vremenu i mijenjaju se odmah nakon upita.

Svaka veza administrativne strane obrađuje se u zasebnom zadatku; čitanje zaglavlja zahtjeva ima vremensko ograničenje, broj istodobnih veza ima gornju granicu, a spori klijenti neće blokirati `/metrics`, `/healthz` ili `/livez`.

## Mreža i jezgra

Osluškivač omogućuje `SO_REUSEPORT` i `TCP_DEFER_ACCEPT`, a za veze postavlja keep-alive i best-effort `TCP_USER_TIMEOUT`. Oslanja se isključivo na automatsko podešavanje sysctl parametara `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, ne ograničava `SO_RCVBUF` i time izbjegava isključivanje automatskog podešavanja prijamnog prozora.
