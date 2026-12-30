# Capa d'emmagatzematge d'objectes

La capa d'emmagatzematge d'objectes és el fonament de persistència de tot el sistema. Utilitza un disseny de nodes iguals (peer-to-peer) per establir consens sense dependre de cap servei extern; les dades s'emmagazen mitjançant codi de tolerància a errors (erasure coding) i compressió transparent per capes, i el sistema admet ampliació en calent en línia sense aturar el servei.

## Compatibilitat amb el protocol S3

- Interfícies estàndard, llestes per usar:

  Nativament compatible amb el protocol S3 cap a l'exterior; suporta autenticació per signatura, càrrega per fragments, control de versions, xifratge al costat del servidor, polítiques d'accés, configuració CORS i expiració i neteja automàtiques del cicle de vida.

  Els clients i les eines S3 existents, de qualsevol llenguatge, poden connectar-hi directament sense cap modificació.

- Optimització unificada per a objectes petits i grans:

  Els objectes petits s'agrupen i es compacten automàticament abans de l'escriptura per evitar que una quantitat enorme de fitxers petits saturen l'índex; els objectes grans utilitzen lectura i escriptura en flux, de manera que no es manté el fitxer sencer en memòria.

  Els buckets i la metadada dels objectes reutilitzen la capa distribuïda clau-valor; els blocs de dades reals s'escriuen directament a la capa d'emmagatzematge d'objectes.

## Emmagatzematge amb codi de tolerància a errors

- Configuració flexible segons l'escala del clúster:

  El codi de tolerància a errors divideix un conjunt de dades en `K` blocs de dades, calcula a continuació `M` blocs de verificació i, en total, distribueix `K+M` fragments en nodes o discs diferents.

  Siguin els blocs trencats de dades o de verificació, sempre que el nombre de fragments trencats simultàniament no superi `M`, qualsevol conjunt de `K` fragments restants permet reconstruir les dades originals per complet.

  Per exemple, amb `2+1` hi ha 3 fragments en total: si es trenca qualsevol 1, els altres 2 n'hi permeten la recuperació; amb `4+2` hi ha 6 fragments: fins i tot amb 2 fragments trencats simultàniament es pot recuperar l'original per complet.

  En un sol node, l'escriptura directa és el valor predeterminat (`1+0`), sense cap redundància addicional.

  Com més nodes tingui el clúster, més blocs de verificació es poden repartir entre més blocs de dades, i menor és el cost per unitat d'emmagatzematge efectiu.

  Un petit clúster de 3 nodes pot configurar-se amb `2+1`, només cal 1,5 vegades l'espai, estalviant un 50% de discs en comparació amb tres còpies; amb 6 o més discs es pot configurar `4+2`, que amb el mateix factor d'espai de 1,5 tolera simultàniament el falliment de dos discs; en grans clústers de 10 o més discs es pot configurar `8+2` o `16+4`, que requereix només 1,25 vegades l'espai, estalviant més del 58% de discos respecte a tres còpies.

- Omissió de discs lents i lectura concurrent:

  El sistema segueix en temps real l'estat de cada disc i salta automàticament els discs lents o fallits.

  En la lectura, els fragments es reullen en paral·lel de diversos discs; un cop s'obtenen `K` fragments, les dades completes es reassembleixen de seguida, sense que un sol disc lent retardi la resposta global.

- Auto-sanació en segon pla i cessament automàtic de prioritat:

  En segon pla, el sistema inspecta periòdicament i repara els fragments de dades trencats o desapareguts.

  Quan detecta un trànsit intens de lectures i escriptures en línia, les tasques de sanació redueixen automàticament el ritme per no desplaçar la banda del negoci.

## Compressió transparent per capes

- Compressió per estrats de temperatura (calenta / tèbia / freda):

  A la base s'han integrat `mzstd` (Zstandard) i LZ4, tots dos implementats íntegrament en Rust.

  Les dades calentes utilitzen compressió ultrarràpida per mantenir la latència baixa; les dades tèbies i fredes empren `mzstd` d'alta ràtio de compressió amb suport de diccionari compartit; per a dades habituals com registres de base de dades, JSON, registres i text, es pot estalviar entre un 50% i un 75% d'espai addicional.

