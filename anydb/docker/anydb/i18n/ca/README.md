# Construcció i publicació pública d'imatges de contenidor d'AnyDB

Ofereix definicions d'imatges de contenidor multiarquitectura per a AnyDB, configuració de serveis bàsics i eines de compilació i desplegament automatitzats.

La imatge es basa en una base d'execució dinàmica minimalista, que redueix la mida i alhora conserva la capacitat de carregar externament mòduls d'extensió. De manera immediata, es pot connectar a clústers distribuïts d'emmagatzematge clau-valor i oferir serveis amb protocols compatibles.

## Descripció del directori

- `.dockerignore`: llista blanca del context de construcció; només permet els productes de compilació creuada i el directori de configuració predeterminat
- `Dockerfile`：definició de la imatge de temps d'execució lleugera per empaquetar artefactes entre arquitectures
- `Dockerfile.source`：definició de la construcció de codi font multietape independent per a entorns sense compilació creuada
- `dist.js`: script basat en Bun per a la compilació multiarquitectura, el desplegament en repositoris públics i la sincronització de la pàgina de descripció
- `conf/anydb.nt`: plantilla de configuració predeterminada del servidor que s'inclou a la imatge

## Arrencada ràpida del clúster de contenidors

El repositori de desplegament és responsable de construir i publicar les imatges de PD i TiKV. La imatge d'AnyDB només empaqueta el seu propi servidor, client i configuració per defecte. N'és suficient clonar el repositori de desplegament per iniciar el clúster.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Inicia el clúster de demostració més bàsic (les dades es desasten a ./data/pd i ./data/tikv)
./up.js

# O bé inicia l'entorn de desenvolupament local amb un sol clic, amb els consol de pgAdmin i phpMyAdmin d'accés sense contrasenya (s'adapta automàticament a la llengua del sistema)
./dev.js
```

Si no es pot accedir a GitHub, es pot clonar mitjançant l'adreça d'AtomGit: `https://atomgit.com/anydb/docker.git`. Per obtenir més informació sobre els directoris i les opcions, consulteu el [repositori de desplegament de contenidors](https://github.com/anydb-run/docker).

## Selecció d'imatges i estratègia de construcció

- La base d'execució utilitza la variant no privilegiada de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), que només conserva les biblioteques dinàmiques mínimes d'execució i els certificats, elimina l'intèrpret d'ordres i el gestor de paquets i, alhora, manté la capacitat de carregar externament extensions
- En temps de compilació s'activen l'optimització completa de vinculació, la unitat de compilació única, l'estratègia d'interrupció directa d'excepcions i el retall de símbols; després de generar executables de doble arquitectura mitjançant compilació creuada a l'amfitrió, s'incorporen directament a la imatge base
- Pel que fa a la línia base d'instruccions del processador, les plataformes d'escriptori i servidor requereixen suport per al conjunt d'instruccions AVX2 i AES, mentre que les plataformes embebudes i de servidors d'alta densitat requereixen suport per a les instruccions d'xifratge estès i vectorials

## Compilació i publicació a la xarxa pública

### Requisits de l'entorn

- El temps d'execució de Bun necessari per executar el script de publicació
- La cadena d'eines configura el compilador Rust nocturn de la versió especificada juntament amb els components de codi font de la biblioteca estàndard
- Zig i l'empaquetador de construcció per a la compilació creuada entre arquitectures
- Un entorn de motor de contenidors on s'hagi completat prèviament l'autenticació d'entrada al repositori d'imatges públic destí

### Procés de publicació en un sol pas

Un cop dins del directori de paquetatge de la imatge, podeu executar, segons les necessitats, una vista prèvia, un desplegament públic oficial, només l'actualització de la pàgina de descripció o una comprovació local d'una única arquitectura:

```bash
cd anydb/docker/anydb

# Vista prèvia del context detectat, el nom del repositori, el número de versió i la seqüència de comandes a executar
./dist.js --dry-run

# Compila creuadament productes per a dues arquitectures, crea una imatge amb manifest mixt, desplega-la en un repositori públic i sincronitza la pàgina de descripció en anglès
./dist.js

# Només sincronitza la pàgina de descripció en anglès del repositori amb Docker Hub, sense activar la compilació ni el desplegament de la imatge
./dist.js --readme-only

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
- `--readme`: especifica explícitament la ruta del document que s'utilitzarà per actualitzar la pàgina de descripció del repositori de Docker Hub (per defecte, es prioritza el document arrel del repositori de desplegament i, quan superi el límit, es torna al document d'origen integrat exclusivament en anglès)
- `--readme-only`: només sincronitza i actualitza la pàgina de descripció del repositori de Docker Hub; omet la compilació i el desplegament de la imatge
- `--no-readme`: després de desplegar la imatge, omet la sincronització de la pàgina de descripció del repositori de Docker Hub
- `--dry-run`: només imprimeix els resultats de l'interpretació i el pla d'ordres, sense desencadenar cap compilació real ni enviament d'imatge

### Construcció de codi font multietape independent

En entorns d'integració contínua sense compiladors creuats preinstal·lats, podeu executar des de l'arrel de l'espai de treball principal del codi un fitxer de descripció estàndard de múltiples fases per completar el paquetatge i el desplegament:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
