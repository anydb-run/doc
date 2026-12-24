# Sestavení a zveřejnění kontejnerových obrazů AnyDB na veřejnosti

Poskytuje definice kontejnerových obrazů pro AnyDB s podporou více architektur, konfigurace základních služeb a nástroje pro automatizované sestavení a odesílání.

Obraz je založen na minimalizované dynamické runtime základně, která snižuje velikost, ale zachovává možnost dynamického načítání externích rozšiřujících modulů. Po spuštění jej lze bez další úpravy napojit na distribuované úložiště typu key-value a poskytovat služby kompatibilní s příslušnými protokoly.

## Popis adresářů

- `.dockerignore`: Seznam povolených souborů v kontextu sestavení; povoleny jsou pouze výsledky cross-kompilace a výchozí konfigurační adresář
- `Dockerfile`: Definice lehkého runtime obrazu pro balíkování vícearchitektonických produktů
- `Dockerfile.source`: Nezávislá definice vícefázového sestavení ze zdrojového kódu pro prostředí bez křížového kompilátoru
- `dist.js`: Skript založený na Bun pro cross-architekturní sestavení, odesílání do veřejného úložiště a synchronizaci stručné stránky
- `conf/anydb.nt`: Výchozí šablona konfigurace serveru zabalená do obrazu

## Rychlé spuštění kontejnerového klastru

Repozitář pro nasazení odpovídá za sestavování a vydávání obrazů PD a TiKV. Obraz AnyDB obsahuje pouze vlastní serverovou a klientskou část a výchozí konfiguraci. Ke spuštění clusteru stačí repozitář pro nasazení naklonovat.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Spusťte nejjednodušší demonstrační cluster (data se ukládají do ./data/pd a ./data/tikv)
./up.js

# Nebo spusťte lokální vývojové prostředí na jedno kliknutí s konzolami pgAdmin a phpMyAdmin bez přihlašování (automaticky se přizpůsobí jazyku systému)
./dev.js
```

Při nedostupnosti GitHubu lze použít adresu AtomGit: `https://atomgit.com/anydb/docker.git`. Podrobnosti o dalších adresářích a možnostech najdete v [repozitáři pro nasazení kontejnerů](https://github.com/anydb-run/docker).

## Volba obrazu a strategie sestavení

- Spouštěcí základna využívá neprivilegovanou variantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless). Zachovává pouze minimální runtime knihovny a certifikáty, odstraňuje interpret příkazů i správce balíčků, ale ponechává možnost dynamického načítání externích rozšíření
- Během kompilace se aktivuje plná optimalizace při odkazování, jediný kompilační modul, strategie přímého ukončení při výjimce a řízání symbolů; na hostitelském stroji se přes křížovou kompilaci vytvoří spustitelné soubory pro dvě architektury, které se přímo zapouzdří do základního obrazu
- Co se týče základní sady instrukcí procesoru, desktopové a serverové platformy vyžadují podporu sady instrukcí AVX2 a AES, vestavěné a high-density serverové platformy vyžadují podporu rozšířených šifrovacích a vektorových sád instrukcí

## Kompilace a publikace do veřejného rejstříku

### Požadavky na prostředí

- Bun runtime požadovaný pro spuštění skriptu pro publikování
- Konfigurace nástrojového řetězce se zadanou verzí nightly kompilátoru Rust a komponentou zdrojového kódu standardní knihovny
- Zig a obalovací sestavovač pro křížovou kompilaci napříč architekturami
- Prostředí kontejnerového engine s předem dokončeným ověřením přístupu do cílového veřejného rejstříku obrazů

### Publikování jedním kliknutím

Po vstupu do adresáře s balíčkem obrazu můžete podle potřeby provést náhled, oficiální odeslání do veřejného úložiště, aktualizaci pouze stručné stránky nebo lokální ověření pro jednu architekturu:

```bash
cd anydb/docker/anydb

# Náhled zjištěného kontextu, názvu rejstříku, verze a sekvence příkazů k provedení
./dist.js --dry-run

# Cross-kompilujte produkty pro dvě architektury, vytvořte obraz se smíšeným manifestem, odešlete jej do veřejného úložiště a synchronizujte anglickou stručnou stránku
./dist.js

# Synchronizujte pouze anglickou stručnou stránku úložiště na Docker Hub; sestavení a odeslání obrazu se nespustí
./dist.js --readme-only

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
- `--readme`: Explicitně určuje cestu k dokumentaci, která se použije k aktualizaci stručné stránky úložiště Docker Hub (ve výchozím případě se upřednostňuje dokumentace v kořenovém adresáři repozitáře pro nasazení; při překročení limitu se použije vestavěný čistě anglický zdrojový dokument)
- `--readme-only`: Aktualizuje pouze stručnou stránku úložiště Docker Hub; přeskočí sestavení a odeslání obrazu
- `--no-readme`: Po odeslání obrazu přeskočí synchronizaci stručné stránky úložiště Docker Hub
- `--dry-run`: Pouze výpis výsledků analýzy a plánu příkazů, bez spustení skutečné kompilace ani odeslání obrazu

### Nezávislé vícefázové sestavení ze zdrojového kódu

V prostředí kontinuální integrace bez předinstalovaných cross-kompilátorů lze v kořenovém adresáři hlavního pracovního prostoru spustit standardní víceúčelový popisný soubor, který zajistí balení a odeslání:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
