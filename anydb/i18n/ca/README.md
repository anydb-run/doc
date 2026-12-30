<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Fesiona la base de dades distribuïda AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

A l'era de la intel·ligència artificial, els principals usuaris de les bases de dades passen dels humans als agents intel·ligents.

Amb una conversa, una tasca o la generació d'una aplicació, la base de dades es crea en qualsevol moment i lloc i continua creixent.

Aquest nou model de base de dades infinita trenca directament l'arquitectura tradicional de bases de dades:

- Una quantitat ingent de microbases de dades que no es poden suportar:

  Les bases de dades tradicionals assignen processos, memòria compartida i pools de connexions per instància, i fins i tot en repòs ocupen una gran quantitat de memòria.

  Davant una quantitat infinita de microbases de dades que es creen en qualsevol moment i que romanen inactives durant llargs períodes, el maquinari queda desbordat i només es pot mirar impotent.

- Complexitat operativa elevada:

  A mesura que els costos de desenvolupament baixen, «crear un lloc web amb una sola frase» s'ha convertit en la norma.

  Preparar l'entorn i configurar les claus per als agents intel·ligents s'està convertint en un nou cost operatiu.

  Bases de dades, emmagatzematge d'objectes, dominis, certificats, correu electrònic, tasques programades… i moltes coses més.

  Quan diversos serveis funcionen cadascun pel seu compte, el cost de manteniment és elevat.

- Escalabilitat limitada:

  Les solucions representades per [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), basades en SQLite i emmagatzematge d'objectes, tot i tenir un inici lleuger, tenen un límit de capacitat de només 10 GB per base de dades, i les escriptures també estan subjectes a un coll de botella en un sol punt.

  Quan el trànsit i les dades d'una aplicació creada de manera espontània augmenten bruscament, aviat topa amb els límits arquitectònics de capacitat i rendiment.

Una nova era necessita una nova arquitectura.

AnyDB neix precisament per a això: construït des de zero amb Rust, ofereix una base completa pensada per a l'era de la intel·ligència artificial i capaç de suportar bases de dades infinites.

AnyDB = emmagatzematge d'objectes + base de dades + entorn d'execució de funcions sense servidor + tasques programades + servidor de correu electrònic + sol·licitud automatitzada de certificats + resolució de dominis + …

## Avantatges de l'arquitectura

### Suport per a bases de dades i taules infinites

En les bases de dades tradicionals, cada vegada que es crea una base de dades o una taula cal generar un directori nou i diversos fitxers físics al sistema de fitxers, a més de duplicar els directoris del sistema; això ocupa diversos megabytes de disc, una quantitat considerable de memòria i nombrosos descriptors de fitxers. Arribar a crear-ne desenes de milers acaba col·lapsant el node.

En AnyDB, cada organització, base de dades i taula només són prefixos lleugers numerats dins d'un espai de claus unificat: no es creen fitxers físics ni s'assignen processos independents o pools de memòria fixos.

Crear una organització o una base de dades buida només afegeix uns 1 KB de metadades al disc; crear una taula buida només n'afegeix uns quants centenars de bytes.

Les dades i les metadades es carreguen segons calgui i es retiren automàticament quan no s'utilitzen: encara que al clúster hi hagin milions de bases de dades i taules creades per agents intel·ligents i inactives durant llargs períodes, quan no hi ha cap sol·licitud el consum de memòria és pràcticament nul i, quan n'hi ha, la resposta és immediata.

### Una única base cobreix tota la pila i redueix els costos operatius

Una única imatge integra totes les capacitats necessàries per al backend d'un lloc web complet i només cal activar-les segons calgui:

- Base de dades relacional distribuïda (compatible amb PostgreSQL i amb cerca vectorial i a text complet integrades)
- Lectura i escriptura de clau-valor a Valkey, scripts Lua i rèpliques de només lectura (activació sota demanda)
- Emmagatzematge d'objectes compatible amb S3
- Entorn d'execució de funcions sense servidor
- Tasques programades distribuïdes
- Servidor de correu electrònic
- Sol·licitud automatitzada de certificats
- Resolució autoritzativa de dominis

