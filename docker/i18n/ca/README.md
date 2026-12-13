# Orquestració de contenidors AnyDB i entorn de desenvolupament local

Configuracions d'orquestració de contenidors per posar en marxa ràpidament un clúster de demostració d'AnyDB i un entorn local complet de desenvolupament i depuració, amb muntatges de volums de dades persistents integrats i accés incorporat a la consola d'administració.

## Clonació del repositori de desplegament

Clona el directori de desplegament des del repositori públic d'allotjament de codi per començar immediatament: no cal descarregar el repositori complet de codi font:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

En xarxes basades a la Xina, també podeu clonar des de la font d'AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Visió general del directori

- `.env.example`: Fitxer d'exemple de variables d'entorn per al clúster de demostració, que inclou etiquetes d'imatge predeterminades, ports de l'amfitrió mapejats mitjançant loopback i credencials d'exemple
- `docker-compose.yml`: Fitxer lleuger d'orquestració del clúster de demostració que inicia seqüencialment el programador de metadades, els nodes d'emmagatzematge clau-valor i el servei principal
- `conf/anydb.nt`: Plantilla de configuració del servei principal dins del contenidor, configurada per defecte per connectar-se al programador dins de la mateixa xarxa i exposar els ports del protocol de compatibilitat
- `conf/pd.toml`: Configuració del programador de metadades amb una única rèplica
- `conf/tikv.toml`: Configuració d'emmagatzematge distribuït amb interfícies de segona generació i neteja basada en TTL activada
- `conf/pgadmin/servers.json`: Llista preconfigurada de paràmetres de connexió sense contrasenya; les contrasenyes d'inici de sessió del backend s'injecten automàticament mitjançant variables d'entorn
- `dev/docker-compose.yml`: Fitxer d'orquestració per al desenvolupament i la depuració local que afegeix un servei de consola sense necessitat d'iniciar sessió al clúster de demostració
- `dev/up.js`: Script d'un sol clic per inicialitzar les claus i l'idioma del sistema i, a continuació, iniciar tots els serveis de desenvolupament
- `dev/down.js`: Script per aturar el clúster de desenvolupament; els directoris locals de dades persistents es conserven per defecte

## Entorn de desenvolupament local d'un sol clic

Ideal per al desenvolupament local quotidià i les proves d'integració; inicia simultàniament el node de metadades, el motor d'emmagatzematge, el servei principal i la consola d'administració incorporada:

```bash
cd dev
./up.js
```

L'script d'inici realitza automàticament la configuració següent:

- En la primera execució, genera un fitxer de configuració d'entorn local accessible únicament per l'usuari actual i hi escriu contrasenyes aleatòries per a la connexió a la base de dades i a la memòria cau del backend, de manera que les credencials no quedin incloses en arguments de línia d'ordres ni en l'historial del repositori
- Detecta automàticament l'idioma de la interfície d'usuari del sistema operatiu host i l'escriu a les preferències de la consola, eliminant la necessitat de canviar manualment d'idioma o d'introduir les credencials d'inici de sessió de la consola
- La consola ja té preconfigurada una entrada de connexió, de manera que podeu obrir directament la interfície de gestió de bases de dades i taules sense haver d'introduir manualment les adreces dels hosts ni les contrasenyes de les bases de dades
- Un cop completat l'inici, s'obre automàticament un navegador en els entorns d'escriptori per accedir a la consola, i s'imprimeixen tots els comandaments de connexió de protocols, així com la contrasenya d'accés a la memòria cau

Descripcions dels paràmetres habituals:

- `--pull`: Descarrega la imatge més recent del registre públic abans d'iniciar
- `--no-open`: Omet l'obertura automàtica d'una finestra del navegador un cop completats l'inici i la configuració de l'idioma
- `--context`: Especifica explícitament el nom del context del motor de contenidors; si s'omet, es detecten automàticament els daemons disponibles
- `--lang`: Sobreescriu manualment el codi d'idioma de la interfície d'usuari; si s'omet, s'ajusta automàticament a l'idioma del sistema host

Atura el clúster de desenvolupament:

```bash
# Atura i elimina només els contenidors; es conserven les dades persistents i la configuració local de contrasenya
./down.js

# Atura els contenidors i també esborra el directori de dades persistents
./down.js --clean
```

## Iniciar el clúster de demostració

L'orquestració següent és adequada per a verificacions mínimes o proves en servidor, i munta explícitament els directoris persistents al directori de treball de l'host:

1. Creeu el directori de muntatge persistent i inicieu en segon pla:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Els mapatges de volums de dades de l'host al contenidor són els següents:

- `./data/pd` es munta al directori `/pd-data` del contenidor del programari de planificació i emmagatzema de manera persistent la topologia del clúster i l'estat de les marques de temps
- `./data/tikv` es munta al directori `/tikv-data` del contenidor d'emmagatzematge i emmagatzema de manera persistent les dades clau-valor subjacents i els registres

Per defecte, l'orquestració de demostració només es vincula a l'adreça de bucle de l'host i permet l'accés local ràpid sense contrasenya mitjançant variables d'entorn; per exposar-la públicament o desplegar-la en producció, consulteu l'arxiu d'entorn d'exemple per configurar les credencials d'accés de manera independent i elimineu l'opció que desactiva la contrasenya.

3. Comproveu l'estat del clúster i sondegeu els punts d'accés:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Connecteu-vos a cada port de protocol compatible per fer-ho servir:

```bash
# Connecteu-vos al port del protocol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Connecta al port del protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connecta al port del protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Comprova les escriptures al disc, atura o reinicia les dades:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Codi font de la imatge i versions públiques

Les imatges lleugeres d'execució multiarquitectura s'empaqueten a partir d'un entorn d'execució dinàmic, mínim i no privilegiat de Debian. Els scripts de construcció i els fitxers descriptius corresponents es mantenen al subdirectori d'empaquetatge de contenidors del repositori principal de codi font: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) i [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
