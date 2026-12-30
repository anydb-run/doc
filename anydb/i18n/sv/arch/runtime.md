# Funktionstolkning och tilläggstjänster

På objekt­lagrings­ och relationell­databas­grund integrerar AnyDB serverlös funktionstolkning, distribuerade schemalagda uppgifter samt kommunikations­ och domän­infrastruktur vanligt förekommande i webb­platsernas bakre del – allt i samma process.

## Serverlös funktionstolkningsskikt

Cloudflares open source-motor [workerd](https://github.com/cloudflare/workerd) integreras som serverlös funktionstolkning med stöd för att direkt exekvera JavaScript- och WebAssembly-kod, så att agenter och utvecklare kan deploya sin affärs­logik direkt intill datat.

- Direkt anslutning i samma process till databas, objekt­lagring och e-post:

  Funktionerna körs inom AnyDB:s sammanhaltade tjänstesystem och kan via inbyggda bindningar direkt åtkomma organisationens databaser (läs­skyddad eller läs/skriv), objekt­lagrings­bucketar och e-post­utskicksförmåga.

  Affärs­logiken behöver inte längre sammanställa externa anslutnings­strängar och en uppsjö av tredjeparts­API-nycklar, samt undviker den extra fördröjning som ett externt nätverks­gateway medför.

  Tillhandahålls även krypterings­nyckel­hantering, standard `fetch`-anrop samt styrning av utåtriktade nätverks­policyer.

- Atomär utgivning och transaktion­baserad händels­utlösning:

  Kod­paket utges och växlas atomärt via versions­manifest; vid utgivning synkroniseras relaterade schemalagda uppgifters konfiguration automatiskt.

  Inbyggd händels­utlösning baserad på databastransaktions­sändask: när affärs­kod skriver till databasen registreras utlösnings­händelsen i samma transaktion, vilket säkerställer strikt konsistens mellan data­commit och funktionstillkallning. Vid misslyckad leverans återförsöks automatiskt med exponentiell backoff.

- Multi­tenant­isolering och resurs­gränser:

  Körs i en V8­isolerad sandbox med antalet parallella instanser reglerat per kärna. Minne per instans (standard 64 MB) och exekverings­timeout (standard 30 s) begränsas för att förhindra att defekta skript tar ner noden.

## Skikt för schemalagda uppgifter

Ett samlat schemaläggningsskikt byggt på en distribuerad nyckel-värde­plattform. En och samma motor täcker både periodiska databas­uppgifter och schemalagda vakningar av serverlösa funktioner, utan att ett externt schemaläggningssystem behöver installeras.

- Kompatibilitet med `pg_cron` och schemaläggning över tjänster:

  Databasen stöder `pg_cron` 1.6 ur ur; periodiska uppgifter och engångs­uppgifter hanteras med standard SQL, inklusive hämtning av utförande­historik.

  Samma schemaläggning­smotor kan även schematigt trigga serverlösa funktioner eller händelse­strömar, vilket passar för regelbunden data­rensning, schemalagda rapport­sammanställningar samt schemalagda vakningar av agenter.

- Distribuerat skydd mot dubbla körningar och själv­läkning vid fel:

  Schemaläggningstillståndet persists i distribuerade nyckel-värde­skivor; exekvering tilldelas med skiv­epoch­stängsel och uppgifts­lease (standard 30 s).

  Varje förfallen uppgift tillämpas exakt en gång av den giltiga primärnoden vid en given tidpunkt. Om en exekverings­nod kraschar mitt i körningen övertar en annan nod automatiskt efter att lease löpt ut – varken uppgifter missas eller dubbla körningar uppstår.

- Händels­drivna vakningar och kon­kurrens­kontroll:

  Schemaläggningssykeln sover exakt till den tidigaste förfallotidpunkten och vaknar omedelbart vid nya uppgiftsskrivningar eller skiv­byten, vilket undviker CPU­slösande hög­frekvens­polning. Max antalet parallella körningar per maskin begränsas samtidigt för att skydda downstream mot samlade utlösningar.

## E-post, certifikat och domänupplösning

För scenariot »sätta upp en komplett webb­plats med ett enda kommando« kan de nätverks­ och kommunikations­infrastrukturer som normalt ingår i en webb­plats bakre del aktiveras på begäran, allt delande samma lagrings­ och multi­tenant­behörighetssystem:

- E-posttjänst: Inkommande och utgående e-post kan aktiveras vid behov, med stöd för koppling till serverlösa funktioner för e-post­hantering.
- Automatiserad certifikat­ansökan: Domän­baserade TLS-certifikat verifieras, lagras och levereras centralt, vilket förenklar HTTPS-drift för flera domäner.
- Auktoritativ domän­upplösning: Inbyggd UDP/TCP-auktoritativ DNS-tjänst som i kombination med databas och objekt­lagring möjliggör komplett webb­plats­hosting ur ett och samma ställe.

## Nästa steg

- [Arkitektur­översikt](./overview.md): Genomgång av skikts­struktur, multi­tenant­styrning och integrations­mekanis­mer mellan skikten.
- [Utvecklings­miljö](../deploy/dev.md): Snabb start av en enskild nod med Docker för prövning.
- [Konfigurations­referens](../deploy/config.md): Beskrivningar av konfigurationen för `worker.nt`, `cron.nt`, `mail.nt` och `dns.nt`.
- [Aktivering och utgivning av funktionstolkning](../fn/provision.md): Utnämna funktioner, konfigurera schemalägg­nings­uttryck och hantera nycklar.
- [Domänupplösning](../dns/provision.md): Auktoritativa zoner, poster och dynamiskt genererade poster.
- [Automatiserade certifikat](../cert/provision.md): Automatisk utfärdande, förnyelse och heta laddning utan omstart.
- [E-posttjänst](../mail/provision.md): Aktivering av e-posttjänst, domän­verifiering och konfiguration av rutterings­konton.
