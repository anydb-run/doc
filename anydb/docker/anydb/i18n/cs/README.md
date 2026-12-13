# Kontejnerové nasazení AnyDB a publikace obrazů

Poskytuje vícearchitektonické kontejnerové obrazy pro AnyDB, lokální ukázkový orgetraný cluster a nástroje pro veřejné publikování.

Obraz je založen na minimálním dynamickém runtime obalu, kombinuje kompaktní velikost s možností externích rozšíření, a hned po rozbalí naváže připojení k clusteru TiKV a nabízí služby protokolů PostgreSQL, MariaDB a Valkey.

## Popis adresářů

- `.dockerignore`: Bílá lista kontextu sestavení, propouští pouze kompilační výstupy a výchozí adresář konfigurace
- `.env`: Prostředové proměnné pro výchozí štítek obrazu a porty mapované na hostitele používané ve ukázkové orchestraci
- `Dockerfile`: Definice lehkého runtime obrazu pro balíkování vícearchitektonických produktů
- `Dockerfile.source`: Nezávislá definice vícefázového sestavení ze zdrojového kódu pro prostředí bez křížového kompilátoru
- `dist.js`: Skript pro vícearchitektonické kompilování založené na Bunu a odesílání do veřejného rejstříku
- `docker-compose.yml`: Orgetraní soubor ukázkového clusteru s jedním uzlem, explicitně připojuje perzistentní datový adresář
- `conf/anydb.nt`: Šablona konfigurace hlavní služby v kontejneru, výchozí připojení k uzlu PD ve stejné síti
- `conf/pd.toml`: Konfigurace služby PD s jedním repou
- `conf/tikv.toml`: Konfigurace úložiště TiKV s povoleným rozhraním 2. generace a TTL

## Volba obrazu a strategie sestavení

- Základní runtime používá neprivilegovanou variantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), zachovává pouze minimální dynamické knihovny runtime a certifikáty, odstraní interpetaor příkazového řádku a správce balíčků, při snížení velikosti si zachová možnost dynamického načítání externích rozšíření PostgreSQL
- Během kompilace se aktivuje plná optimalizace při odkazování, jediný kompilační modul, strategie přímého ukončení při výjimce a řízání symbolů; na hostitelském stroji se přes křížovou kompilaci vytvoří spustitelné soubory pro dvě architektury, které se přímo zapouzdří do základního obrazu
- Co se týče základní sady instrukcí procesoru, desktopové a serverové platformy vyžadují podporu sady instrukcí AVX2 a AES, vestavěné a high-density serverové platformy vyžadují podporu rozšířených šifrovacích a vektorových sád instrukcí

## Spuštění ukázkového clusteru

Následující orchestrace spustí současně uzel pro plánování metadat, uzel distribuovaného klíč-hodnotový úložiště a hlavní službu, a perzistentní datový adresář připojí přímo do pracovního adresáře hostitele, což usnadní sledování zápisů na disk a zachování stavu po obnovení kontejneru.

1. Vytvoření perzistentního adresáře pro připojení na hostiteli a spuštění clusteru na pozadí:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mapování datových svazků mezi hostitelem a kontejnerem je následující:

- `./data/pd` se připojí na plánovací uzel do `/pd-data`, slouží k perzistentnímu uložení topologie clusteru a stavu přidělování časových pečetetí
- `./data/tikv` se připojí na úložištní uzel do `/tikv-data`, slouží k perzistentnímu uložení dat klíč-hodnota na nejnižší úrovni a dat deníků

3. Kontrola stavu clusteru a vestavěné diagnostické sondy:

```bash
# Zobrazení stavu běhu kontejneru a kontrol zdraví
docker compose ps

# Spuštění vestavěného diagnostického nástroje, ověření konektivity uzlu metadat, úložištního engine a protokolového naslouchání
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Přístup k kontrolním bodům zdraví a vitality správcovské vrstvy
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Připojení k portům naslouchání jednotlivých protokolů pro čtení a zápis:

```bash
# Připojení k portu protokolu PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Připojení k portu protokolu MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Připojení k portu protokolu Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Zobrazení perzistentního adresáře, zastavení a reset dat:

```bash
# Kontrola perzistentních datových souborů v připojeném adresáři hostitele
ls -lh data/tikv data/pd

# Pouze zastavení a odpojení kontejneru, data na disku hostitele zůstávají zachována pro následné obnovení
docker compose down

# Při nutnosti plné inicializace clusteru vyčištění lokálního datového adresáře
rm -rf data/pd data/tikv
```

Pokud je na hostiteli aktivní samostatně pojmenovaný kontext démonu, připojte parametr `--context` nebo exportujte odpovídající proměnnou prostředí, předtím než spustíte orgetraní příkazy.

## Kompilace a publikace do veřejného rejstříku

### Požadavky na prostředí

- Bun runtime požadovaný pro spuštění skriptu pro publikování
- Konfigurace nástrojového řetězce se zadanou verzí nightly kompilátoru Rust a komponentou zdrojového kódu standardní knihovny
- Zig a obalovací sestavovač pro křížovou kompilaci napříč architekturami
- Prostředí kontejnerového engine s předem dokončeným ověřením přístupu do cílového veřejného rejstříku obrazů

### Publikování jedním kliknutím

Po přejití do adresáře kontejneru lze dle potřeby spustit náhled, oficiální odeslání do veřejného rejstříku nebo lokální kontrolu pro jednu architekturu:

```bash
cd anydb/docker/anydb

# Náhled zjištěného kontextu, názvu rejstříku, verze a sekvence příkazů k provedení
./dist.js --dry-run

# Křížová kompilace pro dvě architektury, vytvoření obrazu s kombinovaným manifestem a odeslání do veřejného rejstříku
./dist.js

# Pouze lokální sestavení obrazu pro aktuální architekturu ke kontrole, bez odesílání do veřejného rejstříku
./dist.js --no-push --platforms linux/arm64
```

Popis častě používaných voleb skriptu:

- `--image`: Přepsání názvu cílového rejstříku obrazů, při chybí se přednostně načte proměnná prostředí nebo výchozí rejstřík aktuálně přihlášeného účtu
- `--tag`: Přidání zadaného štítku pro dané publikování, výchozí chování současně publikuje verzní štítek, štítek verze s commit souhrnem a výchozí nejnovější štítek
- `--platforms`: Přepsání seznamu cílových platform pro sestavení, výchozí zahrnuje běžné architektury procesorů osobních počítačů a cloud serverů
- `--glibc`: Přepsání přípony minimální kompatibilní verze základní knihovny
- `--context`: Explicitní zadání názvu kontextu kontejnerového engine, při chybí se automaticky postupně prozkoumají živé uzly
- `--builder`: Přepsání názvu instance vícearchitektoního sestavovače
- `--skip-build`: Přeskočení kroku sestavení kompilátorem, přímé opětovné obalení již existujících produktů z lokálního cílového adresáře
- `--no-push`: Vypnutí odesílání do veřejného rejstříku, při sestavení pro jednu platformu se obraz přímo vloží do místní knihovny obrazů
- `--dry-run`: Pouze výpis výsledků analýzy a plánu příkazů, bez spustení skutečné kompilace ani odeslání obrazu

### Nezávislé vícefázové sestavení ze zdrojového kódu

V prostředí průběžné integrace bez předinstalovaného křížového kompilátoru lze ve kořenovém adresáři pracovního prostoru kódu spustit standardní vícefázový popisovací soubor pro dokončení balení a odeslání:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
