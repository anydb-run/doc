# anydb_usage

Grupskribi la CPU-tempon kaj stokŝanĝojn de diversaj organizaĵoj en TiKV. Antaŭaj petoj transdonas nur inkrementojn al la loka vico. La servoj PostgreSQL kaj Valkey uzas `UsageReceiver::into_metered` kaj skribas nur fakturadajn detalojn kaj sendoprogreson. Eniraj roloj, rettrafiko, leg-skrib-fojoj kaj aliaj diagnostikaj indikoj restas en la enmemora vidpunkto de la adminstro.

## CPU-sumo laŭ uzanto

Akumuli la faktajn fadenajn CPU-nanosekundojn laŭ organizaĵo, motoro, datumumbaza instanco, UTC-horo kaj datumumbaza uzantnumero. Kiam pluraj konektoj, roloj kaj nodoj uzas saman uzantnumeron, kombini ilin. Uzantnumero kun malsamaj organizaĵoj, motoroj aŭ datumumbazaj instancoj restas sendependaj. Petoj sen ligita uzantnumero listatas aparte. Sistemaj petoj kaj dediĉitaj administradaj datumumbazoj ne fakturas.

`TiKvUsageStore::cpu_usage` laŭ `UsagePeriod` legas la plenan horan intervalon de unu datumumbazo, inkluzive de la komenco, sen la fino. Unufoje per ŝlosilintervala paĝa legado akiri la akumulantajn nanosekundojn de ĉiuj uzantoj; en la revenvaloro `None` signifas neatribuitan uzon. La totalo de la tuta datumumbazo estas la sumo de ĉiuj detaloj, sen plia stoko aŭ fakturado por la tuta datumumbazo. Unuojn konverti nur ĉe eligo; du frazoj de je 500 nanosekundoj totalas 1 mikrosekondon.

`cpu_usage`, `storage_usage` kaj `database_usage` estas subaj kontroloj interfaĵoj, kiuj uzas la intervalon donitan de la vokanto. Por publikigi fakturon uzi `confirmed_usage`, samtempe kontrolante la daŭran progreson.

## Totala datumumbaza kunkalkulado

`TiKvUsageStore::database_usage` per sama TiKV-Ŝnurbildo legas CPU-n kaj kapaciton. CPU legas nur la indikitajn intervalojn. Kapaciton, laŭ tenanto kaj horo, paĝe legi la ŝanĝhistorion de tiu datumumbazo kaj per la neta ŝanĝoj antaŭ la komenco restarigi la ekvilibron. Tra paĝoj konservi nur la kalkulan staton de la nuna tenanto kaj la sumitajn uzantajn legadojn.

Ekzemple, se lastmonate 24 bajtoj estis skribitaj kaj la unua tago de la nuna monato havas neniun operacon, tiam tuttage restas okupado de 24 bajto·tagoj. Dum fonaj legadoj tiu periodo postfakte kalkuliĝas, sen bezono skribi horajn registraĵojn por neaktivaj datumumbazoj. La historiaj ŝanĝoj ankaŭ servas por restarigi la ekvilibron de la komenco; antaŭ ol enporti portajn registraĵojn ili devas esti plene konservitaj.

La revenvaloro distingas `Share`-ojn laŭ uzantnumero. CPU apartenas al la ekzekutanto, kapacito al la tenanto. Neatribuitaj eroj listatas aparte. Legita uzo ne skribiĝas en TiKV; kiam pli da historiaj ŝanĝoj ekzistas, pli da legadoj bezoniĝas por rekalkulado.

## Aktualiĝo

- `UsageCollector::flush_in` revenas la tempointervalon ĝis la sekva sendado. Registritaj skribantoj, kiam liberaj, atendas nur la sekvan UTC-horlimon; por ĉiu organizaĵo aparte ne lanĉiĝas tempomajstro. Ĉiuj organizaĵoj de sama kolektanto komune havas unu limtempo.
- La detaloj de PostgreSQL kaj skriba progreso troviĝas ĉe `<prefix>_pg`; tiuj de Valkey ĉe `<prefix>_valkey`. Ŝanĝoj en ĉiu celŝlosilspaco ordigiĝas laŭ ŝlosilo kaj sendiĝas per blokoj. Ĉe reprovo de jam sendita aro, jam finitaj blokoj transiĝas. La reprovintervalo estas la malgranda inter la konfigurita ciklo kaj 5 sekundoj; atendado de novaj petoj ne bezoniĝas.
- En miksa dismeto, PostgreSQL kaj Valkey ĉiu sumas la uzon de ĉiuj labor nukoj. Ambaŭ komune havas la adminstran vidpunkton kaj sendepende registras la sendoprogreson. La adminstra vidpunkto servas nur por observado kaj ne povas denove enskribi fakturon.

