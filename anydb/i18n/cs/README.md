<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknutím vyzkoušejte distribuovanou víceprotokolovou databázi AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je víceprotokolová databáze napsaná výhradně v jazyce Rust, postavená na jednotném rozhraní pro ukládání dat ve formě klíč–hodnota, na jednom jádru sdíleného běhového prostředí bez zámků a na místním vysoce hustém úložném enginu.

Integruje více protokolů na jednotném úložném enginu, multi-tenanci a měření využití, čímž odstraňuje potřebu udržovat samostatné instance pro různé enginy. Podporuje plynulé škálování a pozastavení odvodnění milionů nečinných spojení.

Kromě provozu jako samostatná primární databáze lze AnyDB přímo namontovat také jako repliku stávající primární databáze PostgreSQL (PG) nebo Valkey (Redis) pro zálohování mimo lokalitu, offloading analýz pouze pro čtení a inkrementální migraci. Ekvivalentní možnosti pro MariaDB a Oracle jsou stále v plánu.

## Podpora protokolů

PostgreSQL a Valkey jsou na serveru povoleny ve výchozím nastavení a lze je podle potřeby omezit pomocí příznaků funkcí Cargo. MariaDB a Oracle nejsou součástí výchozích funkcí a musí být explicitně povoleny. Každý protokol naslouchá na vlastním portu a izoluje svůj vyhrazený rozsah dat prostřednictvím předpon klíčových prostorů, což umožňuje jedné instanci hostit více pracovních prostorů bez vzájemného rušení.

- PostgreSQL (`pg`, povolen ve výchozím nastavení, výchozí port `5432`): protokol PostgreSQL 19 a obousměrná logická replikace založená na `pgoutput`.
- Valkey (`valkey`, povolen ve výchozím nastavení, výchozí port `6379`): protokol Valkey 9.2 (ve výchozím nastavení RESP2, upgradován na RESP3 pomocí `HELLO 3`), Lua 5.1/funkce (ve výchozím nastavení RESP2, RESP3 povoleno pomocí `setresp(3)`) a replikace `PSYNC2`/AOF.
- MariaDB (`mariadb`, ve výchozím nastavení zakázáno, v plánu, výchozí port `3306`): protokol MariaDB 13.2 a obousměrná replikace Binlog.
- Oracle (`oracle`, ve výchozím nastavení zakázáno, v plánu, výchozí port `1521`): sémantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a logické proudy změn.

