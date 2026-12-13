# Orchestrace kontejnerů AnyDB a místní vývojové prostředí

Konfigurace orchestrace kontejnerů pro rychlé spuštění demo klastru AnyDB a komplexního místního vývojového a ladicího prostředí s předpřipravenými trvalými datovými svazky a vestavěným přístupem k administrativní konzoli.

## Klonování repozitáře nasazení

Skloňte adresář nasazení z veřejného repozitáře kódu pro okamžité spuštění — není třeba stahovat celé zdrojové repozitář:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

V sítích v Číně lze klonovat také ze zdroje AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Přehled adresářů

- `.env.example`: Ukázkový soubor proměnných prostředí pro demo klast, včetně výchozích tagů obrazů, portů mapovaných na smyčkovou smyčku hostitele a ukázkových přihlašovacích údajů
- `docker-compose.yml`: Lehký orchetrační soubor demo klastu, který sekvenčně spustí metadata plánovač, uzly klíč-hodnotového úložiště a hlavní službu
- `conf/anydb.nt`: Šablona konfigurace hlavní služby v kontejneru, výchozí nastavení pro připojení k plánovači ve stejné síti a vystavení portů kompatibilního protokolu
- `conf/pd.toml`: Konfigurace metadata plánovače s jedinou replikou
- `conf/tikv.toml`: Konfigurace distribuovaného úložiště s rozhraním druhé generace a povoleným čištěním na základě TTL
- `conf/pgadmin/servers.json`: Předkonfigurovaný seznam parametrů připojení bez hesla; hesla pro přihlášení k backendu jsou automaticky injikovány pomocí proměnných prostředí
- `dev/docker-compose.yml`: Orchetrační soubor pro místní vývoj a ladění, který nad demo klast přidává konzolovou službu bez přihlašování
- `dev/up.js`: Skript pro spuštění na jedno kliknutí, který inicializuje klíče a systémový jazyk a poté spustí všechny vývojové služby
- `dev/down.js`: Skript pro zastavení vývojového klastu; místní adresáře trvalých dat se výchozí zachovávají

## Místní vývojové prostředí na jedno kliknutí

Ideální pro běžný místní vývoj a integrační testování; zároveň spustí metadata uzel, úložištní engine, hlavní službu a vestavěnou administrativní konzoli:

```bash
cd dev
./up.js
```

Spouštěcí skript automaticky provede následující nastavení:

- Při prvním spuštění vygeneruje místní konfigurační soubor prostředí čitelný pouze aktuálním uživatelem, do nějž zapíše náhodně generovaná hesla pro připojení k backendové databázi a mezipaměti, čímž zabrání jejich vystavení v argumentech příkazového řádku nebo historii repozitáře
- Automaticky detekuje jazyk uživatelského rozhraní hostitelského operačního systému a zapíše ho do nastavení konzole, čímž odstraňuje nutnost ručního přepínání jazyků nebo zadávání přihlašovacích údajů konzole
- V konzoli je předkonfigurován záznam připojení, takže můžete rozhraní pro správu databází a tabulek otevřít přímo, aniž byste museli ručně vyplňovat adresy hostitelů nebo hesla databáze
- Po dokončení spuštění se v desktopových prostředích automaticky spustí prohlížeč pro otevření konzole a vypišou se veškeré příkazy pro připojení protokolů spolu s heslem pro přístup k mezipaměti

Popis běžných parametrů:

- `--pull`: Stáhne nejnovější obraz z veřejného rejstříku před spuštěním
- `--no-open`: Přeskočí automatické spuštění okna prohlížeče po dokončení spuštění a konfigurace jazyka
- `--context`: Explicitně určuje název kontextu kontejnerového engine; pokud je vynechán, dostupné démoni jsou automaticky detekováni
- `--lang`: Ručně přepíše kód jazyka uživatelského rozhraní; pokud je vynechán, automaticky se přizpůsobí jazyku hostitelského systému

Zastavení vývojového clusteru:

```bash
# Zastaví a odstraní pouze kontejnery; perzistentní data a lokální konfigurace hesla zůstávají zachovány
./down.js

# Zastaví kontejnery a zároveň smaže perzistentní adresář s daty
./down.js --clean
```

## Spuštění demo clusteru

Následující orchestrace je vhodná pro minimální ověření nebo zkušební běhy na serveru, explicitně připojuje perzistentní adresáře do pracovního adresáře hostitele:

1. Vytvoření adresáře pro perzistentní připojení a spuštění na pozadí:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mapování datových svazků z hostitele do kontejneru je následující:

- `./data/pd` je připojen do adresáře `/pd-data` kontejneru scheduleru, perzistentně ukládá topologii clusteru a stav časových razítek
- `./data/tikv` je připojen do adresáře `/tikv-data` kontejneru pro úložiště, perzistentně ukládá základní datové páry klíč-hodnota a logy

Demo orchestrace se výchozí vazou pouze na loopback adresu hostitele a pomocí proměnných prostředí umožňuje lokální zkušební přístup bez hesla; pro veřejné vystavení nebo nasazení do produkce viz ukázkový soubor prostředí, kde samostatně nakonfigurujte přístupové údaje a odeberte přepínač pro přístup bez hesla.

3. Kontrola stavu clusteru a zkouška koncových bodů:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Připojení ke každému portu kompatibilního protokolu pro zkusný běh:

```bash
# Připojení k portu protokolu PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Připojit se k portu protokolu MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Připojit se k portu protokolu Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Zkontrolovat zápisy na disk, zastavit nebo resetovat data:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Zdrojový kód obrazu a veřejné verze

Lehké runtime obrazy pro více architektur jsou balíkovány na základě minimálního dynamického runtime prostředí Debian bez privilegí. Odpovídající skripty pro sestavení a popisné soubory jsou udržovány v podsložce pro balíkování kontejnerů hlavního zdrojového úložiště: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) a [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
