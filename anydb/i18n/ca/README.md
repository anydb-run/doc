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

  Davant d'una quantitat infinita de microbases de dades que es creen en qualsevol moment i romanen inactives durant llargs períodes, ni el maquinari ni les factures no donen l'abast.

- Complexitat operativa elevada:

  A mesura que els costos de desenvolupament baixen, «crear un lloc web amb una sola frase» s'ha convertit en la norma.

  Preparar l'entorn i configurar les claus per als agents intel·ligents s'està convertint en un nou cost operatiu.

  Bases de dades, emmagatzematge d'objectes, dominis, certificats, correu electrònic, tasques programades… i moltes coses més.

  Quan diversos serveis funcionen cadascun pel seu compte, el cost de manteniment és elevat.

- Escalabilitat limitada:

  Les solucions representades per [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), basades en SQLite i emmagatzematge d'objectes, tot i tenir un inici lleuger, tenen un límit de capacitat de només 10 GB per base de dades, i les escriptures també estan subjectes a un coll de botella en un sol punt.

  Quan el trànsit i les dades d'una aplicació creada de manera espontània augmenten bruscament, aviat topa amb els límits arquitectònics de capacitat i rendiment.

Una nova era necessita una nova arquitectura.

AnyDB neix per a això, construïda des de zero amb Rust.

## Arquitectura tècnica

AnyDB = emmagatzematge d'objectes + base de dades + entorn d'execució de funcions sense servidor + tasques programades + servidor de correu electrònic + sol·licitud automatitzada de certificats + resolució de dominis + …

### Capa d'emmagatzematge d'objectes

La capa d'emmagatzematge d'objectes constitueix la base de persistència de tot el sistema. Adopta un disseny de nodes entre iguals, permet establir consens sense dependre de serveis externs i emmagatzema les dades mitjançant codis d'eliminació i compressió transparent per capes; a més, admet l'expansió en línia sense aturar el servei.

#### Compatibilitat amb el protocol S3

- Interfície estàndard llesta per utilitzar:

  Ofereix compatibilitat nativa amb el protocol S3, inclosa l'autenticació mitjançant signatures, la càrrega per fragments, el control de versions, el xiframent al servidor, les polítiques d'accés, la configuració CORS i la neteja automàtica per expiració del cicle de vida.

  Els clients i les eines S3 existents per a diversos llenguatges es poden connectar directament sense cap modificació.

- Optimització integrada per a objectes grans i petits:

  Abans d'escriure'ls, els objectes petits s'empaqueten i es fusionen automàticament per evitar que una gran quantitat de fitxers petits saturi els índexs; els objectes grans es llegeixen i s'escriuen en flux, sense carregar el fitxer sencer a la memòria.

  Els metadades dels galleders i dels objectes reutilitzen la capa distribuïda de clau-valor, mentre que els blocs de dades reals es guarden directament a la capa d'emmagatzematge d'objectes.

#### Emmagatzematge amb codis d'eliminació

- Configuració flexible segons la mida del clúster:

  El codi d'eliminació divideix una unitat de dades en `K` blocs de dades i calcula `M` blocs de comprovació, de manera que es generen un total de `K+M` fragments que s'emmagatzemen distribuïts en diferents nodes o discos.

  Independentment que es corrompin blocs de dades o de comprovació, mentre no es corrompin simultàniament més de `M` unitats, qualsevol combinació de `K` fragments restants permet reconstruir completament les dades originals.

  Per exemple, en una configuració `2+1` amb un total de 3 unitats, si se'n corromp qualsevol 1, les 2 restants permeten restaurar les dades; en una configuració `4+2` amb un total de 6 unitats, encara que se'n corrompin simultàniament 2, es poden restaurar completament.

  Per defecte, l'escriptura en una sola màquina és directa (`1+0`), sense cap redundància addicional.

  Com més nodes tingui el clúster, més blocs de dades poden repartir els blocs de comprovació, i més baix és el cost per unitat d'emmagatzematge útil.

  Un clúster petit de 3 nodes es pot configurar com a `2+1` i només necessita 1,5 vegades l'espai, un 50 % menys de disc que tres còpies; amb 6 o més discos es pot configurar com a `4+2` i, amb el mateix espai d'1,5 vegades, tolera simultàniament la fallida de dos discos; en clústers grans de 10 o més discos es poden configurar com a `8+2` o `16+4`, només amb 1,25 vegades l'espai, cosa que suposa un estalvi de més del 58 % de disc respecte de tres còpies.

- Omissió de discs lents i lectura concurrent:

  El sistema supervisa en temps real l'estat de salut de cada disc i omet automàticament els discs lents o defectuosos.

  Durant la lectura, diversos discs recuperen les dades de manera concurrent; tan bon punt es reuneixen `K` fragments, es recomponen immediatament les dades completes, de manera que cap disc lent no allarga la resposta global.

- Autoreparació en segon pla i prioritat automàtica:

  El sistema realitza inspeccions periòdiques en segon pla i repara els fragments de dades malmesos o absents.

  Quan detecta que hi ha molta activitat de lectura i escriptura en línia, redueix automàticament la velocitat de les tasques d'autoreparació per no competir per l'amplada de banda del servei.

#### Compressió transparent per capes

- Compressió per nivells càlid i fred:

  La capa inferior integra `mzstd` (Zstandard) i LZ4, implementats íntegrament en Rust.

  Les dades càlides utilitzen una compressió ultrarràpida per preservar la latència, mentre que les dades tèbies i fredes fan servir `mzstd` amb una alta ràtio de compressió i admeten diccionaris compartits; per a dades habituals com registres de bases de dades, JSON, registres i text, sol permetre estalviar entre un 50 % i un 75 % addicionals d'espai.

- Omissió automàtica de dades incompressibles:

  Identifica automàticament formats ja comprimits com JPEG, PNG, WebP, MP4 i GZIP, així com dades xifrades d'alta entropia, i les escriu directament sense modificar-les per no malgastar CPU; quan el benefici de la compressió és mínim, també conserva automàticament les dades originals.

