# anydb_usage

Escriure en lot a TiKV els canvis de temps de CPU i d'emmagatzematge de diferents organitzacions. Les sol·licituds de primer pla només lliuren l'increment a la cua local. Els serveis de PostgreSQL i Valkey utilitzen `UsageReceiver::into_metered` i només escriuen els detalls de facturació i el progrés de compromís. Mètriques de diagnòstic com els rols d'inici de sessió, el trànsit de xarxa i el nombre d'operacions de lectura i escriptura es mantenen a la vista en memòria de l'administració.

## Agrupar la CPU per usuari

Acumular els nanosegons reals de CPU del fil per organització, motor, instància de base de dades, hora UTC i número d'usuari de base de dades. Quan diverses connexions, rols o nodes utilitzen el mateix número d'usuari, fusionar-los. Organitzacions, motors o instàncies de base de dades diferents amb el mateix número queden independents. Les sol·licituds sense número d'usuari vinculat es llisten per separat. Les sol·licituds del sistema i les bases de dades d'administració dedicades no són objecte de facturació.

`TiKvUsageStore::cpu_usage` llegeix el rang horari complet d'una base de dades segons `UsagePeriod`, incloent-hi el punt d'inici i exclouent el final. En una sola pàgina per rang de claus, llegeix els nanosegons acumulats de tots els usuaris; el valor `None` al retorn indica consum no atribuït. El total de la base de dades és la suma de tots els detalls, sense emmagatzemar ni facturar una còpia addicional per la base de dades sencera. Les unitats es converteixen només en sortida: dues sentències de 500 nanosegons cadascuna sumen 1 microsegon.

`cpu_usage`, `storage_usage` i `database_usage` són interfícies de verificació de baix nivell que utilitzen l'interval indicat pel crident. Per emetre el facturat s'utilitza `confirmed_usage`, que també verifica el progrés persistent.

## Reconciliació de la base de dades completa

`TiKvUsageStore::database_usage` llegeix la CPU i la capacitat amb el mateix instantani de TiKV. La CPU només llegeix l'interval especificat. La capacitat llegeix l'historial de canvis de la base de dades per titular i per hora en pàgines, i restaura el saldo amb el canvi net anterior al principi de període. Entre pàgines només es manté l'estat de càlcul del titular actual i les lectures d'usuaris ja agregades.

Per exemple, si el mes anterior es van escriure 24 bytes i el primer dia d'aquest mes no es realitza cap operació, durant tota la dia hi ha una ocupació de 24 bytes·dia. En la lectura en segon pla es completen aquests càlculs a posteriori, sense cal escriptura hora per hora per a bases de dades inactives. Els canvis històrics també s'utilitzen per restaurar el saldo inicial; fins que es introdueixin registres de compensació, cal conservar-los íntegrament.

El valor de retorn distingeix `Share` per número d'usuari. La CPU s'atribueix a l'executor i la capacitat al titular. Els ítems no atribuïts es llisten per separat. El consum de lectura no s'escriu a TiKV; quant més canvis històrics hi hagi, més lectures caldran per recalcular.

## Refresc

- `UsageCollector::flush_in` retorna el temps fins al proper compromís. Quan un punt d'escriptura registrat està inactiu, només espera el proper hora en punt UTC; no s'activa un temporitzador per a cada organització. Totes les organitzacions del mateix col·lector comparteixen una hora límit.
- Els detalls i el progrés d'escriptura de PostgreSQL es troben a `<prefix>_pg` i els de Valkey a `<prefix>_valkey`. Els canvis de cada espai de claus objectiu s'ordenen per clau i es comprometen en blocs. En reintentar un lot ja compromès, s'ometen els blocs completats. L'interval de reintent és el menor entre el període configurat i 5 segons; no cal esperar noves sol·licituds.
- En desplegament mixt, PostgreSQL i Valkey agreguen cadascun el consum de tots els nuclis de treball. Comparteixen la vista de l'administració i registren el progrés de compromís de forma independent. La vista de l'administració és només d'observació i no es pot registrar de nou.

Quan la cua està plena, PostgreSQL reintenta abans de la propera mesura. Si el reintent també troba la cua plena, es rebutgen les noves sentències per evitar que el crident embebido esperi que la mateixa tasca alliberi espai a la cua. Valkey, en canviar identitat o base de dades, manté l'atribució anterior i espera que la cua tingui lloc lliure per lliurar-ho. El temps d'espera no compta per a la CPU. Si l'error de persistència i el detall de CPU pendent d'escriptura superen el llindar, el col·lector pausa la recepció de dades noves de la cua i reenvia el lot original. En l'aturada de PostgreSQL, `finish_input` extreu les dades restants de la cua i després es compromet el darrer lot. El reintent de lots només pot recuperar registres encara disponibles; no pot recuperar dades en memòria no compromeses abans d'una sortida anòmala del procés.

## Només escriure el consum d'emmagatzematge canviat

Cada procés acumula independentment els canvis de capacitat locals. La CPU es compromet en lot per defecte cada minut. Quan l'increment o decrement net d'emmagatzematge arriba a 128 MB, es compromet a la vora del minut. Els canvis restants esperen el proper hora en punt UTC. Les bases de dades sense canvis no generen registres. Una sortida normal, un refresc explícit o pressió de capacitat permeten comprometre amb antelació.

## Deduplicació en diversos nodes

Només es deduplica el reintent del mateix lot. Dos nodes que cadascun consumeixen 5 ms sumen 10 ms, fins i tot si els valors són idèntics. Dos nodes que cadascun afegeixen 80 MB queden a la seva pròpia màquina per comprometre a l'hora en punt, sense iniciar cap consulta entre nodes per determinar si se superen els 128 MB.

