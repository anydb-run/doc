<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikněte a vyzkoušejte distribuovanou databázi AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

V éře umělé inteligence se hlavní užívatelé databází postupně mění z lidí na inteligentní agenty.

Jeden rozhovor, jedna úloha, jedna generace aplikace – databáze se vytváří kdekoliv a kdykoliv a nepřetržitě roste.

Tento nový model neomezených databází přímo prolomuje tradiční architektoniku databází:

- Neúnosný počet mikrodatabází:

  Tradiční databáze přiřazují procesy, sdílenou paměť a pooly připojení per instance; i při prázdném běhu zabírají značné množství paměti.

  Při neustálém vytváření a dlouhodobém spánku neomezeného počtu mikrodatabází se ani hardware ani faktury nedají rozpočítat.

- Vysoká složitost provozu:

  S klesajícími náklady na vývoj se „vytvořit web jedinou větou" stává standardem.

  Zřizování prostředí pro agenty a konfigurace klíčů se stává novým provozním nákladem.

  Databáze, objektové úložiště, domény, certifikáty, e-mail a plánované úlohy, atd.

  Několik služeb běží každá samostatně, což zvyšuje náklady na údržbu.

- Omezená škálovatelnost:

  Řešení jako [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) jsou postavena na SQLite a objektovém úložišti – sice lehký start, ale kapacita jedné databáze je omezena na 10 GB a zápisy jsou vázány na serializaci na jednom bodě.

  Jakmile u některé náhodně vytvořené aplikace prudce vzroste provoz i objem dat, brzy narazí na architektonický strop kapacity a propustnosti.

Nová éra vyžaduje novou architekturu.

AnyDB byl vytvořen právě pro tohle, postaven od nuly v jazyce Rust.

## Architektura

AnyDB = objektové úložiště + databáze + serverless runtime funkcí + plánované úlohy + e-mailový server + automatické požadování certifikátů + DNS rozbor + …

### Vrstva objektového úložiště

Vrstva objektového úložiště je perzistentním základem celého systému; používá peer-to-peer design, dokáže navázat konsensus bez opory o externí služby, ukládá data na základě korekčního kódování a vrstvené transparentní komprese a podporuje online horké škálování bez výpadku.

#### Kompatibilita s protokolem S3

- Standardní rozhraní je připraveno k okamžitému použití:

  Venkovní rozhraní je nativně kompatibilní s protokolem S3 a podporuje signační ověření, segmentovaný upload, řízení verzí, server-side šifrování, přístupová pravidla, CORS konfiguraci i automatické čištění podle životního cyklu.

  Stávající S3 klienti a nástroje v různých jazycích lze připojit bez jakýchkoli úprav.

- Optimalizace pro objekty různých velikostí:

  Malé objekty se před zápisem automaticky zabalí a sloučí, aby obrovské množství malých souborů nepřekročilo index; velké objekty se čtou a zapisují streamově, takže se celý soubor neuchovává v paměti.

  Metaudaje bucketů a objektů využívají vrstvu distribuovaného klíč–hodnota; skutečné datové bloky se zapisují přímo do vrstvy objektového úložiště.

#### Korekční kódování

- Přizpůsobivé konfigurace podle velikosti clusteru:

  Korekční kódování rozdělí data na `K` datových bloků a vypočítá `M` kontrolních bloků – celkem `K+M` fragmentů rozložených po různých uzlech či discích.

  Bez ohledu na to, zda je poškozen datový blok nebo kontrolní blok, dokud není současně ztraceno více než `M` fragmentů, lze z libovolných zbývajících `K` fragmentů kompletně obnovit původní data.

  Například `2+1` je celkem 3 kusy – selže libovolný 1, zbývající 2 postačí k obnovení; `4+2` je celkem 6 kusů – selže libovolných 2 současně a data se stejně kompletně obnoví.

  Na jediném uzlu je výchozí režim přímý zápis (`1+0`), s nulovou dodatkaya redundancí.

  Čím více uzlů v clusteru, tím lépe se kontrolní bloky rozloží na datové bloky a jednotková efektivní cena úložiště klesá.

  Malý 3uzlový cluster lze konfigurovat jako `2+1` – stačí 1,5násobek prostoru, což šetří 50 % disků oproti třem kopiím; při 6+ discích lze nastavit `4+2`, které za stejných 1,5násobku prostoru zvládne současný pád dvou disků; velký cluster s 10+ disky lze nastavit jako `8+2` nebo `16+4`, stačí 1,25násobek prostoru, což šetří 58 % a více disků oproti třem kopiím.

- Přeskočení pomalých disků a paralelní čtení:

  Systém v reálném čase sleduje zdraví každého disku a pomalé či vadné disky automaticky přeskočí.

  Při čtení se data stahují paralelně z více disků; jakmile je seškrábaných `K` fragmentů, ihned se složí kompletní data a celková odezva se nespomalí kvůli jednému pomalému disku.

- Pozadí autooprava a automatické ustoupení:

  Pozadí pravidelně provádí inspekci a opravuje poškozené nebo chybějící datové fragmenty.

  Při zjištění vysokého zatížení online I/O se autoopravné úlohy automaticky zpomalí a ustoupí, aniž by odebíraly šířku pásma obchodnímu provozu.

#### Vrstvená transparentní komprese

- Komprese podle teploty dat (horké/studené):

  Základní vrstva integruje `mzstd` (Zstandard) i LZ4, oba v čistém Rustu.

  Horká data se komprimují ultra-rýchlou kompresí pro nízkou latenci; teplá a studená data používají `mzstd` s vysokým poměrem komprese a podporou sdíleného slovníku; u běžných dat jako záznamy databází, JSON, logy a text se obvykle ušetří dalších 50–75 % prostoru.