End-to-end regresní testy pokrývající kompatibilitu se základními pracovními postupy open-source aplikací a nástrojů pro správu; podrobnosti najdete v [compat](https://atomgit.com/anydb/compat).

## Replikace a zálohování mimo lokalitu

Na základě nativních replikačních toků jednotlivých protokolů dokáže AnyDB synchronizovat data jako replika, aniž by upravoval existující primární databáze nebo aplikační kód:

- Zálohování pro obnovu po havárii mezi datovými centry: Odebírejte změny z nadřazených primárních databází napříč datovými centry a ukládejte je do jednotného úložiště klíč-hodnota.
- Odběr čtenářských dotazů a reportů: Zpracovávejte čtenářské obchodní dotazy, exporty statistik a zálohování, čímž snižujete zatížení zdrojové primární databáze.
- Prevence obousměrných smyček a fázový přechod: Pomocí identifikátorů původu transakcí zabraňujte replikačním smyčkám a podporujte porovnávání dvojitého zápisu i testy přechodu během migrace.

## Víceúčtovost a správa

- Izolace organizací a databází: Podporuje identifikátory organizací `u64` a identifikátory databází `u64`. Nečinná organizace spotřebuje přibližně 1 KB metadat a nealokuje žádná dedikovaná vlákna ani arény.
- Plánování připojení a deshydratace stavu: Vazba na jednotlivá jádra a bezblokové smyčky síťových událostí jsou implementovány pomocí [hio](https://crates.io/crates/hio). Stav nečinných připojení lze deshydratovat a pozastavit, aby se výchozí spotřeba paměti udržela v rozumných mezích.
- Řízení časových limitů ve čtyřech úrovních: Jako horní hranice časového limitu slouží nejmenší nenulová hodnota z úrovní organizace, databáze, uživatele a relace, čímž se zavádí jednotné omezení pro pomalé dotazy a dlouhodobě běžící transakce.
- Měření využití a alokace nákladů: Využití čtení/zápisu, výpočetního výkonu a úložiště se sleduje v reálném čase podle organizace, databáze a uživatele, což usnadňuje vytváření fakturačních systémů pro více organizací.

## Ultravelké kontejnery a segmentace čínských slov

- Úložiště kontejnerů v řádu stovek milionů: Kontejnery Hash, Set, ZSet, List, Stream a Bitmap ve Valkey (Redis) se rozkládají na verziované podklíče a ukládají do úložiště klíč-hodnota. Velké kontejnery se odstraňují přepínáním verzí v kombinaci s asynchronním čištěním na pozadí, zatímco probuzení blokujících front jsou řízena toky změn a oznámeními mezi jádry.
- Segmentace čínských slov a fulltextové vyhledávání: Jak SQL fulltextové vyhledávání, tak Valkey Search používají [mcut](https://crates.io/crates/mcut) pro segmentaci čínských slov a [lexf](https://crates.io/crates/lexf) pro lematizaci při vytváření inverzních indexů.

## Plán vývoje: MariaDB a Oracle

Rozsah dodávky viditelný pro uživatele v této fázi zahrnuje PostgreSQL, Valkey a sdílenou infrastrukturu. Protokoly, dialekty, systémové pohledy, replikace a sady kompatibility pro MariaDB a Oracle zůstávají v kódu a v kontrolních bodech regresních testů, ale nejsou součástí výchozí distribuce:

- Výchozí funkce Cargo pro `app/srv` a `app/embed` zahrnují pouze `pg`, `valkey`, `builtin_all` a `pg_abi`; sestavení MariaDB nebo Oracle vyžaduje explicitní povolení funkce `mariadb` nebo `oracle`.
- Kontejnerové konfigurace a konfigurace místního vývoje mají `mariadb.enabled` a `oracle.enabled` ve výchozím nastavení na `false`; specializované integrační profily je mohou znovu povolit.
- Související karty úloh jsou umístěny v `issue/next/` a seskupeny podle kategorií, jako jsou sady kompatibility, správa, replikace, aplikační ekosystém a výkon. Na současné hlavní vývojové větvi k nim nebyly přiřazeny žádné paralelní vývojové trasy.
- `./test.sh` a `./sh/clippy.sh` stále používají `--all-features`, takže stávající testy pro oba enginy zůstávají kontrolními body regresních testů, nikoli současnými kritérii akceptace.

Pro jejich opětovné povolení je nejprve nutné dokončit položky backlogu P0/P1 pro PostgreSQL, Valkey a sdílenou infrastrukturu, poskytnout alespoň jednu reprodukovatelnou akceptační cestu reálné aplikace a potvrdit, že se již nebudou znovu ucházet o sdílené exekutory ani cesty protokolů.

## Struktura modulů

- `core/`: Na protokolu nezávislé primitivní typy, aritmetické kódování, serializace tuplů, infrastruktura pro fulltextové vyhledávání a vektorizované vyhodnocování výrazů.
- `net/`: Sdílené síťové primitivy a sestavování posluchačů napříč protokoly.
- `kv/`: Unifikované rozhraní úložiště (`spi`), kompaktní formáty, místní LSM engine, transakce MVCC, směrování shardů, RPC a asynchronní komprese.
- `engine/`: Metadata katalogu, AutoID, indexy, transakční úložiště, online DDL, particionování, fulltextové vyhledávání, adresář organizací, měření využití a zachycování změn dat.
- `sql/`: SQL dialekty, mezipředstavení, optimalizace plánů, exekutor, virtuální stroj a spouštěče.
- `db/pg/`: Protokol PostgreSQL, analýza, vazba, síťový přístup, engine, systémové pohledy a logická replikace.
- `db/valkey/`: Protokol Valkey, úložiště, server, replikace, fronty, Lua, JSON a vyhledávání.
- `db/mariadb/`, `db/oracle/`: Protokoly a implementace MariaDB a Oracle v plánu vývoje.
- `plugin/`: Vestavěné rozšiřující pluginy a adaptéry kompatibilní s PG C ABI.
- `app/`: Vestavěný runtime, démoni služeb, správní rozhraní a nástroje příkazového řádku.
- `dev/`: Testovací stuby a vývojové pomocné runtime.
- `tests/`: Testovací případy pro základní vyhodnocení kompatibility a end-to-end ověření.

## Rychlý start pomocí kontejnerů

Klonujte samostatné [repozitář pro nasazení kontejneru AnyDB](https://github.com/anydb-run/docker), abyste jediným příkazem spustili lokální jednouzlové nebo vestavěné konzolové vývojové prostředí:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimální jednouzlová služba (data jsou trvale uložena v ./data/anydb)
./up.js

# Nebo spusťte lokální vývojové prostředí na jedno kliknutí, které zahrnuje konzole pgAdmin 4, phpMyAdmin a DbGate bez nutnosti hesla
./dev.js
```

Pro sítě v pevninské Číně můžete místo toho použít adresu AtomGit `https://atomgit.com/anydb/docker.git`; další informace o možnostech konfigurace a parametrech najdete v [docker](https://atomgit.com/anydb/docker).

## Sestavení a spuštění

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Spuštění testů

Spusťte `./test.sh` v kořenovém adresáři úložiště, abyste aktivovali všechny funkce, spustili běžné testy a shrnuli selhání. Během vývoje použijte `-p` k výběru balíčků a `--test` k výběru skupin testů, abyste se vyhnuli kompilaci nesouvisejících testů. Na konec můžete přidat fragment názvu testovacího případu.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testovací případy Valkey pro oprávnění, příkazy, síť, pipeline a úložiště se nacházejí v adresářích `access`, `command`, `network`, `pipeline` a `storage`. Nové testovací případy umisťujte do odpovídajícího adresáře a modul zaregistrujte v `main.rs`. Testy vyžadující nezávislý globální alokátor musí být kompilovány samostatně.

Správcovské rozhraní má vlastní pracovní prostor; spusťte `./app/admin/test.sh` k ověření lokálních oprávnění a čtení/zápisu. Přidání `--all` ověří také skutečné vytváření databází, výpočetních skupin a pracovních postupů měření, ale nejprve musíte sestavit `anydbd`.

### Konfigurace

Konfigurační soubory používají formát [NestedText](https://nestedtext.org/) a jsou analyzovány pomocí [serde_nt](https://crates.io/crates/serde_nt):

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
```

- `keyspace_prefix`: Předpona prostoru klíčů sdílená mezi enginy.
- `node_id`: Globálně jedinečný identifikátor uzlu.
- `auto_create_keyspace`: Určuje, zda se prostor klíčů automaticky vytvoří, pokud neexistuje.
- `worker_core_cnt`: Počet pracovních jader. Systém automaticky přidělí další infrastrukturní jádro pro CDC a GC.
- `admin_listen`: Adresa naslouchání pro správcovské rozhraní a monitorovací metriky.
- `default_org_timeout`: Výchozí šablona časového limitu pro nově vytvořené organizace, v milisekundách (`0` znamená neomezený časový limit).
- `tls_mode`: Režim zabezpečení přenosu; podporuje hodnoty `disabled`, `allow` a `require`, přičemž poslední dvě vyžadují nastavení jak `tls_cert`, tak `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Nezávislé konfigurační sekce pro každý engine; `enabled` určuje, zda je naslouchání aktivováno, a `plain_listen` nastavuje adresu pro nešifrované naslouchání.
- `valkey.inline_value_max_byte`: Maximální velikost hodnot vložených přímo (inline); hodnoty překračující tento limit jsou přesměrovány do cesty pro rozdělené bloky.

## Předkompilované verze a multiplatformní sestavení

Jakmile je odeslán tag `pg-v*`, pracovní postup současně sestaví balíčky vydání pro šest cílových platforem v systémech Linux, macOS a Windows (MSVC) v kontejneru Linux (`anydb.pg-<os>-<arch>.tar.zst` a `SHA256SUMS.txt`) a zveřejní je v GitHub Releases.

Místní testovací sestavení (dry-run), ověření a proces vydání jedním kliknutím:

```bash
# Křížové kompilování a ověření všech cílů lokálně pomocí Dockeru (ve výchozím nastavení používá zrcadlový zdroj ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Zobrazení náhledu nebo provedení vydání jedním kliknutím (aktualizace VERSION, commit, tag a push do GitHubu přes SSH)
./dist.js --dry-run
./dist.js
```

Informace o vrstvených proměnných prostředí (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), plánovaných aktualizacích obrazů a dokumentaci skriptů pracovního postupu najdete v [Multiplatformní vydávání a kontinuální integrace](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Výsledky zátěžových testů výkonu a jejich porovnání najdete v [bench](https://atomgit.com/anydb/bench).