Kiam la vico pleniĝas, PostgreSQL reprovas antaŭ la sekva mezuro. Kiam eĉ post reprovo la vico restas plena, novaj frazoj rifuziĝas, por eviti ke enmetita vokanto atendu sin mem liberegi la vicon ene de la sama tasko. Kiam Valkey ŝanĝas identecon aŭ datumumbazon, la malnova aparteno konserviĝas; liveriĝo atendos ĝis kiam la vico havos lokon. Atendotempo ne aldoniĝas al CPU. Kiam daŭrigado fiaskas kaj la atendanta CPU-detalo atingas la limvalon, la kolektanto haltas prenon de novaj datumoj el la vico kaj resendas laŭ la originala aro. Dum ĉesi de PostgreSQL, per `finish_input` preni la restantajn datumojn en la vico, poste sendi la lastan aron. Aro-reprovo povas trakti nur restaŭrebilajn registraĵojn; memordatajn, kiuj ne estis senditaj antaŭ subita procestoproksimiĝo, ne eblas reenakiri.

## Skribi nur ŝanĝintajn stokuzojn

Ĉiu procezo sendepende akumulas la lokajn kapacitŝanĝojn. CPU per defekto grupsendiĝas ĉiuminute. Kiam la neta stokŝanĝo atingas 128 MB, sendi ĉe minutlimo. Aliaj ŝanĝoj atendu la sekvan UTC-horlimon. Datumumbazoj sen ŝanĝoj ne produktas registraĵojn. Normala proksimiĝo, eksplicita aktualiĝo kaj kapacitestaro permesas antaŭontan sendadon.

## Multnoda duplikta forigo

Duplikta forigo aplikiĝas nur al reprovoj de sama aro. Du nodoj ĉiu konsumas 5 milisekundojn; eĉ se la valoroj samas, la sumo estas 10 milisekundoj. Du nodoj ĉiu aldonas 80 MB; ili restas en siaj lokaj maŝinoj por sendiĝi ĉe horlimo, sen inter-noda interrogo por ĉu la limo de 128 MB superiĝis.

Du nodoj ĉiu aldonas 128 MB; la sumo devus esti 256 MB. En TiKV, per sama transakcio, gruplegi la sendoprogreson kaj la ŝanĝitajn vicojn, kune atome skribi. Post tempoelpaso la reprovo reuzas la originalan aranumeron. Jam senditaj blokoj transiĝas; konfliktaj blokoj releĝiĝas. Ĉiu skribanto bezonas propran nodan numero; sama negoca ŝanĝo transdoniĝas nur al unu skribanto.

- La loka taksoj sekvas la neta ŝanĝojn raportitajn de la sesio, atribuitaj al horo laŭ kolektotempo. PostgreSQL provizore kalkulas vicaĵdatuma; indeksa forigo mankas plene originalajn valorajn grandecojn. Valkey: vortaroŝanĝo kalkulas la neta diferencon laŭ la malnova longo legita de la skrib-transakcio; grupkonfigurado de samnoma ŝlosilo nombras nur la lastan valoron. Kapacito kun malkonata aparteno listatas aparte. Ŝanĝoj jam nuligitaj antaŭ sesia raporto ne estas restaŭreblaj.
- Kiam ĉiu ŝanĝo estas akirebla, uzi `StorageBatch::record` kun tenanto, sendotempo kaj bajtnomoj antaŭ kaj post la ŝanĝo. Por la konfirmitaj minutoj laŭ la fonto, voki `advance`, poste la kolektanta `flush`. Por sama ŝanĝaro elekti nur unu fonton.
- `TiKvUsageStore::storage_usage` laŭ la komenca kapacito kaj konfirmitaj plenhoraj intervalo revenas la finan kapaciton kaj la akumulantajn bajtamilisekundojn. Enkuro transsaltas neaktivajn periodo kaj kalkuliĝas rekte laŭ saldo kaj intervaloj. Post aldoni 100 MB kaj poste malpleni post duonhoro, se ambaŭ ŝanĝoj estis raportitaj, kalkuli 50 MB·horo.

