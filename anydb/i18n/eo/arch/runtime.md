# Funkcia Rulumilo kaj Etendaj Servoj

Sur objekta stokejo kaj relaĉa datumuma bazo, AnyDB en sama procezo integris sen-servilan funkcian rulumilon, disdonitajn horarigitajn taskojn kaj la komunikan kaj domenan infrastrukturon, kiujn ret-servoj kutime bezonas.

## Sen-servila Funkcia Rulumila Nivelo

Integris la malfermfontan motoron de Cloudflare [workerd](https://github.com/cloudflare/workerd) kiel sen-servilan funkcian rulumilon; subtenas rektan ekzekuton de JavaScript kaj WebAssembly-kodo, per kio agentoj kaj programistoj povas rekte disdoni negoco-logikon apud la datumoj.

- Sam-procesa rektakonekto al datumumo, objekta stokejo kaj poŝto:

  Funkcioj ruliĝas ene de la sama serva sistemo de AnyDB; per enmetitaj ligiloj ili rekte aliras la datumujon de la propra organizaĵo (nur-lega aŭ leg-skriba), la objekta stokejon kaj la poŝta sendadon.

  Negoco-kodo ne plu bezonas kunmeti eksterajn konekto-ŝnurojn kaj multajn tri-partiajn interfacaŭtajn ŝlosilojn, kaj ankaŭ evitas la aldovan malrapidecon de interretaj portalaj gastujoj.

  Kaj ankaŭ provizas ŝlosilan ĉifriĝan administradon, standardan `fetch`-petojn kaj foriran retan politikan kontrolon.

- Atoma publikigo kaj transakciaj event-trajloj:

  Kodaj pakoj estas atomare publikigitaj kaj ŝaltitaj per versio-manifestoj; ĉe disdonado, la ligitaj horarigitaj taskaj agordoj aŭtomate sinkroniĝas.

  Enmetita event-trajla mekanismo bazita sur datumuma transakcia sendoskatolo: kiam la negoco skribas al la datumumo, en la sama transakcio registras trajlojn; tiel garantias strihe kongruecon de datum-komisiigo kaj funkcio-trajlo; fiaskaj liveroj aŭtomate riprovas per eksponencia ripozigo.

- Multutentara izolado kaj resursaj gardbaroj:

  Ruliĝas per V8 izola ĥaos-ĝardeno; laŭ nukleo kontrolo de paralelaj instancoj; limoj por unuopa instanca memo (defaŭle 64 MB) kaj unuopa ekzekuta tempolimo (defaŭle 30 sekundoj) por preventi ke anormalaj skriboj trafu la nodojn.

## Horarigita Taska Nivelo

Unueca ordata nivelo konstruita sur disdonita ŝlosil-valora bazo; unu motoro kovras ambaŭ datumuman periodan taskon kaj sen-servilan funkcian horarigitan vekadon, sen bezono de aparta eksterordata sistemo.

- Kompatibla kun `pg_cron` kaj inter-serva ordonado:

  En la datumumo enskribe komatibi kun `pg_cron` 1.6; per norma SQL administreblas periodaj kaj unufojaj horarigitaj taskoj, kaj oni povas enigi la ekzekcian historion.

  La sama ordata motoro ankaŭ povas laŭ plano rekte trajli sen-servilan funkcion aŭ event-fluon, taŭge por perioda datum-purigo, horarigita raporto-sumigo kaj horarigita vekado de agentoj.

- Disdonita prevento de dubla ekzekto kaj aŭtomata riparo:

  Ordata stato daŭripas en disdonitaj ŝlosil-valora fragmentoj, kun fragmenta epoka gardbaro kaj taska lokigo (defaŭle 30 sekundoj) por preni la ekzekton.

  Ĉiu alvenanta tasko en la sama momenta punkto estas nur unufoje prena de la leĝa ĉefnodo; se ekzekta nodo meze malkonas, kiam la lokigo finiĝas, alia nodo aŭtomate prenas la kontrolon – neniu tasko estas forgesita nek duoble ekzekcita.

- Event-trajla vekado kaj konkurenteco-administrado:

  Ordata ciklo precize dormas kaj vekiĝas laŭ la plej frua alveninta tempopunkto; ĉe skribo de nova tasko aŭ fragmenta ŝaltado, tuj reagas, evitanta ke altfrekvencaj malplenaj cikloj konsumu CPU; samtempe limigas la maksimuman konkurencan nombron por unuopa maŝino, por preventi ke koncentraj trajloj trafu la malsupran nivelon.

## Poŝto, Atestadoj kaj Domena Rezolvo

Por la scenaro "per unu frazo liveri kompletan ret-paĝon", alpete aktivigeblas kompletigi la kutiman retnan kaj komunikan infrastrukturon de ret-paĝaj malantaŭaj servoj, dividante la saman stokejon kaj multutentaran permesan sistemon:

- Poŝta servo: alpete aktivigeblas enira poŝtrajno kaj fora poŝsendo, kun kapablo de kunagado kun sen-servilaj funkcioj por trakti poŝton.
- Atestataŭtomata peto: centra verifiko, stoko kaj disdonado de TLS-atestoj de domenoj, simpligante multdomenan HTTPS-administradon.
- Autoritata domena rezolvo: enmetita UDP/TCP autoritata domena rezolva servo, kun datumumo kaj objekta stokejo unu-foje kompletigante ret-aloĝigon.

## Sekva Paŝo

- [Arkitektura Superrigardo](./overview.md): Rekonsideru la ŝutan strukturon, multutentaran administradon kaj la integran mekanikon de ĉiu nivelo.
- [Programista Medio](../deploy/dev.md): Rapide lanĉu ununodan ekperon per Docker.
- [Agorda Dosiera Referenco](../deploy/config.md): Konsultu la agordajn priskribojn de `worker.nt`, `cron.nt`, `mail.nt` kaj `dns.nt`.
- [Funkcia Rulumila Aktivigo kaj Disdonado](../fn/provision.md): Publikigu funkciojn, agordu horarigitajn esprimojn kaj administru ŝlosilojn.
- [Domena Rezolvo](../dns/provision.md): Autoritaj zonoj, registradoj kaj dinamike sintezitaj registradoj.
- [Atestataŭtomateco](../cert/provision.md): Aŭtomata subskribo, renovigo kaj nul-redona varma ŝargado.
- [Poŝta Servo](../mail/provision.md): Aktivigo de poŝta servo, domena kontrolo kaj ŝuta konto-agordigo.