Dos nodes que cadascun afegeixen 128 MB han de sumar un increment de 256 MB. TiKV llegeix en lot dins el mateix trànsit el progrés de compromís i les files de canvi, les fusiona i escriu de forma atòmica. Un reintent per temps d'espera excedit reutilitza el número de sèrie original. Els blocs ja compromesos s'ometen i els blocs en conflicte es rellegeixen. Cada punt d'escriptura ha de tenir un número de node independent; un mateix canvi de negoci només es lliura a un punt d'escriptura.

- L'estimació local utilitza el canvi net notificat per la sessió i l'atribueix a l'hora segons el moment de recollida. PostgreSQL estima provisionalment les dades de fila; la supressió d'índex no disposa de la mida completa del valor original. En Valkey, la substitució d'un string calcula el diferencial net segons l'antiga longitud llegida pel trànsit d'escriptura; en una configuració per lots de claus amb el mateix nom, només es compta l'últim valor. La capacitat amb atribució desconeguda es llista per separat. Els canvis ja compensats abans de la notificació de la sessió no es poden restaurar.
- Quan es pot obtenir cada canvi, utilitzar `StorageBatch::record` passant el titular, l'hora de compromís i el nombre de bytes abans i després del canvi. En el minut confirmat per la font, cridar `advance` i després el `flush` del col·lector. Per a un mateix lot de canvis, només escollir una font.
- `TiKvUsageStore::storage_usage`, segons la capacitat inicial i el rang d'hores completes confirmat, retorna la capacitat final i els mil·lisegons de bytes acumulats. La consulta omet els períodes d'inactivitat i calcula directament a partir del saldo i l'interval. Si s'afegeixen 100 MB i mig hora després s'evacua tot, i si els dos canvis s'han notificat, es computen 50 MB·h.

## Determinar si s'han notificat tots els canvis

Cada node de cada motor reutilitza una sola fila de progrés de compromís. En l'arrencada del servei, es crida `register_writer` per registrar a TiKV la marca de temps d'aquest procés. Els nuclis de treball reben sol·licituds de negoci quan el registre està complet. Els números de sèrie dels lots s'incrementen per espai de claus objectiu; en la reexecució no depenen de l'ordre de tractament d'altres motors. Durant un llançament en rotació, cada punt d'escriptura en execució simultània necessita un número de node independent.

Cada hora en punt, `flush_metered` primer processa les dades ja en cua i només actualitza el progrés quan tots els blocs estan compromesos. Fins i tot si el node no té consum, només s'actualitza aquesta fila. El col·lector confirma segons l'increment lliurat. La CPU lliurada després del tancament del període s'atribueix a una hora encara no tancada; l'estimació de capacitat es registra en el moment de la recollida. No es pot restaurar canvis encara no lliurats o ja compensats.

`source_progress` retorna el número de node i l'estat. L'hora és el valor líndar no inclòs en el rang confirmat.

- `Starting` indica que el número de node està registrat i es verifica el temps de confirmació dels nodes d'aquest motor. En aquest moment no es pot escriure consum. Si la verificació falla, es pot reintentar amb el mateix número de node; no es generarà cap buit sense causa.
- `Active` indica que l'escriptura està permesa. Després d'una pèrdua de connexió del node, el progrés es manté a la darrera posició confirmada.
- `Closed` indica que s'ha completat el commit d'aturada. Quan encara hi ha punts d'escriptura actius, no cal esperar els nodes ja tancats. Quan tots els nodes estiguin tancats, es llegeix com a màxim l'última hora completa confirmada.
- `Gap` indica una presa de control anòmala, una aturada sense buidar completament o la pèrdua de registres de capacitat. Es pot continuar la recollida posterior; els reinicis no eliminen automàticament el buit.
- `Unknown` indica que existeixen escriptures no declarades. Quan no hi ha cap registre de declaració o hi ha una font desconeguda, es rebutja la confirmació.

`confirmed_usage` llegeix, dins d'una mateixa captura de TiKV, el consum de tots els nodes del motor i el de cada base de dades individualment. L'hora de confirmació és el valor mínim entre els nodes actius i els que no han reportat. Els nodes declarats només poden limitar aquest horari, però no poden demostrar per si sols que el consum és zero. El buit d'un node impedeix que totes les organitzacions del mateix motor publiquin els períodes posteriors. En la investigació, primer cal verificar el número de node, l'hora i els detalls bruts, mantenir el progrés de commit i suspendre el tancament dels períodes afectats. La reparació del buit i la reconfirmació encara no estan interconnectades.

En aquesta versió s'ha ajustat el format binari del progrés de commit. El prototip de prova d'integració utilitza un espai de claus de prova buit. La lectura del format antic produirà un error; no es pot eliminar simplement la línia de progrés i reproduir els lots antics.

Les dades de memòria no committades, la recollida duplicada del mateix esdeveniment per diversos nodes i la reproducció amb un número de lot diferent després del reinici requereixen calibratge amunt. Les dades estimades no es liquiden directament.

## Exemple de lectura

`examples/read_cpu.rs` demostra una lectura de fons fiable d'un interval confirmat. L'exemple només llegeix l'espai de claus existent i no crea recursos. Els usuaris aval haurien de consultar mitjançant la interfície de facturació de només lectura autoritzada, sense distribuir credencials de TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

La sortida primer llista el progrés dels nodes que comencen amb `source`, i a continuació cada línia conté, en ordre, el número d'usuari de la base de dades i els nanosegons de CPU. El número d'usuari zero indica que no està assignat. La numeració d'hores comença a l'època Unix i l'hora de confirmació de l'exemple s'ha de substituir per la data límit fins a la qual la font ha completat tots els reportes.
