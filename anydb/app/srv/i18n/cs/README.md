# anydbd

`anydbd` je servisní démon pro anydb: na `N` pracovních jádrech váže PostgreSQL posluchače, nezávislé infrastrukturní jádro zajišťuje catalog CDC, GC a zpoplatnění a současně poskytuje Prometheus spravovací rozhraní.

Je určeno pro scénáře, kdy je třeba na jednom stroji nebo v kontejneru spouštět služby kompatibilní s PostgreSQL pro více organizací. Každé pracovní jádro je svázáno s vlastním posluchačem `SO_REUSEPORT`, neexistuje centrální plánování; každá relace patří pouze jednomu jádru.

Spuštění skutečného clusteru probíhá přes `server::run_topology`: `anydb::run_topology` vytvoří topologii s `N + 1` vazbami (Infra jádro + pracovní jádra), každé pracovní jádro si váže vlastní posluchač a první pracovní jádro zároveň obsluhuje správní rozhraní.

Při současném zapnutí více enginových funkcí stejné pracovní jádro kromě vazby PostgreSQL posluchače podle deskriptoru `EngineModuleSpi` váže výchozí porty i pro ostatní enginy (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Všechny protokoly sdílejí stejný eventový smyčkový mechanismus `hio`. Zpracování protokolů nepocházejících z PostgreSQL zajistí později příslušné servisní crate; aktuální sestavení odpovídá za naslouchání, počet pracovních jader a elegantní vypnutí.

Funkce `pg` současně zapíná Wire službu i spravovací rozhraní; při zapnutí pouze `mariadb`, `oracle` nebo `valkey` `serve` váže výchozí porty odpovídajícího enginu a spravovací rozhraní není k dispozici. Každou jednotlivou funkci lze kompilovat samostatně, aniž by se importovaly nesouvisející protokolové zásobníky.

## Správa organizací a výpočetní skupiny

Ve specializovaném nasazení lze nastavením `ANYDB_VALKEY_PLANE=sys` zpřístupnit adresář organizací nebo nastavením `usage` zpřístupnit dotazy na spotřebu této organizace. Obě varianty se nasazují samostatně a používají nezávislý prostor klíčů a ověřovací údaje. Při spuštění je nutné dodat `ANYDB_VALKEY_PASSWORD`. Není-li určen účel, běžné posluchače tyto příkazy neposkytují. Příkaz `SELECT` nelze použít k přepnutí účelu. Podrobnosti viz [Správní rozhraní](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Stav deaktivace organizace se ukládá do systémového prostoru klíčů. Jsou-li adresář PostgreSQL a systémový adresář odděleny, pracovní uzly navíc odebírají metadata organizací a obnovují odběr podle vlastního postupu. Valkey znovu využívá tok změn systému. Po odeslání deaktivace jednotlivé uzly zavřou stará spojení až po obdržení oznámení. Samostatně nasazený správní účet a účet pro čtení spotřeby je nutné oprávnit zvlášť.

Prototyp používá nový formát záznamů organizací a databází. Při přechodu verze se používá prázdný prostor klíčů a výpočetní skupiny i oprávnění účtů se inicializují znovu. Služba stará data automaticky nemigruje.

Nastavte současně `ANYDB_POLICY_SOCKET` i `ANYDB_POLICY_PASSWORD`, aby pracovní jádra PostgreSQL a Valkey mohla prostřednictvím místních soketů číst správní knihovnu. Nejprve pomocí `anydb_admin::AdminExt::set_policy_password` aktivujte účet služby určený pouze pro čtení. Chybějící nebo prázdná proměnná způsobí chybu. Není-li nastavena žádná z nich, použije se místní výchozí skupina a časový limit CPU pro jeden požadavek činí 1 sekundu.

Každé pracovní jádro ukládá do mezipaměti časový limit podle organizace a svázaných uživatelů. Pro uživatele bez svázání platí skupina pro čtení 1. Platforma konfiguruje hash `group` pomocí číselných kódů skupin, účty organizací mají pouze práva na čtení. Při prvním načtení se souběžné požadavky sloučí; při zásahu do mezipaměti není nutné čekat na správní knihovnu. Aktivní uživatelé po 2,5 sekundy v mezipaměti spustí obnovu na pozadí a po 5 sekundách musí získat novou hodnotu. Nečinní uživatelé automatické dotazování nespouštějí.

Čtení ze skupiny zahrnuje frontu s maximální dobou čekání 2 sekundy, přičemž čekání se nezapočítává do CPU spotřebovaného na provoz. Neexistuje-li platná zásada, provedení požadavku se odmítne a PostgreSQL vrátí otevřené transakce. Již spuštěné požadavky nadále používají původní rozpočet. Konfigurace skupiny nemění oprávnění knihovny ani historickou spotřebu.

## Vlastní pluginy

`ServerApp` standardně načítá všechny vestavěné rozšíření zapnutá v aktuální funkci a lze na ně navázat vlastními rozšířeními. Bezstavové pluginy se při spuštění automaticky instalují pomocí `with_auto_plugin`, zatímco `with_plugin` pouze registruje rozšíření a čeká na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Příklad vlastního rozšíření")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Pluginy uchovávající stav uvnitř jádra, například pomocí `Rc` nebo `Cell`, používají `with_plugin_factory` či `with_auto_plugin_factory`. Tovární uzávěr se přenáší mezi jádry a samotná instance pluginu nemusí splňovat `Send`; každé pracovní jádro ji znovu vytvoří:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Úplný příklad najdete v `examples/custom_plugin.rs`.

Nepotřebná vestavěná rozšíření lze oříznout v `Cargo.toml` a zároveň zachovat požadované enginové funkce:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Zapněte pouze ty z `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` a `hstore`, které potřebujete; nezapnutá rozšíření ani jejich závislosti se do binárního souboru nezahrnou.

## Sestavení a spuštění

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Nejprve spusťte PD a TiKV. Adresu PD určete pomocí `--pd-endpoint-li` nebo konfiguračního souboru. Služba prostřednictvím PD rozluští prostor klíčů a připojí se k TiKV; při prvním vytvoření prostoru klíčů je nutné povolit `--auto-create-keyspace`.

Pro zastavení procesu použijte `SIGTERM` nebo `SIGINT`: služba přestane přijímat nová spojení, nečinná spojení po obdržení `FATAL 57P01` uzavře; stále aktivní relace čekají maximálně `--shutdown-grace-ms`, po uplynutí této doby se prostřednictvím ukončovacího tokenu vrátí zpět a uvolní se prostředky.

`anydb_conn{state="active"|"idle"}` v `/metrics` pochází z jednotlivých `ServerStat` a odráží aktuální počet relací a pozastavených spojení, nikoli počet provedených příkazů.

### Ladící sestavení

Ve pracovním adresáři se vývojová a testovací sestavení `anydb_srv` kompilují s optimalizací první úrovně, přičemž se zachovávají ladící aserty a rozbalení výjimek. Tím se zmenší tabulka rozbalení zásobníku pro sestavení celého protokolu a zabrání se překročení rozsahu posunů kompaktního formátu rozbalení macOS.

Server lze sestavit příkazem `cargo build -p anydb_srv --all-features --bin anydbd` a poté příkazem `size -m target/debug/anydbd` zkontrolovat velikost `__eh_frame`.

## Příkazový řádek

- `--config <PATH>`: načte konfigurační soubor `.nt`.
- `--keyspace <NAME>`: název keyspace pro API v2, výchozí `anydb`.
- `--keyspace-id <24-BIT>`: explicitní identifikátor keyspace.
- `--auto-create-keyspace <true|false>`: při neexistenci keyspace jej vytvoří prostřednictvím PD API v2; výchozí hodnota je zapnuto, explicitní `false` výchozí hodnotu přepíše.
- `--worker-core-cnt <N>`: počet pracovních jader pro SQL; k nim se přidává 1 infrastrukturní jádro.
- `--pin-cpu-li <0,2,4>`: explicitní seznam CPU pro vazbu.
- `--default-org-timeout <MS>`: šablona časového limitu pro fázi vytvoření při `CREATE ORG`; výchozí hodnota `0` znamená neomezenou dobu.
- `--tls-mode <disabled|allow|require>`: režim zabezpečení přenosu; explicitní `disabled` nebude certifikátním párem přepsán na `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serverový certifikát a soukromý klíč.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresy naslouchání pro plaintext a samostatné TLS; obě jsou aktivní současně.
- `--admin-listen <ADDR>`: adresa spravovacího rozhraní, výchozí `127.0.0.1:9187`.
- `--pg-port <PORT>`: port v názvu místního souboru socketu.
- `--uds-dir <DIR>`: adresář místních socketů; po nastavení se navíc naslouchá na `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: lhůta pro elegantní vypnutí, výchozí `30000`.
- `--grpc-compression <none|gzip>` a `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: komprese TiKV gRPC.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: mezipaměť AutoID.
- `--pd-endpoint-li <A,B>`: čárkou oddělené adresy PD.

Přednost je pevně stanovena takto: příkazový řádek > soubor `.nt` > vestavěné výchozí hodnoty.

## Konfigurační soubor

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

`autoid.max_entries` i `autoid.max_entry` jsou k dispozici, oba parametry jsou ekvivalentní.

`default_org_timeout` ovlivňuje pouze šablonu časového limitu pro fázi vytvoření, když `CREATE ORG` výslovně neurčí limit; nejde o pevný provozní strop.

## Hromadný zápis spotřeby

`usage.flush_interval_ms` určuje interval, s jakým pozadí zapisuje spotřebu do TiKV; výchozí hodnota je 60 sekund. Dotazy v reálném čase ověřují časový limit CPU podle výpočetní skupiny. Obě konfigurace jsou nezávislé.

Provozní knihovna souhrnně počítá nanosekundy CPU vláken podle stabilních čísel uživatelů; uživatele, které se nepodaří identifikovat, se uvádějí ve zvláštním sloupci. Úložiště se počítá podle místní čisté změny jednotlivých procesů; jednou za minutu se ověřuje, zda přírůstek či úbytek dosáhl 128 MB, zbývající část se odešle v úplné hodině UTC. Adresář organizací a specializovaná knihovna pro dotazy na spotřebu nejsou připojeny k frontě zpoplatnění. Diagnostické statistiky, které správní rozhraní zobrazuje podle rolí, se již nezapisují do knihovny zpoplatnění.

Stejný kolektor slučuje přírůstky jednotlivých organizací a časování začíná po obdržení první položky. Pokračující dotazy odklad odeslání nezpůsobí. Za nečinnosti se spotřeba do databáze nezapisuje a každý uzel každého enginu aktualizuje a odešle postup pouze v úplné hodině. Předčasný pokus o odeslání se provede, když počet čekajících položek dosáhne poloviny kapacity, při explicitním vynucení nebo při normálním vypnutí. Jedno vynucení se rozděluje do bloků podle cílového prostoru klíčů; při selhání se s využitím čísla dávky opakuje.

Služba PostgreSQL s jedinou událostní smyčkou sbírá přírůstky s každým signálem „heartbeat" každých 10 sekund a ověřuje, zda již neuplynula lhůta. Při výchozí konfiguraci může přírůstek, který právě zmeškal signál, čekat na zápis přibližně 70 sekund. Vícejádrová služba při obdržení přírůstku probudí kolektor.

Při vypnutí vícejádrového PostgreSQL se čeká, dokud pracovní jádra dokončí práci a přijmou zbývající přírůstky. Valkey před spuštěním provozního posluchače čeká, až se zapisovatel zaregistruje; při normálním vypnutí čeká na vyprázdnění fronty maximálně 1 sekundu. Při překročení času se stále pokusí odeslat již přijatá data a ponechá stav chybějící zprávy. Abnormální ukončení procesu může způsobit ztrátu dosud neodeslaných přírůstků. Zkrácení intervalu zmenší rizikové okno za běžného provozu, ale zvýší počet zápisů.

## Zveřejnění spotřeby jednotlivých databází

Důvěryhodné pozadí zavolá `server::ledger::publish_database` a předá úložiště spotřeby provozního prostoru klíčů, připojení ke knihovně zpoplatnění, potvrzení o otevření databáze ověřené v adresáři a `end_hour`. Každou databázi zpracovává jedna zveřejňovací úloha v časovém pořadí. Běžné dotazy se ke knihovně zpoplatnění nepřipojují.

- `end_hour` udává hodinu ukončení, která se do statistik nezapočítává. Údaje se souhrnně počítají podle kalendářního měsíce UTC; první den následujícího měsíce v nultou hodinu se uzavírá účet za předchozí měsíc.
- Postup uzlů se automaticky načítá ze snímku TiKV provozního enginu. Do ověřování se zapojují uzly v registraci, aktivní i s chybějící zprávou. Zveřejnění se odmítne, pokud je konec požadavku pozdější než potvrzení nejpomalejšího uzlu. Problém vyšetřete pomocí `TiKvUsageStore::source_progress`. Automatické plánování pozadí a oprava chybějících zpráv dosud nebyly integrovány.
- Výchozí uživatel si i při nečinnosti zachovává nulovou hodnotu. Nezařazená spotřeba se uvádí ve zvláštním sloupci pro uživatele s číslem nula. Souhrn celé databáze i podrobné údaje pocházejí ze stejného načtení a nelze je účtovat dvakrát. Při selhání zveřejnění se nejprve opakuje stejná dávka.

V kořenovém adresáři úložiště spusťte `./app/admin/test.sh --ledger`. K testování je potřeba testovací obraz Dockeru, `valkey-server` a `valkey-cli`. Cestu k programu lze zadat pomocí proměnné `VALKEY_SERVER`. Skript spustí dočasné instance TiKV a Valkey, ověří přehrávání na dvou uzlech, kapacitu napříč měsíci, odmítnutí chybějících zpráv a dotazy v režimu pouze pro čtení, a po ukončení provede úklid. Při zadání `ANYDB_TEST_PD` se použije existující externí testovací klaster a zůstanou v něm testovací data.

## Ověření pozadí úklidu Valkey

Spusťte `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` a ověřte, zda lze po restartu vyprázdnit nahromaděné úlohy, zda lze po dosažení horní hranice v každém kole okamžitě pokračovat a zda lze při nečinnosti zastavit skenování. Data v malém rozsahu se odstraňují po jednotlivých klíčích, zatímco data ve velkém rozsahu lze při úklidu sloučit. Test musí ověřit frontu úloh čekajících na úklid: počet již zpracovaných úloh ani využití úložiště nelze odvodit z počtu případů, kdy nebylo možné odstranit celý úsek.

## Správcovské rozhraní

- `GET /healthz`: kontrola připravenosti, vrací `ok`.
- `GET /livez`: kontrola dostupnosti, vrací `ok`.
- `GET /metrics`: textová data pro Prometheus, zahrnují počet spojení, zpoždění TSO, `slow_score` TiKV, zpoždění CDC, zapisování údajů pro účtování, návraty pagingu/bucketu, rozlišování zámků, opětovné pokusy o Region a zpoždění replikace. Počet spojení a počty požadavků pocházejí z reálných čítačů pracovních jader a po provedení dotazu se okamžitě změní.

Každé spojení ke správcovskému rozhraní se zpracovává v samostatném úkolu. Čtení hlaviček podléhá časovému limitu, počet souběžných spojení je omezen. Pomalí klienti nezablokují `/metrics`, `/healthz` ani `/livez`.

## Síť a jádro

Posluchač používá `SO_REUSEPORT` a `TCP_DEFER_ACCEPT` a pro spojení nastavuje keep-alive i „best-effort" `TCP_USER_TIMEOUT`. Spoléhá se pouze na automatické ladění sysctl pomocí `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, neomezuje `SO_RCVBUF` a tím zabraňuje vypnutí automatického ladění přijímacího okna.
