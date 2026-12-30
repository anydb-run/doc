# Runtime za funkcije i proširene usluge

Iznad temelja skladištenja objekata i relacijske baze podataka, AnyDB unutar istog procesa integrira serverless runtime za funkcije, distribuirane planerske zadatke te komunikacijsku i domensku infrastrukturu koju web-pozadinske usluge najčešće koriste.

## Sloj serverless runtimea za funkcije

Integrira Cloudflareov otvoreni [workerd](https://github.com/cloudflare/workerd) kao serverless runtime za funkcije; podržava izravno pokretanje JavaScript i WebAssembly koda te omogućuje agentima i razvojnicima da poslovanu logiku izravno postavljaju pored podataka.

- Izravna veza s bazom podataka, skladištem objekata i poštom u istom procesu:

  Funkcije se izvršavaju u istom sustavu usluga AnyDB-a; putem ugrađenih vezivanja izravno se pristupa bazi podataka organizacije (samo za čitanje ili za čitanje i pisanje), korpama skladišta objekata i mogućnostima slanja e-pošte.

  Poslovni kod više ne zahtijeva sastavljanje vanjskih narki povezivanja niti niza ključeva API-jeva trećih strana, čime se izbjegava i dodatna latencija prilikom komunikacije preko vanjskih mrežnih kapija.

  Uključuje i upravljanje ključevima za šifriranje, standardne `fetch` zahtjeve te kontrolu politika izlaznog prometa u mreži.

- Atomsko objavljivanje i okidanje događaja unutar transakcija:

  Paketi koda atomski se objavljuju i prebacuju putem manifesta verzija, a pri postavljanju automatski se usklađuje konfiguracija povezanih planerskih zadataka.

  Ugrađen mehanizam okidanja događaja temeljen na sandučiću za slanje (outbox) u transakcijama baze podataka: dok poslovni kod piše u bazu, u istoj transakciji registrira se događaj okidača, osiguravajući strohu usklađenost potvrde podataka i okidanja funkcije; neuspješna isporuka automatski se ponavlja s eksponencijalnim povlačenjem.

- Izolacija više najamnika i zaštitna ograničenja resursa:

  Pokreće se u V8 izoliranim sandbox okruženjima; broj istovremenih instanci kontrolira se po jezgri, a za svaku instancu ograničava se memorija (zadano 64 MB) i vrijeme izvođenja po jednoj izvršnji (zadano 30 sekundi), sprečavajući da iznimni skripti sruše čvor.

## Sloj planerskih zadataka

Jedinstveni sloj upravljanja rasporedom izgrađen na distribuiranom temelju ključ-vrijednost; jedini pokretač istovremeno pokriva periodične zadatke baze podataka i planirano buđenje serverless funkcija, bez potrebe za zasebnim postavljanjem vanjskog sustava upravljanja rasporedom.

- Podrška za `pg_cron` i upravljanje rasporedom među uslugama:

  Unutar baze podataka izvorno podržava `pg_cron` 1.6; standardnim SQL-om upravlja se periodičnim i jednokratnim planiranim zadacima, a može se i izvući povijest izvršenja.

  Isti pokretač upravljanja rasporedom može i izravno, po rasporedu, okinuti serverless funkcije ili tokove događaja, što odgovara redovnom čišćenju podataka, planiranom zbrajanju izvještaja i periodičnom buđenju agenata.

- Distribuirana zaštita od višestrukog izvršenja i samooporavak:

  Stanje upravljanja rasporedom trajno se pohranjuje u distribuirane ključno-vrijednosne fragmente; uz pomoć ograde po epohi fragmenta i ugovora o zadatku (zadano 30 sekundi) vrši se preuzimanje izvršenja.

  Svaki dosuo zadatak u danom trenutku preuzima se točno jednom od strane valjanog primarnog čvora; ako čvor za izvršenje prestane raditi tijekom izvođenja, nakon isteka ugovora drugi čvor automatski preuzima, čime se osigurava ni propušteno ni višestruko izvršenje.

- Buđenje događajem i kontrola konkurentnosti:

  Petlja upravljanja rasporedom točno se spava i budi prema najranijem roku, odmah reagira na upis novog zadatka ili promjenu fragmenta, izbjegavajući često prazno polaganje koje troši CPU; istovremeno ograničava najveći broj istovremenih operacija po stroju, sprječavajući da koncentrirano okidanje preoptereći sljedeće usluge.

## E-pošta, certifikati i rješavanje domena

Za scenario «pokretanje kompletne web stranice jednim zahtjevom», aktiviranjem po potrebi nadopunjuje se uobičajena mrežna i komunikacijska infrastruktura za pozadinske web usluge, uz zajednički sustav skladištenja i prava pristupa za više najamnika:

- Usluga e-pošte: po potrebi aktivirajte primanje prilazne i slanje odlazne e-pošte te podržite suradnju s serverless funkcijama za obradu pošte.
- Automatizacija certifikata: centralno provjerite, pohranite i distribuirajte TLS certifikate domena, pojednostavljajući upravljanje HTTPS-om s više domena.
- Autoritativno rješavanje domena: ugrađena autoritativna služba rješavanja domena putem UDP/TCP; uz bazu podataka i skladište objekata omogućuje sveobuhvatan hosting stranica.

## Sljedeći koraci

- [Pregled arhitekture](./overview.md): pogled na hijerarhijsku strukturu, upravljanje više-najamničkim sustavom i mehanizme integracije slojeva.
- [Razvojno okruženje](../deploy/dev.md): brzo pokretanje iskustva s jednim čvorom pomoću Docker-a.
- [Referenca konfiguracijskih datoteka](../deploy/config.md): pregled opisa konfiguracije `worker.nt`, `cron.nt`, `mail.nt` i `dns.nt`.
- [Aktivacija i postavljanje runtimea za funkcije](../fn/provision.md): objavljanje funkcija, konfiguriranje cron izraza i upravljanje ključevima.
- [Rješavanje domena](../dns/provision.md): autoritativne zone, zapisi i dinamički sintetski zapisi.
- [Automatizacija certifikata](../cert/provision.md): automatsko izdavanje, obnova i vruće učitavanje bez ponovnog pokretanja.
- [Usluga e-pošte](../mail/provision.md): aktiviranje usluge e-pošte, provjera domena i konfiguracija računa za usmjeravanje.
