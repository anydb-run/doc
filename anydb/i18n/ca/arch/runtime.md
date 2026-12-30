# Runtime de funcions i serveis d'extensió

Sobre la infraestructura d'emmagatzematge d'objectes i base de dades relacional, AnyDB integra en el mateix procés un runtime de funcions sense servidor, tasques periòdiques distribuïdes i l'infraestructura de comunicació i domini habitual al backend d'un lloc web.

## Capa de runtime de funcions sense servidor

Integra el motor obert de Cloudflare [workerd](https://github.com/cloudflare/workerd) com a runtime de funcions sense servidor, amb suport per executar codi JavaScript i WebAssembly directament, de manera que els agents i els desenvolupadors puguin desplegar la lògica de negoci just al costat de les dades.

- Connexió directa en el mateix procés a la base de dades, l'emmagatzematge d'objectes i el correu:

  Les funcions s'executen dins del mateix sistema de serveis d'AnyDB i, mitjançant vincles integrats, es pot accedir directament a la base de dades de l'organització (només lectura o lectura-escritura), als contenidors d'emmagatzematge d'objectes i a la capacitat d'enviament de correu.

  El codi de negoci no necessita ja muntar cadenes de connexió externes ni una sèrie de claus d'API de tercers, i també s'evita la latència addicional de travessar una passarel·la externa.

  Alhora, es proporcionen la gestió de claus de xifratge, peticions estàndard `fetch` i el control de polítiques de xarxa de sortida.

- Publicació atòmica i activació d'esdeveniments transaccionals:

  Els paquets de codi es publiquen i es commuten de manera atòmica mitjançant un manifest de versions; en desplegar, es sincronitzen automàticament les configuracions de tasques periòdiques associades.

  Mecanisme integrat d'activació d'esdeveniments basat en la bústia de sortida transaccional de la base de dades: en escriure a la base de dades, es registra l'esdeveniment d'activació dins de la mateixa transacció, garantint una coherència estricta entre el compromís de les dades i l'activació de la funció; en cas d'error d'entrega, es reintenta automàticament amb retrocés exponencial.

- Aïllament multitenant i baranes de recursos:

  S'executa en una sandbox d'aïllament de V8, es controla el nombre d'instàncies concurrents per nucli i es limita la memòria per instància (64 MB per defecte) i el temps d'expiració per execució (30 segons per defecte), per evitar que scripts anòmals col·lapsin el node.

## Capa de tasques periòdiques

Una capa de planificació unificada sobre la infraestructura distribuïda de fitxers clau-valor; un sol motor cobreix tant les tasques periòdiques de la base de dades com l'activació periòdica de funcions sense servidor, sense necessitat de desplegar per separat un sistema de planificació extern.

- Compatibilitat amb `pg_cron` i planificació entre serveis:

  La base de dades és natiivament compatible amb `pg_cron` 1.6; amb SQL estàndard es poden gestionar tasques periòdiques i tasques de temporització d'un sol ús, i consultar l'historial d'execucions.

  El mateix motor de planificació també pot activar directament funcions sense servidor o fluxos d'esdeveniments segons un calendari, ideal per a la neteja periòdica de dades, l'agregació temporal d'informes i l'activació periòdica d'agents.

- Prevenció de reexecucions distribuïda i autorecuperació:

  L'estat de planificació es persisteix en fragments de fitxers clau-valor distribuïts, combinant una barrera d'època de fragments i lloguers de tasques (30 segons per defecte) per reclamar l'execució.

  Cada tasca vençuda es reclama una sola vegada al mateix instant únicament pel node principal legítim; si el node d'execució falla a mig camí, un cop venç el lloguer, un altre node el pren automàticament, de manera que no es perdi cap execució ni es dupliqui.

- Activació per esdeveniments i control de concurrència:

  El bucle de planificació es desperta precisament segons l'hora de venciment més propera; quan s'insereix una tasca nova o canvia el fragment, es respon de manera immediata, evitant el consum de CPU per sondeig buit de alta freqüència; alhora, se limita el nombre màxim de tasques concurrents en un sol node per evitar que una activació massiva col·lapsi els serveis avalats.

## Correus, certificats i resolució de dominis

Orientat al scenari de «posar en línia un lloc web complet amb una sola frase», n'hi ha prou amb activar-ne els components a petició per completar l'infraestructura de xarxa i comunicació habitual al backend d'un lloc web, compartint el mateix sistema d'emmagatzematge i de permisos multitenant:

- Servei de correu: es poden activar a petició la recepció de correus entrants i l'enviament de correus sortints, amb suport per treballar en coordinació amb funcions sense servidor per processar correus.
- Sol·licitud automàtica de certificats: verificació, emmagatzematge i distribució centralitzats de certificats TLS de dominis, simplificant la gestió d'HTTPS multidomini.
- Resolució de dominis autoritativa: servei intern de resolució de dominis autoritatiu UDP/TCP que, juntament amb la base de dades i l'emmagatzematge d'objectes, permet allotjar un lloc web de manera integral.

## Propers passos

- [Resum de l'arquitectura](./overview.md): repassament de l'estructura per capes, el govern multitenant i els mecanismes d'integració entre capes.
- [Entorn de desenvolupament](../deploy/dev.md): inici ràpid d'un node únic amb Docker.
- [Referència de fitxers de configuració](../deploy/config.md): consulteu la documentació de configuració de `worker.nt`, `cron.nt`, `mail.nt` i `dns.nt`.
- [Activació i desplegament del runtime de funcions](../fn/provision.md): publicació de funcions, configuració d'expressions periòdiques i gestió de claus.
- [Resolució de dominis](../dns/provision.md): zones autoritatives, registres i registres sintètics dinàmics.
- [Automatització de certificats](../cert/provision.md): emissió i renovació automàtiques i recàrrega en calent sense reinici.
- [Servei de correu](../mail/provision.md): activació del servei de correu, verificació de dominis i configuració de comptes d'enrutament.
