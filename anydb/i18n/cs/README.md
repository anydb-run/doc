# AnyDB

AnyDB je distribuovaná víceprotokolová databáze napsaná čistě v Rustu, postavená na klíč-hodnotovém úložišti [TiKV](https://github.com/tikv/tikv) a bezlockovém plánování pro každé jádro, s nativní kompatibilitou se čtyřmi protokoly PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) a Valkey(Redis).

Sbíhá více protokolů do jediného distribuovaného úložiště, multi-tenantní a měřicí základny, čímž odpadá nutnost udržovat samostatné klastry pro různé enginy; zároveň podporuje plynulé horizontální škálování do řádu desítek milionů a hostování milionů nečinných spojení.

Kromě provozu jako samostatná primární databáze lze AnyDB také přímo připojit jako repliku stávající primární databáze PostgreSQL(PG), MariaDB(MySQL), Oracle nebo Valkey(Redis), a to pro geograficky vzdálené zálohování, odklonění analytických read-only dotazů a postupnou migraci.

## Podpora protokolů

Server ve výchozím nastavení povoluje všechny protokoly, které lze podle potřeby omezit pomocí přepínačů Cargo features; každý protokol naslouchá na samostatném portu a své Keyspace odděluje podle konfigurovatelného prefixu, takže jeden cluster TiKV může hostit více vzájemně se neovlivňujících instancí AnyDB.

| Protokol | Výchozí port | Přepínač feature | Rozsah kompatibility a replikace |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokol PostgreSQL 19 a obousměrná logická replikace `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokol MariaDB 11.8 a obousměrná replikace Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Sémantika dle [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a tok logických změn |
| Valkey(Redis) | `6379` | `valkey` | Protokol Valkey 9.2 (výchozně RESP2, podpora upgradu na RESP3 pomocí `HELLO 3`), Lua 5.1/Function (výchozně RESP2, podpora zapnutí RESP3 pomocí `setresp(3)`) a replikace `PSYNC2`/AOF |

End-to-end regresní testy kompatibility hlavního toku s open-source aplikacemi a nástroji pro správu se nacházejí v [compat](https://atomgit.com/anydb/compat).

## Repliky a geograficky vzdálené zálohování

Díky napojení na nativní replikační toky jednotlivých protokolů může AnyDB synchronizovat data jako replika, aniž by bylo nutné měnit stávající primární databázi ani aplikační kód:

- Geograficky vzdálené zálohování pro obnovu po havárii: odebírá změny z nadřazené primární databáze napříč datovými centry a centralizovaně je ukládá do jednoho clusteru TiKV.
- Odklonění read-only dotazů a reportů: přebírá business read-only dotazy, export statistik a stahování záloh, čímž snižuje zatížení zdrojové primární databáze.
- Obousměrná ochrana proti smyčkám a postupný přepínací provoz: pomocí identifikace původu transakce zabraňuje replikačním smyčkám a podporuje porovnávání dvojího zápisu a zkušební přepnutí během migrace.

## Multi-tenancy a správa

- Izolace tenantů a databází: podporuje identifikátory tenantů na úrovni `u64` a databází na úrovni `u64`; nečinný tenant zabírá pouze přibližně 1 KB metadat a nepřiděluje se mu samostatné vlákno ani prázdná Region.
- Plánování spojení a dehydratace: na základě [hio](https://crates.io/crates/hio) realizuje vazbu na jednotlivá jádra a bezlockovou smyčku síťových událostí; stav nečinných spojení lze dehydratovat a pozastavit, čímž se řídí paměťová základna.
- Čtyřúrovňová správa timeoutů: ze čtyř úrovní tenant, databáze, uživatel a relace se bere nejmenší nenulová hodnota jako horní hranice timeoutu, což jednotně omezuje pomalé dotazy a dlouhé transakce.
- Rozúčtování spotřeby: v reálném čase statisticky sleduje spotřebu čtení, zápisu, výpočtů a úložiště podle tenanta, databáze a uživatele, což usnadňuje vybudování multi-tenantního fakturačního systému.

## Masivní kontejnery a čínská tokenizace

- Úložiště pro stovky milionů kontejnerů: Hash, Set, ZSet, List, Stream a Bitmap ve Valkey(Redis) jsou rozděleny na verzované podklíče a uloženy v TiKV; mazání velkých kontejnerů se provádí přepnutím verze ve spojení s asynchronním úklidem na pozadí a blokující fronty se probouzejí pomocí toku změn a oznámení mezi jádry.
- Čínská tokenizace a fulltextové vyhledávání: fulltextové vyhledávání v SQL a vyhledávání ve Valkey společně využívají čínskou tokenizaci [mcut](https://crates.io/crates/mcut) a slučování tvarů slov [lexf](https://crates.io/crates/lexf) k vytvoření inverzního indexu.

## Struktura modulů

| Adresář | Odpovědnost |
| --- | --- |
| `core/` | Typy nezávislé na protokolu, aritmetické kódování, serializace tuplů a vyhodnocování vektorizovaných výrazů |
| `codec/` | Nástroje pro binární kódování a generování kódu |
| `kv/` | Transportní vrstva gRPC pro TiKV, řízení toku, handles Keyspace a koordinace transakcí |
| `engine/` | Metadata adresářů, AutoID, indexy, transakční úložiště, online DDL, partition a fulltextové vyhledávání |
| `pg/` | Wire protokol PostgreSQL, síťový přístup, SPI, logická replikace a server |
| `sql/` | Parser SQL, optimalizátor, generování plánu provedení, systémové pohledy, procedurální jazyk a triggery |
| `plugin/` | Vestavěné rozšiřující pluginy a kompatibilní adaptace PG C ABI |
| `app/` | Embedded runtime, démon služby a nástroje příkazového řádku |
| `tests/` | Testy základní kompatibility a end-to-end ověřovací případy |

## Rychlé spuštění kontejneru

Stačí naklonovat samostatný [repozitář pro nasazení kontejnerů AnyDB](https://github.com/anydb-run/docker) a jedním příkazem si vyzkoušet demonstrační cluster nebo místní vývojové prostředí s vestavěnou konzolí:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimální demonstrační cluster (trvalá data jsou připojena v ./data/pd a ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Nebo spusťte místní vývojové prostředí s jedním příkazem, včetně konzole pgAdmin bez hesla
cd dev && ./up.js
```

Pro sítě v Číně lze použít adresu AtomGit `https://atomgit.com/anydb/docker.git`; další konfigurace a vysvětlení parametrů najdete v [docker](https://atomgit.com/anydb/docker).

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

Konfigurační soubor používá formát [NestedText](https://nestedtext.org/) (parsovaný pomocí [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Název Keyspace pro API v2.
- `auto_create_keyspace`: Zda se má Keyspace automaticky vytvořit prostřednictvím PD, pokud chybí.
- `worker_core_cnt`: Počet pracovních jader; navíc se automaticky přiděluje 1 infrastrukturní jádro pro CDC a GC.
- `plain_listen`: Adresa pro naslouchání služby v otevřeném textu.
- `admin_listen`: Adresa pro naslouchání administrační části a monitorovacích metrik.
- `default_tenant_timeout`: Výchozí šablona timeoutu pro nové tenanty (v milisekundách, `0` znamená bez omezení).
- `tls_mode`: Režim zabezpečení přenosu, podporuje `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Seznam adres uzlů PD oddělených čárkami.

Výsledky zátěžových testů a srovnání naleznete v [bench](https://atomgit.com/anydb/bench).