Ja no cal configurar claus repetidament entre desenes de serveis externs del núvol; per a cada organització es poden gestionar de manera unificada les autoritzacions, els límits i la recuperació amb un sol clic.

Integrar l'entorn d'execució de funcions sense servidor, el motor de base de dades i l'emmagatzematge d'objectes en un mateix procés també elimina directament els costos de comunicació entre serveis i aporta una millora de rendiment considerable:

- Elimina els costos de múltiples salts de xarxa i passarel·les:

  En una arquitectura tradicional al núvol, quan una funció consulta una base de dades ha de passar per la xarxa, el protocol TLS i un proxy de pool de connexions (normalment entre 1 i 5 mil·lisegons dins del mateix centre de dades, i fins a 10-30 mil·lisegons entre regions o a través d'una passarel·la HTTP); quan una funció o una base de dades llegeix o escriu objectes al núvol, també ha de passar per HTTPS, autenticació mitjançant signats i reenviament per una passarel·la (entre 10 i 50 mil·lisegons per operació, amb cues llargues que sovint arriben als 50-150 mil·lisegons).

  Si una única sol·licitud de negoci inclou només unes quantes consultes a la base de dades i una o dues operacions de lectura o escriptura de fitxers, només els viatges d'anada i tornada entre serveis ja poden consumir entre desenes i centenars de mil·lisegons.

- La connexió directa dins del mateix procés accelera significativament tota la cadena:

  AnyDB integra en un únic procés l'entorn d'execució de funcions `workerd` incorporat, el motor de base de dades i l'emmagatzematge d'objectes, i comparteix el mateix bucle d'esdeveniments `hio`. Quan una funció accedeix a la base de dades, a l'emmagatzematge d'objectes o als desencadenadors d'esdeveniments del mateix node, ho fa directament per canals interns, sense HTTP, sense protocols d'encriptació addicionals ni reenviament per passarel·les externes.

  Dins del mateix node, una consulta a la base de dades o una operació de lectura/escriptura d'objectes es redueix a entre 0,1 i 0,5 mil·lisegons; fins i tot quan es comunica amb un altre node del clúster mitjançant connexions QUIC internes, només triga entre 0,5 i 2 mil·lisegons.

  En comparació amb les arquitectures tradicionals que combinen múltiples serveis, la latència de cada comunicació d'emmagatzematge i consulta es pot reduir entre 10 i 50 vegades. Per a interfícies típiques i tasques d'agents intel·ligents que consulten successivament la base de dades, llegeixen o escriuen fitxers i desencadenen crides de tornada dins d'una mateixa sol·licitud, la velocitat de resposta de cap a cap sol millorar entre 5 i 20 vegades, i les cues llargues en condicions d'alta concurrència també es redueixen considerablement.

### Reducció considerable dels costos d'emmagatzematge

- Emmagatzematge d'objectes: codi d'eliminació d'errors més compressió transparent per capes

  En comparació amb les tres còpies tradicionals, que ocupen tres vegades l'espai de disc, el codi d'eliminació d'errors només necessita 1,5 vegades l'espai (en clústers petits, amb configuracions `2+1` o `4+2`) o fins i tot 1,25 vegades (en clústers grans, amb `8+2` o `16+4`). Només amb aquesta redundància ja s'estalvia entre un 50% i més d'un 58% d'espai.

  Si a més s'afegeix la compressió transparent per capes `mzstd` i LZ4, implementada íntegrament en Rust, normalment es pot estalviar entre un 50% i un 75% addicionals en objectes de registre, JSON i text (els fitxers d'àudio i vídeo, així com les imatges ja comprimits, es deixen intactes automàticament per no malgastar recursos de càlcul).