## Determini ĉu raportoj estas kompletaj

Ĉiu nodo de ĉiu motoro reuzas unu vicon de sendoprogreso. Ĉe lanĉo de la servo voki `register_writer` kaj registri en TiKV la horomarkon de ĉi tiu procezo. La labor nukoj ricevas negocaĵpetojn post kompletigo de la registaro. Aranumeroj kreskas aparte laŭ celaj ŝlosilspacoj; dum reludo ne depende de traktado de aliaj motoroj. Dum rula eldonado, ĉiu samtempe aktiva skribanto bezonas propran nodan numero.

Ĉe ĉiu horlimo, `flush_metered` unue traktas la vicitajn datumojn; la progreso aktualigas nur post kiam ĉiuj blokoj estas senditaj. Eĉ se la nodo havas neniun uzon, nur tiu vico aktualigiĝas. La kolektanto konfirmas laŭ liveritaj inkremento. CPU liverita post fermita periodo atribuiĝas al nefermita horo; kapacittakso enskribiĝas laŭ kolektomomento. Ŝanĝoj neeldonitaj aŭ jam nuligitaj ne estas restaŭreblaj.

`source_progress` revenas la nodan numero kaj staton. La horo estas la limvaloro ekster la konfirmita intervalo.

- `Starting` indikas ke la nodo numero estas registrita kaj la konfirmttempoj de ĉiuj nodoj de tiu motoro estas kontrolataj. Dum ĉi tiu stato uzo ne estas skribebla. Post fiasko de kontrolo, reprovo per sama nodo numero eblas; ne aperos mankaĵo el nulo.
- `Active` indikas ke skribo estas permesita. Post malkonekto de nodo, la progreso restas ĉe la lasta konfirmita pozicio.
- `Closed` indikas, ke la ĉesigo-submeto estas plenumita. Se skribfinoj ankoraŭ ekzistas, ne bezonas atendi fermit
- `Gap` indikas anormalan transprenadon, haltadon sen elpuŝado, aŭ perdon de kapacitaj registroj. Kolektado povas daŭri poste; rekomencigado ne aŭtomate forigas la foron.
- `Unknown` indikas ekziston de neregistritaj skriboj. Se ne ekas ajna registro aŭ la fonto estas nekonata, konfirmo rifuziĝas.

`confirmed_usage` legas ĉiujn nodojn de la motoro kaj la uzaĵon de unu bazo en la sama TiKV-momentbildo. La konfirma tempo prenas la minimumon inter la aktivaj kaj mankantaj nodoj. Nodoj en registro povas nur limigi ĉi tiun tempon, sed ne povas sole pruvi, ke la uzo estas nula. Fora en unu nodo blovas ĉiujn organizaĵojn de la sama motoro eligi posteajn periodojn. Ĉe diagnozo unue kontrolu la nodan numeron, tempon kaj originalajn detalojn, konservu la submetadan progreson, kaj paŭzu la setladon de la afektitaj periodo. La riparo de la fora kaj la rekonfirmo ankoraŭ ne estas konektitaj.

En ĉi tiu fojo oni aligis la binan formaton de la submetada progreso. La prototipa kunajustigo uzas malplenan testan ŝlosilspacon. La legado de malnova formato kaŭzas eraron; ne eblas simplene forigi progresliniojn kaj reludi malnovajn lotojn.

Nesubmititaj datumoj en la memoro, la ripetaj kolektadoj de la sama evento de pluraj nodoj, kaj la reludo per ŝanĝita lotnumero post rekomencigado – ĉiuj postulas supran kalibron. Taksitaj datumoj ne ricevas direktan setladon.

## Ekzemplo de legado

`examples/read_cpu.rs` demonstras fidindan fona legadon de konfirmita intervalo. La ekzemplo nur legas ekzistantan ŝlosilspacon kaj ne kreas resursuojn. Malsupraj uzantoj devas enketi per aŭtorizita nur-lega faktura interfaĉo kaj ne disdoni TiKV-kredencojn.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

La eldono unue listigas nodajn progresojn komenciĝantajn per `source`, poste ĉiu linio sekve enhavas datumbazan uzantnumeroton kaj CPU-nanosekundojn. Uzantnumero nulo indikas neatribuitan. Horonumeroj komenciĝas de la Unix-epoko; la konfirma tempo en la ekzemplo devas esti anstataŭigita per la reala fina tempo, ĝis kiu la fonto jam plene raportis.
