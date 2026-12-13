# Desplegament containeritzat i publicació d'imatges d'AnyDB

Imatges de contenedors multiarquitectura per a AnyDB, clústers de demostració local amb orquestració i eines de publicació a xarxes públiques.

Les imatges es basen en un encapsulament de temps d'execució dinàmic mínim que equilibra una mida compacta amb la capacitat d'extensió externa; des

## Descripció del directori

- `.dockerignore`：llista de permisos del context de compilació, que només deixa passar els artefactes compilats i el directori de configuració per defecte
- `.env`：variables d'entorn amb les etiquetes d'imatge per defecte i els ports mapejats de l'amfitrió que s'utilitzen en l'orquestració de demostració
- `Dockerfile`：definició de la imatge de temps d'execució lleugera per empaquetar artefactes entre arquitectures
- `Dockerfile.source`：definició de la construcció de codi font multietape independent per a entorns sense compilació creuada
- `dist.js`：script de compilació entre arquitectures i enviament al repositori públic basat en Bun
- `docker-compose.yml`：fitxer d'orquestració del clúster de demostració de sol nucli, amb muntatge explícit del directori de dades persistent
- `conf/anydb.nt`：plantilla de configuració del servei principal dins el contenidor, connectat per defecte amb el node PD de la mateixa xarxa
- `conf/pd.toml`：configuració del servei PD de còpia única
- `conf/tikv.toml`：configuració d'emmagatzematge de TiKV amb la interfície de segona generació i el TTL activats

## Selecció d'imatges i estratègia de construcció

- La base d'execució utilitza la variant no privilegiada de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), que només conserva les llibreries dinàmiques mínimes de temps d'execució i els certificats, elimina l'interpretador d'ordres i el gestor de paquets, i redueix la mida alhora que manté la capacitat de carregar dinàmicament extensions externes de PostgreSQL
- En temps de compilació s'activen l'optimització completa de vinculació, la unitat de compilació única, l'estratègia d'interrupció directa d'excepcions i el retall de símbols; després de generar executables de doble arquitectura mitjançant compilació creuada a l'amfitrió, s'incorporen directament a la imatge base
- Pel que fa a la línia base d'instruccions del processador, les plataformes d'escriptori i servidor requereixen suport per al conjunt d'instruccions AVX2 i AES, mentre que les plataformes embebudes i de servidors d'alta densitat requereixen suport per a les instruccions d'xifratge estès i vectorials

## Iniciar el clúster de demostració

L'orquestració següent inicia simultàniament el node d'agrupament de metadades, el node d'emmagatzematge clau-valor distribuït i el servei principal, i munta directament el directori de dades persistent al directori de treball de l'amfitrió, per facilitar l'observació de les escriptures a disc i conservar l'estat en reconstruir el contenidor.

1. Crear el directori de muntatge persistent de l'amfitrió i iniciar el clúster en segon pla:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. La relació de mapeig entre el volum de dades de l'amfitrió i el contenidor és la següent:

- `./data/pd` s'munta al `/pd-data` del node d'agrupament per emmagatzemar de forma persistent la topologia del clúster i l'estat d'assignació de marques temporals
- `./data/tikv` s'munta al `/tikv-data` del node d'emmagatzematge per emmagatzemar de forma persistent les dades de claus i valors subjacents i els registres

3. Comprovar l'estat de salut del clúster i les sondes integrades:

```bash
# Visualitzar l'estat d'execució i de comprovació de salut dels contenidors
docker compose ps

# Executar l'eina de diagnòstic integrada per validar la connectivitat del node de metadades, el motor d'emmagatzematge i els ports d'escolta de protocols
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Accedir a les sondes de salut i supervivència del costat d'administració
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Connectar-se als ports d'escolta de cada protocol per provar lectures i escriptures:

```bash
# Connectar al port del protocol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Connectar al port del protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connectar al port del protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Visualitzar el directori persistent, aturar i reiniciar les dades:

```bash
# Comprovar els fitxers de dades persistents al directori muntat de l'amfitrió
ls -lh data/tikv data/pd

# Aturar i desmuntar els contenidors sense eliminar les dades del disc de l'amfitrió, per poder restaurar-les la propera vegada
docker compose down

# Netejar el directori de dades local quan calgui inicialitzar un clúster completament nou
rm -rf data/pd data/tikv
```

Si l'amfitrió ha activat un context de demoni amb un nom independent, afegiu el paràmetre `--context` o exporteu la variable d'entorn corresponent abans d'executar la comanda d'orquestració.

## Compilació i publicació a la xarxa pública

### Requisits de l'entorn

- El temps d'execució de Bun necessari per executar el script de publicació
- La cadena d'eines configura el compilador Rust nocturn de la versió especificada juntament amb els components de codi font de la biblioteca estàndard
- Zig i l'empaquetador de construcció per a la compilació creuada entre arquitectures
- Un entorn de motor de contenidors on s'hagi completat prèviament l'autenticació d'entrada al repositori d'imatges públic destí

### Procés de publicació en un sol pas

Un cop dins del directori del contenidor, segons les necessitats es pot executar una vista prèvia, un enviament oficial a la xarxa pública o una verificació local d'una sola arquitectura:

```bash
cd anydb/docker/anydb

# Vista prèvia del context detectat, el nom del repositori, el número de versió i la seqüència de comandes a executar
./dist.js --dry-run

# Compilar creuat els artefactes de doble arquitectura, crear una imatge de manifest mixt i enviar-la al repositori públic
./dist.js

# Construir només localment la imatge de l'arquitectura actual per a validació, sense enviar-la a la xarxa pública
./dist.js --no-push --platforms linux/arm64
```

Descripció de les opcions habituals del script:

- `--image`: substitueix el nom del repositori d'imatge destí; si no s'indica, es llegeix primer la variable d'entorn o el repositori predeterminat del compte actualment autenticat
- `--tag`: afegeix l'etiqueta d'imatge de la publicació especificada; per defecte es publiquen simultàniament l'etiqueta de versió, l'etiqueta de versió més resum de commit i l'etiqueta predeterminada `latest`
- `--platforms`: substitueix la llista de plataformes de construcció destí; per defecte inclou les arquitectures de processador habituals d'ordinadors personals i servidors en núvol
- `--glibc`: substitueix el sufix de la versió mínima compatible de la biblioteca base
- `--context`: especifica explícitament el nom del context del motor de contenidors; si no s'indica, es probeja automàticament cada node viu
- `--builder`: substitueix el nom de la instància del constructor multiarquitectura
- `--skip-build`: ometeix el pas de construcció del compilador i reutilitza directament els artefactes d'alliberament existents al directori objectiu local per tornar-los a empaquetar
- `--no-push`: desactiva l'acció d'enviament a la xarxa pública; en una construcció de sol plataforma, carrega directament a la biblioteca local d'imatges
- `--dry-run`: només imprimeix els resultats de l'interpretació i el pla d'ordres, sense desencadenar cap compilació real ni enviament d'imatge

### Construcció de codi font multietape independent

En un entorn d'integració contínua sense un compilador creuat preinstal·lat, es pot executar el fitxer de descripció multietape estàndard des del directori arrel de l'àrea de treball del codi per completar l'empaquetament i l'enviament:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
