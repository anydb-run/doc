# Runtime funkcij in razširitvene storitve

Na podlagi objektovne shrambe in relacijske baze podatkov AnyDB v istem procesu združuje serverless runtime funkcij, razporejene urejene naloge ter komunikacijsko in domensko infrastrukturo, pogosto uporabljeno na strežniški strani spletnih mest.

## Sloj za serverless runtime funkcij

Vgrajen je odprtokoden Cloudflarejev motor [workerd](https://github.com/cloudflare/workerd) kot serverless runtime funkcij; omogoča neposredno izvajanje kode JavaScript in WebAssembly, kar agentom in razvijalcem omogoča, da poslovno logiko namestijo neposredno ob podatkih.

- Neposreden dostop v istem procesu do baze podatkov, objektovne shrambe in e-pošte:

  Funkcije delujejo v okviru iste servisne infrastrukture kot AnyDB; prek vgrajenih vezi je na voljo neposreden dostop do baze podatkov organizacije (samo za branje ali branje in pisanje), vedrov objektovne shrambe in zmogljivosti pošiljanja e-pošte.

  Poslovna koda se ne mora več ukvarjati s sestavljanjem zunanjih nizov za povezavo niti z zbiranjem ključev tretjih ponudnikov API, hkrati pa se izogne dodatni zakasnitvi, ki bi jo povzročil prehod zunanjih omrežnih vrat.

  Hkrati zagotavlja upravljanje kriptografskih ključev, standardne zahteve `fetch` in nadzor politike odhodnega omrežja.

- Atomska objava in sprožanje dogodkov prek transakcij:

  Kodni paketi se atomske objavijo in preklopijo prek manifests različic; med namestitvijo se samodejno uskladijo povezane nastavitve urejenih nalog.

  Vgrajen mehanizem sprožanja dogodkov na podlagi transakcijskega pošiljnika baze podatkov: ob zapisovanju poslovnih podatkov se v isti transakciji zabeleži sprožilni dogodek, kar zagotovi strogo skladnost med potrjevanjem podatkov in sprožitvijo funkcije; ob neuspešni dostavi se samodejno ponovi z eksponentnim odlašanjem.

- Izolacija več najemnikov in omejevalniki virov:

  Delovanje v izoliranih V8 peskovnikih, nadzor števila soizvrševanih instanc po jedru ter omejevanje spomina na instanco (privzeto 64 MB) in časa izvajanja na povabilo (privzeto 30 s), da nevarni skripti ne bi zrušili vozla.

## Sloj urejenih nalog

Združen razporejevalni sloj, zgrajen na razporejeni ključ-vrednostni podlagi; en pogon hkrati pokrije obdobje nalog baze podatkov in urejeno budenje serverless funkcij, brez potrebe po ločeno nameščenem zunanjem razporejevalnem sistemu.

- Združljivost s `pg_cron` in razporejanje med storitvami:

  V bazi podatkov je vztrajna združljivost s `pg_cron` 1.6; obdobje in enkratne urejene naloge se upravljajo s standardnim SQL, možno je tudi vpogled v zgodovino izvajanja.

  Isti razporejevalni pogon lahko po načrtu neposredno sproži serverless funkcije ali tok dogodkov, kar je primerno za redno čiščenje podatkov, urejene povzetke poročil in urejeno budenje agentov.

- Razporejeno preprečevanje podvojenega zagona in samodejno obnavljanje po napakah:

  Stanje razporejanja se trajno shranjuje v razporejenih ključ-vrednostnih fragmentih; v kombinaciji s pregradami fragmentarske dobe in najemom opravil (privzeto 30 s) se izvajanje samodejno prevzame.

  Vsako zapadlo opravilo v istem trenutku prevzame le enkrat veljavno vmesno vozlišče; če izvajalno vozlišče pade med izvajanjem, po poteku najema ga samodejno prevzame drugo vozlišče – brez zamud in brez podvojenega izvajanja.

- Zbuditev na podlagi dogodkov in nadzor hkratnosti:

  Zanka razporejanja natančno spi in se zbudi po najzgodnejšem roku zapadlosti; ob zapisu novega opravila ali preklapljanju fragmenta takoj odzove, da se izogne pogostemu praznemu kroženju, ki porablja CPU; hkrati omezi največjo hkratnost na posameznem stroju, da prepreči, da bi koncentrirano sprožanje obremenilo podrejene storitve.

## E-pošta, certifikati in reševanje imen

Za scenarje »objava celotnega spletnega mesta v eni povedi« je dovolj, da se po potrebi omogoči in tako dopolni običajno omrežno in komunikacijsko infrastrukturo strežnega dela spletnega mesta; vse skupaj deli isti sistem shranjevanja in večstanarska dovoljenja:

- Storitev e-pošte: po potrebi omogočite sprejem in pošiljanje sporočil ter podprto obdelavo e-pošte v povezavi s funkcijami brez strežnika.
- Samodejno pridobivanje certifikatov: centralizirano validiranje, shranjevanje in distribucija TLS certifikatov za domene, s čimer se poenostavi vodenje HTTPS za več imen.
- Avtoritativno reševanje imen: vgrajena storitev UDP/TCP avtoritativnega reševanja imen, ki skupaj z bazo podatkov in shranjevanjem objektov omogoča celovito gostovanje spletnega mesta na enem mestu.

## Naslednji koraki

- [Pregled arhitekture](./overview.md): povzetek plastične strukture, upravljanja večstanarnosti in mehanizmov integracije na vseh ravneh.
- [Razvojno okolje](../deploy/dev.md): hiter zagon enega vozlišča z Dockerjem.
- [Referenca konfiguracijskih datotek](../deploy/config.md): razlaga nastavitev `worker.nt`, `cron.nt`, `mail.nt` in `dns.nt`.
- [Odpiranje in namestitev funkcij](../fn/provision.md): objava funkcij, nastavljanje časovnih izrazov in upravljanje ključev.
- [Reševanje imen](../dns/provision.md): avtoritativni območji, vnosi in dinamično sestavljeni vnosi.
- [Samodejno pridobivanje certifikatov](../cert/provision.md): samodejno izdajanje, podaljšanje in tople nalaganje brez ponovnega zagona.
- [Storitev e-pošte](../mail/provision.md): omogočanje storitve e-pošte, preverjanje domene in nastavitev usmerjevalnih računov.