- Omissió automàtica de dades incompressibles:

  Es detecten automàticament formats ja compressos com JPEG, PNG, WebP, MP4, GZIP, així com dades xifrades d'alta entropia; si no es poden comprimir, s'escriuen tal com són al disc sense despesegar CPU; quan el benefici de compressió és mínim, també es desa l'original automàticament.

- Estalvi acumulatiu:

  La combinació de codi de tolerància a errors i compressió transparent redueix, en comparació amb el mètode tradicional de tres còpies sense compressió, l'ús de disc per a text i dades estructurades habituals fins a una quarta o una vuitena part.

## Ampliació en calent en línia i retirada ordenada

- Creació de nous pools i pujada en línia (per exemple, de `2+1` a `8+2`):

  El factor `K+M` dels pools existents queda bloquejat al disc; la ampliació no requereix esborrar discs antics ni recalcular dades.

  En ampliar el clúster des d'una escala petita, n'hi ha prou amb agrupar les màquines noves en un nou pool amb una ràtio més estalviadora d'espai (com `8+2`); un cop el sistema ha verificat prèviament que tots els nous nodes són en línia, que el nombre de discos coincideix i que no hi ha conflictes d'adreces, es pot posar en servei de manera atòmica, tot el procés sense cap aturada.

  Cada node, en segon pla, monitoritza contínuament els canvis de topologia del clúster; en afegir, eliminar o canviar l'adreça d'un node, les connexions es reactualitzen en calent automàticament, sense necessitat de reiniciar el servei.

- Enrutament de les dades noves per pes:

  Cada pool permet ajustar de manera independent el pes d'escriptura. Un cop el pool nou és en servei, en augmentar-ne el pes, les dades noves flueixen automàticament cap al pool més estalviador; les dades antigues queden al seu pool original i es llegeixen com sempre.

- Esgotament controlat per velocitat i retirada segura dels pools antics:

  Quan cal retirar un pool antic de `2+1` o descartar màquines antigues, es posa el pes del pool antic a 0 per entrar en estat d'esgotament.

  En segon pla, les dades antigues es traslladen al pool nou amb velocitat limitada, amb suport de reanudació des del punt de tall i verificació de contingut; un cop canviat l'índex, s'esborren les dades anteriors. Davant d'escriptures concurrents, el sistema es desvia automàticament; un cop buidat el pool antic, es pot retirar de manera segura o recuperar les màquines antigues.

## Protocol de consens i enrutament consistent

- Consens de testimonis QuePaxa:

  Basat en [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) (desenvolupament intern), gestiona els membres del clúster, la pertinença dels fragments i el canvi de principal a reserva, sense dependre d'un clúster de metadades independent.

  En condicions normals, un sol viatge de xarxa és suficient per confirmar el compromís; en cas d'oscil·lació de xarxa o fallida de nodes, es commuta i es convergix automàticament per evitar el split-brain.

- Enrutament consistent MementoHash:

  Basat en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mapa uniformement els fragments sobre els diferents nodes, sense necessitat de mantenir un pesant anell de nodes virtuals.

  En afegir o retirar nodes, només es trasllada la petita fracció de dades afectades, evitant que una ampliació desencadeni una migració massiva de totes les dades.

## Directoris locals i escriptura directa a discs nus (Linux)

Per a desenvolupament i desplegaments lleugers, es llegeix i s'escriu directament sobre directoris locals, llest per usar.

En clústers de producció amb Linux, es pot prendre el control directe de discs nus, saltant-se el sistema de fitxers per reduir sobrecàrrecs addicionals.

## Següent pas

- [Capa de base de dades relacional](./db.md): coneixeu el motor de parells clau-valor distribuït que es construeix sobre l'emmagatzematge d'objectes, la memòria cau de dos nivells i la implementació compatible amb PostgreSQL.
- [Activació i desplegament de l'emmagatzematge d'objectes](../storage/provision.md): configureu els pools d'emmagatzematge i les claus d'accés.
- [Lectura, escriptura i connexió de clients](../storage/usage.md): lliu i escriva objectes amb AWS CLI i SDK.
- [Ampliació en línia i operació](../storage/ops.md): verificacions preliminars, muntatge de nous pools, enrutament per pes i esgotament dels pools antics.
- [Referència dels fitxers de configuració](../deploy/config.md): consulteu la descripció completa dels paràmetres de configuració de `obj.nt` i `s3.nt`.
