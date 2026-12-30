# Funktsioonide ajajaminek ja laiendusteenused

Objektide salvestuse ja suhtarvuti andmebaasi alusel integreerib AnyDB samas protsessis serverlessi funktsioonide ajajameku, jaotatud ajastatud ülesanded ning veebiserveri tagaküljele tavaliselt vajalikud suhtlus- ja domeeniinfrastruktuuri.

## Serverlessi funktsioonide ajajameku kiht

Integreeritud Cloudflare'i avatud allika mootor [workerd](https://github.com/cloudflare/workerd) serverlessi funktsioonide ajajamekuna, mis toetab otse JavaScripti ja WebAssembly koodi käitamist, võimaldades agenditel ja arendajatel ärilogikat otse andmete kõrval paigutada.

- Otse samas protsessis andmebaasi, objektide salvestuse ja e-posti kasutamine:

  Funktsioonid töötavad AnyDB samas teenuseseemes ja sisseehitatud sidemete kaudu on otse juurdepääs organisatsiooni andmebaasile (ainult lugemiseks või lugemine ja kirjutamine), objektide salvestuse paagidele ja e-posti saatmise võimalustele.

  Ärikood ei vaja enam väliseid ühendussilmeid ega hulk kolmande osapoolte liidesevõtmeid ning säästab lisalaienust, mis tekiks välisvõrgu porte kaudu liikumisel.

  Pakub ka šifrivõtmete haldust, standardse `fetch` päringuid ning väljumisi võrguettevõtetega seotud poliitikate kontrolli.

- Atoomne avaldamine ja transaktioonipõhine sündmuste käivitamine:

  Koodipakke avaldatakse ja lülitatakse üle atomaarversiooniloendite abil; paigaldamisel sünkroniseeritakse automaatselt seotud ajastatud ülesannete seadistused.

  Sisseehitatud andmebaasi transaktioonipõhine väljakauba sündmuste käivituse mehhanism: ärikirjutamisel registreeritakse sama transaktsiooni raames käivitavat sündmust, tagades andmete kinnitamise ja funktsiooni käivitamise range kooskõla; edastamise ebaõnnestumisel toimub automaatne uuesti katseksitamine eksponentsiaalse taganemise põhimõttel.

- Mitme tenanti eraldus ja resursssirgete kaitseraamid:

  Töötab V8 isoleeritud liivakastis; konkureerivate instantside arv piiratakse tuuma kaupa ning ühe instantsi mälu (vaikimisi 64 MB) ja ühe käigutamise ajaületus (vaikimisi 30 s) on piiratud, et vältida ebakorraliku skripti mõju ühele sõlmese.

## Ajastatud ülesannete kiht

Ühendatud ajastamise kiht, mis rajatud jaotatud võtme-väärtuse aluspõhjal; üks mootor katavad korraga andmebaasi perioodilised ülesanded ja serverlessi funktsioonide ajastatud ärkamine, nii et eraldi väliseid ajastussüsteeme paigaldada pole vaja.

- Ühilduv `pg_cron`-iga ning teenusteülese ajastusega:

  Andmebaasis on sisseehitatud ühilduvus `pg_cron` 1.6-ga; standardse SQL-iga saab hallata perioodilisi ja üksikuid ajastatud ülesandeid ning pärida käigutamise ajalugu.

  Sama ajastusmootor suudab plaani järgi otse käivitada serverlessi funktsiooni või sündmuste voogu, mis sobib andmete perioodilise puhastuse, ajastatud kokkuvõttearuannete koostamise ja agendite ajastatud ärkamise jaoks.

- Jaotatud korduvate käivitamiste ennetamine ja rikest ise taastumine:

  Ajastamise olek on püsivalt salvestatud jaotatud võtme-väärtuse lõikudesse, kasutades lõigu epoohe valetit ja ülesande lasingi (vaikimisi 30 sekundit) tegevuse kinnitamiseks.

  Iga tähtaega saavutanud ülesanne kinnitatakse samal ajahetkel ainult kord, seda teeb legitiimne peasõlm; kui tegevussõlm vahepeal lakkab töötamast, võtavad lasingu aegumisel teised sõlmed automaatselt üle, nii et ühegi tegevuse ei jää ära ega korduks.

- Sündmusjuhtimise ärkamine ja samaaegsuse kontroll:

  Ajastamise tsükkel magab ja ärkab täpselt varaseima tähtaegu järgi, reageerib kohe uute ülesannete kirjutamisel või lõigu vahetumisel, vältides sagedast tühja küsitlust, mis tarbib CPU-d; samal ajal piiratakse ühe sõlme maksimaalset samaaegsust, et takistada koondkäivitamist, mis võiks allvoolu teenuseid alla suruda.

## E-post, sertifikaadid ja domeenide lahutamine

«Täie veebisaidi käivitamine ühe lausega» stsenaariumis saab vajadusel lubada veebisaidi tagaosa jaoks tavaliste võrgu- ja suhtlusinfstruktuuri täiendamise, jagades sama salvestus- ja paljuüürija lubade süsteemi:

- E-kirja teenus: vajadusel lubada sissevõtmise ja väljasaatmise võimekust ning koostööd serverita funktsioonidega e-kirjade töötlemiseks.
- Sertifikaatide automaatne taotlemine: domääninimede TLS sertifikaatide keskeine kontrollimine, salvestamine ja edastamine, lihtsustades mitme domääniga HTTPS haldamist.
- Autoritatiivne domeenide lahutamine: sisseehitatud UDP/TCP autoritatiivne domeenide lahutamise teenus, mis koos andmebaasiga ja objektisalvestusega võimaldab saidi majutamist ühes kohas lõpetada.

## Järgmised sammud

- [Arhitektuuri ülevaade](./overview.md): vaata üle kihiline struktuur, paljuüürija juhtimine ja iga kihi integreerimise mehanismid.
- [Arenduskeskkond](../deploy/dev.md): käivita Dockeriga kiiresti ühe sõlme proovikasutus.
- [Konfiguratsiooni failide viide](../deploy/config.md): vaata `worker.nt`, `cron.nt`, `mail.nt` ja `dns.nt` konfiguratsiooni kirjeldust.
- [Funktsioonide rajasutuse käivitamine ja paigaldamine](../fn/provision.md): avalda funktsioonid, seadista ajastuse avaldised ja halda võtmeid.
- [Domeenide lahutamine](../dns/provision.md): autoritatiivsed vööndid, kirjed ja dünaamiliselt koostatud kirjed.
- [Sertifikaatide automatiseerimine](../cert/provision.md): automaatne väljastamine, uuendamine ja uuestikäivitamata kuuma laadimine.
- [E-posti teenus](../mail/provision.md): e-posti teenuse käivitamine, domeeni verifitseerimine ja suundamiskontode seadistamine.
