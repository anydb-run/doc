# Vrstva vztahové databáze

Nad vrstvou objektového úložiště je postavena distribuovaná vztahová databáze s nativní kompatibilitou s PostgreSQL, která zohledňuje jak lehkost jednoho uzlu, tak horizontální škálovatelnost.

## Kompatibilita s PostgreSQL

- Nativní kompatibilita protokolu a ekosystému:

  Přímá kompatibilita s protokolovým rozhraním PostgreSQL – bezproblémové připojení přes `psql` a existující ovladače ve všech jazycích, bez nutnosti přepisování obchodního kódu.

  Podpora plných transakcí, optimalizace dotazů, online změny schématu a logické replikace; kromě provozu jako samostatného primárního uzlu lze předplatit stávající toky logické replikace PostgreSQL pro zálohování, rozdělení dotazů jen pro čtení nebo plynulou migraci.

- Vestavěná rozšíření připravená k okamžitému použití:

  Následující běžně používaná PostgreSQL rozšíření jsme přepsali v jazyce Rust a zabudovali přímo do engine – bez nutnosti instalace externích dynamických knihoven; aktivace jedním příkazem `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): ukládání vektorů a vyhledávání podle podobnosti pro paměť agentů a sémantické vyhledávání.
  - [pg_cron](https://github.com/citusdata/pg_cron): vestavěné plánované úlohy databáze, pravidelné provádění SQL pomocí standardní Cron syntaxe.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): rozmazaná shoda textu a vyhledávání podle podobnosti na základě trigramů.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): běžné šifrovací a dešifrovací funkce – hashování, šifrování a výpočet hašů hesel.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generování globálně unikátních identifikátorů UUID v různých standardních formátech.
  - [citext](https://www.postgresql.org/docs/current/citext.html): řetězcový typ nezávislý na velikosti písmen, často používaný pro e-mailové adresy a uživatelské jména.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): odstranění diakritických znaků u znaků více jazyků pro sjednocené vyhledávání.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): výpočet editační vzdálenosti řetězců a fonetické podobnosti.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): ukládání lehkých sad klíč–hodnota do jediného sloupce.

  Více toho: engine nativně podporuje celoplošné vyhledávání v textu čínštiny i více jazyků, zároveň poskytuje kompatibilní vrstvu nativních C rozšíření pro načítání externích PostgreSQL rozšíření podle potřeby.

## Key-value engine postavený na objektovém úložišti

- Distribuovaný engine orientovaný na objektové úložiště (s ohledem na [SlateDB](https://github.com/slatedb/slatedb)):

  Tradiční databáze přímo zapisují tabulky a indexy jako sbírku lokálních souborů, omezenou kapacitou jednoho uzlu a počtem souborových descriptorů.

  AnyDB vychází z přístupu [SlateDB](https://github.com/slatedb/slatedb) a staví distribuovaný LSM engine přímo nad vrstvou objektového úložiště: zápis nejprve projde předem zapisovaným journalem, po vybití dat na disk vzniknou neměnné seřazené datové soubory a seznam verzí – vše se ukládá do vrstvy objektového úložiště.

  Oproti tradičním distribuovaným databázím s třemi kopiemi (data ve třech kopiích, každá s vlastní opakovanou slučovací operací), přímé ukládání do vrstvy objektového úložiště přirozeně přebírá výhody korekčního kódování a průhledné komprese – spotřeba diskového prostoru klesne o více než polovinu a eliminuje se navíc plýtvání výpočetní kapacitou způsobené opakovaným slučováním více kopií.

  Slučování datových souborů v pozadí a sběr odpadu se provádí pouze jednou a lze ho oddělit do samostatného procesu `anydb-compactd`, nasazeného na levnější stroje a dokonavaného asynchronně, aniž by okradal CPU a diskovou přenosovou kapacitu online dotazů.

- Fúze objektového úložiště a databázového engine eliminuje náklady na vzdálené volání:

  Běžné řešení „databáze + cloudové objektové úložiště" vyžaduje při každém zápisu logu na disk nebo načítání chladných dat HTTPS volání externí služby S3 – přes rozbalení domény, šifrované podání, podpisové ověření a přesměrování bránou; jeden požadavek obvykle trvá 10 až 50 ms, extrémy na konci rozložení často dosahují 50 až 150 ms a více, a častý zápis generuje značné náklady za volání rozhraní.

  AnyDB integruje objektové úložiště a databázový engine do jediného systému a tím plně obejde externí S3 bránový řetězec:

  Na samostatném uzlu nebo na uzlu se smíšeným uložením a výpočty volá databázový engine vrstvu objektového úložiště přímo ve stejném procesu – bez síťové serializační přenose – s přímým čtením a zápisem do lokálního NVMe; jeden round-trip je v řádu 0,1 až 0,5 ms.

  V klastru více uzlů, i při čtení a zápisu mezi stroji, se uzly spojují lehkým binárním QUIC dlouhým přímým spojení (interní síť defaultně používá nešifrované přímé přenosy s CRC32C kontrolou, veřejné připojení podle potřeby aktivuje oboustrannou TLS šifrovanou autenticitu); round-trip v LAN typicky činí 0,5 až 2 ms.

  Celkově odhadnuto, ve srovnání s architekturou s externím cloudovým objektovým úložením, AnyDB snižuje latenci na těchto dvou klíčových cestách – synchronní zápis transakčního logu a načítání chladných dotazů – typicky 10- až 50násobně (z desítek milisekund na méně než jednu milisekundu nebo 1–2 ms), přitom zcela eliminuje poplatky za individuální požadavky externího objektového úložiště.

  V měření YCSB benchmarku na 8 jádru dosahuje end-to-end SQL bodový dotaz median latence přibližně 0,13 ms, čteno-zápisová směs zátěže median přibližně 0,86 ms; celková odezva je blízká úrovni lokální databáze.

## Dvouúrovňová hybridní cache a chladné načítání na vyžádání

- Dvouúrovňová hybridní cache – paměť + lokální disk (s ohledem na [foyer](https://github.com/foyer-rs/foyer)):

  Abychom získali jak nízký náklad a neomezenou kapacitu objektového úložiště, tak nízkou latenci jako u lokální databáze, engine implementoval podle [foyer](https://github.com/foyer-rs/foyer) bezzámkovou dvouúrovňovou hybridní cache pro každý jádro.

  První úroveň využívá paměťovou cache `S3-FIFO`, druhá úroveň cache na lokálním NVMe úsekovém disku; frekvenční filtr nechá na disk pouze opakovaně navštěvované horké bloky dat, aby náhodné skenování velkých tabulek nepropláchalo horkou cache.

  Souběžné požadavky na stejný datový blok se automaticky sloučí a od duplikují, aby selhání horkého bodu nezpůsobilo prolomení cache.

- Jemně zrnité chladné načítání na vyžádání:

  Při chladném dotazu s cache mechem není třeba stahovat celý datový soubor.

  Bodový dotaz přesně stahuje výchozí datový blok 16 KB (nastavitelné od 4 KB do 64 KB); při prvním čtení konce chladného souboru se index a filtry stáhnou v jedné kombinované operaci po 64 KB.

  Rozsahový sken automaticky slučuje sousední bloky do nepřebytného 1 MB sériového čtení, aby se zohlednila jak latence chladného spuštění, tak pořadový přenosový výkon.

## Výpočet bez stavu a záruky perzistence

- Výpočetní vrstva je bezstavová, lze ji kdykoli škálovat nahoru i dolů, výpadek uzlů nestvoří žádné zatížení:

  SQL brána odpovědná za připojení a provádění dotazů je zcela bezstavová, lokálně neukládá žádná perzistentní data a uzly lze podle toku kdykoli přidávat či odebírat.

  KV výpočetní uzly obsluhující čtení a zápis shardů rovněž nespoléhají na lokální disk pro uchování autoritativních dat: paměťové zápisné buffery i dvoustupňová cache jsou jen akcelerační vrstvy, které lze kdykoli zahodit; uzly obsluhují shardy pouze prostřednictvím exkluzivního oprávnění s pronájmem.

  Ať už výpočetní uzel náhle ztratí napájení, bude zabité nebo přímo vyjmut z provozu, není třeba ruční záchrany ani kopie lokálního disku.

  Po uplynutí pronájmu starého uzlu (výchozí 15 s, dle potřeby nastavitelné) nebo po plánové odstávce s předáním automaticky převezmou shardy jiné uzly v klastru: nejprve na úrovni objektového úložiště atomicky zvýší epochu a zavedou závoru, která rovnou odmítá zpožděné zápisy, které by mohly od starého uzlu zůstat, a tím zabraňují rozštěpení; poté z objektového úložiště načtou nejnovější manifest a přehrají záznamy, které se nedostaly na disk, čímž rychle obnoví službu.

- Zajištění perzistence (nulová ztráta odvedených transakcí):

  Odvedení transakcí v relační databázi – ať už v rámci jednoho shardu nebo napříč shards – je vždy prováděno přes synchronní cestu skupinového odvedení: předem zapsané logy více souběžných transakcí se sloučí do dávky a potvrzení odvedení se klientovi vrátí až po trvalém zapsání do objektového úložiště a obdržení potvrzení.

  V klastru s více uzly prochází logy redundantním zápisem na disky více strojů; jakmile klient obdrží úspěšné `COMMIT`, i kdyby výpočetní uzel o milisekundu později ztratil napájení, odvedená data se nikdy neztratí (nulová ztráta dat), zatímco neodvedené transakce se po obnovení z poruchy automaticky vrátí.

  Zásadní KV engine zároveň nabízí volitelný asynchronní dávkový režim zápisu na disk, určený pro cache scénáře s tolerancí velmi krátkého okna ztráty dat a maximálním throughputem; standardní SQL transakce výchozí přísně zajišťují synchronní zápis na disk.

## Implementace distribuovaných transakcí

- Bezstředové časování a vícezverze snímky:

  AnyDB nespoléhá na samostatný středový časovací server, čímž se vyhýbá lahvovému hrdlu středového jediného bodu a navíc obíhajícího časového otisku mezi uzly.

  Každý uzel pomocí hybridní logické hodiny (HLC) generuje globálně monotonicky rostoucí verzní časové otisky; všechna data se ukládají podle klíče a časového otisku ve vícezverzní formě, čtené dotazy přímo načtou příslušnou verzi snímku, čtení i zápis se navzájem neblokují.

- Lokální zápisné buffery a lehké kontrolní body:

  Změny během provádění transakce se nejdřív cacheují v lokální překryvné vrstvě, před odvedením neznečistí zásadní úložiště.

  Zasekávané `SAVEPOINT` a lokální návrat zruší pouze klíče upravené touto podtransakcí; náklad je úměrný rozsahu změn podtransakce, vhodné pro složitou obchodní logiku a zpracování výjimek.

- Rychlá cesta bez koordinace pro jeden shard:

  Velká většina transakcí v rámci jedné databáze nebo jednoho shardu nevyžaduje spuštění složitého dvoufázového odvedení.

  Při odvězení, pokud jsou všechny změny v rámci jednoho shardu, engine přímo v tomto shardu serializovaně ověří zápisové konflikty a předpoklady; jedním synchronním skupinovým odvedením se zápis do logu stane atomicky účinný, bez dodatečného záznamu stavu transakce a bez mezzuzlové koordinační náklady.

- Dvoufázové odvězení dle potřeby napříč shards:

  Když jedna transakce současně mění více shardů, automaticky se povýší na dvoufázové odvězení s primárním klíčem jako jediným atomickým bodem odvězení:

  První fáze (příprava): Souběžně se do všech zapojených shardů zapíší trvalé záměrové zámky (s polohou primárního klíče a expiračním časem) a provizorní záznamy s synchronním zápisem; jakýkoli shard, který zjistí konflikt, okamžitě proces ukončí a uklidí záměrové zámky.

  Druhá fáze (atomické odvězení primárního klíče): Do shardu, kde se nachází primární klíč, se zapíše odvedený stav a časový otisk odvedení s synchronním zápisem. Jakmile tato fáze uspěje, celá distribuovaná transakce je prohlášena atomicky účinná; i kdyby se v tomto okamžiku koordinátor zhroutil, pozdější požadavky, které narazí na reziduální záměrové zámky, automaticky vyhledají stav primárního klíče, dokončí odvězení nebo uklidí expirované zámky.

  Třetí fáze (účinnost vedlejších shardů): Souběžně se záměrové zámky v ostatních zapojených shards přemění na oficiální datové verze a záznamy o zámocích se uklidí.

- Úplné úrovně izolace a pesimistické řádkové zámky:

  Vlastně podporuje standard PostgreSQL: `READ COMMITTED` (výchozí, každý dotaz čte nejnovější odvedený snímek), `REPEATABLE READ` (transakční snímková izolace) a distribuované `SERIALIZABLE` (při odvězení ověřuje čtenou sadu a epochu predikátů, zabraňuje zápisovému sklonu).

  Zároveň podporuje pesimistické řádkové zámky `SELECT ... FOR UPDATE` i `FOR SHARE`; při aktualizaci vysoce konkurovaných horkých řádků se žádosti přímo zařadí do fronty pro zamykání, čímž se vyhne prázdnému otáčení optimistických zkoušených pokusů.

## Nekonečné databázy a nekonané tabulky

V nativním PostgreSQLu každé vytvoření databáze nebo tabulky vyžaduje na souborovém systému nový adresář, více fyzických souborů a kopii systémového katalogu; zabere několik MB disku i značnou stálou paměť a souborové deskriptory – při desítkách tisíc by to uzel přetěžovalo.

V AnyDB je každá organizace, databáze a tabulka jen lehké číslované prefixy v unifikovaném uspořádaném klíčovém prostoru; všechna řádková data, indexy a systémové katalogy se ukládají jako unifikované klíčko-hodnotové kódování.

Vytvoření databáze a tabulky netvoří fyzické soubory, nealokuje nezávislé procesy ani pevné paměťové pooly: vytvoření prázdné organizace nebo prázdné databáze na disku přidá jen cca 1 KB metadat; vytvoření prázdné tabulky jen stovky bajtů strukturovaných metadat.

Během provozu se metadata i datové bloky načítají na požadání a při nečinnosti se automaticky vylučují. I když v klastru leží stovky tisíc databází a tabulek vytvořených agenty, které jsou dlouhodobě spící, při nepřítomnosti požadavků je paměťová spotřeba téměř nulová, při požadavku reaguje okamžitě a při obchodním špičkovém vytížení stejný zásadní shardovací mechanismus automaticky škáluje horizontálně.

## Dlouhodobý plán

Později se na stejném základu rozšíří podpora protokolů Valkey, MariaDB a Oracle.

Nejde o jednoduché vtělení více databází do jednoho procesu, ale o odspojení na základní úrovni:

- Odspojení protokolu od úložiště a provádění:

  Objektové úložiště, distribuovaný transakční KV, indexy, plné textové vyhledávání i univerzální plány a provedení SQL dotazů jsou zcela odpojené od konkrétních databázových linkových protokolů.

  Napojení nového databázového protokolu vyžaduje pouze implementaci příslušného síťového protokolu a syntaktické dialektu; přímo se dále používá ověřené úložiště i provedení jádro.

- Univerzální multi-tenancy a izolace klíového prostoru:

  Síťové naslouchání, izolace organizací, ověření oprávnění a měření spotřeby v reálném čase byly od projektu abstrahovány podle typu engine; různé protokoly ukládají data do samostatných prefixů klíového prostoru, navzájem se neovlivňují.

  Až se v budoucnu aktivuje více databázových protokolů, stále se bude udržovat jen jedna sada úložišť a operační systém, není třeba pro každou databázi nasazovat a zálohovat samostatně.

## Další kroky

- [Runtime funkcí a rozšířené služby](./runtime.md): Seznámení s serverless funkcemi ve stejném procesu, plánovanými úlohami a backendní infrastrukturou webu.
- [Otevření a oprávnění PostgreSQL](../pg/provision.md): Vytvoření organizace, databáze, rolí a aktivace vestavěných rozšíření.
- [Připojení a běžné použití](../pg/usage.md): Použití `psql`, jazykových ovladačů, vektorového vyhledávání, plánovaných úloh a vyhledávání účtenek.
- [Provozní klastry](../deploy/cluster.md): Nasazení tříuzlového vysokodostupnostního nebo úložiště-výpočet odděleného klastru.
