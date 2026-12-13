# Desplegamento containerizado e publicación de imaxes de AnyDB

Proporciona imaxes de contedor multiarquitectura para AnyDB, un clúster de orquestración de demostración local e ferramentas de publicación en redes públicas.

As imaxes basan nun envoltura de tempo de execución dinámico mínimo, cun equilibrio entre tamaño compacto e capacidade de extensión externa, permitindo conectar directamente a un clúster TiKV para experimentar servizos de protocolo PostgreSQL, MariaDB e Valkey.

## Descrición do directorio

- `.dockerignore`: lista de admitidos do contexto de compilación, só permite os produtos de compilación e o directorio de configuración predeterminado
- `.env`: variables de ambiente para as etiquetas de imaxe predeterminadas e os portos mapeados no equipo anfitrión usados na orquestración de demostración
- `Dockerfile`: definición de imaxe de tempo de execución lixeira para empaquetar produtos entre arquitecturas
- `Dockerfile.source`: definición de compilación de código fonte multiestadio independente para ambientes sen compilador cruzado
- `dist.js`: script baseado en Bun para compilación cruzada de arquitecturas e envío ao repositorio público
- `docker-compose.yml`: ficheiro de orquestración dun clúster de demostración de nodo único, con montaxes explícitos de directorios de datos persistentes
- `conf/anydb.nt`: plantilla de configuración do servizo principal dentro do contedor, conectada por defecto ao nodo PD na mesma rede
- `conf/pd.toml`: configuración do servizo PD de copia única
- `conf/tikv.toml`: configuración de almacenamento TiKV con interfaz de segunda xeración e TTL activados

## Estratexia de selección de imaxe e compilación

- A base de execución emprega a variante non privilexada de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), conservando só as bibliotecas dinámicas de tempo de execución mínimas e certificados, eliminando o intérprete de comandos e o xestor de paquetes, reducindo o tamaño mentres se preserva a capacidade de cargar dinamicamente extensións externas de PostgreSQL
- Na fase de compilación actívanse a optimización completa de vinculación, unha unidade de compilación, a estratexia de aborte directo de excecións e o recorte de símbolos; despois de producir executables de dúas arquitecturas mediante compilación cruzada no equipo anfitrión, instálanse directamente na imaxe base
- En canto á liña base de instrucións do procesador, as plataformas de escritorio e servidor requiren soporte para os conxuntos de instrucións AVX2 e AES, mentres que as plataformas embebidas e de servidores de alta densidade requiren soporte para conxuntos de instrucións de cifrado estendido e vectoriais

## Iniciar o clúster de demostración

A seguinte orquestración inicia simultaneamente o nodo de planificación de metadatos, o nodo de almacenamento de pares clave-valor distribuído e o servizo principal, e monta os directorios de datos persistentes directamente no directorio de traballo do equipo anfitrión, facilitando a observación das escrituras en disco e a preservación do estado despois de reconstruír os contedores.

1. Crear os directorios de montaxe persistente no equipo anfitrión e iniciar o clúster en segundo plano:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. A relación de mapeo entre os volumes de datos do equipo anfitrión e os contedores é a seguinte:

- `./data/pd` móntase no nodo de planificación en `/pd-data`, para almacenar persistentemente a topoloxía do clúster e o estado de asignación de marcas temporais
- `./data/tikv` móntase no nodo de almacenamento en `/tikv-data`, para almacenar persistentemente os datos de pares clave-valor de baixo nivel e os rexistros

3. Verificar o estado de saúde do clúster e as sondas de detección integrais:

```bash
# Verificar o estado de execución dos contedores e as comprobacións de saúde
docker compose ps

# Executar a ferramenta de diagnóstico integral, validar a conectividade do nodo de metadatos, o motor de almacenamento e a escucha de protocolo
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Acceder ás sondas de saúde e vitalidade do lado de xestión
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Conectar aos portos de escucha de cada protocolo para experimentar operacións de lectura e escritura:

```bash
# Conectar ao porto de protocolo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Conectar ao porto de protocolo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectar ao porto de protocolo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Verificar os directorios persistentes, deter e reinicializar os datos:

```bash
# Comprobar os ficheiros de datos persistentes no directorio montado no equipo anfitrión
ls -lh data/tikv data/pd

# Deten e desmonta os contedores, preservando os datos en disco do equipo anfitrión para a seguinte recuperación
docker compose down

# Limpar o directorio de datos local cando se necesite inicializar o clúster dende cero
rm -rf data/pd data/tikv
```

Se o equipo anfitrión ten un contexto de demonio con nome independente activado, engada o parámetro `--context` ou exporte a variable de ambiente correspondente antes de executar o comando de orquestración.

## Compilar e publicar en rede pública

### Requisitos de ambiente

- O tempo de execución de Bun necesario para executar o script de publicación
- A cadea de ferramentas configura un compilador Rust nocturno de versión especificada e os compoñentes de código fonte da biblioteca estándar
- Zig e o construtor de empaquetado para compilación cruzada entre arquitecturas
- Un ambiente de motor de contedores xa autenticado e conectado ao repositorio público de imaxes obxectivo

### Fluxo de publicación cun só botón

Despois de entrar no directorio dos contedores, pódese executar unha vista previa, un envío formal á rede pública ou unha validación local dunha única arquitectura, segundo as necesidades:

```bash
cd anydb/docker/anydb

# Vista previa do contexto detectado, nome do repositorio, número de versión e secuencia de comandos por executar
./dist.js --dry-run

# Compilar cruzadamente produtos de dúas arquitecturas, crear unha imaxe de manifiesto mesturado e enviálao ao repositorio público
./dist.js

# Construír localmente só a imaxe da arquitectura actual para validación, sen enviar á rede pública
./dist.js --no-push --platforms linux/arm64
```

Descrición das opcións máis comúns do script:

- `--image`: sobreescribe o nome do repositorio de imaxes obxectivo; se non se especifica, lésase primeiro a variable de ambiente ou o repositorio predeterminado da conta conectada
- `--tag`: engade etiquetas de imaxe para a publicación especificada; por defecto publícanse a etiqueta de versión, a etiqueta de versión máis resumo do envío e a etiqueta de última versión predeterminada
- `--platforms`: sobreescribe a lista de plataformas de compilación obxectivo; por defecto inclúe as arquitecturas de procesador máis comúns de PCs e máquinas virtuais na nube
- `--glibc`: sobreescribe o sufixo da versión mínima de compatibilidade da biblioteca básica obxectivo
- `--context`: especifica explicitamente o nome do contexto do motor de contedores; se non se transmite, explóranse automaticamente os nodos vivos un a un
- `--builder`: sobreescribe o nome da instancia do construtor multiarquitectura
- `--skip-build`: omite o paso de compilación, reutilizando directamente os produtos de distribución existentes no directorio obxectivo local para reemballar
- `--no-push`: desactiva o envío á rede pública; ao construír para unha soa plataforma, instálase directamente no almacén local de imaxes
- `--dry-run`: só imprime os resultados de análise e o plan de instrucións, sen activar unha compilación real nin un envío de imaxes

### Compilación de código fonte independente multiestadio

En ambientes de integración continua sen compiladores cruzados preinstalados, pódese executar o ficheiro de descrición multiestadio estándar no directorio raíz do espazo de traballo de código para completar o empaquetado e o envío:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
