# Capa de base de dades relacional

Sobre la capa d'emmagatzematge d'objectes, es construeix una base de dades relacional distribuïda compatible de manera nativa amb PostgreSQL, que combina un perfil lleuger en una sola màquina amb capacitat d'escalat horitzontal.

## Compatibilitat amb PostgreSQL

- Compatibilitat nativa amb el protocol i l'ecosistema:

  Compatibilitat directa amb el protocol de línia de PostgreSQL; es poden utilitzar `psql` i els controladors existents de diversos llenguatges per connectar-se-hi sense problemes, sense necessitat de modificar el codi de negoci.

  Admet transaccions completes, optimització de consultes, modificació en línia d'estructures de taula i replicació lògica; a més d'executar-se com a base de dades principal independent, també es pot subscriure a un flux de replicació lògica d'una instància PostgreSQL existent per a còpies de seguretat, derivació de trànsit de només lectura o migracions suaus.

- Complements integrats llestos per utilitzar:

  Hem reescrit en Rust els següents complements habituals de PostgreSQL i els hem integrat directament al motor, de manera que no cal instal·lar cap biblioteca dinàmica externa; n'hi ha prou d'executar `CREATE EXTENSION` per activar-los:

  - [pgvector](https://github.com/pgvector/pgvector): emmagatzematge de vectors i cerca de similitud, destinat a la memòria dels agents intel·ligents i a la cerca semàntica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tasques programades integrades a la base de dades que executen SQL periòdicament mitjançant la sintaxi estàndard de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidència difusa de text i cerca de similitud basades en trigrames.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funcions habituals de xifrat i desxifrat, com ara hash, xifrat i resums criptogràfics.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genera UUID únics a escala mundial en diversos formats estàndard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipus de cadena que ignora la caixa, utilitzat sovint per a adreces de correu electrònic i noms d'usuari.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): elimina els signes diacrítics dels caràcters multilingües per facilitar una cerca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): calcula la distància d'edició i la similitud fonètica entre cadenes.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): emmagatzema conjunts lleugers de parelles clau-valor dins d'una única columna.

  A més, el motor admet de manera nativa la cerca de text complet en xinès i en diversos idiomes, i també proporciona una capa de compatibilitat per a extensions en C nativa, de manera que es poden carregar complements externs de PostgreSQL segons les necessitats.

## Motor clau-valor construït sobre emmagatzematge d'objectes

- Motor distribuït orientat a l'emmagatzematge d'objectes (vegeu [SlateDB](https://github.com/slatedb/slatedb)):

  Les bases de dades tradicionals escriuen directament les taules i els índexs en un conjunt de fitxers locals, cosa que les limita per la capacitat d'una sola màquina i pel nombre de descriptors de fitxers.

  AnyDB, inspirant-se en l'enfocament de [SlateDB](https://github.com/slatedb/slatedb), construeix directament un motor LSM distribuït sobre la capa d'emmagatzematge d'objectes: les escriptures es registren primer en un log de preescriptura i, un cop les dades es descarreguen al disc, generen fitxers de dades immutables ordenats i un inventari de versions, tot quedant persistit a la capa d'emmagatzematge d'objectes.

  En comparació amb les bases de dades distribuïdes tradicionals amb tres còpies (que emmagatzemen tres còpies de les dades i les fusionen repetidament per cadascuna), l'emmagatzematge directe sobre objectes hereta de manera natural els avantatges del codi d'eliminació d'erros i de la compressió transparent, redueix en més de la meitat l'espai ocupat al disc i elimina el desaprofitament addicional d'escriptura i de recursos computacionals causat per les fusiones repetides de múltiples còpies.

  La fusió de fitxers de dades i la neteja d'escombraries en segon pla només s'han d'executar una vegada; a més, es poden delegar al procés independent `anydb-compactd`, desplegat en màquines econòmiques, perquè les completi de manera asíncrona sense monopolitzar la CPU ni l'amplada de banda del disc de les consultes en línia.

- Integració de l'emmagatzematge d'objectes i el motor de base de dades per eliminar els costos de les crides remotes:

  Les solucions habituals del mercat que combinen una base de dades amb emmagatzematge d'objectes al núvol han de recórrer a crides HTTPS al servei S3 extern cada vegada que es descarrega un log al disc o es recuperen dades fredes. Aquestes crides passen per la resolució de noms de domini, l'apretada de mans xifrat, l'autenticació per signatura i el reenviament pel gateway, de manera que una sola petició sol trigar entre 10 i 50 mil·lisegons, amb cues llargues que sovint superen els 50 o 150 mil·lisegons; les escriptures d'alta freqüència també generen costos considerables per les crides a la interfície.

  AnyDB integra l'emmagatzematge d'objectes i el motor de base de dades en un únic sistema, de manera que elimina completament el recorregut pel gateway extern de S3:

  En una sola màquina o en un node que combina càlcul i emmagatzematge, el motor de la base de dades crida directament la capa d'emmagatzematge d'objectes dins del mateix procés, sense cap cost de serialització de xarxa i accedint directament a operacions de lectura i escriptura NVMe locals; una sola ida i tornada sol durar entre 0,1 i 0,5 mil·lisegons.

  En un clúster de diversos nodes, fins i tot quan es llegeix o s'escriu entre màquines, els nodes es connecten directament mitjançant connexions binàries llargues i lleugeres basades en QUIC (a la xarxa interna es transmeten directament sense xifratge per defecte, amb verificació CRC32C, i es pot activar autenticació amb xifratge TLS bidireccional quan es travessa Internet); dins d'una xarxa local, una ida i tornada sol durar entre 0,5 i 2 mil·lisegons.

  Segons una estimació global, en comparació amb una arquitectura que connecta externament emmagatzematge d'objectes al núvol, AnyDB pot reduir entre 10 i 50 vegades la latència en els dos recorreguts principals —la sincronització i descàrrega dels logs de transacció i la recuperació de dades fredes per a consultes—, passant de desenes de mil·lisegons a menys d'un mil·lisegon o a entre 1 i 2 mil·lisegons; alhora, elimina completament els costos de pagament per petició de l'emmagatzematge d'objectes extern.

  En proves reals amb YCSB en una màquina de 8 nuclis, la latència mediana de les consultes puntuals SQL de cap a cap és d'aproximadament 0,13 mil·lisegons, mentre que en càrregues mixtes de lectura i escriptura és d'aproximadament 0,86 mil·lisegons; la resposta general s'aproxima al nivell d'una base de dades local.

## Memòria cau híbrida de dos nivells i lectura freda sota demanda

- Memòria cau híbrida de dos nivells, amb memòria i disc local (vegeu [foyer](https://github.com/foyer-rs/foyer)):

  Per combinar el baix cost i la capacitat pràcticament il·limitada de l'emmagatzematge d'objectes amb la baixa latència d'una base de dades local, el motor implementa, inspirant-se en [foyer](https://github.com/foyer-rs/foyer), una memòria cau híbrida de dos nivells sense bloquejos per nucli.

  El primer nivell utilitza una memòria cau `S3-FIFO` a la memòria, mentre que el segon nivell utilitza una memòria cau en una unitat NVMe local; un filtre de freqüència permet que només els blocs de dades calents accedits repetidament arribin al disc, evitant que escanejos ocasionals de taules grans buidin la memòria cau calenta.

  Les sol·licituds simultànies per recuperar el mateix bloc de dades també es fusionen i es dedupliquen automàticament, evitant que la pèrdua de validesa d'un bloc calent desencadeni un col·lapse de la memòria cau.

- Lectura freda granular sota demanda:

  Quan una consulta freda no troba les dades a la memòria cau, no cal descarregar el fitxer de dades sencer.

  Les consultes puntuals recuperen amb precisió només el bloc de dades de 16 KB per defecte (ajustable entre 4 KB i 64 KB); quan es llegeix per primera vegada el final d'un fitxer fred, l'índex i els filtres es recuperen junts en una única operació de 64 KB.

  En canvi, els escanejos de rang fusionen automàticament els blocs adjacents en operacions de lectura contínues de fins a 1 MB, equilibrant la latència d'arrencada en fred amb el rendiment seqüencial.

## Càlcul sense estat i garanties de persistència

- La capa de càlcul no té estat: es pot ampliar o reduir en qualsevol moment i una avaria no suposa cap càrrega.

  La passarel·la SQL, encarregada de les connexions i de l'execució de consultes, és completament sense estat i no desa cap dada persistent en local, de manera que es poden afegir o treure nodes en qualsevol moment segons el trànsit.

  Els nodes de càlcul clau-valor que gestionen les lectures i escriptures de les particions tampoc no depenen del disc local per desar les dades d'autoritat: el búfer d'escriptura en memòria i les dues capes de memòria cau només són capes d'acceleració que es poden descartar en qualsevol moment, i els nodes només atenen les particions mitjançant un dret exclusiu amb lloguer.

  Si un node de càlcul qualsevol pateix un tall de llum inesperat, és mort o es retira directament, no cal cap rescat manual ni copiar el disc local.

  Quan venç el lloguer del node antic (15 segons per defecte, configurable segons calgui) o aquest finalitza el traspàs de manera voluntària, els altres nodes del clúster assumeixen automàticament la partició: primer incrementen de manera atòmica el número d'era a la capa d'emmagatzematge d'objectes per alçar una barrera que rebutja directament les escriptures retardades que pugui haver deixat el node antic, evitant el cervell dividit; després llegeixen el manifest més recent de l'emmagatzematge d'objectes i reprodueixen els registres encara no escrits al disc, i així restableixen ràpidament el servei.

- Garantia de persistència (zero pèrdua de transaccions confirmades):

  Totes les confirmacions de transaccions de les bases de dades relacionals —tant si són d'una sola partició com si abasten diverses particions— passen obligatòriament pel camí de confirmació síncrona en grup: els registres d'escriptura prèvia de diverses transaccions concurrents s'agrupen en lots i cal esperar que s'escriguin de manera persistent a la capa d'emmagatzematge d'objectes i que se'n rebi la confirmació abans no es retorna l'èxit de la confirmació al client.

  En un clúster de diversos nodes, els registres es desen de manera redundant en diverses màquines a la capa inferior; sempre que el client rebi l'èxit de `COMMIT`, encara que el node de càlcul perdi l'alimentació al mil·lisegon següent, les dades confirmades no es perdran mai (zero pèrdua de dades), i les transaccions no confirmades es reverteixen automàticament després de la recuperació de l'avaria.

  El motor clau-valor de la capa inferior també conserva un mode opcional d'escriptura asíncrona en lots al disc, perquè els escenaris de memòria cau que poden tolerar la pèrdua de dades durant una finestra molt curta i busquen el màxim rendiment el puguin triar segons les necessitats; en canvi, les transaccions SQL estàndard garanteixen per defecte una escriptura síncrona estricta al disc.

## Implementació de transaccions distribuïdes

- Sense servei central de marcatge temporal i amb instantànies multiversió:

  AnyDB no depèn d'un servidor central independent de marcatge temporal, cosa que evita el coll d'ampolla d'un punt únic central i els viatges d'anada i tornada addicionals entre nodes per obtenir marques de temps.

  Cada node utilitza un rellotge lògic híbrid (HLC) per generar marques de temps de versió globals i creixents de manera monòtona; totes les dades es desen en múltiples versions per clau i marca de temps, i les peticions de lectura llegeixen directament la versió d'instantània corresponent, de manera que lectors i escriptors no es bloquegen entre si.

- Búfer d'escriptura local i punts de desat lleugers:

  Les modificacions fetes durant l'execució d'una transacció es bufferitzen primer a la capa de superposició local i no contaminen l'emmagatzematge inferior abans de la confirmació.

  Els `SAVEPOINT` niuats i la reversió parcial només desfan les claus modificades per la mateixa subtransacció; el cost és proporcional al volum de canvis de la subtransacció, cosa que els fa adequats per a lògica de negoci complexa i gestió d'excepcions.

- Camí ràpid sense coordinació per a una única partició:

  La gran majoria de transaccions d'una sola base de dades o d'una sola partició no necessiten engegar una confirmació en dues fases complexa.

  En el moment de la confirmació, si totes les modificacions recauen en la mateixa partició, el motor comprova en sèrie dins de la partició els conflictes d'escriptura i les precondicions i, amb una sola escriptura síncrona en grup al registre, ho fa efectiu de manera atòmica; no hi ha cap registre addicional d'estat de transacció ni cap cost de coordinació entre nodes.

- Confirmació en dues fases sota demanda per a diverses particions:

  Quan una transacció modifica diverses particions alhora, passa automàticament a una confirmació en dues fases amb la clau primària com a únic punt de confirmació atòmica:

  Primera fase (preparació): s'escriuen de manera concurrent a totes les particions participants bloquejos d'intenció persistents (que registren la posició de la clau primària i el temps de caducitat) i registres pendents, i es sincronitzen al disc; si qualsevol partició detecta un conflicte, s'avorta immediatament i es netegen els bloquejos d'intenció.

  Segona fase (confirmació atòmica de la clau primària): s'escriu l'estat confirmat i la marca de temps de confirmació a la partició on és la clau primària, i es sincronitza al disc. Un cop aquesta passa té èxit, tota la transacció distribuïda es declara efectiva de manera atòmica; encara que el node coordinador falli en aquest moment, les peticions posteriors que trobin bloquejos d'intenció residuals consultaran automàticament l'estat de la clau primària per avançar la confirmació o netejar els bloquejos caducats.

  Tercera fase (efectivació a les particions secundàries): es converteixen de manera concurrent els bloquejos d'intenció de les altres particions participants en versions de dades oficials i es netegen els registres de bloqueig.

- Nivells d'aïllament complets i bloqueig pessimista de files:

  Suport natiu dels estàndards de PostgreSQL `READ COMMITTED` (per defecte, cada sentència llegeix la instantània confirmada més recent), `REPEATABLE READ` (aïllament per instantània a nivell de transacció) i `SERIALIZABLE` distribuït (en confirmar es valida el conjunt de lectura i l'era del predicat per evitar la desviació d'escriptura).

  També admet els bloquejos pessimistes de files `SELECT ... FOR UPDATE` i `FOR SHARE`; les actualitzacions de files calentes amb molta contenció fan cua directament per obtenir el bloqueig, cosa que evita els intents optimistes en buit.

## Bases de dades i taules il·limitades

En el PostgreSQL natiu, cada vegada que es crea una base de dades o una taula cal crear un directori nou al sistema de fitxers, diversos fitxers físics i copiar els catàlegs del sistema, cosa que ocupa uns quants MB de disc i una quantitat considerable de memòria resident i de descriptors de fitxer; si se n'arriben a crear desenes de milers, el node s'ensorra.

A AnyDB, cada organització, base de dades i taula només és un prefix numerat lleuger dins d'un espai de claus unificat i ordenat; totes les dades de les files, els índexs i els catàlegs del sistema es desen amb una codificació clau-valor unificada.

Crear una base de dades o una taula no crea fitxers físics ni assigna processos independents ni cap pool de memòria fix: crear una organització o una base de dades buida només afegeix uns 1 KB de metadades al disc; crear una taula buida només afegeix uns quants centenars de bytes de metadades d'estructura de taula.

Les metadades i els blocs de dades es carreguen segons calgui durant l'execució i s'eliminen automàticament quan queden inactius. Encara que al clúster hi hagi milions de bases de dades i taules creades per agents intel·ligents que romanen inactives durant molt de temps, el consum de memòria és gairebé nul quan no hi ha peticions, i quan n'hi ha responen a l'instant; si el negoci esclata, el mateix mecanisme de particions inferior escala horitzontalment de manera automàtica.

## Planificació a llarg termini

Més endavant s'ampliarà el suport dels protocols de Valkey, MariaDB i Oracle sobre la mateixa base.

Això no consisteix simplement a ficar diverses bases de dades dins d'un mateix procés, sinó que prové del disseny desacoblat de la capa inferior:

- Desacoblament entre els protocols i l'execució de l'emmagatzematge:

  L'emmagatzematge d'objectes, el clau-valor de transaccions distribuïdes, els índexs, la cerca de text complet i el planificador i executor genèrics de consultes SQL estan tots desacoblats dels protocols de fila concrets de cada base de dades.

  Per incorporar un nou protocol de base de dades, només cal implementar l'adaptació del protocol de xarxa i del dialecte sintàctic corresponents i reutilitzar directament el nucli d'emmagatzematge i execució ja validat.

- Aïllament unificat de multinquilins i d'espai de claus:

  L'escolta de xarxa, l'aïllament d'organitzacions, la validació de permisos i el mesurament d'ús en temps real s'han abstret des del disseny inicial segons el tipus de motor; els diferents protocols desen les dades amb prefixos d'espai de claus independents i no es molesten entre si.

  Quan en el futur s'activin diversos protocols de base de dades, encara caldrà mantenir només un mateix clúster d'emmagatzematge i un mateix sistema d'explotació, sense caldre desplegar i fer còpies de seguretat per separat de cada base de dades.

## Passos següents

- [Entorn d'execució de funcions i serveis d'extensió](./runtime.md): descobriu les funcions sense servidor dins del mateix procés, les tasques programades i la infraestructura de backend web.
- [Habilitació i permisos de PostgreSQL](../pg/provision.md): creeu organitzacions, bases de dades i rols, i activeu les extensions integrades.
- [Connexió i ús diari](../pg/usage.md): feu servir `psql`, controladors de llenguatge, cerca vectorial, tasques programades i consultes de facturació.
- [Clúster en producció](../deploy/cluster.md): desplegueu un clúster d'alta disponibilitat de tres nodes o un clúster amb separació de càlcul i emmagatzematge.
