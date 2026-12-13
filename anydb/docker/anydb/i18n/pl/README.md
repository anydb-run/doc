# Wdrożenie AnyDB w kontenerach i publikacja obrazów

Udostępniamy wieloarchitekturowe obrazy kontenerowe AnyDB, lokalny klaster demonstracyjny do orkiestracji oraz narzędzia do publikacji w sieci publicznej.

Obrazy są oparte na minimalnym środowisku uruchomieniowym o dynamicznym ładowaniu, łącznie kompaktowy rozmiar z możliwością rozszerzania o komponenty zewnętrzne. Po uruchomieniu można od razu połączyć się z klastrem TiKV i wypróbować usługi zgodne z protokołami PostgreSQL, MariaDB oraz Valkey.

## Opis katalogów

- `.dockerignore`: lista wyłączeń kontekstu budowania; zezwala jedynie na produkty kompilacji oraz domyślne katalogi konfiguracyjne
- `.env`: zmienne środowiskowe określające domyślne tagi obrazów oraz porty mapowane na hoście dla demonstracyjnej orkiestracji
- `Dockerfile`: definiujący lekki obraz uruchomieniowy do pakowania produktów dla różnych architektur
- `Dockerfile.source`: definiujący niezależną, wieloetapową kompilację kodu źródłowego w środowiskach bez kompilacji krzyżowej
- `dist.js`: skrypt oparty na Bun do kompilacji dla różnych architektur i przesyłania do publicznego repozytorium
- `docker-compose.yml`: plik orkiestracji dla jednowęzłowego klastra demonstracyjnego, z jawnym zamontowaniem katalogu danych trwałych
- `conf/anydb.nt`: szablon konfiguracji głównej usługi w kontenerze, domyślnie łączący się z węzłami PD w tej samej sieci
- `conf/pd.toml`: konfiguracja usługi PD z pojedynczą repliką
- `conf/tikv.toml`: konfiguracja magazynu TiKV z włączonym interfejsem drugiej generacji oraz TTL

## Wybór obrazu i strategia budowania

- Baza uruchomieniowa opiera się na nieuprzywilejowanej wariacji [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), zawierającej wyłącznie minimalne biblioteki współdzielone i certyfikaty, z wyeliminowaniem interpretera poleceń i menedżera pakietów, co przy zmniejszaniu rozmiaru zachowuje możliwość dynamicznego ładowania zewnętrznych rozszerzeń PostgreSQL
- W fazie kompilacji włączono pełną optymalizację przy linkowaniu, pojedynczą jednostkę kompilacji, strategię bezpośredniego przerwania wyjątków oraz redukcję symboli; po skompilowaniu krzyżowym na hoście plików wykonywalnych dla dwóch architektur są one bezpośrednio wbudowywane do obrazu bazowego
- W zakresie linii bazowej instrukcji procesora platformy stacjonarne i serwerowe wymagają obsługi zestawów instrukcji AVX2 i AES, a platformy wbudowane i serwerowe o wysokiej gęstości wymagają obsługi rozszerzonych zestawów instrukcji szyfrujących i wektorowych

## Uruchomienie klastra demonstracyjnego

Poniższa orkiestracja uruchomi jednocześnie węzeł harmonogramowania metadanych, węzły rozproszonego magazynu klucz–wartość oraz usługę główną, a katalog danych trwałych zostanie bezpośrednio zamontowany w katalogu roboczym hosta, co ułatwia obserwowanie zapisów na dysk i zachowanie stanu po odbudowie kontenera.

1. Utwórz katalogi montowania danych trwałych na hoście i uruchom klastrowe w tle:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mapowanie wolumenów danych między hostem a kontenerami wygląda następująco:

- `./data/pd` jest montowany w węźle harmonogramowania pod `/pd-data`, służąc do trwałego przechowywania topologii klastra i stanu przydzielania znaczników czasu
- `./data/tikv` jest montowany w węźle magazynowania pod `/tikv-data`, służąc do trwałego przechowywania danych klucz

3. Sprawdzenie stanu zdrowia klastra i wbudowanych sond diagnostycznych:

```bash
# Wyświetlanie statusu pracy kontenera i kontroli zdrowia
docker compose ps

# Uruchomienie wbudowanego narzędzia diagnostycznego w celu weryfikacji łączności węzłów metadanych, silnika magazynowania i nasłuchu protokołu
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Dostęp do sondy stanu zdrowia i żywości panelu zarządzania
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Łączenie się z portami nasłuchu poszczególnych protokołów w celu testu operacji odczytu i zapisu:

```bash
# Połączenie z portem protokołu PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Połączenie z portem protokołu MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Połączenie z portem protokołu Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Wyświetlanie katalogu trwałego, zatrzymywanie i reset danych:

```bash
# Sprawdzenie trwałych plików danych w zamontowanym katalogu hosta
ls -lh data/tikv data/pd

# Zatrzymanie i odmontowanie kontenera z zachowaniem danych na dysku hosta w celu przywrócenia przy kolejnym uruchomieniu
docker compose down

# Czyszczenie lokalnego katalogu danych przy pełnej reinitializacji klastra
rm -rf data/pd data/tikv
```

Jeśli na hoście włączono niezależnie nazwany kontekst demona, należy dodać parametr `--context` lub wyeksportować odpowiednią zmienną środowiskową przed uruchomieniem komendy orkiestracji.

## Kompilacja i publikacja do sieci publicznej

### Wymagania środowiska

- Runtime Bun wymagany przez skrypt publikacji
- Narzędzie konfigurujące nightly-owy kompilator Rust określonej wersji wraz ze składnikiem źródłowym biblioteki standardowej
- Zig i zapakowany builder do kompilacji krzyżowej międzyarchitekturowej
- Środowisko silnika kontenerowego z wcześniej ukończonym logowaniem uwierzytelniającym do docelowego publicznego repozytorium obrazów

### Proces publikacji jednym kliknięciem

Po przejściu do katalogu kontenera można w razie potrzeby uruchomić podgląd, oficjalne wysłanie do sieci publicznej lub lokalną weryfikację pojedynczej architektury:

```bash
cd anydb/docker/anydb

# Podgląd zidentyfikowanego kontekstu, nazwy repozytorium, numeru wersji i kolejki komend do wykonania
./dist.js --dry-run

# Kompilacja krzyżowa artefaktów dwuarchitekturowych, utworzenie hybrydowego obrazu manifestu i wysłanie do publicznego repozytorium
./dist.js

# Tylko lokalne zbudowanie obrazu bieżącej architektury do weryfikacji, bez wysyłania do sieci publicznej
./dist.js --no-push --platforms linux/arm64
```

Wyjaśnienie powszechnie stosowanych opcji skryptu:

- `--image`: nadpisanie nazwy docelowego repozytorium obrazów; w razie braku parametru najpierw odczytywana jest zmienna środowiskowa lub domyślne repozytorium zalogowanego konta
- `--tag`: dodanie etykiety obrazu dla określonej publikacji; domyślnie publikowane są jednocześnie etykieta wersji, etykieta wersji z identyfikatorem commita i domyślna etykieta najnowszej
- `--platforms`: nadpisanie listy docelowych platform budowania; domyślnie obejmuje popularne architektury procesorów komputerów osobistych i maszyn w chmurze
- `--glibc`: nadpisanie sufiksu minimalnej kompatybilnej wersji biblioteki bazowej
- `--context`: jawne podanie nazwy kontekstu silnika kontenera; w razie braku parametru automatycznie skanowane są aktywne węzły
- `--builder`: nadpisanie nazwy instancji buildera wieloarchitekturowego
- `--skip-build`: pominięcie etapu kompilacji, bezpośrednie ponowne pakowanie istniejących artefaktów wydania z lokalnego katalogu docelowego
- `--no-push`: wyłączenie wysyłania do sieci publicznej; przy budowaniu pojedynczej platformy obraz jest bezpośrednio umieszczany w lokalnym magazynie obrazów
- `--dry-run`: tylko wydrukowanie wyników analizy i planu poleceń, bez uruchomienia rzeczywistej kompilacji ani wysyłania obrazu

### Samodzielny wieloetapowy build ze źródła

W środowisku CI bez wstępnie zainstalowanego kompilatora krzyżowego, w katalogu głównym obszaru roboczego kodu można uruchomić standardowy plik wieloetapowy, aby dokończyć pakowanie i wysłanie:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