- Automatické přeskočení nekomprimovatelných dat:

  Automaticky rozpoznává již komprimované formáty (JPEG, PNG, WebP, MP4, GZIP) i šifrovaná data s vysokou entropií – pokud se to nedá stlačit, uloží se jako je bez zbytečného zatížení CPU; při minimálním kompresním zisku se automaticky uloží původní data.

- Kumulativní snižování nákladů:

  Kombinace korekčního kódování s transparentní kompresí: oproti tradičnímu nekomprimovanému řešení se třemi kopiemi se disková spotřeba běžného textu a strukturovaných dat obvykle sníží na čtvrtinu až osminu.

#### Online horké škálování a elegantní odpojení

- Online upgrade nového poolu (např. z `2+1` na `8+2`):

  Stávající `K+M` v poolu úložiště je na disku zajištěno – škálování nevyžaduje přečíslování starých disků.

  Při rozšíření clusteru z menšího na větší stačí nové stroje zařadit do nového poolu s úspornějším poměrem (např. `8+2`); systém provede pre-check, že všechny nové uzly jsou online, počet disků odpovídá a adresy se nekolizují, poté provede atomické zapojení – celou operaci bez výpadku.

  Každý uzel neustále sleduje změny topologie clusteru; při přidání, odebrání nebo změně adresy se připojení automaticky horkě obnoví, bez nutnosti restartu služby.

- Směrování nových dat podle váhy:

  Váha zápisu se pro každý pool dá nastavit nezávisle. Po zapojení nového poolu se zvýší jeho váha a nová data pak automaticky putují do úspornějšího poolu; stará data zůstávají v původním poolu a čtou se jako obvykle.

- Řízené vyprázdnění a bezpečné vyřazení starého poolu:

  Při vyřazení starého poolu `2+1` nebo odstavování stárnoucích strojů se váha starého poolu nastaví na 0 a ten přejde do režimu vyprázdnění.

  Pozadí s omezenou rychlostí přesouvá stará data do nového poolu, s podporou obnovení od posledního bodu a kontrolou obsahu; po přepnutí indexů se stará data smažou. Při detekci souběžného zápisu se automaticky vyhnou konfliktům; po dokončení migrace lze starý pool bezpečně vyřadit nebo recyklovat staré stroje.

#### Konsenzní protokol a konzistentní routing

- QuePaxa witness konsensus:

  Na základě vlastního [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) spravuje členy clusteru, přiřazení fragmentů a přepínání primárního a záložního uzlu, bez nutnosti samostatného metadata clusteru.

  V běžném případě stačí jedno síťové RTT k potvrzení commitu; při síťovém výkyvu nebo selhání uzlu se automaticky přepne a konverguje, aby se předešlo rozdělení (brain-split).

- MementoHash konzistentní routing:

  Pomocí [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) se fragmenty rovnoměrně mapují na jednotlivé uzly, bez nutnosti údržby těžkého kroužku virtuálních uzlů.

  Při přidání nebo odebrání uzlu se přesouvá jen malá část dotčených dat, aby se předešlo masivní migraci dat při škálování.

#### Lokální adresář a přímý zápis na syrový disk v Linuxu

Pro vývoj a lehké nasazení stačí čtení a zápis přímo do lokálního adresáře – funkční okamžitě.

Produkční Linuxový klaster může přímo převzít holé disky a obejít souborový systém, čímž se sníží dodatečná zátěž.

### Vrstva relační databáze

Nad vrstvou objektového úložiště je postavena distribuovaná relační databáze s nativní kompatibilitou s PostgreSQL, která kombinuje lehkost samostatného uzlu se schopností horizontálního škálování.

#### Kompatibilita s PostgreSQL

- Kompatibilita s nativním protokolem a ekosystémem:

  Databáze je přímo kompatibilní s linkovým protokolem PostgreSQL a lze ji bez problémů propojit pomocí `psql` i existujících ovladačů pro různé programovací jazyky, aniž by bylo nutné upravovat aplikační kód.

  Podporuje úplné transakce, optimalizaci dotazů, online změny schématu tabulek a logickou replikaci. Kromě provozu jako samostatná primární databáze ji lze také přihlásit k existujícímu toku logické replikace PostgreSQL pro zálohování, oddělení čtecí zátěže nebo plynulou migraci.

