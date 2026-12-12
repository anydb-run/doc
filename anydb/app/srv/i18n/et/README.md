# anydbd

`anydbd` on anydb teenindava demond: sidub PostgreSQLi kuulajad `N` töötuumale, iseseisev Infra-tuuma kannab catalog CDC-d, GC-d ja arveldust ning pakub samal ajal Prometheusi haldusliidest.

See on mõeldud olukordadeks, kus ühel masinal või konteineris tuleb käitada mitmeüürnikulisi PostgreSQLiga ühilduvaid teenuseid. Iga töötuuma sidub oma `SO_REUSEPORT`-kuulaja, keskset sünkroniseerijat ei ole; iga seanss kuulub ainult ühele tuumale.

Tegeliku klasteri käivitamisel kasutatakse `server::run_topology`: `anydb::run_topology` loob `N + 1` sidumistopoloogia (Infra-tuuma + töötuumad), iga töötuuma sidub oma kuulaja, esimene töötuuma kannab ühtlasi haldusliidest. `--mock`-konfiguratsioon kasutab endiselt ühe-joonelise `serve`i, et võimaldada deterministlikke teste otse juhtida.

Mitme mootorifunktsiooni korraga lubamisel sidub sama töötuuma PostgreSQLi kuulaja lisaks ülejäänud mootoritele nende vaikimisi pordid vastavalt `EngineModuleSpi`-deskriptorile (MariaDB `3306`, Oracle `1521`, Valkey `6379`); kõik protokolliühendused jagavad ühist `hio` sündmustsüklit. Mitte-PostgreSQLi mootorite protokolli töötlemise võtavad hiljem üle vastavad teenuse crate'ud; praegune konfiguratsioon vastutab kuulamise, töötuumade arvu ja sujuva väljalülitamise eest.

`pg`-funktsioon lubab korraga nii Wire-teenuse kui ka haldusliidese; kui lubatud on ainult `mariadb`, `oracle` või `valkey`, sidub `serve` üksnes vastava mootori vaikimisi pordi ning haldusliides pole saadaval. Iga üksikfunktsioon on võimalik eraldi kompileerida, ilma et see tõmbaks kaasa seotud protokollihunnikuid.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` kasutab protsessisisest deterministlikku klasterit, mis sobib arenduseks ja integratsioonitestideks. Selle parameetrita loetakse `--pd-endpoint-li`, mille põhjal PD analüüsib keyspace'i, avastab talletusüksused ja loob tegeliku TiKV-i kliendi.

Protsessi peatamiseks kasutage `SIGTERM`i või `SIGINT`i: teenus lõpetab uute ühenduste vastuvõtmise, hoidvatüütud ühendused suletakse pärast `FATAL 57P01`-i saatmist; endiselt aktiivsed seansid ootavad maksimaalselt `--shutdown-grace-ms`, pärast aja möödumist tühistatakse nad abortimistokeni abil ja vabastatakse ressursid.

`/metrics`-i `anydb_conn{state="active"|"idle"}` pärineb iga `ServerStat`-ist ning kajastab praeguste seansside ja ootel ühenduste arvu, mitte täidetud käskude arvu.

## Käsuliin

- `--config <PATH>`: loeb `.nt`-konfiguratsioonifaili.
- `--keyspace <NAME>`: API v2 keyspace'i nimi, vaikimisi `anydb`.
- `--keyspace-id <24-BIT>`: keyspace'i eksplitsiitne identaator.
- `--auto-create-keyspace <true|false>`: loob keyspace'i PD API v2 kaudu, kui see puudub; vaikimisi lubatud, eksplitsiitne `false` ületab vaikimissätte.
- `--worker-core-cnt <N>`: SQL-i töötuumade arv; lisaks on üks Infra-tuuma.
- `--pin-cpu-li <0,2,4>`: eksplitsiitne CPU sidumise loend.
- `--default-tenant-timeout <MS>`: `CREATE TENANT`-i loomisperioodi mall, vaikimisi `0` tähendab piiranguteta.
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
- `--mock`: kasutab protsessisisest deterministlikku klasterit.

Eelisjärjekord on kindlalt määratud: käsurea > `.nt`-fail > sisseehitatud vaikeseaded.

## Konfiguratsioonifail

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` ja `autoid.max_entry` on mõlemad kasutatavad ning on omavahel samaväärsed.

`default_tenant_timeout` mõjutab ainult `CREATE TENANT` käsu loomismalli, kui piirangut pole selgesõnaliselt määratud; see ei ole käitamisaegne range ülempiir.

## Haldusliides

- `GET /healthz`: valmisoleku kontroll, tagastab `ok`.
- `GET /livez`: elusoleku kontroll, tagastab `ok`.
- `GET /metrics`: Prometheusi tekstivormingus andmed, mis hõlmavad ühenduste arvu, TSO viivitust, TiKV `slow_score`, CDC viivitust, tasustamise kirjutamisi, pagingu/bucket tagasivõtteid, lukkude lahendamist, piirkonna taaskatseid ja replikatsiooniviivitust. Ühenduste arv ja päringute lugemid pärinevad töötuumade reaalajas loenduritest ning muutuvad kohe pärast päringut.

Iga haldusliidese ühendust töödeldakse eraldi ülesandes; päringuotsa lugemisel on aegumisaeg ja paralleelsete ühenduste arv on piiratud. Aeglased kliendid ei blokeeri `/metrics`, `/healthz` ega `/livez`.

## Võrk ja tuum

Kuulaja kasutab `SO_REUSEPORT` ja `TCP_DEFER_ACCEPT` ning seadistab ühendustele keep-alive’i ja pingutusega `TCP_USER_TIMEOUT`. Toetutakse üksnes `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl-i automaatsele optimeerimisele, `SO_RCVBUF`-i ei piirata, et vältida vastuvõtuakna automaatse optimeerimise keelamist.
