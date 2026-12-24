# Creación de imágenes de contenedor de AnyDB y publicación en la red pública

Proporciona definiciones de imágenes de contenedor multiarquitectura para AnyDB, configuración de servicios básicos y herramientas automatizadas de compilación y publicación.

La imagen se encapsula sobre una base de ejecución dinámica minimalista, lo que reduce su tamaño sin perder la capacidad de cargar dinámicamente módulos de extensión externos; lista para usar, permite conectarse a clústeres distribuidos de almacenamiento clave-valor y ofrecer servicios con protocolos compatibles.

## Descripción del directorio

- `.dockerignore`: lista blanca del contexto de construcción que solo permite los artefactos de compilación cruzada y el directorio de configuración predeterminado
- `Dockerfile`: definición de imagen de runtime ligero para el empaquetado de artefactos de arquitectura cruzada
- `Dockerfile.source`: definición de compilación multiestapa independiente de código fuente para entornos sin compilador cruzado
- `dist.js`: script basado en Bun para la compilación multiarquitectura, la publicación en el repositorio público y la sincronización de la página de descripción
- `conf/anydb.nt`: plantilla de configuración predeterminada del servidor empaquetada en la imagen

## Inicio rápido del clúster de contenedores

El repositorio de despliegue se encarga de compilar y publicar las imágenes de PD y TiKV. La imagen de AnyDB solo empaqueta su propio servidor, cliente y configuraciones predeterminadas. Clonar el repositorio de despliegue basta para iniciar el clúster.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Iniciar el clúster de demostración más sencillo (los datos se guardan en ./data/pd y ./data/tikv)
./up.js

# O iniciar un entorno de desarrollo local con un solo clic que incluye consolas de pgAdmin y phpMyAdmin sin contraseña (se adapta automáticamente al idioma del sistema)
./dev.js
```

Si no puede acceder a GitHub, puede clonar desde la dirección de AtomGit: `https://atomgit.com/anydb/docker.git`. Para obtener más información sobre directorios y opciones, consulte el [repositorio de despliegue de contenedores](https://github.com/anydb-run/docker).

## Selección de imágenes y estrategia de construcción

- La base de ejecución utiliza la variante no privilegiada de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), que conserva únicamente las bibliotecas dinámicas y los certificados mínimos del tiempo de ejecución, elimina el intérprete de comandos y el gestor de paquetes, y mantiene la capacidad de cargar dinámicamente extensiones externas
- Durante la compilación se activan la optimización completa en tiempo de vinculación, la unidad de compilación única, la política de interrupción inmediata de excepciones y el recorte de símbolos; una vez que la máquina anfitriona genera ejecutables para dos arquitecturas mediante compilación cruzada, estos se instalan directamente en la imagen base
- En cuanto a la base de instrucciones del procesador, las plataformas de escritorio y servidor requieren soporte para los conjuntos de instrucciones AVX2 y AES, mientras que las plataformas embebidas y de servidores de alta densidad requieren soporte para conjuntos de instrucciones de cifrado extendido y vectoriales

## Compilar y publicar en la red pública

### Requisitos del entorno

- Entorno de ejecución Bun necesario para ejecutar el script de publicación
- Configuración de la cadena de herramientas que especifica una versión determinada del compilador Rust nightly y los componentes de código fuente de la biblioteca estándar
- Zig y el constructor envolvente para la compilación cruzada entre arquitecturas
- Entorno del motor de contenedores con el inicio de sesión de autenticación en el repositorio de imágenes públicas objetivo ya completado

### Proceso de publicación con un solo clic

Una vez dentro del directorio de empaquetado de la imagen, puede ejecutar, según sus necesidades, una vista previa, una publicación oficial en el repositorio público, una actualización exclusiva de la página de descripción o una verificación local de una sola arquitectura:

```bash
cd anydb/docker/anydb

# Vista previa del contexto, el nombre del repositorio, el número de versión y la secuencia de comandos a ejecutar
./dist.js --dry-run

# Compilar de forma cruzada los artefactos de ambas arquitecturas, crear una imagen con manifiesto mixto, publicarla en el repositorio público y sincronizar la página de descripción en inglés
./dist.js

# Sincronizar únicamente la página de descripción en inglés del repositorio con Docker Hub, sin activar la compilación ni la publicación de la imagen
./dist.js --readme-only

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
- `--readme`: especifica explícitamente la ruta del documento utilizado para actualizar la página de descripción del repositorio de Docker Hub (de forma predeterminada se prioriza el documento raíz del repositorio de despliegue y, si supera el límite, se recurre al documento fuente incorporado, exclusivamente en inglés)
- `--readme-only`: solo sincroniza y actualiza la página de descripción del repositorio de Docker Hub; omite la compilación y la publicación de la imagen
- `--no-readme`: después de publicar la imagen, omite la sincronización de la página de descripción del repositorio de Docker Hub
- `--dry-run`: Mostrar únicamente los resultados del análisis y el plan de instrucciones, sin activar la compilación real ni el envío de imágenes

### Construcción por fases múltiple con código fuente independiente

En entornos de integración continua sin compiladores cruzados preinstalados, puede ejecutar el archivo de descripción estándar de múltiples etapas en el directorio raíz del espacio de trabajo del código principal para completar el empaquetado y la publicación:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
