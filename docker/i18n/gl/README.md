# Orquestación de contedores de AnyDB e entorno de desenvolvemento local

Configuracións de orquestación de contedores para arrancar rapidamente un clúster de demostración de AnyDB e un entorno integral de desenvolvemento e depuración local, con montaxes de volumes de datos persistentes prontos para usar e acceso integrado á consola de administración.

## Clonaxe do repositorio de despliegue

Clonea o directorio de despliegue do repositorio de aloxamento de código público para comezar de inmediato—non é necesario descargar o repositorio de código fonte completo:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

En redes baseadas en China, tamén podes clonar desde a fonte de AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Vistado do directorio

- `.env.example`: ficheiro de exemplo de variables de entorno para o clúster de demostración, incluíndo etiquetas de imaxe predeterminadas, portos mapeados á loopback do host e credenciais de exemplo
- `docker-compose.yml`: ficheiro de orquestación lixeiro do clúster de demostración que inicia secuencialmente o planificador de metadatos, os nodos de almacenamento de clave-valor e o servizo principal
- `conf/anydb.nt`: plantilla de configuración do servizo principal dentro do contedor, configurada por defecto para conectarse ao planificador na mesma rede e expoñer os portos do protocolo de compatibilidade
- `conf/pd.toml`: configuración do planificador de metadatos de réplica única
- `conf/tikv.toml`: configuración de almacenamento distribuído con interfaces de segunda xeración e limpeza baseada en TTL habilitada
- `conf/pgadmin/servers.json`: lista de parámetros de conexión sen contrasina preconfigurada; as contrasina de inicio de sesión do backend inxéitanse automaticamente mediante variables de entorno
- `dev/docker-compose.yml`: ficheiro de orquestación de desenvolvemento e depuración local que engade un servizo de consola sen inicio de sesión sobre o clúster de demostración
- `dev/up.js`: guión dun clic para inicializar as claves e o idioma do sistema, e despois lanzar todos os servizos de desenvolvemento
- `dev/down.js`: guión para detener o clúster de desenvolvemento; os directorios locais de datos persistentes consérvanse por defecto

## Entorno de desenvolvemento local dun clic

Ideal para o desenvolvemento local cotián e as probas de integración; arranca simultaneamente o nodo de metadatos, o motor de almacenamento, o servizo principal e a consola de administración integrada:

```bash
cd dev
./up.js
```

O guión de arranque realiza automaticamente a seguinte configuración:

- Na primeira execución, xera un ficheiro de configuración de entorno local legible só polo usuario actual, escribindo contrasina de conexión aleatorias para a base de datos e a caché do backend para manter as credenciais afastadas dos argumentos da liña de comandos ou do historial do repositorio
- Detecta automaticamente o idioma da interface do sistema operativo anfitrión e gravao na preferencia da consola, eliminando a necesidade de cambiar manualmente de idioma ou introducir credenciais de inicio de sesión na consola
- Na consola está preconfigurada unha entrada de conexión, polo que pode abrir directamente a interface de xestión de bases de datos e táboas sen ter que introducir manualmente enderezos do anfitrión nin contrasinais de base de datos
- Unha vez completado o inicio, ábrese automaticamente un navegador nos entornos de escritorio para acceder á consola e imprímense todos os comandos de conexión de protocolo xunto co contrasinal de acceso ao caché

Descricións dos parámetros habituais:

- `--pull`: Descarga a imaxe máis recente do rexistro público antes de iniciar
- `--no-open`: Omite a apertura automática dunha xanela do navegador unha vez completados o inicio e a configuración do idioma
- `--context`: Especifica explicitamente o nome do contexto do motor de contedores; se se omite, detectanse automaticamente os demonios dispoñibles
- `--lang`: Sobrescribe manualmente o código de idioma da interface; se se omite, emparella automaticamente co idioma do sistema anfitrión

Dete o clúster de desenvolvemento:

```bash
# Detén e elimina unicamente os contedores; conservanse os datos persistentes e a configuración local de contrasinais
./down.js

# Detén os contedores e tamén elimina o directorio de datos persistentes
./down.js --clean
```

## Inicio do clúster de demostración

A seguinte orquestración é axeitada para verificacións mínimas ou probas en servidor, montando explicitamente os directorios persistentes no directorio de traballo do anfitrión:

1. Cree o directorio de montaxe persistente e inicie en segundo plano:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. As correspondencias de volumes de datos entre o anfitrión e os contedores son as seguintes:

- `./data/pd` móntase no directorio `/pd-data` do contedor do programador, gardando de forma persistente a topoloxía do clúster e o estado da marca temporal
- `./data/tikv` móntase no directorio `/tikv-data` do contedor de almacenamento, gardando de forma persistente os datos subxacentes de clave-valor e os rexistros

Por defecto, a orquestración de demostración só se vincula ao enderezo de bucle do anfitrión e permite un acceso local rápido sen contrasinal mediante variables de contorno; para expoñelo publicamente ou implementalo en produción, consulte o ficheiro de contorno de exemplo para configurar de forma independente as credenciais de acceso e elimine a opción que desactiva o contrasinal.

3. Comprobe o estado do clúster e sonde os puntos finais:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Conéctese a cada porto de protocolo compatible para facer unha proba:

```bash
# Conéctese ao porto do protocolo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Conectar ao porto do protocolo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectar ao porto do protocolo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Comprobar as escritas no disco, deter ou restablecer os datos:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Código fonte das imaxes e versións públicas

As imaxes de tempo de execución lixeiras e multiarquitectura empaquetanse a partir dunha contorna de execución dinámica, mínima, sen privilexios e baseada en Debian. Os scripts de compilación e os ficheiros de descrición correspondentes xestionanse no subdirectorio de empaquetado de contedores do repositorio fonte principal: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) e [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
