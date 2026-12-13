# Despliegue contenedorizado y publicación de imágenes de AnyDB

Ofrece imágenes de contenedor multiarquitectura para AnyDB, un clúster de orquestación de demostración local y herramientas de publicación en la red pública.

Las imágenes se basan en un runtime dinámico minimalista, equilibrando un tamaño compacto con la capacidad de extensión externa; permiten conectar directamente con un clúster de TiKV para experimentar los servicios de protocolo PostgreSQL, MariaDB y Valkey, listos para usar.

## Descripción del directorio

- `.dockerignore`: lista de permitidos del contexto de compilación; solo se permiten los artefactos compilados y el directorio de configuración predeterminado
- `.env`: variables de entorno para las etiquetas de imagen predeterminadas y los puertos mapeados al host utilizados en la orquestación de demostración
- `Dockerfile`: definición de imagen de runtime ligero para el empaquetado de artefactos de arquitectura cruzada
- `Dockerfile.source`: definición de compilación multiestapa independiente de código fuente para entornos sin compilador cruzado
- `dist.js`: Script de compilación multiarquitectura y envío a repositorio público basado en Bun
- `docker-compose.yml`: Archivo de orquestación de clúster de demostración de un solo nodo, con montaje explícito del directorio de datos persistentes
- `conf/anydb.nt`: Plantilla de configuración del servicio principal dentro del contenedor, que por defecto se conecta al nodo PD dentro de la misma red
- `conf/pd.toml`: Configuración del servicio PD con una única réplica
- `conf/tikv.toml`: Configuración de almacenamiento de TiKV con interfaz de segunda generación y TTL habilitados

## Selección de imágenes y estrategia de construcción

- La base de ejecución utiliza la variante sin privilegios de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), que solo conserva las bibliotecas dinámicas y certificados mínimos del entorno de ejecución, elimina el intérprete de comandos y el gestor de paquetes, y reduce el tamaño manteniendo la capacidad de cargar dinámicamente extensiones externas de PostgreSQL
- Durante la compilación se activan la optimización completa en tiempo de vinculación, la unidad de compilación única, la política de interrupción inmediata de excepciones y el recorte de símbolos; una vez que la máquina anfitriona genera ejecutables para dos arquitecturas mediante compilación cruzada, estos se instalan directamente en la imagen base
- En cuanto a la base de instrucciones del procesador, las plataformas de escritorio y servidor requieren soporte para los conjuntos de instrucciones AVX2 y AES, mientras que las plataformas embebidas y de servidores de alta densidad requieren soporte para conjuntos de instrucciones de cifrado extendido y vectoriales

## Iniciar el clúster de demostración

La siguiente orquestación iniciará simultáneamente el nodo de programación de metadatos, el nodo de almacenamiento de clave-valor distribuido y el servicio principal, y montará el directorio de datos persistentes directamente en el directorio de trabajo de la máquina anfitriona, para facilitar la observación de las escrituras en disco y conservar el estado tras reconstruir los

1. Crear el directorio de montaje persistente del host y poner en marcha el clúster en segundo plano:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. La relación de mapeo entre los volúmenes de datos del host y los contenedores es la siguiente:

- `./data/pd` se monta en el nodo de programación `/pd-data`, destinado a guardar de forma persistente la topología del clúster y el estado de asignación de marcas de tiempo
- `./data/tikv` se monta en el nodo de almacenamiento `/tikv-data`, destinado a guardar de forma persistente las claves-valor subyacentes y los datos de registro

3. Comprobar el estado de salud del clúster y las sondas de detección integradas:

```bash
# Ver el estado de ejecución y de comprobación de salud de los contenedores
docker compose ps

# Ejecutar la herramienta de diagnóstico integrada para verificar la conectividad de los nodos de metadatos, el motor de almacenamiento y la escucha de protocolos
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Acceder a las sondas de salud y de supervivencia del panel de administración
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Conectarse a los distintos puertos de escucha de protocolos para probar lectura y escritura:

```bash
# Conectarse al puerto del protocolo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Conectarse al puerto del protocolo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectarse al puerto del protocolo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Ver los directorios persistentes, detener y restablecer los datos:

```bash
# Comprobar los archivos de datos persistentes en los directorios montados del host
ls -lh data/tikv data/pd

# Detener y desmontar únicamente los contenedores, conservando los datos del disco del host para su recuperación posterior
docker compose down

# Limpiar el directorio local de datos cuando se necesite inicializar un clúster completamente nuevo
rm -rf data/pd data/tikv
```

Si el host tiene activado un contexto de daemon con nombre independiente, añada el parámetro `--context` o exporte la variable de entorno correspondiente antes de ejecutar los comandos de orquestación.

## Compilar y publicar en la red pública

### Requisitos del entorno

- Entorno de ejecución Bun necesario para ejecutar el script de publicación
- Configuración de la cadena de herramientas que especifica una versión determinada del compilador Rust nightly y los componentes de código fuente de la biblioteca estándar
- Zig y el constructor envolvente para la compilación cruzada entre arquitecturas
- Entorno del motor de contenedores con el inicio de sesión de autenticación en el repositorio de imágenes públicas objetivo ya completado

### Proceso de publicación con un solo clic

Una vez dentro del directorio del contenedor, puede ejecutar según sus necesidades la vista previa, el envío oficial a la red pública o la verificación local de una sola arquitectura:

```bash
cd anydb/docker/anydb

# Vista previa del contexto, el nombre del repositorio, el número de versión y la secuencia de comandos a ejecutar
./dist.js --dry-run

# Compilar cruzadamente productos para dos arquitecturas, crear una imagen con manifiesto mixto y enviarla al repositorio público
./dist.js

# Construir únicamente en local la imagen de la arquitectura actual para verificación, sin enviarla a la red pública
./dist.js --no-push --platforms linux/arm64
```

Descripción de las opciones habituales del script:

- `--image`: Sobrescribir el nombre del repositorio de imágenes objetivo; si no se proporciona, se prioriza la variable de entorno o el repositorio predeterminado de la cuenta actualmente iniciada
- `--tag`: Añadir la etiqueta de imagen para la publicación especificada; por defecto, se publican simultáneamente la etiqueta de versión, la etiqueta con versión más resumen del commit y la etiqueta predeterminada de última
- `--platforms`: Sobrescribir la lista de plataformas de construcción objetivo; por defecto, incluye las arquitecturas de procesador habituales en ordenadores personales y servidores en la nube
- `--glibc`: Sobrescribir el sufijo de la versión mínima compatible de la biblioteca base objetivo
- `--context`: Especificar explícitamente el nombre del contexto del motor de contenedores; si no se proporciona, detecta automáticamente uno a uno los nodos activos
- `--builder`: Sobrescribir el nombre de la instancia del constructor multiarquitectura
- `--skip-build`: Omitir el paso de compilación y reutilizar directamente los productos de distribución ya existentes en el directorio objetivo local para volver a empaquetarlos
- `--no-push`: Desactivar el envío a la red pública; en construcciones de una sola plataforma, instalar directamente en la biblioteca de imágenes local
- `--dry-run`: Mostrar únicamente los resultados del análisis y el plan de instrucciones, sin activar la compilación real ni el envío de imágenes

### Construcción por fases múltiple con código fuente independiente

En entornos de integración continua sin compiladores cruzados preinstalados, puede ejecutar en el directorio raíz del espacio de trabajo del código el archivo de descripción estándar de construcción por fases múltiple para completar el empaquetado y el envío:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
