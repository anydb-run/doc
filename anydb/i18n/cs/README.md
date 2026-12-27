<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cs/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cs/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cs/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/cs/mobile.24.svg" width="100%" alt="Kliknutím vyzkoušejte distribuovanou víceprotokolovou databázi AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je víceprotokolová databáze napsaná zcela v jazyce Rust, postavená na jednotném rozhraní úložiště klíč-hodnota, sdíleném bezblokovacím runtime na jednom jádru a místním vysoce kompaktním úložném enginu.

Integruje více protokolů do jednotného úložného enginu, multi-tenantního prostředí a základů pro měření spotřeby, takže není nutné udržovat samostatné instance pro různé enginy. Podporuje plynulé škálování i uspaní milionů nečinných spojení.

Kromě provozu jako samostatná primární databáze lze AnyDB připojit přímo jako repliku existující primární databáze PostgreSQL (PG) nebo Valkey (Redis), a to pro offsite zálohy, offloading pouze-čítacích analytických dotazů a inkrementální migrace. Odpovídající funkce pro MariaDB a Oracle jsou stále v plánování.

## Podpora protokolů

PostgreSQL a Valkey jsou ve výchozím nastavení povoleny na straně serveru a lze je podle potřeby omezit pomocí příznaků Cargo. MariaDB a Oracle nepatří do výchozího souboru funkcí a je třeba je explicitně povolit. Každý protokol naslouchá na samostatném portu a pomocí prefixu prostoru klíčů izoluje svůj datový rozsah, takže jedna instance může hostit více pracovních oblastí bez vzájemného rušení.

- PostgreSQL (`pg`, výchozí zapnutí, výchozí port `5432`): protokol PostgreSQL 19 a obousměrná logická replikace založená na `pgoutput`.
- Valkey (`valkey`, výchozí zapnutí, výchozí port `6379`): protokol Valkey 9.2 (výchozí RESP2, na RESP3 lze přejít pomocí `HELLO 3`), Lua 5.1/funkce (výchozí RESP2, RESP3 lze povolit pomocí `setresp(3)`) a replikace `PSYNC2`/AOF.
- MariaDB (`mariadb`, výchozí vypnutí, plánované rozšíření, výchozí port `3306`): protokol MariaDB 13.2 a obousměrná replikace Binlog.
- Oracle (`oracle`, výchozí vypnutí, plánované rozšíření, výchozí port `1521`): sémantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a tok logických změn.