- Vestavěné doplňky připravené k okamžitému použití:

  Následující běžně používané doplňky PostgreSQL jsme přepsali v jazyce Rust a integrovali přímo do enginu. Není třeba instalovat žádné externí dynamické knihovny; stačí spustit `CREATE EXTENSION` a doplněk se aktivuje:

  - [pgvector](https://github.com/pgvector/pgvector): Úložiště vektorů a vyhledávání podobnosti, určené pro paměť agentů a sémantické vyhledávání.
  - [pg_cron](https://github.com/citusdata/pg_cron): Vestavěné plánované úlohy v databázi, které pomocí standardní syntaxe Cron pravidelně provádějí příkazy SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Nejasné textové porovnávání a vyhledávání podobnosti založené na trigramech.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Běžné funkce šifrování a dešifrování, včetně hashování, šifrování a výpočtu kryptografických souhrnů.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generování globálně jedinečných identifikátorů UUID v různých standardních formátech.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Typ řetězce ignorující velikost písmen, běžně používaný pro e-mailové adresy a uživatelská jména.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Odstraňování diakritických znamének z textu v různých jazycích, což usnadňuje sjednocené vyhledávání.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Výpočet editační vzdálenosti a fonetické podobnosti řetězců.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Ukládání lehkých sad klíč-hodnota do jediného sloupce.

  Engine navíc nativně podporuje fulltextové vyhledávání v čínštině i dalších jazycích a nabízí také vrstvu kompatibility pro nativní rozšíření v C, takže lze podle potřeby načítat externí doplňky PostgreSQL.

#### Klíč-hodnotový engine postavený na objektovém úložišti

- Distribuovaný engine navržený pro objektové úložiště (viz [SlateDB](https://github.com/slatedb/slatedb)):

  Tradiční databáze zapisují tabulky a indexy přímo do lokálních souborů, jejichž kapacita je omezena objemem jednoho stroje a počtem otevřených souborových deskriptorů.

  AnyDB vychází z koncepce [SlateDB](https://github.com/slatedb/slatedb) a staví distribuovaný LSM engine přímo na vrstvě objektového úložiště: zápisy se nejprve zapisují do protokolu předpisu a po jejich zapsání na disk vznikají neměnné, seřazené datové soubory spolu se seznamem verzí, které jsou následně uloženy v objektovém úložišti.

  Ve srovnání s tradičními distribuovanými databázemi s třemi replikami (data uložena ve třech kopiích, které se každá samostatně slučují) přímé nasazení na objektovém úložišti přirozeně využívá výhod erasových kódů a transparentní komprese. Spotřeba disku se snižuje o více než polovinu a zároveň odpadá zbytečné opakování zápisů a spotřeba výpočetního výkonu způsobené slučováním více replik.

  Slučování datových souborů a sběr nepotřebných dat na pozadí se provádí pouze jednou a jejich zpracování lze navíc svěřit samostatnému procesu `anydb-compactd` spuštěnému na levných strojích, takže neukradává procesory ani diskovou šířku pásu potřebnou pro online dotazy.

- Sloučení objektového úložiště a databázového enginu odstraňuje náklady na vzdálené volání:

  Běžná řešení kombinující databázi s cloudovým objektovým úložištěm musí při každém zápisu protokolu na disk nebo načítání chladných dat volat externí službu S3 přes HTTPS. DNS vyhledávání, šifrovaný handshake, ověřování podpisu a směrování přes bránu obvykle způsobí, že jedna žádost trvá 10 až 50 milisekund, přičemž v dlouhém ocasu se doba prodlužuje na 50 až více než 150 milisekund. Časté zápisy navíc vedou k výrazným nákladům na volání rozhraní.

  AnyDB integruje objektové úložiště a databázový engine do jediného systému, čímž zcela obchází externí bránu S3:

  Na samostatném uzlu nebo uzlu kombinujícím výpočetní a úložné prostředky volá databázový engine přímo vrstvu objektového úložiště v rámci stejného procesu. Odpadá veškerá síťová serializace a data se čtou a zapisují přímo přes místní NVMe, takže doba jedné cesty je na úrovni 0,1 až 0,5 milisekundy.

  V víceuzelovém klasteru komunikují uzly při čtení a zápisu napříč stroji pomocí lehkých binárních dlouhodobých spojení QUIC (ve vnitřní síti se standardně přenáší data bez šifrování spolu s kontrolou CRC32C, zatímco přes veřejný internet se podle potřeby aktivuje obousměrné šifrování a ověřování TLS). Doba cesty v místní síti obvykle činí 0,5 až 2 milisekundy.

  Celkově lze odhadnout, že ve srovnání s architekturou využívající externí cloudové objektové úložiště AnyDB zkracuje latenci na dvou klíčových cestách – synchronním zápisem transakčního protokolu na disk a načítáním chladných dat při dotazech – obvykle 10 až 50násobně (z několika desítek milisekund na submilisekundové hodnoty nebo 1 až 2 milisekundy). Zároveň zcela odstraňuje poplatky za jednotlivá volání externího objektového úložiště.

  Ve skutečném benchmarku YCSB na stroji s 8 jádry činí medián latence koncových bodových dotazů SQL přibližně 0,13 milisekundy a medián latence při smíšené čtecí a zapisovací zátěži přibližně 0,86 milisekundy. Celková odezva se tak blíží úrovni místní databáze.

#### Dvoustupňová hybridní mezipaměť a načítání chladných dat podle potřeby

- Dvoustupňová hybridní mezipaměť kombinující paměť a místní disk (viz [foyer](https://github.com/foyer-rs/foyer)):

  Aby engine využíval nízké náklady a prakticky neomezenou kapacitu objektového úložiště a zároveň poskytoval nízkou latenci srovnatelnou s místní databází, implementoval podle [foyer](https://github.com/foyer-rs/foyer) bezblokovou dvoustupňovou hybridní mezipaměť na jedno jádro.

  Prvním stupněm je mezipaměť `S3-FIFO` v operační paměti a druhým stupněm je mezipaměť na místním disku NVMe. Frekvenční filtr umožňuje zapsat na disk pouze opakovaně přístupná horká datová bloky, aby náhodné skenování velkých tabulek nevyprázdnilo horkou mezipaměť.

  Souběžné žádosti o načítání téhož datového bloku se automaticky slučují a odstraňují duplikáty, čímž se zabraňuje kolapsu mezipaměti způsobenému selháním horkých dat.

- Granulární načítání chladných dat podle potřeby:

  Při zásahu do chladné mezipaměti při dotazu není nutné stahovat celý datový soubor.

  Bodové dotazy stahují přesně potřebný rozsah v předvolených 16 KB datových blocích (lze nastavit od 4 KB do 64 KB). Při prvním načítání konce chladného souboru se současně načtou index a filtr v jedné operaci o velikosti 64 KB.

  Skenování rozsahu automaticky slučuje sousední bloky do souvislých čtení o maximální velikosti 1 MB, čímž vyvažuje latenci při studeném startu a sekvenční propustnost.

#### Bezstavové výpočty a zajištění perzistence

- Výpočetní vrstva je bezstavová, lze ji kdykoli škálovat nahoru i dolů a výpadek nezpůsobuje žádné potíže:

  SQL brána zodpovědná za připojení a provádění dotazů je zcela bezstavová, lokálně neuchovává žádná trvalá data a počet uzlů lze podle provozní zátěže kdykoli upravovat.

  Klíč-hodnotové výpočetní uzly pro čtení a zápis do fragmentů rovněž nespočívají na lokálních discích jako úložišti autoritativních dat: zápisová vyrovnávací paměť i dvouúrovňová mezipaměť jsou pouze zrychlovací vrstvy, které lze kdykoli zahodit; uzel spravuje fragmenty pouze prostřednictvím exkluzivního práva s pronájmem.

  Ať už výpočetní uzel nečekaně ztratí napájení, bude ukončen nebo přímo odpojen, není nutné zasahovat ručně ani kopírovat lokální disky.

  Po vypršení pronájmu starého uzlu (výchozně 15 sekund, lze nakonfigurovat podle potřeby) nebo po jeho aktivním odstavení a předání převzímí fragmenty automaticky ostatní uzly v clusteru: nejprve se na úrovni objektového úložiště atomicky zvýší epocha a vytvoří se bariéra, která přímo odmítne případné zpožděné zápisy starého uzlu a tím zabrání rozdělení clusteru; poté se z objektového úložiště načte nejnovější manifest a znovu provedou se zápisy deníku, které ještě nebyly zapsány na disk, čímž se služba rychle obnoví.

- Zajištění perzistence (nulová ztráta potvrzených transakcí):

  Všechna potvrzení transakcí v relační databázi – ať už v rámci jednoho fragmentu, nebo mezi více fragmenty – musí povinně projít cestou synchronního skupinového potvrzení: předem zápisované deníky (WAL) více souběžných transakcí se sloučí do dávek a teprve po jejich trvalém zápisu do objektového úložiště a obdržení potvrzení se klientovi vrátí úspěšné potvrzení.

  V clusteru s více uzly se zápisy deníku redundantně ukládají na více strojů; jakmile klient obdrží úspěšné potvrzení `COMMIT`, potvrzená data se neztratí ani v případě, že výpočetní uzel o milisekundu později ztratí napájení (nulová ztráta dat), zatímco nepotvrzené transakce se po obnově po selhání automaticky vrátí.

  Podkladový klíč-hodnotový engine zároveň nabízí volitelný režim asynchronního hromadného zápisu na disk, určený pro scenáře mezipaměti, které tolerují ztrátu dat během velmi krátkého časového okna a usilují o maximální propustnost; standardní transakce SQL však výchozně přísně zaručují synchronní zápis na disk.

#### Implementace distribuovaných transakcí

- Bez centrálního časového značení a více verzí snímků:

  AnyDB se nespoléhá na samostatný centrální server pro časové značení, čímž se eliminuje centrální úzké hrdlo i další cesty tam a zpět při získávání časových razítek mezi uzly.

  Každý uzel pomocí hybridních logických hodin (HLC) generuje globálně monotonně rostoucí verzní časová razítka; všechna data se ukládají ve více verzích podle kombinace klíče a časového razítka, čtecí požadavky přímo načítají odpovídající verzi snímku a čtení s zápisem se navzájem neblokuje.

- Lokální zápisová vyrovnávací paměť a lehké savepointy:

  Změny provedené během transakce se nejprve ukládají do lokální překrývající vrstvy a před potvrzením neovlivňují podkladové úložiště.

  Vnořené `SAVEPOINT` a částečné vrácení zruší pouze klíče upravené danou podtransakcí; náklady jsou úměrné rozsahu změn podtransakce, což je vhodné pro složitou obchodní logiku a zpracování výjimek.

- Rychlá cesta bez koordinace pro jeden fragment:

  Naprostá většina transakcí v rámci jedné databáze nebo jednoho fragmentu nemusí spouštět složité dvoustupňové potvrzení.

  Pokud při potvrzení všechny úpravy spadají do stejného fragmentu, engine v rámci fragmentu sekvenciálně ověří konflikty zápisů a předpoklady; po jediném synchronním skupinovém potvrzení a zápisu do deníku se změny atomicky projeví – bez dodatečných záznamů o stavu transakce a bez nákladů na koordinaci mezi uzly.

- Dvoustupňové potvrzení mezi fragmenty podle potřeby:

  Když jedna transakce současně upravuje více fragmentů, automaticky se přepne na dvoustupňové potvrzení, jehož jediným atomickým bodem potvrzení je primární klíč:

  První fáze (příprava): souběžně se do všech zúčastněných fragmentů zapsou trvalé zámky záměru (s umístěním primárního klíče a dobou vypršení) a čekající záznamy a synchronně se zapsou na disk; jakýkoli fragment, který zjistí konflikt, transakci okamžitě ukončí a zámky záměru odstraní.

  Druhá fáze (atomické potvrzení primárního klíče): do fragmentu obsahujícího primární klíč se zapiše potvrzený stav a časové razítko potvrzení a synchronně se zapsou na disk. Jakmile tento krok úspěšně proběhne, celá distribuovaná transakce se považuje za atomicky účinnou; i kdyby v této chvíli selhal koordinační uzel, následné požadavky, které narazí na zbytkové zámky záměru, automaticky ověří stav primárního klíče a dokončí potvrzení nebo odstraní prošlé zámky.

  Třetí fáze (projevení ve vedlejších fragmentech): souběžně se zámky záměru v ostatních zúčastněných fragmentech převedou na oficiální verze dat a záznamy zámků se odstraní.

- Úplné úrovně izolace a pesimistické zámky řádků:

  Nativně podporuje standardy PostgreSQL: `READ COMMITTED` (výchozí, každý příkaz čte nejnovější potvrzený snímek), `REPEATABLE READ` (izolace snímku na úrovni transakce) a distribuovaný `SERIALIZABLE` (při potvrzení ověřuje čtenou množinu a epochu predikátů, aby zabránil write skewu).

  Současně podporuje pesimistické zámky řádků `SELECT ... FOR UPDATE` i `FOR SHARE`; při vysoké konkurenci se aktualizace často upravovaných řádků řadí do fronty a získávají zámek, čímž se předejde zbytečným opakovaným pokusům při optimistickém přístupu.

#### Nekonečné databáze a nekonečné tabulky

Při nativním PostgreSQL je nutné pro každou novou databázi nebo tabulku vytvořit nový adresář v souborovém systému, několik fyzických souborů a zkopírovat systémové katalogy, což zabere několik MB disku i značné množství trvalé paměti a souborových popisovačů; při vytvoření desítek tisíc takových objektů se uzel zhroutí.

V AnyDB je každá organizace, databáze i tabulka pouze lehkým číslovaným prefixem v jednotném uspořádaném prostoru klíčů; všechna data řádků, indexy i systémové katalogy se ukládají pomocí jednotného kódování klíč-hodnota.

Vytvoření databáze nebo tabulky nevytváří fyzické soubory ani nepřiděluje samostatné procesy nebo pevné paměťové pooly: prázdná nová organizace nebo databáze přidá na disk pouze přibližně 1 KB metadat; prázdná nová tabulka jen několik set bajtů metadat struktury tabulky.

Metadata i datové bloky se během provozu načítají podle potřeby a nečinné se automaticky evikují. I když v clusteru zůstávají miliony databází a tabulek vytvořených inteligentními agenty, které dlouhodobě spí, jejich paměťová zátěž při absenci požadavků je téměř nulová; při požadavku reagují okamžitě a při prudkém nárůstu provozu se stejný podkladový mechanismus fragmentace automaticky rozšíří horizontálně.

#### Dlouhodobé plány

V budoucnu se na stejném podkladu rozšíří podpora protokolů Valkey, MariaDB a Oracle.

Nejde o jednoduché vložení více databází do jednoho procesu, ale o výsledek odděleného návrhu podkladové vrstvy:

- Oddělení protokolu od provádění úložiště:

  Objektové úložiště, klíč-hodnotový systém distribuovaných transakcí, indexy, fulltextové vyhledávání i obecné plány a vykonávače SQL jsou zcela odděleny od konkrétních protokolů databází.

  Pro připojení nového databázového protokolu stačí implementovat odpovídající síťový protokol a adaptaci syntaxe; ověřené jádro úložiště a provádění lze použít přímo.

- Jednotná izolace multi-tenantů a prostoru klíčů:

  Síťové naslouchání, izolace organizací, ověřování oprávnění a měření spotřeby v reálném čase byly od počátku navrženy jako abstrakce podle typu enginu; různým protokolům se data ukládají pod nezávislými prefixy prostoru klíčů, takže se navzájem neovlivňují.

  Po budoucím zavedení více databázových protokolů bude stále stačit spravovat jediný cluster úložiště a jediný systém správy a zálohování, bez nutnosti samostatného nasazování a zálohování pro každou databázi.

### Vrstva běhu bezserverových funkcí

Jako běhové prostředí pro bezserverové funkce je integrován open-source engine Cloudflare [workerd](https://github.com/cloudflare/workerd), který umožňuje přímo spouštět kód v JavaScriptu i WebAssembly, takže inteligentní agenti i vývojáři mohou obchodní logiku nasadit přímo vedle dat.

- Přímé připojení k databázi, objektovému úložišti a e-mailu v rámci jednoho procesu:

  Funkce běží v rámci stejného systému AnyDB a prostřednictvím vestavěných vazeb mohou přímo přístupovat k databázi dané organizace (pouze ke čtení nebo se zápisem), k koši objektového úložiště i k možnosti odesílání e-mailů.

  Obchodní kód již nemusí skládat externí připojovací řetězce a množství klíčů třetích stran, zároveň odpadá dodatečná latence způsobená přechodem přes externí síťové brány.

  Současně nabízí správu šifrovacích klíčů, standardní požadavky `fetch` i řízení výstupních síťových zásad.

- Atomické vydávání a spouštění událostí transakcemi:

  Balíčky kódu se vydávají a přepínají atomicky prostřednictvím seznamu verzí; při nasazování se automaticky synchronizují související konfigurace naplánovaných úloh.

  Vestavěný mechanismus spouštění událostí založený na odesílací schránce transakcí databáze: při zápisu do databáze se ve stejné transakci registruje spouštěcí událost, což zaručuje, že potvrzení dat a spuštění funkce budou přísně konzistentní; při selhání doručení se automaticky opakuje podle exponenciálního zpětného postupu.

- Izolace multi-tenantů a ochranné bariéry zdrojů:

  Běží v izolovaném V8 pískovišti; počet současných instancí je řízen podle jader, paměť jedné instance (výchozí 64 MB) i časový limit jednoho spuštění (výchozí 30 s) jsou omezeny, aby chybný skript nezahltil uzel.

### Vrstva plánovaných úloh

Unifikovaná plánovací vrstva postavená na distriburovaném klíč-hodnotovém úložišti. Jeden engine zároveň pokrývá periodické úlohy databáze i časované probuzení bezserverových funkcí, takže není nutné nasazovat samostatný externí plánovací systém.

- Kompatibilita s `pg_cron` a napříčslužební plánování:

  Nativní kompatibilita s `pg_cron` 1.6 přímo v databázi: periodické i jednorázové plánované úlohy se spravují standardním SQL a lze dotazovat historii spuštění.

  Tenže plánovací engine dále dokáže podle rozvržení přímo spustit bezserverovou funkci nebo proud událostí – vhodné pro pravidelné čištění dat, plánovanou souhrnnou reportáž i časované probuzení agentů.

- Distriburované zajištění proti duplicitnímu spuštění a samolečení:

  Stav plánování je perzistentně uložen v distriburovaném klíč-hodnotovém úložišti; kombinace epochové bariéry shardu a task lease (výchozí 30 s) určuje, který uzel úlohu převzme.

  Každá splatná úloha se v daném časovém okamžiku jednou a pouze jednou převzme legitimním primárním uzlem; pokud výkonný uzel zastaví, po expiraci lease ji automaticky převezme jiný uzel – žádná úloha se nevynechá ani nespustí dvakrát.

- Událostmi řízené probuzení a ovládání konkurence:

  Plánovací smyčka spí přesně do nejdříve splatného okamžiku; při zápisu nové úlohy nebo přepnutí shardu reaguje okamžitě a eliminuje tak vysokofrekvenční prázdný polling. Zároveň je omezen maximální počet současných úloh na jednom uzlu, aby hromadné spuštění nezahltilo downstream.

### E-mail, certifikáty a doménové rozlišení

Pro scénář „celý web nasadíte jedinou větou" se dle potřeby aktivuje a doplní běžnou backendovou infrastrukturní web – sdílené úložiště i multi-tenant oprávnění:

- E-mailové služby: dle potřeby se zapne příjem i odesílání pošty, včetně propojení s bezserverovými funkcemi pro zpracování e-mailů.
- Automatizace certifikátů: centralizovaná validace, uložení a distribuce TLS certifikátů pro domény – zjednodušení údržby HTTPS napříč mnoha doménami.
- Autoritativní DNS: vestavěná UDP/TCP autoritativní DNS služba – společně s databází a object storage tvoří kompletní hosting webu na jednom místě.

### Vrstva multi-tenant správy

Unifikovaný multi-tenant mechanismus prochází všemi protokoly a umožňuje obrovskému počtu organizací bezpečně sdílet jeden cluster.

- Lehká izolace:

  Data i oprávnění jsou izolována podle organizace a databáze; neaktivní organizace téměř nezabírají residentní vlákna ani paměť.

- Časové limity a kvóty:

  Podpora časových limitů ve čtyřech úrovních (organizace, databáze, role, relace) a unifikované kvóty zdrojů pro PostgreSQL i S3.

- Měření v reálném čase:

  Po organizacích se kontinuálně měří spotřeba výpočtu, I/O i úložiště – přímé napojení na facturing a alokaci nákladů.

### Jak se jednotlivé vrstvy skládají dohromady

Vrstevnatost neznamená řadu mikroservisů, které si předávají požadavky. AnyDB propojuje všechny schopnosti do jednoho celku pomocí dvou mechanismů.

- Přímé volání v rámci procesu a transparentní přepínání mezi uzly:

  Při single-node nasazení se jednotlivé vrstvy volají přímo v jednom procesu – žádná síťová serializace.

  Po rozdělení na více strojů se stejné rozhraní automaticky přepne na mezíuzlové QUIC volání (na vnitřní síti výchozí bez šifrování + CRC32C pro snížení přenosu, přes veřejnou síť se zapne oboustranné TLS). Logika vyšší vrstvy se nemění.

- Dle potřeby ořezání modulů a katalogové určení rolí:

  Serverová část podporuje překladačské ořezání modulů; v runtime stačí do konfiguračního katalogu vložit odpovídající soubor `.nt` a tím se určí role daného stroje.

  Stejný image lze spustit buď jako univerzální single-node, nebo rozdělit na čistý storage uzel, konsenční witness uzel, background merge uzel nebo stateless protokolovou bránu.

## Výhody architektury

### Hladké mikro-databáze a minimální nečinná spotřeba

- Minimální nečinná spotřeba na jádro:

  Základní vrstva stojí na vlastní single-threaded runtime per jádro [hio](https://atomgit.com/anydb/hio) – residentní paměť na jádro pod 64 KB, bezzámkové plánování v rámci jádra.

  V porovnání 103 benchmark scénářů na 11 crossplatformních hardwarových zařízeních průměrné zrychlení ×1.4 oproti mainstreamovým Rust async runtime.

- Obrovský počet idle připojení téměř nezabírá paměť:

  Na Linuxu se naměřilo, že 20 000 idle TCP připojení zabírá jen 311,2 KiB heapu – cca 15 bajtů na připojení (viz [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Dlouhodobě neaktivní relace se automaticky dehydratují a usnou; volnou fyzickou paměť vrací operačnímu systému.

- Idle mikro-databáze bez residentních procesů:

  Organizace i databáze jsou lehkým způsobem izolovány v unifikovaném klíčovém prostoru – pro neaktivní DB se nepřidělují samostatné procesy ani fixní paměťové pooly; jeden uzel zvládne obrovský počet spících DB.

### Výrazně nižší náklady na úložiště

- Erasure coding kombinovaný s transparentní kompresí:

  Erasure coding nejprve ušetří 50–58 % prostoru oproti klasické 3× replikaci, a po přidaní vrstvené transparentní komprese `mzstd` a LZ4 se skutečný objem strukturovaných i textových dat na disku sníží na čtvrtinu až osminu oproti nekompresované 3× replikaci.

- Úspora faktur za externí object storage:

  Data leží přímo na vlastním disku – bez poplatků za requesty ani egress u cloudového object storage.

### Překročení limitů jedné DB a hladké horizontální škálování

- Lehký start, bez migrace při prudkém růstu:

  Na rozdíl od řešení omezených na 10 GB a jediný write uzel je AnyDB nativně postaven na distriburovaném shardovaném úložišti.

  Mikro-DB vytvořená na přestočnou se při prudkém nárůstě provozu automaticky rozšíří napříč shardy i uzly – bez down-time splitu ani migrace napříč enginy.

- Background merge oddělený od online dotazů:

  Náročné diskové operace merge i reclaim lze přenést na levný samostatný stroj, čímž se zachová stabilita latence dotazů i při vysoké konkurenci.

### Jedna platforma pokrývá celý stack a snižuje operační náklady

- Konec se skládáním z více externích služeb:

  Jeden image nese databázi (vč. vektorového i fulltextového vyhledávání), S3 object storage i dle potřeby aktivovatelné DNS, certifikátovou automatizaci, e-mail, plánované úlohy a runtime bezserverových funkcí.

  Nemusíte opakovaně konfigurovat klíče napříč desítkami cloudových služeb – pro jednu organizaci stačí unifikovaný grant, kvóty a jednonásledkové zrušení.

- Nativní ochrana a měření dle spotřeby:

  Čtyřúrovňové časové limity, kvóty a reálné měření spotřeby pokrývají všechny protokoly – zastaví nekontrolovatelné úlohy a umožňují facturing podle skutečné spotřeby.

## Návod na single-node vývoj

Oficiální image je na [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), dostupný pro Linux AMD64 i ARM64, postavený na neprivilegovaném `distroless`.

Image obsahuje server `anydbd`, klient `anydb` a výchozí single-node konfiguraci; při startu se automaticky aktivuje object storage, PostgreSQL, S3 brána i management/monitoring API.

### Spuštění jedním příkazem

Stáhněte image a spusťte single-node instanci s perzistentním volume; heslo nahraďte svým:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Výchozí lokální porty:

- `127.0.0.1:5432`: vstup pro protokol PostgreSQL, výchozí uživatelské jméno i název DB jsou `anydb`.
- `127.0.0.1:9000`: vstup S3 object storage, výchozí SigV4 ověřování podpisu.
- `127.0.0.1:9187`: operační vstup s `/livez` (zážítí), `/healthz` (ready) a `/metrics` (monitoring).

Pokud chcete data přímo v hostitelském adresáři, doporučujeme přepnout `--user` na odpovídajícího uživatele, aby se neobjevily omezení oprávnění v neprivilegovaném kontejneru (výchozí UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Kontrola zdraví uzlu

Ověřte připravenost uzlu a zobrazte výstup metrik:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Případně můžete přímo spustit vestavěné diagnostické příkazy v obraze a zkontrolovat protokolový stack PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Připojte se k databázi a ověřte trvalé uložení

Obraz obsahuje vestavěného klienta `anydb`, takže i bez instalace `psql` na hostitelském systému můžete přímo vytvářet tabulky a provádět dotazy:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Pokud je na místním počítači nainstalován `psql` nebo ovladač PostgreSQL pro libovolný jazyk, připojte se přímo standardním způsobem:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Restartujte kontejner a ověřte, že data byla trvale uložena do podřízeného úložiště objektových segmentů:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Vyzkoušejte správu více organizací a bránu S3

Pomocí vestavěného klienta vytvořte organizaci a zobrazte seznam organizací:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Ověřte port brány S3 na stejném uzlu. Anonymní přístup ke kořenové cestě vrátí podle specifikace S3 chybu `403 AccessDenied`, což znamená, že řetězec ověření již funguje:

```sh
curl -i http://127.0.0.1:9000/
```

Po vystavení přístupového klíče pro organizaci můžete libovolný SDK nebo příkazový nástroj kompatibilní se S3 namířit na `http://127.0.0.1:9000` a v rámci stejné instance číst a zapisovat objekty.

### Orchestrujte místní vývojové prostředí pomocí Compose

Pro dlouhodobý místní vývoj doporučujeme spravovat hesla, datové svazky a kontroly integrity pomocí `compose.yaml`:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Spusťte prostředí a počkejte, až kontrola integrity projde:

```sh
docker compose up -d --wait
docker compose ps
```

Pokud potřebujete jednoduše vytvořit prostředí s webovou konzolí bez nutnosti zadávat heslo (například pgAdmin 4 nebo DbGate) nebo s nativním prostředím PostgreSQL pro porovnání, můžete použít samostatný [repozitář pro nasazení kontejnerů](https://github.com/anydb-run/docker) (čínské zrcadlo: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Návod na nasazení clusteru

Přechod od jednoho uzlu ke clusteru nevyžaduje výměnu obrazu ani zavádění externích komponent pro koordinaci.

Stačí pro každý hostitelský systém připravit adresář s konfigurací [NestedText](https://nestedtext.org/) a namontovat jej do `/etc/anydb`. Následně lze spustit tříuzlový cluster s vysokou dostupností nebo jej dále rozdělit na architekturu se separací výpočetních a úložných funkcí.

### Plánování portů a sítě

Kromě portů dostupných zvenčí (`5432`, `9000`, `9187`) bude komunikace mezi uzly pomocí QUIC využívat tři po sobě jdoucí porty UDP počínaje `peer_listen` (ve výchozím nastavení `9200` až `9202`).

Před nasazením povolte ve firewalli interní sítě clusteru tento soubor portů UDP.

### Scénář 1: Symetrický tříuzlový cluster s vysokou dostupností

Předpokládejme, že tři interní hostitelské systémy mají adresy `10.0.0.1` (uzel 1), `10.0.0.2` (uzel 2) a `10.0.0.3` (uzel 3). Společně tvoří tříkopírový konsenzus s přihlížejícími uzly a objektový pool s erasovým kódem `2+1`, který toleruje výpadek jednoho uzlu bez ztráty dat a přerušení služeb.

Na uzlu 1 vytvořte konfigurační adresář `./conf` a zapište do něj následující čtyři soubory:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Na uzlech 2 a 3 použijte stejný adresář, ale v souboru `node.nt` změňte `node_id` a `peer_listen` na `2` / `10.0.0.2:9200` a `3` / `10.0.0.3:9200`.

Na všech třech hostitelských systémech namontujte místní konfigurační a datové adresáře a spusťte kontejnery v režimu sítě hostitelského systému:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Po spuštění všech tří uzlů ověřte jejich připravenost a členy konsenzu s přihlížejícími uzly:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Data zapsaná do kteréhokoli portu `5432` nebo `9000` kteréhokoli uzlu budou automaticky replikována mezi uzly prostřednictvím směrování fragmentů a objektové vrstvy. Pro poskytnutí jednotného vstupního bodu zvenčí postačí na front-endu připojit běžný čtyřúrovňový vyrovnávač zatížení.

### Scénář 2: Rozdělení podle rolí na cluster se separací výpočetních a úložných funkcí

Při dalším růstu propustnosti lze oddělit úložiště se stavem od bezstavových výpočetních vstupních bodů a každou vrstvu samostatně rozšiřovat a zmenšovat.

- Samostatná bezstavová protokolová brána (například uzel 4 `10.0.0.4`):

  V souboru `node.nt` deaktivujte místní úložiště a konsenzus a ponechte pouze seznam tras směrujících do backendového clusteru. Do konfiguračního adresáře vložte pouze `pg.nt` nebo `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Samostatný uzel pro asynchronní kompaktaci:

  Na levném hardwaru nakonfigurujte `compact.nt` a spusťte `anydbd --roles compact` nebo samostatný démon `anydb-compactd`.

  Přesuňte slučování LSM a sběr nepotřebných dat mimo uzly obsluhující online dotazy.

- Ochrana komunikace mezi datovými centry pomocí obousměrného TLS:

  Při komunikaci uzlů přes veřejnou síť je nutné v části `tls` souboru `node.nt` nakonfigurovat úplné hodnoty `peer_ca_cert`, `peer_cert` a `peer_key`, aby bylo povoleno obousměrné ověření a šifrování komunikace QUIC mezi uzly.

- Přímý zápis na surové NVMe zařízení v Linuxu:

  Produkční úložné uzly mohou v části `nvme_li` souboru `obj.nt` specifikovat cesty k surovým blokovým zařízením.

  Při první inicializaci prázdného surového disku je nutné explicitně potvrdit totožnost zařízení pomocí `--roles obj --init-raw-cluster <32místný šestnáctkový identifikátor clusteru> --init-raw-device <hlavní_číslo_zařízení:vedlejší_číslo_zařízení:počet_byteů>`, aby nedošlo k nechtěnému zápisu do systémového disku.

### Rychlý přehled konfiguračních položek

Význam běžně používaných polí v `node.nt`:

- `node_id`: Jedinečné číslo uzlu v clusteru.
- `worker_core_cnt`: Počet pracovních jader. Systém přiřadí každému pracovnímu jádru samostatnou smyčku událostí a navíc vyhradí infrastrukturní jádra pro pozadí zpracování sběru nepotřebných dat a toků změn.
- `pin_cpu_li`: Volitelný seznam jader CPU, na která mají být pracovní vlákna navázána (například `1,2,3,4`). Používá se v produkčním prostředí k izolaci mezi jádry.
- `keyspace_prefix`: Logická předpona sdíleného prostoru klíčů pro všechny enginy.
- `data_dir`: Cesta, kam se lokálně ukládají objektové segmenty a metadaty adresářů.
- `admin_listen`: Adresa, na které se naslouchají požadavky na kontroly integrity, metriky a správu.
- `peer_listen`: Adresa, na které se naslouchají interní kanály QUIC mezi uzly.
- `consensus`: Identifikátor clusteru `cluster_id`, seznam členů konsenzu `consensus_peer_li`, seznam výchozích adres `seed_li`, seznam přihlížejících uzlů `witness_li` a počáteční počet fragmentů `shard_count`.
- `tls`: Bezpečnostní nastavení přenosu mezi klientem a uzly, včetně `mode` (`disabled`, `allow`, `require`), `cert`, `key` a hodnot `peer_ca_cert`, `peer_cert` a `peer_key` pro obousměrné ověření mezi uzly.
- Volitelné soubory rolí: Do stejného adresáře lze podle potřeby přidat nebo odebrat soubory `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` a `mail.nt`.

## Sestavení ze zdrojového kódu

Pokud chcete omezit velikost binárního souboru podle potřebných rolí nebo se podílet na vývoji jádra, můžete v kořenovém adresáři hlavního repozitáře provést inicializaci a kompilaci:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Příklady samostatného sestavení podle kombinace rolí:

```sh
# Sestavte pouze úložnou základnu (objekty, klíč-hodnota, konsenzus a kompaktace)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Sestavte pouze brány PostgreSQL a S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Ověření pracovního prostoru monorepa, spuštění testů podle modulů a instrukce pro offline sestavení – viz [Sestavení a testování monorepa](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Související repozitáře a další čtení

- [Oficiální obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): předem sestavené obrazy pro architektury Linux AMD64 a ARM64.
- [Orchestrace kontejnerů a vývojové prostředí jedním kliknutím](https://github.com/anydb-run/docker): orchestrace vývoje na jednom stroji i s dvěma databázemi, srovnávací prostředí s nativním PostgreSQL a webová konzole.
- [Sada testů kompatibility](https://atomgit.com/anydb/compat): end-to-end ověření kompatibility s reálnými ovladači a open-source aplikacemi.
- [Pracovní prostor pro hodnocení výkonu](https://atomgit.com/anydb/bench): benchmarkové testy YCSB, TPC-H a smíšených zátěží objektového úložiště.
