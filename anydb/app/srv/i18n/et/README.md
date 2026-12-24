# anydbd

`anydbd` on anydb teenindava demond: sidub PostgreSQLi kuulajad `N` töötuumale, iseseisev Infra-tuuma kannab catalog CDC-d, GC-d ja arveldust ning pakub samal ajal Prometheusi haldusliidest.

See on mõeldud stsenaariumideks, kus ühes masinas või kontaineris käitatakse mitme organisatsiooni PostgreSQLiga ühilduvat teenust. Igal töötuul on oma `SO_REUSEPORT` kuulaja, tsentraalset planeerijat pole; iga seanss kuulub ainult ühele tuumale.

Tegeliku klastri käivitamine toimub `server::run_topology` kaudu: `anydb::run_topology` loob `N + 1` sidumise topoloogia (infrastrukturituom + töötuud), iga töötuom sidub oma kuulajaga, esimene töötuom kantseb ka halduspunkti.

Mitme mootorifunktsiooni korraga lubamisel sidub sama töötuuma PostgreSQLi kuulaja lisaks ülejäänud mootoritele nende vaikimisi pordid vastavalt `EngineModuleSpi`-deskriptorile (MariaDB `3306`, Oracle `1521`, Valkey `6379`); kõik protokolliühendused jagavad ühist `hio` sündmustsüklit. Mitte-PostgreSQLi mootorite protokolli töötlemise võtavad hiljem üle vastavad teenuse crate'ud; praegune konfiguratsioon vastutab kuulamise, töötuumade arvu ja sujuva väljalülitamise eest.

`pg`-funktsioon lubab korraga nii Wire-teenuse kui ka haldusliidese; kui lubatud on ainult `mariadb`, `oracle` või `valkey`, sidub `serve` üksnes vastava mootori vaikimisi pordi ning haldusliides pole saadaval. Iga üksikfunktsioon on võimalik eraldi kompileerida, ilma et see tõmbaks kaasa seotud protokollihunnikuid.

## Organisatsiooni haldus ja arvutusrühmad