Konečné regresní testy pokrývající kompatibilitu s hlavními workflowmi open-source aplikací a správcovských nástrojů; viz [compat](https://atomgit.com/anydb/compat).

## Replika a offsite záloha

Sběrem nativních replikačních toků jednotlivých protokolů dokáže AnyDB synchronizovat data v režimu repliky, aniž by bylo nutné měnit existující primární databázi nebo kód aplikací:

- Zálohování a zotavení po havárii napříč lokacemi: odebírá změny z nadřazené primární databáze v jiném datovém centru a trvale je ukládá do jednotného úložiště klíč-hodnota.
- Offloading čtení a reportů: zpracování pouze-čítacích obchodních dotazů, exportu statistik a stažení záloh, čímž se snižuje zátěž primární databáze.
- Prevence obousměrných smyček a fázové přepnutí: využití identifikátoru původu transakce pro prevenci replikačních smyček; podpora porovnání dvojitého zápisu a cvičení přepnutí (cutover) během migrace.

## Multi-tenancy a správa

- Izolace organizací a databází: podporuje identifikátory organizací `u64` a identifikátory databází `u64`. Nečinná organizace spotřebuje pouze přibližně 1 KB metadat; nejsou jí přidělována samostatná vlákna ani prázdné oblasti.
- Dispečink připojení a dehydratace stavu: pomocí [hio](https://crates.io/crates/hio) je dosaženo jádrové vazby a bezuzamkového sítěvého event loopu. Stav neaktivních připojení lze dehydatovat a pozastavit, čímž se baseline paměti drží v rozumných mezích.
- Štírování časových limitů ve čtyřech úrovních: jako horní limit timeoutu se bere nejmenší nenulová hodnota z úrovní organizace, databáze, uživatele a relace, čímž se klade jednotné omezení na pomalé dotazy a dlouhé transakce.
- Měření spotřeby a alokace nákladů: reálné vyhodnocování čtení, zápisu, výpočtu a úložiště podle organizace, databáze a uživatele, které usnadňuje stavbilling pro více organizací.

## Ultra-large kontejnery a čínské tokenizace

- Úložiště pro stovky milionů kontejnerů: kontejnery Hash, Set, ZSet, List, Stream a Bitmap v Valkey (Redis) se rozdělí na podklíče s verzemi a uloží do úložiště klíč-hodnota. Velké kontejnery se odstraňují přepínáním verzí v kombinaci s asynchronním čištěním na pozadí; probuzení blokovacích front řídí tok změn a mezijádrová oznámení.
- Čínská tokenizace a fulltextové vyhledávání: SQL fulltext search i Valkey Search používají [mcut](https://crates.io/crates/mcut) pro čínskou tokenizaci a [lexf](https://crates.io/crates/lexf) pro normalizaci tvarů slov při stav inverted indexu.

## Plán: MariaDB a Oracle

Uživatelský rozsah dodávky této fáze zahrnuje PostgreSQL, Valkey a sdílené základní komponenty. Protokoly, dialekty, system views, replikace a sadu kompatibility pro MariaDB a Oracle zůstávají v kódu a bráně regresních testů, ale nejsou součástí výchozí verze:

- Výchozí Cargo funkce pro `app/srv` a `app/embed` zahrnují pouze `pg`, `valkey`, `builtin_all` a `pg_abi`; sestavení MariaDB nebo Oracle vyžaduje explicitní povolení funkce `mariadb` nebo `oracle`.
- Kontejnerová a lokální vývojová konfigurace má výchozí `mariadb.enabled` a `oracle.enabled` nastaveno na `false`; specializovaná integrační konfigurace je může znovu povolit.
- Příslušné úkolové karty se nacházejí v adresáři `issue/next/`, seskupené do kategorií jako sada kompatibility, správa, replikace, ekosystémové aplikace a výkon. Aktuální mainline jim zatím neasignoval paralelní vývojový kanál.
- `./test.sh` a `./sh/clippy.sh` stále používají `--all-features`, a proto stávající testy pro oba enginy slouží jako brána regresních testů, nikoli jako aktuální akceptační cíl.

K jejich opětovnému povolení je nejdříve nutné dokončit P0/P1 backlogged úkoly pro PostgreSQL, Valkey a sdílené základní komponenty, poskytnout alespoň jednu reprodukovatelnou akceptační cestu pro reálnou aplikaci a zajistit, že nebudou znovu obsazovat sdílený executor ani protokolové cesty.

## Struktura modulů

- `core/`: protokolem nezávislé základní typy, aritmetické kódování, serializace tuple, základní struktury plnotextového vyhledávání a vyhodnocování vektorizovaných výrazů.
- `net/`: síťová primitiva a sestavování naslouchačů sdílená napříč protokoly.
- `kv/`: jednotné rozhraní úložiště (`spi`), kompaktní formát, místní LSM engine, transakce MVCC, směrování fragmentů, RPC a asynchronní komprese.
- `engine/`: metadata adresáře, AutoID, indexy, úložiště transakcí, online DDL, partice, plnotextové vyhledávání, adresář organizací, měření spotřeby a zachycování změn.
- `sql/`: SQL dialekty, mezipředstavení, optimalizace plánů, exekutor, virtuální stroj a spouštěče.
- `db/pg/`: protokol PostgreSQL, analýza, vazba, síťový přístup, engine, systémová zobrazení a logická replikace.
- `db/valkey/`: protokol Valkey, úložiště, server, replikace, fronty, Lua, JSON a vyhledávání.
- `db/mariadb/`, `db/oracle/`: protokoly MariaDB a Oracle a jejich implementace v rámci plánovaných rozšíření.
- `plugin/`: vestavěné rozšiřující pluginy a adaptéry kompatibilní s PG C ABI.
- `app/`: vestavěný runtime, servisní démon, administrační rozhraní a nástroje příkazového řádku.
- `dev/`: testovací náhražky a vývojové pomocné runtime.
- `tests/`: testovací případy pro posouzení kompatibility jádra a end-to-end ověření.

## Rychlý start pomocí kontejnerů

Klonováním samostatného [úložiště pro nasazení kontejnerů AnyDB](https://github.com/anydb-run/docker) lze jedním krokem spustit místní jedno uzlové nebo vývojové prostředí s vestavěnou konzolí:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimální jedno uzlová služba (data jsou trvale uložena do ./data/anydb)
./up.js

# Nebo spuštění jednoúčelového místního vývojového prostředí, které obsahuje konzole pgAdmin 4, phpMyAdmin a DbGate bez nutnosti zadávat heslo
./dev.js
```

Pro síťové připojení v pevninské Číně lze použít adresu AtomGit `https://atomgit.com/anydb/docker.git`. Další informace o možnostech konfigurace a parametrech najdete v [docker](https://atomgit.com/anydb/docker).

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

V kořenovém adresáři repozitáře spusťte `./test.sh`, čímž se zapnou všechny funkce, provedou běžné testy a shrnou selhání. Při vývoji použijte `-p` k výběru balíčku a `--test` k výběru skupiny testů, abyste předešli kompilaci nesouvisejících testů. Na závěr lze přidat fragment názvu konkrétního testovacího případu.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testovací případy pro oprávnění, příkazy, síť, pipeline a úložiště Valkey se nacházejí v adresářích `access`, `command`, `network`, `pipeline` a `storage`. Nové testovací případy umísťujte do příslušného adresáře a modul registrujte v `main.rs`. Testy vyžadující samostatný globální alokátor se kompilují odděleně.

Administrační rozhraní má vlastní pracovní prostor. Spusťte `./app/admin/test.sh` a zkontrolujte místní oprávnění i čtení a zápis metrik využití. Přidáním `--all` lze současně ověřit skutečné otevření databáze, výpočetní skupiny a procesy měření; nejprve je však nutné sestavit `anydbd`.

### Konfigurace

Konfigurační soubory používají formát [NestedText](https://nestedtext.org/) a analyzuje je [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: společný prefix prostoru klíčů pro všechny enginy.
- `node_id`: globálně jedinečné číslo uzlu.
- `auto_create_keyspace`: zda se prostor klíčů automaticky vytvoří, pokud neexistuje.
- `worker_core_cnt`: Počet pracovních jader. Systém automaticky přidělí další infrastrukturní jádro pro CDC a GC.
- `admin_listen`: Adresa, na které se naslouchá administračnímu rozhraní a monitorovacím metrikám.
- `default_org_timeout`: Výchozí šablona časového limitu pro nově vytvořené organizace, udávaná v milisekundách (`0` znamená neomezeně).
- `tls_mode`: Režim zabezpečení přenosu; podporovány jsou hodnoty `disabled`, `allow` a `require`. Poslední dvě vyžadují současnou konfiguraci `tls_cert` a `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Samostatné konfigurační bloky pro jednotlivé enginy; `enabled` řídí zapnutí nebo vypnutí naslouchání a `plain_listen` nastavuje adresu pro naslouchání v nešifrované podobě.
- `valkey.inline_value_max_byte`: Horní mez pro uložení hodnoty inline; po jejím překročení se hodnota přesune do cesty s rozdělením na bloky.

## Předkompilace vydání a multiplatformní sestavení

Při každém odeslání tagu `pg-v*` workflow souběžně sestaví v Linuxu kontejner vydávací balíčky pro šest cílů (Linux, macOS a Windows (MSVC)) (`anydb.pg-<os>-<arch>.tar.zst` a `SHA256SUMS.txt`) a zveřejní je na GitHub Releases.

Místní předem sestavení, ověření a publikování jedním kliknutím:

```bash
# Místní crosskompilace všech cílů pomocí Dockeru a jejich ověření (ve výchozím nastavení se používá zdroj obrazu ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Náhled nebo provedení publikování jedním kliknutím (aktualizace VERSION, odeslání, vytvoření tagu a odeslání na GitHub přes SSH)
./dist.js --dry-run
./dist.js
```

Podrobnosti o vrstvených proměnných prostředí (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), pravidelné aktualizaci obrazů a skriptech workflow najdete v dokumentaci [Multiplatformní vydávání a kontinuální integrace](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Informace o testech zátěže a porovnávacích výsledcích najdete v [bench](https://atomgit.com/anydb/bench).
