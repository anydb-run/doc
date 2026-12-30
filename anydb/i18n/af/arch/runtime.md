# Funksie-runtime en uitbreidingsdienste

Op die fundasie van objekstoor en relasiedatabasis, integreer AnyDB binne dieselfde proses 'n sonder server-funksie-runtime, gedistribueerde geskeduleerde taakke, asook die kommunikasi- en domeininfrastruktuur wat algemeen op webwerfkante gebruik word.

## Sonder server-funksie-runtimelaag

Integreer die Cloudflare-oorkode-enjin [workerd](https://github.com/cloudflare/workerd) as die sonder server-funksie-runtime; dit ondersteun direkte uitvoering van JavaScript- en WebAssembly-kode, sodat intelligente agente en ontwikkelaars besigheidslogika direk langs die data kan plaas.

- Direk-konneksies binne dieselfde proses na die databasis, objekstoor en e-pos:

  Funksies word binne AnyDB se dieselfde diensstelsel uitgevoer; deur ingeboude bindings kan hulle direk toegang kry tot die organisasie se databasis (slegs-lees of lees-skrif), objekstoor-bakke en e-posafleweringvermoë.

  Besigheidskode hoef nie meer eksterne verbindingsrekkings en derdeparte-interface-sleutels saam te stel nie, en dit bespaar ook die bykomse vertraging van eksterne netwerkgate.

  Bied tevens versleutelingssleutelbestuur, standaard-`fetch`-versoeke en uitgaande netwerkbeleidbeheer.

- Atomaire uitgawe en transaksie-gebaseerde gebeurtenistriggering:

  Kodepakke word atoomarig uitgegee en omgeskakel volgens 'n weergaelys; tydens implementasie word die verwante geskeduleerde taak-konfigurasies outomaties gesinkroniseer.

  Ingeboude databasis-transaksie-uitslae-gebaseerde gebeurtenistriggeringsmeganisme: terwyl besigheidsdata aan die databasis geskryf word, word die trigger-gebeurtenis in dieselfde transaksie geregistreer om te verseker dat data-kommitterting en funksietriggering strik ooreenstem; mislukte lewering word outomaties met eksponensiële aftrek herhaal.

- Meerhuur-sonering en hulpbrongrepe:

  Word op 'n V8-geïsoleerde sandbak uitgevoer; die aantal gelyktydige instansies word per kern beheer, en beperkings word op 'n enkele instansie se geheue (standaard 64 MB) en 'n enkele uitvoering se timeout (standaard 30 sekondes) geplaas om te voorkom dat onregmatige skripte die knooppunt neerhaal.

## Geskeduleerde-taak-laag

'n Geïntegreerde skeduleringlaag op 'n gedistribueerde sleutel-waarde-basis; een enjin dek beide databasis-periodelike taakke en sonder server-funksie-geplande wekker, sonder dat 'n eksterne skeduleringstelsel separaat geïmplementeer hoef te word.

- Kompatibel met `pg_cron` en kruisdienste-skedulering:

  Inheems kompatible met `pg_cron` 1.6 binne die databasis; periodelike taakke en eenmalige geskeduleerde taakke kan met standaard SQL bestuur word, en die uitvoeringsgeskiedenis kan nagegaan word.

  Dieselfde skeduleringsenjin kan sonder server-funksies of gebeurtenisstrome volgens skedule direk aktiveer, geskik vir gereelde data-opskoonmaak, geskeduleerde opsomming-rapporte en intelligente agente se geskeduleerde wekker.

- Gedistribueerde herhaalvoorkoming en selfherstel van foute:

  Skeduleringsstatus word in gedistribueerde sleutel-waarde-parties permaant gemaak, met 'n partie-aeon-hek en taak-verhure (standaard 30 sekondes) vir die bewering van uitvoering.

  Elke verstreke taak word op dieselfde tydstip slegs een keer deur die geldige hoofknooppunt bewaar; as die uitvoerknooppunt halfpad neergeslaan, word dit ná die verhure se verstrik outomaties deur ander knooppunte oorgeneem, sodat dit nie misloop nie en nie twee keer uitgevoer word nie.

- Gebeurtenis-aangedrewe wekker en gelyktydigheidsbeheer:

  Die skeduleringssiklus slaap en word presies op die vroeëste verstriktyd gewek; dit reageer onmiddellik wanneer nuwe taakke geskryf word of parties wissel, om hoë-frequentie leë-poling wat CPU verbruik te vermy; gelyktydig word die maksimum gelyktydige aantal per masien beperk om te voorkom dat gesentraliseerde aktivering die afstroomstelsels oorlaai.

## E-pos, sertifikate en domeinnaam-oplosing

Vir die senario om "'n volledige webwerf met een sin live te kry", kan die algemene netwerk- en kommunikasi-infrastruktuur op webwerfkante op aanvraag geaktiveer word en deel dieselfde stoor- en meerhuur-toestemmingstelsel:

- E-posdiens: aktiveer instroom- en uitstroom-e-posvermoë op aanvraag, en ondersteun gekoppelde e-posverwerking met sonder server-funksies.
- Otomatiese sertifikaatuitgawe: sentrale verifikasie, stoor en verspreiding van domein-TLS-sertifikate, wat meer-domein HTTPS-bediening vereenvoudig.
- Oorheersende domeinnaam-oplosing: ingeboude UDP/TCP-oorheersende domeinnaam-oplossingsdiens, wat saam met die databasis en objekstoor op een plek webwerfhuisvesting voltooi.

## Volgende stappe

- [Argitektuur-opsomming](./overview.md): kyk die gelaagde struktuur, meerhuur-bestuur en die integrasiemeganismes tussen die lae na.
- [Ontwikkelingsomgewing](../deploy/dev.md): begin 'n enkelknoop-ervaring vinnig met Docker.
- [Konfigurasiebestandsverwysing](../deploy/config.md): beskou die konfigurasiebeskrywing vir `worker.nt`, `cron.nt`, `mail.nt` en `dns.nt`.
- [Funksie-runtime-aktivering en implementasie](../fn/provision.md): gee funksies uit, konfigureer skeduleringsuitdrukkings en bestuur sleutels.
- [Domeinnaam-oplosing](../dns/provision.md): oorheersende zone's, opnames en dinamies gesintegiseerde opnames.
- [Sertifikaat-automatisering](../cert/provision.md): outomatiese uitgifting, vernuwing en warm laai sonder herbegin.
- [E-posdiens](../mail/provision.md): aktiveer die e-posdiens, domeinverifikasie en roete-akkont-konfigurasie.