- Reducció acumulada de costos:

  En combinar codis d'eliminació i compressió transparent, l'ocupació de disc per a text habitual i dades estructurades es redueix normalment a entre una quarta i una vuitena part respecte de la solució tradicional de tres còpies sense comprimir.

#### Expansió en línia sense aturar el servei i retirada ordenada

- Actualització en línia de pools nous (per exemple, de `2+1` a `8+2`):

  Els blocs `K+M` del pool d'emmagatzematge existent queden bloquejats al disc, de manera que l'expansió no requereix eliminar els discos antics ni recalcular les dades.

  Quan el clúster s'amplia des d'una escala petita, només cal agrupar les màquines noves en un pool nou amb una proporció que estalviï més espai (com ara `8+2`). Un cop el sistema comprova que tots els nodes nous estan en línia, que el nombre de discos coincideix i que no hi ha conflictes d'adreces, els posa en línia de manera atòmica, sense interrompre el servei en cap moment.

  Cada node supervisa contínuament en segon pla els canvis en la topologia del clúster i actualitza automàticament les connexions quan s'afegeixen o s'eliminen nodes, o quan se'n canvia l'adreça, sense necessitat de reiniciar el servei.

- Dirigiment de noves dades segons el pes:

  Cada pool pot ajustar de manera independent el seu pes d'escriptura. Quan es posa en línia un pool nou, n'augmentar el pes fa que les dades noves s'enviïn automàticament al pool nou, que estalvia més espai, mentre que les dades antigues romanen al pool original i es poden llegir amb normalitat.

- Descàrrega limitada i retirada segura dels pools antics:

  Quan cal retirar un pool antic `2+1` o eliminar màquines antigues, es fixa el pes del pool antic en 0 perquè entri en estat de descàrrega.

  El sistema trasllada les dades antigues al pool nou a una velocitat limitada, admet la represa de transferències interrompudes i la verificació del contingut, i elimina les dades antigues després de canviar els índexs; si hi ha escriptures concurrents, les evita automàticament, de manera que un cop finalitzada la descàrrega es pot retirar de manera segura el pool antic o reaprofitar les màquines antigues.

#### Protocol de consens i encaminament consistent

- Consens amb testimonis QuePaxa:

  Basat en [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), desenvolupat internament, gestiona els membres del clúster, la pertinença dels fragments i el canvi entre primari i secundari, sense dependre d'un clúster de metadades independent.

  En condicions normals, una sola ronda d'anada i tornada per xarxa és prou per confirmar un compromís; en cas d'instabilitat de xarxa o fallida de nodes, el sistema convergex automàticament per evitar divisions del clúster.

- Encaminament consistent amb MementoHash:

  Basat en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), distribueix els fragments uniformement entre els nodes, sense necessitat de mantenir un anell complex de nodes virtuals.

  Quan s'afegeixen o es retiren nodes, només es migra la petita part de dades afectada, cosa que evita haver de traslladar grans volums de dades per tota la xarxa durant l'expansió.

#### Directori local i escriptura directa en discos nus de Linux

Per al desenvolupament i els desplegaments lleugers, es poden llegir i escriure directament fitxers en un directori local, sense cap configuració prèvia.

Els clústers de producció de Linux poden prendre el control directament de discos durs nus, evitant el sistema de fitxers per reduir la sobrecàrrega addicional.

### Capa de base de dades relacional

Sobre la capa d'emmagatzematge d'objectes, es construeix una base de dades relacional distribuïda compatible de manera nativa amb PostgreSQL, que combina un perfil lleuger en una sola màquina amb capacitat d'escalabilitat horitzontal.

#### Compatibilitat amb PostgreSQL

- Compatibilitat nativa amb el protocol i l'ecosistema:

  Compatibilitat directa amb el protocol de línia de PostgreSQL; es pot connectar sense problemes mitjançant `psql` i els controladors existents de cada llenguatge, sense necessitat de reescriure el codi d'aplicació.

  Admet transaccions completes, optimització de consultes, modificació en línia d'estructures de taula i replicació lògica; a més de funcionar com a base de dades principal independent, també es pot subscriure a un flux de replicació lògica de PostgreSQL existent per a còpies de seguretat, distribució de càrrega de lectura només o migracions suaus.

