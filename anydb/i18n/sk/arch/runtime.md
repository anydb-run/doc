# Runtime funkcií a rozšírené služby

Na základe objektového úložiska a relačnej databázy má AnyDB v tom istom procese integrovaný serverless runtime funkcií, distribuované plánované úlohy a infraštruktúru pre komunikáciu a riešenie domain bežne používanú na backend webových stránok.

## Vrstva serverless runtime funkcií

Integrovaný open-source engine Cloudflare [workerd](https://github.com/cloudflare/workerd) slúži ako serverless runtime funkcií, podporuje priamy beh kódu v JavaScript a WebAssembly a umožňuje agentom aj vývojárom nasadiť obchodnú logiku priamo vedľa dát.

- Priamy prístup k databáze, objektovému úložisku a e-mailu v tom istom procese:

  Funkcie bežia v rámci tej istej servisnej platformy AnyDB a cez vstavané viazania majú priamy prístup k databáze organizácie (len čítanie alebo čítanie a zápis), kôšu objektového úložiska a k odosielaniu e-mailov.

  Obchodný kód už nemusí ručne skladať externé reťazce pripojenia ani množstvo kľúčov tretej strany pre API, a šetrí aj dodatočné oneskorenie cez vonkajšiu sieťovú bránu.

  Zaraz ponúka správu kľúčov šifrovania, štandardné požiadavky `fetch` aj riadenie odchojej sieťovej politiky.

- Atómové publikovanie a transakčné spúšťanie udalostí:

  Kódové balíky sa atómovo publikujú a prepínajú prostredníctvom verziou manifestu; pri nasadzovaní sa automaticky synchronizuje konfigurácia príslušných plánovaných úloh.

  Vstavaný mechanizmus spúšťania udalostí na základe transakčnej odosielacej schránky databázy: pri zápise do databázy sa v tej istej transakcii registruje spúšťacia udalosť, čím sa zaistí striktná konzistencia medzi commitom dát a spustením funkcie; pri zlyhaní doručenia sa automaticky opakuje s exponenciálnym odstupovaním.

- Izolácia viacerých nájomcov a ochrana zdrojov:

  Beží v izolovanom V8 sandboxi, počet súbežných inštancií sa riadi podľa jadra a sú stanovené obmedzenia pre pamäť jednej inštancie (predvolené 64 MB) a časový limit na vykonanie (predvolené 30 sekúnd), aby sa zabránilo preťaženiu uzla chybným skriptom.

## Vrstva plánovaných úloh

Unifikovaná vrstva plánovania postavená na distribuovanom kľúč-hodnotovom základe; jeden engine pokrýva súčasne periódické úlohy databázy aj časované spúšťanie serverless funkcií, bez nutnosti samostatného nasadenia externého plánujúceho systému.

- Kompatibilita s `pg_cron` a plánovaním naprieč službami:

  V databáze je natívne kompatibilná s `pg_cron` 1.6; periódické aj jednorazové časované úlohy sa spravujú štandardným SQL a je možné prehľadať históriu vykonaní.

  Ten istý plánovací engine vie podľa rozvrhu priamo spúšťať serverless funkcie aj prúdy udalostí – vhodný napríklad pre pravidelné upratovanie dát, časované generovanie súhrnných výkazov aj periodické prebudenie agentov.

- Distribuovaná ochrana proti zdvojenému spusteniu a automatické zotavenie:

  Stav plánovania sa perzistentne ukladá v distribuovanom kľúč-hodnotovom shardu; vykonanie sa preberá pomocou bariéry epochovej generácie shardu a nájomnej zmluvy úlohy (predvolené 30 sekúnd).

  Každá splatná úloha sa v danom okamihu prevezme iba raz a to výhradne oprávneným primárnym uzlom; ak vykonávaci uzel zlyhá počas behu, po vypršaní nájomnej zmluvy ju automaticky prevezme iný uzel – ani sa nevynechá, ani sa neopakuje.

- Udalostné spúšťanie a kontrola konkurencie:

  Plánovací cyklus presne usína do najbližšieho času splatnosti a okamžite reaguje na zápis novej úlohy alebo prepnutie shardu, čím sa vyhýba vysokofrekvenčnému prázdnemu opytovaniu, ktoré by vyťažovalo CPU; zároveň obmedzuje maximálny počet súbežných operácií na jednom stroji, aby sa zabránilo preťaženiu nadol prúdiacich systémov sústredeným spustením.

## E-mail, certifikáty a riešenie domain

Pre scenár „publikácia celého webu jedným príkazom" stačí na vyžiadanie doplniť bežnú sieťovú a komunikačnú infraštruktúru na backend webu; zdieľa sa taký istý úložný systém aj súbor oprávnikov pre viacerých nájomcov:

- E-mailová služba: na vyžiadanie sa dajú zapnúť prijímanie príchovej aj odosielanie odchovej pošty, vrátane prepojenia so serverless funkciami na spracovanie e-mailov.
- Automatické získavanie certifikátov: centralizované overenie, ukladanie a distribúcia TLS certifikátov pre domény, čo zjednodušuje údržbu HTTPS pre viacero domain.
- Autoritatívne riešenie domain: vstavaná autoritatívna DNS služba cez UDP/TCP, ktorá spolu s databázou a objektovým úložiskom umožňuje kompletný hosting webu na jednom mieste.

## Ďalšie kroky

- [Prehľad architektúry](./overview.md): prehliadka vrstevnej štruktúry, riadenia viacerých nájomcov a mechanizmov prepojenia jednotlivých vrstiev.
- [Vývojové prostredie](../deploy/dev.md): rýchle spustenie jedného uzla cez Docker na vyskúšanie.
- [Referencia konfiguračných súborov](../deploy/config.md): popis konfigurácie `worker.nt`, `cron.nt`, `mail.nt` a `dns.nt`.
- [Otvorenie a nasadenie runtime funkcií](../fn/provision.md): publikovanie funkcií, nastavenie časových výrazov a správa kľúčov.
- [Riešenie domain](../dns/provision.md): autoritatívne zóny, záznamy a dynamicky generované záznamy.
- [Automatizácia certifikátov](../cert/provision.md): automatické vystavenie, obnovenie a bezrestartové teplé načítanie.
- [E-mailová služba](../mail/provision.md): aktivácia e-mailovej služby, overenie domény a konfigurácia smerovacieho účtu.
