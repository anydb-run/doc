# Budowanie obrazów kontenerowych AnyDB i ich publikacja w sieci publicznej

Udostępnia definicje wieloarchitekturowych obrazów kontenerowych AnyDB, konfiguracje usług podstawowych oraz narzędzia do automatycznej kompilacji i przesyłania.

Obraz bazuje na minimalnym, dynamicznym środowisku uruchomieniowym, które zmniejsza rozmiar, zachowując jednocześnie możliwość dynamicznego ładowania zewnętrznych modułów rozszerzeń. Po uruchomieniu od razu umożliwia podłączenie do rozproszonego klastra magazynu klucz-wartość i świadczenie usług zgodnych z odpowiednimi protokołami.

## Opis katalogów

- `.dockerignore`: lista wykluczeń kontekstu budowania, zezwalająca wyłącznie na produkty kompilacji krzyżowej oraz domyślny katalog konfiguracyjny
- `Dockerfile`: definiujący lekki obraz uruchomieniowy do pakowania produktów dla różnych architektur
- `Dockerfile.source`: definiujący niezależną, wieloetapową kompilację kodu źródłowego w środowiskach bez kompilacji krzyżowej
- `dist.js`: skrypt oparty na Bun do kompilacji wieloarchitekturowej, przesyłania do publicznego repozytorium i synchronizacji strony z krótkim opisem
- `conf/anydb.nt`: domyślny szablon konfiguracji serwera dołączany do obrazu

## Szybkie uruchamianie klastra kontenerów

Środowiska do codziennej pracy, demonstracji i orkiestracji, a także jednoklikowe środowiska deweloperskie z konsolą administracyjną zostały wyodrębnione do osobnych podrepozytoriów. Uruchom je, klonując bezpośrednio to repozytorium wdrożeniowe:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Uruchom lekki klaster demonstracyjny (automatycznie montuje ./data/pd i ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Lub użyj jednoklikowego skryptu dewelopersko-debugującego, aby uruchomić pełne lokalne środowisko z wbudowaną konsolą sterującą
cd dev && ./up.js
```

W przypadku braku dostępu do GitHub można sklonować repozytorium za pomocą adresu AtomGit: `https://atomgit.com/anydb/docker.git`. Więcej informacji o katalogach i opcjach znajduje się w [repozytorium wdrożenia kontenerów](https://github.com/anydb-run/docker).

## Wybór obrazu i strategia budowania

- Podstawowe środowisko uruchomieniowe wykorzystuje niuprzywilejowaną wersję [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), zawierającą jedynie minimalny zestaw dynamicznych bibliotek uruchomieniowych i certyfikatów. Usunięto interpretatory poleceń oraz menedżery pakietów, zachowując jednocześnie możliwość dynamicznego ładowania zewnętrznych rozszerzeń.
- W fazie kompilacji włączono pełną optymalizację przy linkowaniu, pojedynczą jednostkę kompilacji, strategię bezpośredniego przerwania wyjątków oraz redukcję symboli; po skompilowaniu krzyżowym na hoście plików wykonywalnych dla dwóch architektur są one bezpośrednio wbudowywane do obrazu bazowego
- W zakresie linii bazowej instrukcji procesora platformy stacjonarne i serwerowe wymagają obsługi zestawów instrukcji AVX2 i AES, a platformy wbudowane i serwerowe o wysokiej gęstości wymagają obsługi rozszerzonych zestawów instrukcji szyfrujących i wektorowych

## Kompilacja i publikacja do sieci publicznej

### Wymagania środowiska

- Runtime Bun wymagany przez skrypt publikacji
- Narzędzie konfigurujące nightly-owy kompilator Rust określonej wersji wraz ze składnikiem źródłowym biblioteki standardowej
- Zig i zapakowany builder do kompilacji krzyżowej międzyarchitekturowej
- Środowisko silnika kontenerowego z wcześniej ukończonym logowaniem uwierzytelniającym do docelowego publicznego repozytorium obrazów

### Proces publikacji jednym kliknięciem

Po wejściu do katalogu z pakietem obrazu można w razie potrzeby przeprowadzić podgląd, oficjalne przesyłanie do sieci publicznej, aktualizację wyłącznie strony z opisem lub lokalną weryfikację dla pojedynczej architektury:

```bash
cd anydb/docker/anydb

# Podgląd zidentyfikowanego kontekstu, nazwy repozytorium, numeru wersji i kolejki komend do wykonania
./dist.js --dry-run

# Skompiluj produkty dla dwóch architektur, utwórz obraz z mieszaną listą manifestów, prześlij go do publicznego repozytorium i zsynchronizuj angielską stronę z opisem
./dist.js

# Zsynchronizuj wyłącznie angielską stronę z opisem repozytorium na Docker Hub, bez inicjowania kompilacji i przesyłania obrazu
./dist.js --readme-only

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
- `--readme`: jawnie określa ścieżkę do dokumentacji użytej do aktualizacji strony z opisem repozytorium na Docker Hub (domyślnie priorytet ma dokumentacja w katalogu głównym repozytorium wdrożeniowego; w razie przekroczenia limitu rozmiaru stosowana jest wbudowana dokumentacja wyłącznie w języku angielskim)
- `--readme-only`: aktualizuje wyłącznie stronę z opisem repozytorium na Docker Hub, pomijając kompilację i przesyłanie obrazu
- `--no-readme`: po przesłaniu obrazu pomija synchronizację strony z opisem repozytorium na Docker Hub
- `--dry-run`: tylko wydrukowanie wyników analizy i planu poleceń, bez uruchomienia rzeczywistej kompilacji ani wysyłania obrazu

### Samodzielny wieloetapowy build ze źródła

W środowisku integracji ciągłej bez preinstalowanych kompilatorów krzyżowych można w katalogu głównym przestrzeni roboczej kodu uruchomić standardowy plik opisowy wieloetapowy, aby zakończyć pakowanie i przesyłanie:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
