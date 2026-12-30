# Koha e ekzekutimit të funksioneve dhe shërbimet e zgjeruara

Mbi bazën e ruajtjes së objekteve dhe të bazës së të dhënave relacionale, AnyDB integron në të njëjtin proces kohën e ekzekutimit të funksioneve pa server, detyrat e caktuara me orë të shpërndara, si dhe infrastrukturën e komunikimit dhe emrave të fushave, e përdorur zakonisht në backend të faqeve të internetit.

## Shtresa e kohës së ekzekutimit të funksioneve pa server

Integron motorin e burimeve të hapura të Cloudflare, [workerd](https://github.com/cloudflare/workerd), si kohë ekzekutimi për funksione pa server, duke mbështetur ekzekutimin e drejtpërdrejtë të kodit JavaScript dhe WebAssembly, duke lejuar që agjentët dhe developer-at ta vendosin logjikën e biznesit direkt pranë të dhënave.

- Lidhje e drejtpërdrejtë në të njëjtin proces me bazën e të dhënave, ruajtjen e objekteve dhe email-in:

  Funksionet ekzekutohen brenda të njëjtës sisteme të shërbimeve të AnyDB-s dhe, përmes lidhjeve të integruara, mund të aksesojnë direkt bazën e të dhënave të organizatës (vetëm lexim ose lexim-shkrim), kubet e ruajtjes së objekteve dhe aftësinë e dërgimit të email-it.

  Kodi i biznesit nuk ka më nevojë të kompozojë vargrat e lidhjeve të jashtme dhe një sërë kyçesh ndërfaqesh të palëve të treta, as nuk pëson vargun shtesë të portave të jashtme të rrjetit.

  Ofron gjithashtu menaxhimin e kyçeve të kriptimit, kërkesat standarde `fetch` dhe kontrollin e politikave të rrjetit të daljes.

- Publikim atomik dhe ndezje e ngjarjeve transaksionale:

  Paketat e kodit publikohen dhe ndërrohen atomikisht me anë të listave të versioneve, me sinkronizim automatik të konfiguracionit të detyrave të caktuara me orë të lidhura gjatë vendosjes.

  Mekanizëm i integruar i ndezjes së ngjarjeve bazuar në kutinë dërgese transaksionale të bazës së të dhënave: kur biznesi shqeson në bazën e të dhënave, ngjarjet e ndezjes regjistrohen brenda të njëjtës transaksioni, duke siguruar që dërgesa e të dhënave dhe ndezja e funksionit të jenë të përshtatshme rreptësisht, me përsëritje automatike me terheqje eksponenciale në rast dështimi të dorëzimit.

- Izolimi i shumë-klientëve dhe kufizimet e burimeve:

  Egzekutohet brenda sandbox-it të izoluar V8, me kontroll të numrit të instanceve konkurente për bërthamë, dhe me kufizime për kujtesën e një instance (64 MB si parazgjedhje) dhe kohën maksimale të një ekzekutimi (30 sekonda si parazgjedhje), për të parandaluar që skriptat me anomali të rrëzojnë nyjën.

## Shtresa e detyrave të caktuara me orë

Shtresë e unifikuar e planifikimit e ndërtuar mbi bazën e shpërndarjes me çelës-vlerë, ku një motor i vetëm mbulon njëkohësisht detyrat periodike të bazës së të dhënave dhe ndezjet me orë të funksioneve pa server, pa nevojë për vendosje të një sistemi të jashtëm planifikimi.

- Konfigurueshëm me `pg_cron` dhe planifikim ndërsjeshmëror:

  Brenda bazës së të dhënave, konfigurueshëm natyrisht me `pg_cron` 1.6, me menaxhim të detyrave periodike dhe njëherëse përmes SQL-it standard, si dhe me akses historikut të ekzekutimeve.

  I njëjti motor i planifikimit mund të ndezë direkt sipas planit funksione pa server ose rrjedha ngjarjesh, i përshtatshëm për pastrim periodik të të dhënave, raporte të caktuara me orë dhe ndezje periodike të agjentëve.

- Parandalimi i përsëritjes së ekzekutimeve në mënyrë të shpërndarë dhe vetëriparimi nga dështimet:

  Gjendja e planifikimit ruhet në shume çelës-vlerë të shpërndara, duke përdorur varku i epokës së shumit dhe qirasovani të detyrave (në mënyrë të parazgjedhur 30 sekonda) për të marrë ekzekutimin.

  Cdo detyrë e ardhur në afat në të njëjtin moment merret një herë vetëm nga nyja kryesore e ligjshme; nëse nyja e ekzekutimit rrëzohet gjatë procesit, pas skadimit të qirasovanit, nyjet e tjera e marrin automatikisht — asnjë detyrë nuk humbet dhe nuk ekzekutohet dy herë.

- Gjatimi i ngjizur nga ngjarjet dhe kontrolli i konkurencës:

  Cikli i planifikimit fjetet me saktësi deri te ora më e hershme e ardhshme, zgjohet menjëherë kur shkruhen detyra të reja ose kur ndodh ndërrimi i shumave, duke shmangur konsumin e tepërt të CPU-së nga rrotullimet e zbrazëta me frekuencë të lartë; gjithashtu kufizon konkurencën maksimale në një nyje, për të parandaluar që shpërthimet e bashkuara të rrëzojnë poshtëm.

## Postë, certifikata dhe rezolvimi i emrave të domenave

Në skenat e 'publikimit të një faqeje të plotë me një fjali', mjafton aktivizimi sipas nevojës për të plotësuar infrastrukturën e zakonshme të rrjetit dhe komunikimit të anashfaqes, me ndarjen e të njëjtës sisteme ruajtjeje dhe të drejtash shumë-klientësh:

- Shërbimi i postës: aktivizohet sipas nevojës për marrjen e postës hyrëse dhe dërgimin e postës dalëse, me mbështetje për përpunim të postës përmes funksioneve pa-server.
- Kërkesa automatike e certifikatave: verifikim, ruajtje dhe shpërndarje e qendrueshme e certifikatave TLS të emrave të domenave, thjeshtim i administrimit HTTPS me shumë domene.
- Rezolvim autoritativ i emrave të domenave: shërbim i integruar i rezolvimit autoritativ UDP/TCP, i cili bashkë me bazën e të dhënave dhe ruajtjen e objekteve plotëson mirëmbajtjen e faqes në një vend.

## Hapi tjetër

- [Përmbledhje arkitekture](./overview.md): përsëritja e strukturës shtresore, qeverisja shumë-klientësh dhe mekanizmet e integrimit të secilës shtresë.
- [Ajëtori i zhvillimit](../deploy/dev.md): nisje e shpejtë e një nyjeje me Docker për përvojë.
- [Udhëzues i skedarëve të konfigurimit](../deploy/config.md): shikoni shpjegimet e konfigurimit për `worker.nt`, `cron.nt`, `mail.nt` dhe `dns.nt`.
- [Aktivizimi dhe vendosja e ekzekutorit të funksioneve](../fn/provision.md): publikimi i funksioneve, konfigurimi i shprehjeve të planifikuara dhe administrimi i kyçe.
- [Rezolvimi i emrave të domenave](../dns/provision.md): zonat autoritative, regjistrat dhe regjistrat e sintezuar dinamikisht.
- [Automatizimi i certifikatave](../cert/provision.md): nënshkrim automatik, rinovim dhe ngarkim i nxehtë pa ndalim.
- [Shërbimi i postës](../mail/provision.md): aktivizimi i shërbimit të postës, verifikimi i domenit dhe konfigurimi i llogarive të drejtimit.
