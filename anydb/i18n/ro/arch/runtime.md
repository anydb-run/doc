# Runtime de funcțiuni și servicii extindibile

Peste fundația de stocare de obiecte și baze de date relaționale, AnyDB integrează în același proces un runtime de funcțiuni serverless, task-uri planificate distribuite, precum și infrastructura de comunicații și de domenii uzuală în backend-ul site-urilor web.

## Strat de runtime pentru funcțiuni serverless

Integrează motorul open-source Cloudflare [workerd](https://github.com/cloudflare/workerd) ca runtime pentru funcții serverless, permițând executarea directă a codului JavaScript și WebAssembly, astfel încât agenții inteligenți și dezvoltatorii să poată desfășura logica de business direct lângă date.

- Conectare directă în același proces la baza de date, stocarea de obiecte și serviciul de e-mail:

  Funcțiile rulează în același sistem de servicii AnyDB, permițând accesul direct la baza de date a organizației (doar citire sau citire/scriere), bucket-urile de stocare de obiecte și capacitatea de trimitere a e-mailurilor prin bindings-urile integrate.

  Codul de business nu mai trebuie să asambleze șiruri de conectare externe și o mulțime de chei de API terțe, eliminând totodată latența suplimentară asociată trecerii prin gateway-urile de rețea externă.

  Se oferă de asemenea managementul cheilor de criptare, cereri `fetch` standard și controlul politicilor de rețea pentru traficul de ieșire.

- Publicare atomică și declanșare de evenimente tranzacționale:

  Pachetele de cod sunt publicate și comutate atomic, pe baza manifestelor de versiune, iar la deploy se sincronizează automat configurația taskurilor programate asociate.

  Mecanism integrat de declanșare a evenimentelor bazat pe cozile de tranzacții ale bazei de date: în momentul în care codul de business scrie în baza de date, evenimentele de declanșare sunt înregistrate în aceeași tranzacție, garantând consistența strictă între commit-ul datelor și declanșarea funcțiilor; în caz de eșec la livrare, se efectuează automat retry cu backoff exponențial.

- Izolarea multi-tenant și guardrail-urile de resurse:

  Rulează în sandbox-uri izolate V8, cu controlul numărului de instanțe concurente pe nucleu, limite de memorie per instanță (implicit 64 MB) și timeout per execuție (implicit 30 secunde), prevenind scripturile defecte să compromită nodul.

## Strat de taskuri programate

Strat de orchestrare unificat, construit pe o bază de stocare key-value distribuită; un singur motor acoperă simultan taskurile periodice ale bazei de date și trezirea programată a funcțiilor serverless, fără a mai fi nevoie de un sistem de orchestrare extern dedicat.

- Compatibilitate cu `pg_cron` și orchestrare inter-servicii:

  Compatibilitate nativă cu `pg_cron` 1.6 în interiorul bazei de date; cu SQL standard se gestionează taskurile periodice și taskurile programate o singură dată, cu posibilitatea de a interoga istoricul de execuții.

  Același motor de orchestrare poate declanșa direct, conform unui program, funcții serverless sau fluxuri de evenimente, fiind potrivit pentru curățarea periodică a datelor, generarea periodică de rapoarte agregate și trezirea programată a agenților inteligenți.

- Prevenirea distribuită a re-execuției și autovindecarea la defectiuni:

  Starea de orchestrare este persistată în fragmente de stocare key-value distribuită, folosind bariere de epocă ale fragmentelor și lease-uri de task (implicit 30 secunde) pentru revendicarea execuției.

  Fiecare task dus la scadență este revendicat o singură dată de nodul master legitim la același punct temporal; dacă nodul de execuție pică în timpul rulării, la expirarea lease-ului alt nod preia automat execuția, asigurând că nu se pierde nicio rulare și nu se execută dublu.

- Trezire bazată pe evenimente și control al concurenței:

  Bucla de orchestrare adoarme și se trezește cu precizie la cea mai timpurie scadență, răspunzând imediat la scrierea unui task nou sau la comutarea fragmentelor, evitând polling-ul gol cu frecvență ridicată care consumă CPU; totodată, se limitează numărul maxim de concurențe pe un singur nod, prevenind un declanșament concentrat să doboare serviciile în aval.

## E-mail, certificate și rezolvare de domenii

Pentru scenariul de «a lansa un site complet cu o singură comandă», activarea pe cerință completează infrastructura de rețea și comunicare de obicei necesară pe partea de back-end, partajând același sistem de stocare și de control al accesului multi-tenant:

- Serviciu de e-mail: activare pe cerință a capacității de primire (inbound) și trimitere (outbound) a e-mailurilor, cu suport pentru procesarea e-mailurilor în legătură cu funcțiile serverless.
- Obținere automată a certificatelor: validare, stocare și distribuire centralizate a certificatelor TLS pentru domenii, simplificând operaționalizarea HTTPS pe multiple domenii.
- Rezolvare autoritară de domenii: serviciu integrat de rezolvare autoritară UDP/TCP, combinat cu baza de date și stocarea de obiecte pentru a oferi găzduire de site-uri completă într-un singur loc.

## Pașii următori

- [Prezentare generală a arhitecturii](./overview.md): repovadere a structurii pe straturi, a guvernanței multi-tenant și a mecanismelor de integrare inter-strat.
- [Mediu de dezvoltare](../deploy/dev.md): pornire rapidă a unui nod unic cu Docker.
- [Referință fișiere de configurare](../deploy/config.md): descrierea configurării pentru `worker.nt`, `cron.nt`, `mail.nt` și `dns.nt`.
- [Activare și deploy runtime pentru funcții](../fn/provision.md): publicarea funcțiilor, configurarea expresiilor programate și managementul cheilor.
- [Rezolvare de domenii](../dns/provision.md): zone autoritare, înregistrări și înregistrări sintetizate dinamic.
- [Automatizarea certificatelor](../cert/provision.md): emitere și reînnoire automată, încărcare caldă fără restart.
- [Serviciu de e-mail](../mail/provision.md): activarea serviciului de e-mail, verificarea domeniului și configurarea conturilor de rutare.
