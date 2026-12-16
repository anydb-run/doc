# AnyDB

AnyDB je distribuovaná víceprotokolová databáze napsaná kompletně v jazyce Rust. Postavená na klíč-hodnotovém úložišti [TiKV](https://github.com/tikv/tikv) a bezblokovém plánování pro jednotlivá jádra, aktuálně nabízí jako hlavní produkty PostgreSQL (PG) a Valkey (Redis), přičemž soustavně zdokonaluje sdílenou organizaci, katalog, transakce, indexy a základní mechanismy pro sběr nepotřebných dat. Implementace a testy pro MariaDB (MySQL) a Oracle (IvorySQL) zůstávají zachovány, ale jsou výchoze deaktivované a přesunuté do plánu vývoje.

Konsoliduje více protokolů na jediném základu distribuovaného úložiště, multi-tenancy a měření spotřeby, čímž odstraňuje nutnost udržovat samostatné klastry pro různé enginy. Zároveň podporuje plynulé horizontální škálování až do řádů desítek milionů a zvládá hostit miliony nečinných spojení.

AnyDB lze kromě provozu jako samostatná primární databáze přímo připojit jako repliku existující primární databáze PostgreSQL (PG) nebo Valkey (Redis) pro offsite zálohování, offloading analýz v režimu pouze pro čtení a inkrementální migraci. Stejné možnosti pro MariaDB a Oracle zůstávají v plánu vývoje.

## Podpora protokolů

PostgreSQL a Valkey jsou na serveru výchoze povolené a lze je podle potřeby omezit pomocí Cargo feature flagů. MariaDB a Oracle nejsou součástí výchozí sady funkcí a vyžadují explicitní zapnutí. Každý protokol naslouchá na jiném portu a izoluje vlastní Keyspace pomocí konfigurovatelné předpony, což umožňuje jednomu klastru TiKV hostit více instancí AnyDB bez vzájemného rušení.

| Protokol | Výchozí port | Feature flag | Výchozí stav | Rozsah kompatibility a replikace |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Povolen | Protokol PostgreSQL 19 a obousměrná logická replikace prostřednictvím `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Povolen | Protokol Valkey 9.2 (výchoze RESP2, s přechodem na RESP3 pomocí `HELLO 3`), Lua 5.1/Funkce (výchoze RESP2, s povolením RESP3 pomocí `setresp(3)`) a replikace `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktivované, v plánu vývoje | Protokol MariaDB 11.8 a obousměrná replikace Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktivované, v plánu vývoje | Sémantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a logické proudy změn |

Komplexní regresní testy ověřující kompatibilitu základního pracovního postupu s open-source aplikacemi a administračními nástroji jsou k dispozici v [compat](https://atomgit.com/anydb/compat).

## Repliky a offsite zálohování

Příjemem nativního replikačního toku každého protokolu dokáže AnyDB synchronizovat data jako replika, aniž by upravovala stávající primární databáze nebo aplikační kód:

- Zálohování pro obnovu po havárii mimo lokalitu: odebírejte změny z nadřazené primární databáze napříč datovými centry a ukládejte je centralizovaně do stejného klasteru TiKV.
- Odlehčení čtení a reportování: zajišťujte zpracování obchodních dotazů pouze ke čtení, statistických exportů a zálohovacích stažení, čímž snížíte zatížení zdrojové primární databáze.
- Předcházení obousměrným smyčkám a fázový přechod: používejte identifikátory původu transakcí k zabránění replikačním smyčkám a využívejte podporu pro porovnávání duálního zápisu a simulace přechodu během migrace.

## Víceúčtovost a správa

- Izolace organizací a databází: podporuje identifikátory organizací `u64` a identifikátory databází `u64`. Nečinná organizace spotřebuje pouze přibližně 1 KB metadat a nejsou jí přidělovány samostatná vlákna ani prázdné oblasti.
- Plánování připojení a dehydratace: implementuje přiřazení ke konkrétním jádrům a bezblokové smyčky síťových událostí pomocí [hio](https://crates.io/crates/hio). Stav nečinných připojení lze dehydratovat a pozastavit, aby se paměťová základna udržovala pod kontrolou.
- Správa časových limitů na čtyřech úrovních: jako limit časového vypršení se používá nejnižší nenulová hodnota z úrovní organizace, databáze, uživatele a relace, což zajišťuje jednotná omezení pro pomalé dotazy a dlouhodobě běžící transakce.
- Měření využití a rozdělování nákladů: poskytuje statistiky v reálném čase o čteních a zápisech, výpočetním výkonu a využití úložiště podle organizace, databáze a uživatele, což usnadňuje vytvoření fakturačního systému pro více organizací.

## Kontejnery v obrovském měřítku a segmentace čínských slov

- Úložiště pro stovky milionů kontejnerů: kontejnery Hash, Set, ZSet, List, Stream a Bitmap v Valkey (Redis) jsou rozděleny na verziované podklíče a uloženy v TiKV. Velké kontejnery se odstraňují přepínáním verzí v kombinaci s asynchronním pozadím čištěním, zatímco probuzení blokovacích front je řízeno proudy změn a mezi-jádrovými oznámeními.
- Segmentace čínských slov a fulltextové vyhledávání: fulltextové vyhledávání v SQL i Valkey Search používají [mcut](https://crates.io/crates/mcut) k segmentaci čínských slov a [lexf](https://crates.io/crates/lexf) k normalizaci tvarů slov za účelem vytváření inverzních indexů.

## Plán vývoje: MariaDB a Oracle

Uživatelsky viditelný rozsah dodávky pro tuto fázi zahrnuje PostgreSQL, Valkey a sdílenou základnu. Protokoly, dialekty, systémové pohledy, replikace a sady kompatibility pro MariaDB a Oracle zůstávají v úložišti a pod kontrolou regresního testování, ale nejsou součástí výchozí distribuce:

- Výchozí funkce Cargo pro `app/srv` a `app/embed` obsahují pouze `pg`, `valkey`, `builtin_all` a `pg_abi`; sestavení MariaDB nebo Oracle vyžaduje explicitní funkci `mariadb` nebo `oracle`.
- Konfigurace kontejnerů a místního vývoje nastavují `mariadb.enabled` a `oracle.enabled` výchoze na `false`; specializované integrační konfigurace je mohou znovu povolit.
- Jejich úlohové karty jsou umístěny v `issue/next/` a jsou seskupeny podle sad kompatibility, správy, replikace, aplikačních ekosystémů a výkonu. Aktuální hlavní větev pro ně nespušťá souběžné pracovní dráhy.
- `./test.sh` a `./sh/clippy.sh` nadále používají `--all-features`, takže stávající testy obou enginů zůstávají regresní kontrolou, nikoli aktuálním cílem akceptace.

Jejich opětovné povolení vyžaduje vyřešení fronty úloh P0/P1 pro PostgreSQL, Valkey a sdílenou základnu, poskytnutí alespoň jedné reprodukovatelné akceptační cesty založené na reálné aplikaci a potvrzení, že znovu nepřevzaly sdílené cesty exekutoru ani protokolu.

## Struktura modulů

| Adresář | Odpovědnosti |
| --- | --- |
| `core/` | Nezávislé typy na protokolu, aritmetické kódování, serializace tuplů a vektorované vyhodnocování výrazů |
| `codec/` | Nástroje pro binární kódování a generování kódu |
| `kv/` | Transportní vrstva TiKV gRPC, řízení toku, obsluha Keyspace a koordinace transakcí |
| `engine/` | Metadata katalogu, AutoID, indexy, transakční úložiště, online DDL, particionování a fulltextové vyhledávání |
| `pg/` | Drátový protokol PostgreSQL, síťový vstup, SPI, logická replikace a server |
| `sql/` | Analýza SQL, optimalizátor, generování realizačních plánů, systémové pohledy, procedurální jazyky a spouštěče |
| `plugin/` | Vestavěné rozšiřující pluginy a adaptéry kompatibility s PG C ABI |
| `app/` | Vestavěný runtime, démon služby a nástroje příkazového řádku |
| `tests/` | Hlavní hodnocení kompatibility a end-to-end validační testovací případy |

## Rychlý start pomocí kontejnerů

Klonujte samostatné [úložiště pro nasazení kontejnerů AnyDB](https://github.com/anydb-run/docker) pro spuštění demonstračního clusteru nebo místního vývojového prostředí s vestavěnou konzolí jedním kliknutím:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimální jádrový klastor (trvalé úložiště je namontováno v ./data/pd a ./data/tikv)
./up.js

# Nebo spusťte lokální vývojové prostředí jedním kliknutím s pgAdmin 4 bez hesla a konzolí phpMyAdmin
./dev.js
```

Pro sítě v pevninské Číně můžete místo toho použít AtomGit adresu `https://atomgit.com/anydb/docker.git`; podrobnosti o možnostech konfigurace a parametrech najdete v [docker](https://atomgit.com/anydb/docker).

## Sestavení a spuštění

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurační soubory používají formát [NestedText](https://nestedtext.org/) a jsou analyzovány pomocí [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Název Keyspace pro API v2.
- `auto_create_keyspace`: Určuje, zda má být Keyspace automaticky vytvořen prostřednictvím PD, pokud chybí.
- `worker_core_cnt`: Počet pracovních jader. Jedno dodatečné infrastrukturní jádro je automaticky přiděleno pro CDC a GC.
- `plain_listen`: Adresa pro naslouchání služeb s prostým textem.
- `admin_listen`: Adresa pro naslouchání administračního rozhraní a monitorovacích metrik.
- `default_org_timeout`: Výchozí šablona časového limitu pro nově vytvořené organizace v milisekundách (`0` znamená žádný limit).
- `tls_mode`: Režim zabezpečení přenosu; podporuje `disabled`, `allow` a `require`.
- `tikv.pd_endpoint_li`: Čárkou oddělený seznam adres uzlů PD.

Podrobnosti o zátěžových testech výkonu a porovnávacích výsledcích najdete v [bench](https://atomgit.com/anydb/bench).