- Complements integrats i llestos per utilitzar:

  Hem reescrit en Rust els següents complements habituals de PostgreSQL i els hem integrat directament al motor, de manera que no cal instal·lar cap biblioteca dinàmica externa; n'hi ha prou d'executar `CREATE EXTENSION` per activar-los:

  - [pgvector](https://github.com/pgvector/pgvector): emmagatzematge de vectors i cerca de similitud, destinat a la memòria dels agents intel·ligents i a la cerca semàntica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tasques programades integrades a la base de dades, que executen SQL periòdicament mitjançant la sintaxi estàndard de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidència difusa de text i cerca de similitud basades en trigrames.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funcions habituals de criptografia, com ara hash, xifratge i resums de contrasenyes.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genera UUID únics a escala mundial en diversos formats estàndard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipus de cadena que ignora la caixa, utilitzat habitualment per a adreces electròniques i noms d'usuari.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): elimina els signes diacrítics dels caràcters en diversos idiomes per facilitar una cerca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): calcula la distància d'edició i la similitud fonètica entre cadenes.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): emmagatzema conjunts lleugers de parelles clau-valor dins d'una única columna.

  A més, el motor admet de manera nativa la cerca a text complet en xinès i en diversos idiomes, i també proporciona una capa de compatibilitat per a extensions natives en C, de manera que es poden carregar complements externs de PostgreSQL segons les necessitats.

#### Motor clau-valor construït sobre emmagatzematge d'objectes

- Motor distribuït orientat a l'emmagatzematge d'objectes (vegeu [SlateDB](https://github.com/slatedb/slatedb)):

  Les bases de dades tradicionals escriuen directament les taules i els índexs en un conjunt de fitxers locals, cosa que queda limitada per la capacitat d'una sola màquina i pel nombre de descriptors de fitxers.

  AnyDB, inspirant-se en l'enfocament de [SlateDB](https://github.com/slatedb/slatedb), construeix directament un motor LSM distribuït sobre la capa d'emmagatzematge d'objectes: les escriptures es registren primer en un log de pre-escriptura i, un cop les dades es descarreguen al disc, generen fitxers de dades ordenats immutables i un inventari de versions, que queden emmagatzemats íntegrament a la capa d'emmagatzematge d'objectes.

  En comparació amb les bases de dades distribuïdes tradicionals amb tres còpies (que emmagatzemen tres còpies de les dades i les fusionen repetidament per cadascuna), l'emmagatzematge directe a la capa d'objectes hereta de manera natural els avantatges del codi d'eliminació d'errors i de la compressió transparent: redueix en més de la meitat l'espai ocupat al disc i elimina el desaprofitament addicional d'escriptura i de recursos computacionals causat per la fusió repetida de múltiples còpies.

  La fusió de fitxers de dades i la recollida de residus en segon pla només s'han d'executar una vegada; a més, es poden delegar al procés independent `anydb-compactd`, desplegat en màquines econòmiques, perquè les completi de manera asíncrona sense monopolitzar la CPU ni l'amplada de banda del disc de les consultes en línia.

- Fusió de l'emmagatzematge d'objectes i el motor de base de dades per eliminar la sobrecàrrega de les crides remotes:

  Les solucions habituals del mercat que combinen una base de dades amb un servei d'emmagatzematge d'objectes al núvol han de recórrer a crides HTTPS a un servei S3 extern cada vegada que es descarrega un log o es recupera dada freda. Aquestes crides passen per la resolució DNS, el protocol d'acoblament xifrat, l'autenticació mitjançant signatures i el reenviament per una passarel·la; una sola sol·licitud sol trigar entre 10 i 50 mil·lisegons, i els valors extrems poden superar els 50-150 mil·lisegons. Les escriptures d'alta freqüència també generen costos considerables per les crides a la interfície.

  AnyDB integra l'emmagatzematge d'objectes i el motor de base de dades en un únic sistema, eliminant completament la cadena de la passarel·la S3 externa:

  En una sola màquina o en un node que combina càlcul i emmagatzematge, el motor de la base de dades crida directament la capa d'emmagatzematge d'objectes dins del mateix procés, sense cap sobrecàrrega de serialització de xarxa i utilitzant directament operacions de lectura i escriptura NVMe locals; una sola ida i tornada es mou en l'ordre de 0,1 a 0,5 mil·lisegons.

  En un clúster de múltiples nodes, fins i tot quan es llegeix o s'escriu entre màquines, els nodes es comuniquen directament mitjançant connexions binàries llargues i lleugeres basades en QUIC (a la xarxa interna es transmeten directament sense xifratge per defecte, amb verificació CRC32C; a través d'Internet es pot activar opcionalment autenticació i xifratge TLS bidireccional). En una xarxa local, una ida i tornada sol durar entre 0,5 i 2 mil·lisegons.

  Segons una estimació global, en comparació amb una arquitectura que connecta externament un servei d'emmagatzematge d'objectes al núvol, AnyDB pot reduir habitualment entre 10 i 50 vegades la latència en els dos camins principals —la sincronització i descàrrega dels logs de transacció i la recuperació de dades fredes per a consultes—, passant de desenes de mil·lisegons a menys d'un mil·lisegon o a entre 1 i 2 mil·lisegons; alhora, elimina completament els costos basats en el nombre de sol·licituds de l'emmagatzematge d'objectes extern.

  En proves reals amb YCSB en una màquina de 8 nuclis, la latència mediana de les consultes puntuals SQL de cap a cap és d'aproximadament 0,13 mil·lisegons, mentre que en una càrrega mixta de lectura i escriptura és d'aproximadament 0,86 mil·lisegons; la resposta general s'aproxima al nivell d'una base de dades local.

#### Memòria cau híbrida de dos nivells i lectura freda sota demanda

- Memòria cau híbrida de dos nivells, amb memòria i disc local (vegeu [foyer](https://github.com/foyer-rs/foyer)):

  Per combinar el baix cost i la capacitat pràcticament il·limitada de l'emmagatzematge d'objectes amb la baixa latència d'una base de dades local, el motor implementa, inspirant-se en [foyer](https://github.com/foyer-rs/foyer), una memòria cau híbrida de dos nivells sense bloquejos per a cada nucli.

  El primer nivell utilitza una memòria cau `S3-FIFO` a la memòria, mentre que el segon nivell utilitza una memòria cau local en un disc NVMe; un filtre de freqüència permet que només els blocs de dades calents accedits repetidament arribin al disc, evitant que escanejos ocasionals de taules grans buidin la memòria cau calenta.

  Les sol·licituds simultànies per recuperar el mateix bloc de dades també es fusionen i es dedupliquen automàticament, evitant que la pèrdua de validesa d'un bloc calent desencadeni un col·lapse de la memòria cau.

- Lectura freda granular sota demanda:

  Quan una consulta freda no troba dades a la memòria cau, no cal descarregar el fitxer de dades complet.

  Les consultes puntuals recuperen amb precisió només el bloc de dades de 16 KB per defecte (ajustable entre 4 KB i 64 KB); quan es llegeix per primera vegada el final d'un fitxer fred, l'índex i els filtres es recuperen conjuntament en una única operació de 64 KB.

  L'escaneig per rang fusiona automàticament els blocs adjacents en lectures contigües de fins a 1 MB, equilibrant la latència d'arrencada en fred i el rendiment seqüencial.

#### Càlcul sense estat i garantia de persistència

- La capa de càlcul no conserva estat i es pot ampliar o reduir en qualsevol moment, sense càrrega en cas d'avaria:

  La passarel·la SQL encarregada de les connexions i l'execució de consultes és totalment sense estat; no emmagatzema localment cap dada persistent i permet afegir o eliminar nodes segons el trànsit.

  Els nodes de càlcul de clau-valor que gestionen les lectures i escriptures de particions tampoc no depenen del disc local per guardar dades d'autoritat: els búfers d'escriptura en memòria i les memòries cau de dos nivells són només capes d'acceleració que es poden descartar en qualsevol moment; els nodes gestionen les particions únicament mitjançant drets d'exclusivitat amb lloguer.

  Si qualsevol node de càlcul pateix un tall inesperat d'alimentació, s'interromp o es retira directament, no cal cap rescat manual ni còpia del disc local.

  Quan expira el lloguer del node anterior (per defecte, 15 segons, configurable segons calgui) o aquest finalitza activament la transició, els altres nodes del clúster assumeixen automàticament les particions: primer incrementen atòmicament el número d'era a la capa d'emmagatzematge d'objectes per establir una barrera i rebutjar directament qualsevol escriptura retardada que pugui haver quedat pendent al node antic, evitant així una divisió del clúster; després llegeixen la llista més recent de l'emmagatzematge d'objectes i reprodueixen els registres encara no persistits al disc, cosa que permet restablir ràpidament el servei.

- Garantia de persistència (cap pèrdua de transaccions ja confirmades):

  Totes les confirmacions de transaccions de la base de dades relacional —tant si afecten una única partició com si n'afecten diverses— passen obligatòriament pel camí de confirmació síncrona en grup: els registres de preescriptura de diverses transaccions concurrents s'agrupen en lots i només es retorna al client que la confirmació ha tingut èxit un cop s'han persistit a l'emmagatzematge d'objectes i s'ha rebut l'acuse de rebuda.

  En un clúster de diversos nodes, els registres es redunden en diversos equips a nivell inferior; sempre que el client rebi una confirmació d'èxit del `COMMIT`, les dades ja confirmades no es perdran en absolut, fins i tot si el node de càlcul pateix un tall d'alimentació l'instant següent (zero pèrdua de dades), mentre que les transaccions no confirmades es revertiran automàticament després de la recuperació de l'avaria.

  L'motor de clau-valor subjacent també ofereix opcionalment un mode d'escriptura en massa asíncrona, destinat a escenaris de memòria cau que puguin tolerar pèrdues de dades durant finestres molt breus i necessitin el màxim rendiment; les transaccions SQL estàndard, en canvi, garanteixen per defecte una persistència síncrona estricta.

#### Implementació de transaccions distribuïdes

- Sincronització sense servidor central i instantànies multiversió:

  AnyDB no depèn d'un servidor central independent per a la sincronització, cosa que evita el coll d'ampolla d'un únic punt central i els viatges d'anada i tornada addicionals per obtenir la marca temporal entre nodes.

  Cada node utilitza un rellotge lògic híbrid (HLC) per generar marques temporals de versió globals i monotònicament creixents; totes les dades es conserven en múltiples versions mitjançant la clau i la marca temporal, i les sol·licituds de lectura accedeixen directament a la versió d'instantània corresponent, de manera que lectures i escriptures no s'interbloquegen.

- Búfer d'escriptura local i punts de guardat lleugers:

  Els canvis efectuats durant l'execució d'una transacció es bufferitzen primer a la capa de sobrescritura local i no contaminen l'emmagatzematge subjacent fins a la confirmació.

  Els `SAVEPOINT` imbricats i la reversió parcial només desfan les claus modificades per aquella subtransacció; el cost és proporcional a l'abast dels canvis de la subtransacció, cosa que els fa adequats per a lògiques de negoci complexes i gestió d'excepcions.

- Camí ràpid sense coordinació per a una única partició:

  La gran majoria de les transaccions d'una única base de dades o d'una única partició no necessiten iniciar una complexa confirmació en dues fases.

  Si en el moment de la confirmació tots els canvis pertanyen a la mateixa partició, el motor comprova serialment els conflictes d'escriptura i les precondicions dins d'aquella partició; una única escriptura síncrona en grup del registre n'assegura l'eficàcia atòmica, sense registres addicionals d'estat de transacció ni costos de coordinació entre nodes.

- Confirmació en dues fases segons calgui per a múltiples particions:

  Quan una transacció modifica simultàniament diverses particions, es passa automàticament a una confirmació en dues fases que utilitza la clau primària com a únic punt de confirmació atòmica:

  Primera fase (preparació): s'escriuen simultàniament a totes les particions participants bloquejos d'intenció persistents —que registren la posició de la clau primària i el temps d'expiració— i registres pendents, i es sincronitzen al disc; si qualsevol partició detecta un conflicte, interromp immediatament l'operació i neteja els bloquejos d'intenció.

  Segona fase (confirmació atòmica de la clau primària): s'escriuen a la partició que conté la clau primària l'estat confirmat i la marca temporal de la confirmació, i es sincronitzen al disc. Un cop completada aquesta etapa amb èxit, tota la transacció distribuïda queda efectivada atòmicament; encara que el node de coordinació falli en aquell moment, les sol·licituds posteriors que trobin bloquejos d'intenció pendents consultaran automàticament l'estat de la clau primària per avançar la confirmació o netejar els bloquejos caducats.

  Tercera fase (eficàcia a les particions secundàries): es converteixen simultàniament els bloquejos d'intenció de les altres particions participants en versions oficials de les dades i es netegen els registres de bloqueig.

- Nivell d'aïllament complet i bloqueig pessimista de files:

  Ofereix compatibilitat nativa amb els estàndards de PostgreSQL `READ COMMITTED` (per defecte, cada instrucció llegeix la versió d'instantània més recent ja confirmada), `REPEATABLE READ` (aïllament mitjançant una instantània a nivell de transacció) i `SERIALIZABLE` distribuït (comprova el conjunt llegit i l'era dels predicats en el moment de la confirmació per evitar desviacions d'escriptura).

  També admet el bloqueig pessimista de files mitjançant `SELECT ... FOR UPDATE` i `FOR SHARE`; les actualitzacions de files calentes amb alta contenció entren directament en cua per obtenir el bloqueig, evitant així reintentos optimistes que només generen inactivitat.

#### Bases de dades i taules il·limitades

En PostgreSQL natiu, cada vegada que es crea una base de dades o una taula cal crear un directori nou al sistema de fitxers, diversos fitxers físics i copiar-hi el catàleg del sistema, cosa que ocupa diversos megabytes de disc i una quantitat considerable de memòria resident i descriptors de fitxers; crear-ne desenes de milers acaba sobrecarregant el node.

En AnyDB, cada organització, base de dades i taula només és un prefix lleuger i numerat dins d'un espai de claus unificat i ordenat; totes les dades de les files, els índexs i els catàlegs del sistema s'emmagatzemen mitjançant una codificació unificada de clau-valor.

Crear una base de dades o una taula no genera fitxers físics ni assigna processos independents o pools de memòria fixos: crear una organització o una base de dades buida només afegeix aproximadament 1 KB de metadades al disc; crear una taula buida només afegeix uns quants centenars de bytes de metadades d'estructura de taula.

Les metadades i els blocs de dades es carreguen segons calgui durant l'execució i es retiren automàticament quan queden inactius. Encara que al clúster hi hagi milions de bases de dades i taules creades per agents intel·ligents que romanen inactives durant molt de temps, el consum de memòria és gairebé nul quan no hi ha sol·licituds; quan n'arriba una, responen immediatament i, en cas d'un pic sobtat de la càrrega de negoci, el mateix mecanisme de particions subjacent amplia automàticament el sistema horitzontalment.

#### Planificació a llarg termini

Més endavant s'afegirà compatibilitat amb els protocols de Valkey, MariaDB i Oracle sobre la mateixa base.

Això no consisteix simplement a agrupar diverses bases de dades en un mateix procés, sinó que deriva del disseny desacoblat del sistema:

- Desacoblament entre protocols i execució d'emmagatzematge:

  L'emmagatzematge d'objectes, el motor de clau-valor per a transaccions distribuïdes, els índexs, la cerca de text complet, així com els plans i executors generals de consultes SQL, estan totalment desacoblats dels protocols de xarxa específics de cada base de dades.

  Per incorporar un nou protocol de base de dades, només cal implementar l'adaptació corresponent al protocol de xarxa i al dialecte sintàctic, i reutilitzar directament el nucli d'emmagatzematge i execució ja validat.

- Aïllament unificat multinquilí i de l'espai de claus:

  L'escolta de xarxa, l'aïllament entre organitzacions, la verificació d'autoritzacions i la mesura del consum en temps real s'han abstract des del principi segons el tipus de motor; els diferents protocols emmagatzemen les dades amb prefixos d'espai de claus independents, sense interferir entre si.

  Quan en el futur s'habilitin diversos protocols de base de dades, només caldrà mantenir un únic clúster d'emmagatzematge i un únic sistema d'operacions i manteniment, sense necessitat de desplegar i fer còpies de seguretat per separat per a cada base de dades.

### Capa d'execució de funcions sense servidor

Integra el motor de codi obert de Cloudflare [workerd](https://github.com/cloudflare/workerd) com a entorn d'execució de funcions sense servidor, cosa que permet executar directament codi JavaScript i WebAssembly i desplegar la lògica de negoci dels agents intel·ligents i dels desenvolupadors just al costat de les dades.

- Connexió directa des del mateix procés a la base de dades, l'emmagatzematge d'objectes i el correu electrònic:

  Les funcions s'executen dins del mateix ecosistema de serveis d'AnyDB i, mitjançant vinculacions integrades, poden accedir directament a la base de dades de la seva organització —només lectura o lectura i escriptura—, als gots d'emmagatzematge d'objectes i a la capacitat d'enviament de correu electrònic.

  El codi de negoci ja no necessita muntar cadenes de connexió externes ni un grapat de claus d'interfícies de tercers, i també s'estalvia la latència addicional de travessar passarel·les externes.

  També ofereix gestió de claus de xifratge, sol·licituds estàndard mitjançant `fetch` i control de polítiques de xarxa sortint.

- Publicació atòmica i activació d'esdeveniments mitjançant transaccions:

  Els paquets de codi es publiquen i es canvien atòmicament mitjançant una llista de versions, i durant el desplegament es sincronitzen automàticament les configuracions associades de tasques programades.

  Inclou un mecanisme integrat d'activació d'esdeveniments basat en una safata de sortida de transaccions de la base de dades: alhora que el negoci escriu a la base de dades, registra l'esdeveniment activador dins de la mateixa transacció, cosa que garanteix una coherència estricta entre la confirmació de les dades i l'activació de la funció; si l'enviament falla, es reintentarà automàticament amb retrocés exponencial.

- Aïllament multinquilí i protecció de recursos:

  Funciona dins d'una sandbox aïllada basada en V8, controla el nombre d'instàncies concurrents per nucli i imposa límits a la memòria per instància (64 MB per defecte) i al temps màxim d'execució per invocació (30 segons per defecte), per evitar que scripts anòmals desplacin el node.

### Capa de tasques programades

Capa de programació unificada construïda sobre una base distribuida de clau-valor; un únic motor gestiona tant les tasques periòdiques de la base de dades com l'activació programada de funcions sense servidor, sense necessitat de desplegar un sistema de programació extern.

- Compatibilitat amb `pg_cron` i programació entre serveis:

  Compatibilitat nativa amb `pg_cron` 1.6 dins de la base de dades: les tasques periòdiques i les programades d'una sola execució es poden gestionar amb SQL estàndard, i també es pot consultar l'historial d'execucions.

  El mateix motor de programació també pot activar directament funcions sense servidor o fluxos d'esdeveniments segons un calendari, cosa que resulta adequada per netejar dades periòdicament, generar informes resumits a hores fixades i activar agents intel·ligents de manera programada.

- Prevenció distribuida d'execucions duplicades i autorrecuperació davant fallades:

  L'estat de la programació es persisteix en fragments distribuïts de clau-valor i, mitjançant barreres d'era dels fragments i lloguers de tasques (30 segons per defecte), es designa un executor.

  Cada tasca que expira només pot ser assumida una vegada pel node primari vàlid en el mateix instant; si el node d'execució cau a mitja execució, quan el lloguer expira un altre node en pren el relleu automàticament, de manera que no s'omet cap execució ni se'n fa cap de duplicada.

- Activació basada en esdeveniments i control de concurrència:

  El bucle de programació entra en hibernació i es reactiva amb precisió segons la data d'expiració més propera; respon immediatament quan s'afegeixen tasques noves o es produeix un canvi de fragment, evitant el consum de CPU per sondejos buits freqüents. Alhora, limita el nombre màxim d'execucions concurrents per màquina per impedir que les activacions concentrades desplacin els sistemes posteriors.

### Correu electrònic, certificats i resolució de noms de domini

Dirigit a l'escenari de «posar en línia un lloc web complet amb una sola frase», permet activar només els components necessaris per completar la infraestructura de xarxa i comunicació habitual en el backend d'un lloc web, tot compartint el mateix emmagatzematge i sistema d'autoritzacions multinquilínia:

- Servei de correu electrònic: es poden activar segons necessitat les capacitats de recepció i enviament de missatges, i també permet interactuar amb funcions sense servidor per processar el correu.
- Sol·licitud automatitzada de certificats: centralitza la validació, l'emmagatzematge i la distribució de certificats TLS per a dominis, i simplifica el manteniment d'HTTPS en múltiples dominis.
- Resolució autoritzativa de noms de domini: inclou un servei integrat de resolució autoritzativa de noms de domini mitjançant UDP/TCP que, combinat amb la base de dades i l'emmagatzematge d'objectes, permet allotjar un lloc web de manera integral.

### Capa de governança multinquilínia

El mecanisme unificat multinquilínia s'estén a tots els protocols i permet que un gran nombre d'organitzacions comparteixin de manera segura el mateix clúster.

- Aïllament lleuger:

  Separa els espais de dades i les autoritzacions per organització i base de dades; les organitzacions inactives gairebé no consumeixen fils permanents ni memòria.

- Límits de temps d'espera i quotes:

  Permet establir límits de temps d'espera a quatre nivells —organització, base de dades, rol i sessió— i aplica de manera unificada les quotes de recursos a PostgreSQL i S3.

- Mesurament en temps real:

  Comptabilitza contínuament el consum de processament, lectura, escriptura i emmagatzematge per organització, cosa que facilita la integració directa amb la facturació i el repartiment de costos.

### Com s'integren les diferents capes

La divisió en capes no implica múltiples microserveis que es reenvien dades entre si. AnyDB integra totes les capacitats en un únic conjunt mitjançant dos mecanismes.

- Connexió directa dins del mateix procés i canvi transparent entre nodes:

  En un desplegament d'una sola màquina, les capes es criden directament dins del mateix procés, sense sobrecàrregues de serialització de xarxa.

  Quan es distribueix en vàries màquines, la mateixa interfície passa automàticament a fer crides de xarxa QUIC entre nodes (amb xifratge desactivat per defecte a la xarxa interna i CRC32C per reduir la sobrecàrrega; quan es travessa Internet pública s'activa autenticació i xifratge TLS bidireccional), sense modificar la lògica de nivell superior.

- Retallada segons necessitats i orquestració de rols basada en directoris:

  El servidor permet retallar mòduls segons necessitats durant la compilació; en temps d'execució, només cal col·locar el fitxer `.nt` corresponent al directori de configuració per determinar el rol local.

  La mateixa imatge pot iniciar un node únic completament funcional o bé dividir-se en un node d'emmagatzematge pur, un node testimoni de consens, un node de fusió en segon pla o una passarel·la de protocol sense estat.

## Avantatges de l'arquitectura

### Microbases de gran densitat i consum mínim en inactivitat

- Ruí de fons extremament baix per nucli:

  La capa inferior es basa en el temps d'execució monofil per nucli de desenvolupament propi [hio](https://atomgit.com/anydb/hio); la memòria resident per nucli és inferior a 64 KB i la programació dins del nucli no utilitza bloquejos.

  En una comparativa amb 103 proves de referència en 11 màquines reals de diferents plataformes, ofereix una acceleració mitjana de ×1,4 respecte dels temps d'execució asíncrons de Rust més habituals.

- Un gran nombre de connexions inactives gairebé no ocupa memòria:

  En proves reals a Linux, 20.000 connexions TCP inactives només van ocupar 311,2 KiB de memòria heap, és a dir, 15 bytes per connexió (vegeu [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Les sessions inactives durant un període prolongat entren automàticament en hibernació després d'eliminar-ne les dades, i retornen la memòria física inactiva al sistema operatiu.

- Les microbases inactives no tenen processos permanents:

  Les organitzacions i les bases de dades s'aïllen lleugerament dins del mateix espai de claus; no s'assignen processos independents ni pools de memòria fixos a les bases de dades inactives, de manera que una sola màquina pot allotjar un gran nombre de bases de dades hibernades.

### Reducció considerable dels costos d'emmagatzematge

- Còdics d'eliminió combinats amb compressió transparent:

  El codi d'eliminió ja estalvia entre un 50% i més d'un 58% d'espai en disc respecte de la replicació tradicional per tres còpies; en combinar-lo amb la compressió transparent en capes de `mzstd` i LZ4, l'ocupació real en disc de les dades estructurades i textuals pot reduir-se fins a una quarta o una vuitena part de la d'una replicació tradicional sense comprimir.

- Eliminació de les factures d'emmagatzematge d'objectes extern:

  Les dades es guarden directament en els discos propis, de manera que s'eliminen les taxes per sol·licitud i per trànsit de sortida de l'emmagatzematge d'objectes en núvol contractat externament.

### Superació del límit d'una sola base de dades i escalat horitzontal fluid

- Començament molt lleuger i escalat sense migrar bases de dades:

  A diferència de les solucions basades en una única base de dades limitada a 10 GB i amb escriptura centralitzada, la capa inferior d'AnyDB està concebuda de manera nativa sobre un emmagatzematge distribuït per fragments.

  Les microbases creades fàcilment s'expandeixen automàticament entre fragments i nodes quan el trànsit augmenta bruscament, sense necessitat d'aturar el sistema per dividir-les ni de migrar-les entre motors.

- Desacoblament entre la fusió en segon pla i les consultes en línia:

  La fusió i la recuperació de dades que consumeixen molt de disc es poden desplaçar a màquines independents i de baix cost, cosa que manté estable la latència de les consultes en condicions d'alta concurrència.

### Una única base cobreix tota la pila i redueix els costos operatius

- Adéu a la integració de múltiples serveis externs:

  Una sola imatge alberga de manera unificada la base de dades —incloses les capacitats de cerca vectorial i a text complet—, l'emmagatzematge d'objectes S3 i, activats segons necessitat, la resolució de noms de domini, la sol·licitud automatitzada de certificats, el correu electrònic i el temps d'execució de funcions sense servidor.

  Ja no cal configurar claus repetidament entre desenes de serveis externs del núvol; per a cada organització es poden gestionar de manera unificada les autoritzacions, els límits i la recuperació amb un sol clic.

- Protecció nativa i mesurament segons consum:

  El control de temps d'espera a quatre nivells, les quotes de recursos i el mesurament del consum en temps real cobreixen tots els protocols; així es poden aturar les tasques que se'n descontrolen i, alhora, facturar directament segons el consum real.

## Tutorial de desenvolupament en una sola màquina

La imatge oficial està disponible a [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), amb versions per a Linux AMD64 i ARM64, i està construïda sobre `distroless` sense privilegis.

La imatge inclou el servidor `anydbd`, el client `anydb` i la configuració predeterminada d'un node únic; en iniciar-se, activen l'emmagatzematge d'objectes, PostgreSQL, la passarel·la S3 i les interfícies de gestió i monitoratge.

### Inici amb una sola ordre

Descarregueu la imatge i inicieu una instància d'un sol node amb un volum persistent; substituïu la contrasenya per la vostra:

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

Els ports locals exposats per defecte són els següents:

- `127.0.0.1:5432`: punt d'accés del protocol PostgreSQL; tant el nom d'usuari com el nom de la base de dades predeterminats són `anydb`.
- `127.0.0.1:9000`: punt d'accés de l'emmagatzematge d'objectes S3; la verificació de signatures SigV4 està activada per defecte.
- `127.0.0.1:9187`: punt d'accés de gestió operativa, que ofereix els punts `/livez` per a proves de vida, `/healthz` per a proves de disponibilitat i `/metrics` per a mètriques de monitoratge.

Si voleu connectar directament les dades a un directori de la màquina host, es recomana passar el mateix `--user` que l'usuari actual per evitar problemes de permisos d'escriptura en un contenedor sense privilegis (UID predeterminat `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Comprovar l'estat de salut del node

Confirmeu que el node està llest i consulteu la sortida de mètriques:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

També podeu executar directament la comanda de diagnòstic integrada a la imatge per comprovar la pila de protocol de PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Connecteu a la base de dades i verifiqueu la persistència

La imatge inclou el client `anydb`, de manera que, fins i tot si la màquina host no té `psql` instal·lat, podeu crear taules i fer consultes directament:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Si teniu `psql` o un controlador de PostgreSQL en qualsevol llenguatge instal·lat localment, connecteu directament amb el mètode estàndard:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Reinicieu el contenidor i confirmeu que les dades s'han persistit a l'emmagatzematge de segments d'objectes de nivell inferior:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Exploreu la gestió multiorganització i la porta S3

Creeu una organització amb el client integrat i consulteu la llista d'organitzacions:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Comproveu el port de la porta S3 del mateix node. L'accés anònim a la ruta arrel tornarà `403 AccessDenied` segons l'especificació S3, la qual cosa indica que la cadena d'autenticació ja és operativa:

```sh
curl -i http://127.0.0.1:9000/
```

Un cop emetèssiu una clau d'accés per a l'organització, podeu apuntar l'endpoint de qualsevol SDK o eina de línia d'ordres compatible amb S3 a `http://127.0.0.1:9000` per llegir i escriure objectes dins de la mateixa instància.

### Orquestreu l'entorn de desenvolupament local amb Compose

Per al desenvolupament local a llarg termini, es recomana utilitzar `compose.yaml` per gestionar contrasenyes, volums de dades i comprovacions de salut:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Inicieu i espereu que les comprovacions de salut superin:

```sh
docker compose up -d --wait
docker compose ps
```

Si necessiteu una orquestració d'un sol clic amb una consola web lliure de contrasenya (pgAdmin 4, DbGate, etc.) o un entorn de referència amb PostgreSQL natiu, podeu utilitzar directament el [repositori de desplegament de contenidors](https://github.com/anydb-run/docker) independent (espelma de Xina: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutorial de desplegament de clúster

Per passar d'una sola màquina a un clúster, no cal canviar la imatge ni introduir components externs de coordinació.

Només cal preparar un directori de configuració [NestedText](https://nestedtext.org/) per a cada màquina i muntar-lo a `/etc/anydb` per desplegar un clúster de tres nodes altament disponible, o bé separar-lo en una arquitectura de desglossament d'emmagatzematge i càlcul.

### Planificació de ports i xarxa

A més dels ports externs (`5432`, `9000`, `9187`), la comunicació QUIC entre nodes ocupa tres ports UDP consecutius que comencen a `peer_listen` (per defecte, del `9200` al `9202`).

Abans del desplegament, obriu aquests ports UDP al parelll de la xarxa interna del clúster.

### Escenari 1: Clúster simètric de tres nodes altament disponible

Suposem que les tres màquines de la xarxa interna són `10.0.0.1` (node 1), `10.0.0.2` (node 2) i `10.0.0.3` (node 3), que conjuntament formen un consens de testimoni amb tres còpies i un dipòsit d'objectes amb codi d'esborrat `2+1`, tolerant la caiguda d'un node sense pèrdua de dades ni interrupció del servei.

Creeu el directori de configuració `./conf` al node 1 i escriviu-hi els quatre fitxers següents:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Utilitzeu el mateix directori als nodes 2 i 3, canviant només el `node_id` i el `peer_listen` del `node.nt` a `2` / `10.0.0.2:9200` i `3` / `10.0.0.3:9200`, respectivament.

Munteu el directori de configuració i dades locals a cadascuna de les tres màquines i inicieu el contenidor en mode de xarxa de la màquina host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Un cop tots els tres nodes siguin en marxa, verifiqueu l'estat de preparació dels nodes i els membres del consens de testimoni:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

En aquest moment, les dades escrites al port `5432` o `9000` de qualsevol node es persistiran automàticament entre nodes mitjançant l'enrutament de fragments i la capa d'objectes; al costat de negoci, n'hi ha prou amb connectar un equilibrador de càrrega de capada 4 convencional al frontal per oferir un punt d'entrada unificat cap a l'exterior.

### Escenari 2: Clúster segregat per rols amb desglossament d'emmagatzematge i càlcul

Quan el trànsit de negoci continua creixent, podeu desplegar l'emmagatzematge amb estat i la porta d'entrada de càlcul sense estat per separat, ampliant i reduint cada capa de forma independent.

- Porta de protocol independent sense estat (per exemple, node 4 `10.0.0.4`):

  Desactiveu l'emmagatzematge local i el consens a `node.nt`, mantingueu només la llista d'enrutament que apunta al clúster de serveis i col·loqueu només `pg.nt` o `s3.nt` al directori de configuració.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Node de compactació asincrònic independent:

  Configureu `compact.nt` en màquines de baix cost i executeu `anydbd --roles compact` o el dimoni independent `anydb-compactd`.

  Trieu les operacions de combinació LSM i recollida de residus dels nodes de consulta en línia.

- Reforç TLS bidireccional entre centres de dades:

  Quan els nodes comuniquen a través de la xarxa pública, cal configurar completament el `peer_ca_cert`, el `peer_cert` i el `peer_key` a la secció `tls` de `node.nt` per activar l'autenticació i el xifratge QUIC bidireccionals entre nodes.

- Escriitura directa a NVMe nu a Linux:

  Els nodes d'emmagatzematge de producció poden declarar la ruta del dispositiu de blocs nu a `nvme_li` dins de `obj.nt`.

  Per a la primera inicialització d'un disc nu en blanc, cal verificar explícitament la identitat del dispositiu mitjançant `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` per evitar escriure per error al disc de sistema.

### Referència ràpida de paràmetres de configuració

Descripció dels camps més habituals de `node.nt`:

- `node_id`: número únic del node dins del clúster.
- `worker_core_cnt`: nombre de nuclis de treball. El sistema assigna un bucle d'esdeveniments independent a cada nucli de treball i reserva addicionalment nuclis d'infraestructura per gestionar la recollida en segon pla i el flux de canvis.
- `pin_cpu_li`: llista opcional de nuclis de CPU a fixar (per exemple, `1,2,3,4`), per a l'aïllament entre nuclis en entorns de producció.
- `keyspace_prefix`: prefix lògic de l'espai de claus compartit pels diferents motors.
- `data_dir`: ruta d'emmagatzematge al disc per als segments d'objectes locals i les metadades del directori.
- `admin_listen`: adreça d'escolta per a les comprovacions de salut, les mètriques de monitorització i les interfícies d'administració.
- `peer_listen`: adreça d'escolta del canal intern QUIC entre nodes.
- `consensus`: identificador del clúster `cluster_id`, membres del consens `consensus_peer_li`, adreces de llavors `seed_li`, llista de testimonis `witness_li` i nombre inicial de fragments `shard_count`.
- `tls`: configuració de seguretat de la transmissió entre clients i nodes, que inclou `mode` (`disabled`, `allow`, `require`), `cert`, `key` i el `peer_ca_cert`, el `peer_cert` i el `peer_key` per a l'autenticació bidireccional entre nodes.
- Fitxers de rols opcionals: podeu afegir o eliminar `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` i `mail.nt` al mateix directori segons les necessitats.

## Compilació des del codi font

Si necessiteu reduir la mida del binari segons el rol o participar en el desenvolupament del nucli, podeu inicialitzar i compilar a la carpeta arrel del repositori principal:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exemples de compilació independent per combinació de rols:

```sh
# Només compileu la base d'emmagatzematge (objectes, claus-vals, consens i compactació)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Només compileu les portes de PostgreSQL i S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validació de l'espai de treball d'un sol repositori, execució de proves per mòduls i instruccions de construcció fora de línia; vegeu [Construcció i proves d'un sol repositori](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositoris relacionats i lectures complementàries

- [Imatges oficials de Docker Hub](https://hub.docker.com/r/anydb/anydb): imatges preconstruïdes per a les arquitectures Linux AMD64 i ARM64.
- [Orquestració de contenidors i entorn de desenvolupament amb un sol clic](https://github.com/anydb-run/docker): orquestració de desenvolupament amb una o dues bases de dades, entorn comparatiu amb PostgreSQL natiu i consola web.
- [Paquet de proves de compatibilitat](https://atomgit.com/anydb/compat): validació de compatibilitat de cap a cap per a controladors reals i aplicacions de codi obert.
- [Espai de treball d'avaluació de rendiment](https://atomgit.com/anydb/bench): proves de referència amb càrregues mixtes de YCSB, TPC-H i emmagatzematge d'objectes.
