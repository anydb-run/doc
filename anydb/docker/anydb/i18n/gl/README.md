# Construción de imaxes de contedor de AnyDB e publicación en repositorios públicos

Proporciona definicións de imaxes de contedor multiarquitectura para AnyDB, configuración de servizos básicos e ferramentas de compilación e envío automatizados.

A imaxe baséase nunha base mínima de tempo de execución dinámica; reduce o tamaño e, ao mesmo tempo, conserva a capacidade de cargar dinamicamente módulos de extensión externos, estando lista para conectarse a clústeres distribuídos de almacenamento chave-valor e ofrecer servizos de protocolo compatible.

## Descrición do directorio

- `.dockerignore`: lista branca do contexto de compilación; só permite os produtos de compilación cruzada e o directorio de configuración predeterminado
- `Dockerfile`: definición de imaxe de tempo de execución lixeira para empaquetar produtos entre arquitecturas
- `Dockerfile.source`: definición de compilación de código fonte multiestadio independente para ambientes sen compilador cruzado
- `dist.js`: script baseado en Bun para a compilación multiarquitectura, o envío a repositorios públicos e a sincronización da páxina de resumo
- `conf/anydb.nt`: modelo de configuración predeterminada do servidor incluído na imaxe

## Inicio rápido dun clúster de contedores

O repositorio de implementación encárgase de construír e publicar as imaxes de PD e TiKV. A imaxe de AnyDB só inclúe o seu propio servidor, cliente e configuracións predeterminadas. Para iniciar o clúster, abonda con clonar o repositorio de implementación.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Iniciar o clúster de demostración máis sinxelo (os datos guárdanse en ./data/pd e ./data/tikv)
./up.js

# Ou iniciar un entorno de desenvolvemento local dun só clic con paneis de pgAdmin e phpMyAdmin sen contrasinal (adapta automaticamente ao idioma do sistema)
./dev.js
```

Se non se pode acceder a GitHub, pódese clonar mediante o enderezo de AtomGit: `https://atomgit.com/anydb/docker.git`. Para obter máis información sobre os directorios e as opcións, consulte o [repositorio de implementación de contedores](https://github.com/anydb-run/docker).

## Estratexia de selección de imaxe e compilación

- A base de execución utiliza a variante sen privilexios de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), que só conserva as bibliotecas dinámicas mínimas de tempo de execución e os certificados, elimina o intérprete de comandos e o xestor de paquetes, e ao mesmo tempo mantén a capacidade de cargar dinamicamente extensións externas
- Na fase de compilación actívanse a optimización completa de vinculación, unha unidade de compilación, a estratexia de aborte directo de excecións e o recorte de símbolos; despois de producir executables de dúas arquitecturas mediante compilación cruzada no equipo anfitrión, instálanse directamente na imaxe base
- En canto á liña base de instrucións do procesador, as plataformas de escritorio e servidor requiren soporte para os conxuntos de instrucións AVX2 e AES, mentres que as plataformas embebidas e de servidores de alta densidade requiren soporte para conxuntos de instrucións de cifrado estendido e vectoriais

## Compilar e publicar en rede pública

### Requisitos de ambiente

- O tempo de execución de Bun necesario para executar o script de publicación
- A cadea de ferramentas configura un compilador Rust nocturno de versión especificada e os compoñentes de código fonte da biblioteca estándar
- Zig e o construtor de empaquetado para compilación cruzada entre arquitecturas
- Un ambiente de motor de contedores xa autenticado e conectado ao repositorio público de imaxes obxectivo

### Fluxo de publicación cun só botón

Tras acceder ao directorio de empaquetado da imaxe, pódense executar, segundo as necesidades, a vista previa, o envío público oficial, a actualización exclusiva da páxina de resumo ou a verificación local dunha soa arquitectura:

```bash
cd anydb/docker/anydb

# Vista previa do contexto detectado, nome do repositorio, número de versión e secuencia de comandos por executar
./dist.js --dry-run

# Compilar produtos de dúas arquitecturas en modo cruzado, crear unha imaxe con lista mixta, enviala ao repositorio público e sincronizar a páxina de resumo en inglés
./dist.js

# Sincronizar unicamente a páxina de resumo en inglés do repositorio con Docker Hub, sen activar a compilación nin o envío da imaxe
./dist.js --readme-only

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
- `--readme`: especifica explicitamente o camiño do documento que se utilizará para actualizar a páxina de resumo do repositorio de Docker Hub (por defecto, prioritariamente utilízase o documento raíz do repositorio de implementación; se excede o límite, recórrese ao documento fonte incorporado exclusivamente en inglés)
- `--readme-only`: sincronizar e actualizar unicamente a páxina de resumo do repositorio de Docker Hub, omitindo a compilación e o envío da imaxe
- `--no-readme`: omitir a sincronización da páxina de resumo do repositorio de Docker Hub despois de enviar a imaxe
- `--dry-run`: só imprime os resultados de análise e o plan de instrucións, sen activar unha compilación real nin un envío de imaxes

### Compilación de código fonte independente multiestadio

Nun entorno de integración continua sen compiladores cruzados preinstalados, pódese executar no directorio raíz do espazo de traballo principal do código o ficheiro de descrición estándar de múltiples fases para completar o empaquetado e o envío:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