Spetsiaalsel paigaldusel saab määrata `ANYDB_VALKEY_PLANE=sys`, et avada organisatsiooni kaatalog, või `usage`, et avada käesoleva organisatsiooni tarbimise päringud. Mõlemad paigaldatakse eraldi, kasutades sõltumatuid võtmeraume ja tunnistusi. Käivitamisel tuleb kindlasti määrata `ANYDB_VALKEY_PASSWORD`. Kui otstarbet ei ole määratud, tavalised kuulajad ei paku neid käsureid. `SELECT` ei võimalda otstarve vahetamist. Vaata [haldusliides](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Organisatsiooni keelamise seisund salvestatakse süsteemivõtmeruumi. Kui PostgreSQLi kaatalog ja süsteemikaatalog on eraldatud, tellivad tööliidud lisaks organisatsiooni metaandmeid ja taastavad tellimused vastavalt oma edasiminekule. Valkey kasutab ümber süsteemimuutuste voogu. Pärast keelamise kinnitamist suudavad liidud vana ühenduse läbi alles pärast teavituse saamist. Eraldi paigaldatud haldusarvete ja tarbimise lugemisarvete õigused tuleb eraldi tagasi võtta.

Prototüüp kasutab uut organisatsiooni ja andmebaasi kirjeformaati. Versioonide vahetamisel kasutage tühja võtmerauma ning initialiseerige arvutusrühmad ja kontode volitused uuesti. Teenus ei migreeri vanu andmeid automaatselt.

Määrake nii `ANYDB_POLICY_SOCKET` kui ka `ANYDB_POLICY_PASSWORD`, et PostgreSQLi ja Valkey töötuud saaksid lugeda haldusbaasi kohaliku sokli kaudu. Kasutage enne `anydb_admin::AdminExt::set_policy_password`, et luua teenuse ainultlugemisarve. Kui muutuja puudub või on tühi, ilmneb viga. Kui mõlemad pole määratud, kasutatakse kohalikku vaikimisi rühma ja ühe päringu CPU-ajalimiit on 1 sekund.

Igal töötuul on organisatsiooni ja seotud kasutaja kaupa salvestatud ajalimiid. Seostamata kasutajad kuuluvad ainult lugemisrühma 1. Platform seadistab `group` räsita arvestlikke rühmanumbre, organisatsiooni kontod on ainult lugemiseks. Esimene lugemine ühendab paralleelsed päringud; salvestiku täppimisel ei pea ootama haldusbaasi. Aktiivsed kasutajad käivitavad taustal uuendamise, kui salvestik on vananenud 2,5 sekundit, ja 5 sekundi pärast tuleb saada uus väärtus. Laibad kasutajad ei käivita küsitlust.

Rühma lugemine sisaldab reastumist kuni 2 sekundi, ooteaeg ei arvestata äri CPU-sse. Kui kehtivat poliitikat pole, keeldub tegevus; PostgreSQL viib tagasi avatud transaktsiooni. Juba alanud päringud jätkavad algse eelarvega. Rühmade seadmine ei muuda andmebaasi õiguseid ega varasemat tarbimist.

## Kohandatud pistikprogrammid

`ServerApp` laadib vaikimisi kõik praegu lubatud funktsioonide sisseehitatud laiendused ning nende kohale saab lisada kohandatud laiendusi. Olekuta pistikprogrammid paigaldatakse käivitamisel automaatselt `with_auto_plugin`i abil, samas kui `with_plugin` registreerib ainult laienduse ja ootab `CREATE EXTENSION`-i käsku:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Kohandatud laienduse näide")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` või muud tuumasiseseid olekuid kasutavad pistikprogrammid vajavad `with_plugin_factory` või `with_auto_plugin_factory`-i; tehasesulgu kantakse üle tuumade vahel, pistikprogrammi instants ise ei pea olema `Send`, iga töötuuma loob selle uuesti:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Täielik näide on failis `examples/custom_plugin.rs`.

Vajamatud sisseehitatud laiendused saab `Cargo.toml`-is kärpida, jättes samal ajal alles vajalikud mootorifunktsioonid:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kompileeritakse ainult need `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` või `hstore` laiendused, mis on lubatud; lubamata laiendused ja nende sõltuvused ei sisaldu binaarfailis.

## Koostamine ja käivitamine

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Käivitage esmalt PD ja TiKV. Määrake PD aadress `--pd-endpoint-li` või seadistefaili kaudu. Teenus lahendab võtmeraume PD kaudu ja ühendub TiKV-ga; esmasel võtmeraumi loomisel tuleb lubada `--auto-create-keyspace`.

Protsessi peatamiseks kasutage `SIGTERM`i või `SIGINT`i: teenus lõpetab uute ühenduste vastuvõtmise, hoidvatüütud ühendused suletakse pärast `FATAL 57P01`-i saatmist; endiselt aktiivsed seansid ootavad maksimaalselt `--shutdown-grace-ms`, pärast aja möödumist tühistatakse nad abortimistokeni abil ja vabastatakse ressursid.

`/metrics`-i `anydb_conn{state="active"|"idle"}` pärineb iga `ServerStat`-ist ning kajastab praeguste seansside ja ootel ühenduste arvu, mitte täidetud käskude arvu.

### Silumiskoostamine

Projektiruumis kasutavad `anydb_srv` arendus- ja testikoostamised esimese taseme optimeerimist, säilitades silumisassertid ja erinde avamise. See väikendab täiskokkuprotsessi paadi avamislaua, et vältida macOS kompaktsel avamiskujundusel nihkepiiride ületamist.

Teenuse koostamiseks kasutage `cargo build -p anydb_srv --all-features --bin anydbd` ja seejärel kontrollige `__eh_frame` suurust käsuriga `size -m target/debug/anydbd`.

## Käsuliin

- `--config <PATH>`: loeb `.nt`-konfiguratsioonifaili.
- `--keyspace <NAME>`: API v2 keyspace'i nimi, vaikimisi `anydb`.
- `--keyspace-id <24-BIT>`: keyspace'i eksplitsiitne identaator.
- `--auto-create-keyspace <true|false>`: loob keyspace'i PD API v2 kaudu, kui see puudub; vaikimisi lubatud, eksplitsiitne `false` ületab vaikimissätte.
- `--worker-core-cnt <N>`: SQL-i töötuumade arv; lisaks on üks Infra-tuuma.
- `--pin-cpu-li <0,2,4>`: eksplitsiitne CPU sidumise loend.
- `--default-org-timeout <MS>`: `CREATE ORG` loomisfaasi šabloon, vaikimisi `0` tähendab piiramata.
- `--tls-mode <disabled|allow|require>`: ülekandesüsteemi turvarežiim; eksplitsiitset `disabled`-i ei muudeta sertifikaatide tõttu `allow`-ks.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serveri sertifikaat ja privaatvõti.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: teksti- ja eraldi TLS-kuulamise aadressid; mõlemad on korraga kehtivad.
- `--admin-listen <ADDR>`: haldusliidese aadress, vaikimisi `127.0.0.1:9187`.
- `--pg-port <PORT>`: kohaliku sokli failinimes kasutatav port.
- `--uds-dir <DIR>`: kohaliku sokli kataloog; pärast selle määramist kuulatakse lisaks ka `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: väljalülitamise leebusperiood, vaikimisi `30000`.
- `--grpc-compression <none|gzip>` ning `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC-kompressioon.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID vahemälu.
- `--pd-endpoint-li <A,B>`: komaga eraldatud PD aadressid.

Eelisjärjekord on kindlalt määratud: käsurea > `.nt`-fail > sisseehitatud vaikeseaded.

## Konfiguratsioonifail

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

`autoid.max_entries` ja `autoid.max_entry` on mõlemad kasutatavad ning on omavahel samaväärsed.

`default_org_timeout` mõjutab ainult `CREATE ORG` loomisfaasi šablooni, kui piirangut pole selgitatult esitatud; see ei ole sündmuseaegne sundlik piir.

## Tarbimise massikirjutamine

`usage.flush_interval_ms` määrab taustal TiKV-sse tarbimise kirjutamise vahe, vaikimisi 60 sekundit. Päringud kontrollivad arvutusrühma kaupa CPU ajalimiiti reaalajas. Molemad seaded on sõltumatud.

Äriandmebaasid kokkuarvutavad lõngu CPU-nanosekendid stabiilse kasutajaidu kaupa; tuvastamata kasutajad eraldatakse. Salvestust arvutatakse protsessi kaupa kohaliku netomõjuna; iga minut kontrollitakse, kas suurenemine või vähenemine on saavutanud 128 MB, jääk kirjutatakse UTC tunditipil. Organisatsiooni kaatalog ja tarbimise päringute spetsiaalne baasi ei ühendata arvekoostusjärjekorda. Halduspunktis rolli kaupa esitatud diagnostikastatistikaid ei kirjutata enam arvebaasi.

Sama koguja ühendab kõikide organisatsioonide kasvud, taimer algab esimese kasvu saamisega. Jatkuvad päringud ei lüita kinnitamist. Laibuses ei kirjutata andmebaasi tarbimist; iga silmuse iga liides uuendab kinnituse edasiminekut ainult tunditipil. Kirjutamiselolevad kirjed, mis on saavutanud mahtu pooli, selgitatud uuendus või tavapärane väljavalgus käivitavad varajase kinnitamise. Üks uuendus jagatakse sihtvõtmeraumi kaupa; ebaõnnestumisel korratakse sama paarkinumbriga.

Ühe sündmuskokkuprotsessi PostgreSQL-teenus kogub iga 10 sekundi kaupa südamesignaali kaudu kasvud ja kontrollib, kas aeg on aegunud. Vaikimisi seadistega võib vaevalt vahelejäänud kasv oodata umbes 70 sekundit, enne kui kirjutamine algab. Mitme tuumaga teenus äratab koguja kasvu saamisel.

Mitme tuumaga PostgreSQL väljavalgusel oodatakse töötuude lõpetamist ja järelejäänud kasvude vastuvedmist. Valkey ootab ärikuulamist enne kirjutaja registreerumist; tavapärane väljavalgus ootab maksimaalselt 1 sekund, et tühjendada järjekorda. Ajalõppu püütakse siiski kinnitada saadud andmed ja säilitada puuduliku aruandluse seisund. Protsessi eriline väljumine võib kaotada kinnitamata kasvud. Lühem intervall vähendab tavatöös riski akna, kuid suurendab kirjutiste arvu.

## Igaandmebaasi tarbimise avalikustamine

Usaldusväärne taustaprotsess kutsub `server::ledger::publish_database`, edastades ärivõtmeraumi tarbimise salvestuse, arveandmebaasi ühenduse, kaatalogis kinnitatud andmebaasi avamise kinnituse ja `end_hour`. Iga baasi käsitleb üks avalikustamise ülesandekäsitlusaegjärjes. Tavalised päringud ei ühenda arveandmebaasi.

- `end_hour` on lõpptund, mis arvestamisse ei kuulu. Kokkuarvutamine toimub UTC kalendrikuu kaupa; järgmise kuu esimese päeva null tundi kasutatakse eelmise kuu suutmiseks.
- Liidete edasiminek loetakse automaatselt ärisilmuse TiKV pildist. Registreeruvad, aktiivsed ja puudulikult aruandvad liided kõik osalevad kontrollis. Kui taotluse lõpptund ületab aeglasima liideti kinnitusaega, avalikustamine keeldub. Kasutage `TiKvUsageStore::source_progress`, et viga otsida. Taustal automaatne planeerimine ja puuduliku aruandluse parandamine on endiselt ootel.
- Vaikimisi kasutaja säilitab nulliväärtuse isegi laibuses. Määramata tarbimist eraldatakse kasutajaiduks null. Baasi kokkuvõte ja üksikasjad tulevad sama lugemisest, neid ei tohi kaheti arvestada. Avalikustamise ebaõnnestumisel korratakse esmalt sama paakki.

Käivitage hoidla juhkatalogis käsurida `./app/admin/test.sh --ledger`. Vajalikud on Dockeri testimispilt, `valkey-server` ja `valkey-cli`. Programmi asukohta saab määrata muutujaga `VALKEY_SERVER`. Skript käivitab ajutised TiKV ja Valkey instantsid, kontrollib kahe sõlme taasesitust, ülekuu mahtuvust, puuduvate aruannete tõrjumist ja ainult lugemise päringuid ning puhastab ressursid väljumisel. Kui määrata `ANYDB_TEST_PD`, taaskasutatakse välise testimisklasteri ja säilitatakse selles olevad testimisandmed.

## Valkey taustaprotsessi taaskasutuse kontrollimine

Käivitage `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` ning kontrollige, kas pärast taaskäivitamist saab kuhjunud ülesanded tühjaks teha, kas pärast iga vooru ülemäära saavutamist saab kohe jätkata ning kas tühikäigul suudetakse skaneerimise peatada. Väikese ulatusega andmeid kustutatakse võti-võtalt, suure ulatusega andmeid saab ühise taaskasutamiseks ühendada. Test kontrollib taaskasutamisele mõeldud järjekorda; tervest lõigust kustutamiste arvu põhjal ei tohi töödeldud ülesannete arvu ega salvestusruumi kasutust määrata.

## Haldusliides

- `GET /healthz`: valmisoleku kontroll, tagastab `ok`.
- `GET /livez`: elusoleku kontroll, tagastab `ok`.
- `GET /metrics`: Prometheusi tekstivormingus andmed, mis hõlmavad ühenduste arvu, TSO viivitust, TiKV `slow_score`, CDC viivitust, tasustamise kirjutamisi, pagingu/bucket tagasivõtteid, lukkude lahendamist, piirkonna taaskatseid ja replikatsiooniviivitust. Ühenduste arv ja päringute lugemid pärinevad töötuumade reaalajas loenduritest ning muutuvad kohe pärast päringut.

Iga haldusliidese ühendust töödeldakse eraldi ülesandes; päringuotsa lugemisel on aegumisaeg ja paralleelsete ühenduste arv on piiratud. Aeglased kliendid ei blokeeri `/metrics`, `/healthz` ega `/livez`.

## Võrk ja tuum

Kuulaja kasutab `SO_REUSEPORT` ja `TCP_DEFER_ACCEPT` ning seadistab ühendustele keep-alive’i ja pingutusega `TCP_USER_TIMEOUT`. Toetutakse üksnes `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl-i automaatsele optimeerimisele, `SO_RCVBUF`-i ei piirata, et vältida vastuvõtuakna automaatse optimeerimise keelamist.