- Base de dades relacional: reducció dràstica dels costos respecte de les tres còpies tradicionals de PostgreSQL

  Una instància PostgreSQL tradicional d'alta disponibilitat sol implementar-se amb un node primari, dos secundaris i tres còpies; tant les dades de les taules com els índexs i els registres s'han d'emmagatzemar íntegrament en tres còpies.

  A més, PostgreSQL només activa per defecte la compressió de valors individuals (TOAST, mitjançant `pglz` o `lz4`) per a camps grans de més de 2 KB; en les taules habituals de negoci, amb moltes files petites, textos curts i pàgines d'índex, pràcticament no s'aplica cap compressió.

  AnyDB comprimeix les taules i els índexs per capes en blocs de dades complets (LZ4 per a la capa càlida i `mzstd`, amb una taxa de compressió superior i suport per a diccionaris compartits, per a les capes tèbia i freda), i després els escriu al disc mitjançant codi d'eliminació d'errors (1,5 o 1,25 vegades l'espai original); en segon pla, només cal dur a terme una única fusió.

  Gràcies a la combinació de la taxa de compressió i el codi d'eliminació d'errors, encara que la càrrega de treball estigui dominada per text (i PostgreSQL ja hagi aplicat la compressió TOAST), l'ocupació total de disc sol ser només entre una tercera i una cinquena part de la de les tres còpies tradicionals. Si predomina el contingut habitual de files petites i múltiples índexs, fins i tot es pot reduir entre una cinquena i una desena part.

### Superació del límit d'una sola base de dades i escalat horitzontal fluid

- Començament molt lleuger i escalat sense migrar bases de dades:

  La capa inferior d'AnyDB està concebuda de manera nativa al voltant d'un emmagatzematge distribuït fragmentat.

  Les microbases creades fàcilment s'expandeixen automàticament entre fragments i nodes quan el trànsit augmenta bruscament, sense necessitat d'aturar el sistema per dividir-les ni de migrar-les entre motors.

- Capa de càlcul sense estat:

  Totes les dades persistents queden concentrades a la capa d'emmagatzematge d'objectes; els nodes de càlcul només conserven localment memòria cau d'acceleració que es pot descartar en qualsevol moment.

  Els nodes de càlcul es poden augmentar o reduir en qualsevol moment segons el trànsit. Encara que algun node falli inesperadament, no cal recuperar-ne el disc local: quan expiri el lloguer (15 segons per defecte, tot i que es pot configurar), els altres nodes se'n faran càrrec automàticament i no es perdrà cap transacció ja confirmada.

- Ampliació en calent:

  Tant els nodes d'emmagatzematge com els pools d'emmagatzematge es poden ampliar en línia en tot moment, sense necessitat d'aturar el servei, migrar bases de dades ni reconstruir les dades existents.

  Per exemple, si en la fase inicial s'ha creat un pool d'emmagatzematge `2+1` amb 3 màquines, a mesura que creixen les dades es poden afegir màquines noves i muntar directament un nou pool amb una proporció més eficient, com ara `8+2`. Només cal augmentar el pes del nou pool perquè les dades noves s'hi redirigeixin automàticament.

  Quan cal retirar una màquina antiga, només cal reduir a 0 el pes del pool antic. El sistema de segon pla traslladarà automàticament les dades antigues al nou pool a una velocitat controlada i cedirà recursos a les operacions de lectura i escriptura en línia; un cop buidat, el pool antic es podrà retirar de manera segura.

- Desacoblament entre la fusió en segon pla i les consultes en línia:

  La fusió de dades i la recollida de residus, que consumeixen molt de disc, es poden executar de manera asincrònica en màquines independents i de baix cost, sense competir pels recursos de càlcul ni per l'amplada de banda del disc de les consultes en línia, cosa que manté estable la latència en condicions d'alta concurrència.

### Entorn d'execució intern propi i hibernació de connexions

- Entorn d'execució i biblioteca de xarxa asíncrons desenvolupats internament:

  La capa inferior es basa en [hio](https://atomgit.com/anydb/hio), desenvolupat internament, i cobreix completament la planificació asíncrona, l'E/S de fitxers i les piles de xarxa TCP, UDP, TLS, HTTP i QUIC. A Linux activa per defecte `io_uring` i és compatible automàticament amb `epoll`.

  S'utilitza una arquitectura d'un únic fil per nucli, amb els fils de treball vinculats un a un als nuclis de la CPU. Cada nucli disposa del seu propi bucle d'esdeveniments i del seu propi pool de memòria, cosa que elimina la competència per bloquejos entre nuclis i els canvis de context a les rutes crítiques.

  En una comparativa amb 103 proves de referència en 11 màquines reals de diferents plataformes, ofereix una acceleració mitjana de ×1,4 respecte dels temps d'execució asíncrons de Rust més habituals.

- Un gran nombre de connexions inactives gairebé no ocupa memòria:

  En proves reals a Linux, 20.000 connexions TCP inactives només ocupen 311,2 KiB de memòria heap, és a dir, 15 bytes per connexió.

  Tan bon punt una connexió queda inactiva, el sistema allibera la seva memòria cau de lectura i escriptura i el seu context d'execució, i només conserva un marcador minúscul que escolta el port, sense continuar consumint memòria innecessàriament.

  Si una connexió roman inactiva durant molt de temps, l'estat de la sessió es comprimeix i s'agrupa encara més; la memòria física alliberada s'organitza periòdicament i es retorna al sistema operatiu.

  Tan bon punt el client envia una nova sol·licitud, el sistema reactiva la connexió i restaura immediatament l'estat anterior, sense que l'aplicació noti res.

## Prova ràpida

Arrenqueu amb una sola ordre de Docker una instància d'un únic node amb volum persistent (substituïu la contrasenya per la vostra):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Per a més informació sobre el desenvolupament local, les comprovacions d'estat i l'orquestració amb Compose, consulteu [Entorn de desenvolupament](./deploy/dev.md); per a la instal·lació de binaris en màquines físiques en producció i la creació de clústers d'alta disponibilitat, consulteu [Clúster en línia](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` només s'utilitza per establir la contrasenya predeterminada de PostgreSQL; si cal inicialitzar simultàniament les claus d'accés a l'emmagatzematge d'objectes S3, consulteu [Inicialització i gestió de credencials](./deploy/init.md).

## Navegació de la documentació

- [Visió general de l'arquitectura](./arch/overview.md): posicionament per capes de tota la pila, govern multiquilini i mecanismes d'integració intra-procés entre les capes.
- [Capa d'emmagatzematge d'objectes](./arch/storage.md): compatibilitat amb el protocol S3, codi d'eliminació, compressió jeràrquica, ampliació en calent, encaminament per consens i escriptura directa en disc nu.
- [Capa de base de dades relacional](./arch/db.md): compatibilitat amb PostgreSQL, motor clau-valor per a emmagatzematge orientat a objectes, memòria cau de dos nivells, computació sense estat i transaccions distribuïdes.
- [Entorn d'execució de funcions i serveis d'extensió](./arch/runtime.md): entorn d'execució de funcions `workerd` integrat, tasques programades distribuïdes, correu electrònic, certificats i resolució de noms de domini.
- [Entorn de desenvolupament](./deploy/dev.md): inici ràpid d'un sol node amb Docker, verificació de la persistència, gestió multiorganitzativa i orquestració amb Compose.
- [Clúster en producció](./deploy/cluster.md): paquets d'instal·lació binaris per a Linux i desplegament amb systemd, alta disponibilitat de tres nodes i clúster amb separació d'emmagatzematge i computació.
- [Inicialització i gestió de credencials](./deploy/init.md): contrasenya per a un sol node, inicialització de tots els motors (PostgreSQL i claus S3) i recuperació de l'administrador arrel.
- [Divisió de funcions del pla de control i tokens](./deploy/control.md): divisió de funcions entre la base de dades i la interfície HTTP, autorització de rols natius i model unificat de tokens.
- [Provisionament i permisos de PostgreSQL](./pg/provision.md): gestió multiorganitzativa i multi-base de dades, autorització de rols i extensions integrades.
- [Provisionament i autorització de Valkey](./valkey/provision.md), incloent-hi [connexió i operacions de lectura i escriptura](./valkey/usage.md), [execució de scripts Lua](./valkey/lua.md), [rèpliques de només lectura](./valkey/replica.md) i [consultes de consum](./valkey/metering.md).
- [Provisionament i desplegament de l'emmagatzematge d'objectes](./storage/provision.md): pools d'emmagatzematge, claus d'accés, connexió de clients i ampliació en línia.
- [Provisionament i desplegament de l'entorn d'execució de funcions](./fn/provision.md): publicació de funcions, invocació de desencadenadors i vinculació intra-procés.
- [Referència de fitxers de configuració](./deploy/config.md): descripció completa de `node.nt`, dels fitxers `.nt` de cada rol opcional i de les variables d'entorn.
- [Resolució de noms de domini](./dns/provision.md): zones i registres autoritatius, i generació dinàmica de registres de correu electrònic.
- [Automatització de certificats](./cert/provision.md): emissió i renovació automàtiques mitjançant ACME, càrrega en calent i distribució a múltiples extrems.
- [Servei de correu electrònic](./mail/provision.md): activació de dominis de correu, DKIM, reenviament de rutes i comptes d'enviament.

## Compilació des del codi font

Si cal reduir la mida dels binaris segons el rol o participar en el desenvolupament del nucli, podeu clonar directament el repositori de codi obert `anydb` per compilar-lo (instal·leu prèviament la cadena d'eines de Rust i [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Obté una versió fixada de workerd independent (necessària per resoldre les dependències de l'espai de treball de l'aplicació)
./sync.js

# Compila el servidor (anydbd) i l'eina de línia d'ordres (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La compilació predeterminada inclou PostgreSQL, S3, emmagatzematge d'objectes, clau-valor distribuït, consens, tasques programades, resolució de noms de domini i capacitats de correu electrònic, i no cal instal·lar Bazel. Si també voleu incloure l'entorn d'execució de funcions sense servidor (`workerd`), instal·leu Bazel i activeu el tret `worker_workerd`.

Exemples de compilació independent per combinació de rols:

```sh
# Només compileu la base d'emmagatzematge (objectes, claus-vals, consens i compactació)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Només compileu les portes de PostgreSQL i S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Si voleu participar en el desenvolupament i executar el conjunt de proves, executeu `./init.sh` per instal·lar els scripts compartits de desenvolupament i, a continuació, `./test.sh`; abans de compilar, també podeu utilitzar `./sync.js --dry-run` per comprovar prèviament el directori de l'espai de treball. Per obtenir més informació sobre la validació de l'espai de treball, les proves per mòduls i la compilació fora de línia, consulteu [Compilació i proves amb un únic repositori](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositoris relacionats i lectures complementàries

- [Imatges oficials de Docker Hub](https://hub.docker.com/r/anydb/anydb): imatges preconstruïdes per a les arquitectures Linux AMD64 i ARM64.
- [Orquestració de contenidors i entorn de desenvolupament amb un sol clic](https://github.com/anydb-run/docker): orquestració de desenvolupament amb una o dues bases de dades, entorn comparatiu amb PostgreSQL natiu i consola web.
- [Paquet de proves de compatibilitat](https://atomgit.com/anydb/compat): validació de compatibilitat de cap a cap per a controladors reals i aplicacions de codi obert.
- [Espai de treball d'avaluació de rendiment](https://atomgit.com/anydb/bench): proves de referència amb càrregues mixtes de YCSB, TPC-H i emmagatzematge d'objectes.
