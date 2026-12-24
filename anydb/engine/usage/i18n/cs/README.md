# anydb_usage

Čas CPU a změny úložiště různých organizací se zapisují do TiKV hromadně v dávkách. Front-end požadavky odevzdávají jen přírůstky do lokální fronty. Služby PostgreSQL a Valkey používají `UsageReceiver::into_metered`, zapisují pouze detaily fakturace a pokrok odesílání. Diagnostické ukazatele jako přihlašovací role, síťový provoz a počet čtení a zápisů zůstávají v paměťovém pohledu administrace.

## Souhrn CPU podle uživatele

Podle organizace, engine, instance databáze, UTC hodiny a identifikačního čísla uživatele databáze se kumuluují skutečné nanosekundy vláken CPU. Více připojení, rolí a uzlů používajících stejné číslo uživatele se slučují. Stejné číslo v různých organizacích, enginech nebo instancích databáze je navzájem nezávislé. Požadavky bez přiřazeného čísla uživatele se vedou zvlášť. Systémové požadavky a výhradní administrativní databáze se nezpoplatňují.

`TiKvUsageStore::cpu_usage` podle `UsagePeriod` načítá kompletní hodinový interval jedné databáze, včetně počátku, bez konce. V jedné stránce klíče se načtou kumulované nanosekundy všech uživatelů; v návratové hodnotě `None` znamená nezařazenou spotřebu. Celkový součet databáze je součtem všech detailů, žádné další uchování ani samostatný poplatek za celou databázi se nepřipisuje. Převod jednotek probíhá pouze při výstupu, dva příkazy po 500 nanosekundách celkem tvoří 1 mikrosekundu.

`cpu_usage`, `storage_usage` a `database_usage` jsou rozhraní nižší vrstvy pro ověřování, používají interval zadaný volající stranou. Odesílání fakturace používá `confirmed_usage`, současně ověřuje perzistentní pokrok.

## Reconcilace celé databáze

`TiKvUsageStore::database_usage` čte CPU a kapacitu ze stejného snapshotu TiKV. CPU se čte pouze pro zadaný interval. Kapacita se čte stránkově podle držitele a hodiny – historie změn databáze – a počáteční zůstatek se obnoví ze čistých změn před počátkem. Mezi stránkami se drží jen výpočetní stav aktuálního držitele a již součtené hodnoty uživatelů.

Například v předchozím měsíci bylo zápisem 24 bajtů, první den tohoto měsíce žádná operace, celý den přesto zůstává obsazenost 24 bajtů·dně. Při pozadíovém čtení se tento interval dopočítá, není třeba pro nečinnou databázi psát hodinové záznamy. Historické změny slouží i k obnově počátečního zůstatku; před zavedením převodních záznamů je musí být zachovány kompletně.

Návratová hodnota podle čísla uživatele rozlišuje `Share`. CPU patří vykonavateli, kapacita držiteli. Nezařazené položky se vedou zvlášť. Čtená spotřeba se nezapisuje do TiKV; čím více historických změn, tím více čtení vyžaduje přepočítání.

## Flúš

- `UsageCollector::flush_in` vrací čas do dalšího odeslání. Registrovaný zapisovač v klidu čeká jen na příští celé hodiny UTC, nespouští samostatný časovač pro každou organizaci. Všechny organizace jednoho sběrače sdílejí jeden lhůtový okamžik.
- Detaily a pokrok zápisu PostgreSQL jsou v `<prefix>_pg`, Valkey v `<prefix>_valkey`. Změny v každém cílovém klíčovém prostoru se řadí podle klíče a odesílají se v blocích. Při opakování již odeslaných dávek se přeskočí dokončené bloky. Interval opakování je menší z konfigurovaného cyklu a 5 sekund, není třeba čekat na nové požadavky.
- V kombinovaném nasazení PostgreSQL i Valkey každý nezávisle agregují spotřebu všech pracovních jader. Oba sdílejí pohled administrace a nezávisle vedou pokrok odesílání. Pohled administrace slouží pouze k pozorování, nelze ho znovu zaúčtovat.

Když je fronta plná, PostgreSQL opakuje před dalším měřením. Opakuje-li a fronta je stále plná, zamítnou se nové příkazy, aby vestavěný volající nečekal ve stejném úkolu na uvolnění fronty. Valkey při přepnutí identity nebo databáze drží staré zařazení a čeká na uvolnění místa ve frontě před odovzdáním. Čas čekání se nepočítá do CPU. Při selhání perzistence, pokud počet čekajících detailů CPU dosáhne prahu, sběrač pozastaví příjem nových dat z fronty a znovu odesílá dle původních dávek. Při odstavení PostgreSQL se pomocí `finish_input` vytáhne zbývající data z fronty a odesleje se poslední dávka. Opakování dávek umí zpracovat pouze záznamy, které se dají obnovit; paměťová data z doby před abnormálním ukončením procesu, která nebyla odeslána, nelze získat zpět.

## Zapisovat pouze změněnou spotřebu úložiště

Každý proces nezávisle kumuluje lokální změny kapacity. CPU se výchozí každou minutu odesílá v dávce. Dosáhne-li čistá změna úložiště 128 MB, odesílá se na hraně minuty. Zbylé změny čekají na příští celé hodiny UTC. Databáze bez změn nevytvoří záznam. Pravidelné ukončení, explicitní flúš a tlak kapacity umožňují dřívější odeslání.

## Odstranění duplicit mezi uzi

Duplicity se odstraňují pouze u opakování téže dávky. Dva uzly každý spotřebují 5 milisekund; i když jsou hodnoty stejné, sečtou se na 10 milisekund. Dva uzly každý navýší o 80 MB; každý zůstává lokálně a čeká na příští celé hodiny k odeslání, meziuzlový dotaz pro určení překročení 128 MB se nevykonává.

Dva uzly každý navýší o 128 MB, celkem by mělo být navýšení 256 MB. TiKV ve stejné transakci hromadně načte pokrok odesílání a změněné řádky, po sloučení se atomicky zapíše. Při timeoutu opakování se znovu použije původní číslo dávky. Odeslané bloky se přeskočí, konfliktní bloky se přečtou znovu. Každý zapisovač musí mít vlastní číslo uzlu; tentýž obchodní change se odevzdá pouze jednomu zapisovači.

- Lokální odhad pokračuje s čistými změnami nahlášenými relací a zařazuje je podle času sběru do hodiny. PostgreSQL prozatím počítá data řádků; při smazání indexu chybí úplná velikost původní hodnoty. Překrytí řetězce Valkey počítá čistý rozdíl podle staré délky zapsané transakcí; hromadné nastavení stejného klíče počítá pouze poslední hodnotu. Kapacita s nejasným zařazením se vede zvlášť. Změny již kompenzované před nahlášením relace nelze obnovit.
- Je-li možné získat každou změnu, `StorageBatch::record` předá držitele, čas odeslání a počet bajtů před a po změně. Podle potvrzené minuty ze zdroje se zavolá `advance`, poté `flush` sběrače. Pro stejnou dávku změn se volí pouze jeden zdroj.
- `TiKvUsageStore::storage_usage` podle počáteční kapacity a potvrzených celých hodinových intervalů vrací koncovou kapacitu a kumulované bajt·milisekundy. Dotaz přeskočí nečinná období a počítá přímo podle zůstatku a intervalu. Po navýšení o 100 MB zrušení po půl hodině – pokud byly obě změny nahlášeny – se počítá 50 MB·hodina.

## Určení, zda je nahlášení kompletní

Každý uzel každého engine opakovně používá jeden řádek pokroku odesílání. Při spuštění služby se zavolá `register_writer`, do TiKV se zaregistruje časové razítko tohoto procesu. Pracovní jádra přijímají obchodní požadavky až po dokončení registrace. Číslo dávky se inkrementuje zvlášť pro každý cílový klíčový prostor; při přehrávání nezávisí na pořadí zpracování jiných engine. Během postupného nasazování každý zároveň běžící zapisovač potřebuje vlastní číslo uzlu.

Každé celé hodiny `flush_metered` nejprve zpracuje data ve frontě; pokrok se aktualizuje až po odeslání všech bloků. I když uzel nemá spotřebu, aktualizuje se pouze tento řádek. Sběrač potvrzuje podle odevzdaných přírůstků. CPU odevzdaná až po uzamčení účetního období se zařadí do hodiny, která ještě není uzamčená; odhad kapacity se zaeviduje podle okamžiku sběru. Změny, které se neodevzdaly nebo se již kompenzovaly, nelze obnovit.

`source_progress` vrací číslo uzlu a stav. Hodina je ukončecí hodnota, která není zahrnuta v potvrzeném intervalu.

- `Starting` znamená, že číslo uzlu je zaregistrované a probíhá ověřování potvrzených časů všech uzlů tohoto engine. V této fázi nelze zapisovat spotřebu. Při selhání ověření lze opakovat se stejným číslem uzlu; mezera nevzniká bezdůvodně.
- `Active` znamená, že zápis je povolen. Po přerušení spojení uzlu pokrok zůstává na posledním potvrzeném místě.
- `Closed` znamená dokončené odevzdání po vypnutí. Pokud stále existují zapisující uzly, není třeba čekat na již uzavřené uzly. Po úplném uzavření všech uzlů lze načíst maximálně poslední potvrzený celohodinový údaj.
- `Gap` znamená mimořádné převzetí, nevyladěné vypnutí nebo ztrátu záznamu kapacity. Sběr lze následně pokračovat, ale restart mezeru automaticky neodstraní.
- `Unknown` znamená existenci neregistrovaného zápisu. Pokud neexistuje žádný záznam o registraci nebo je zdroj neznámý, potvrzení se odmítne.

`confirmed_usage` načte v rámci stejného snímku TiKV využití všech uzlů tohoto enginu i jednotlivých databází. Čas potvrzení je menší z hodnot pro aktivní uzly a uzly s chybějícími hlášeními. Uzly v procesu registrace mohou tento čas pouze omezit, ale samy neprokážou nulové využití. Mezeru v jednom uzlu zabrání všem organizacím v tomto enginu zveřejnit údaje pro následující období. Při řešení nejprve ověřte číslo uzlu, čas a původní podrobnosti, zachovejte postup odevzdávání a pozastavte vyúčtování dotčeného období. Oprava mezer a opětovné potvrzení zatím nejsou propojeny.

Tentokrát byla upravena binární forma postupu odevzdávání. Prototypové společné ladění používalo prázdný testovací prostor klíčů. Načtení starého formátu vyvolá chybu; nelze proto přímo odstranit řádky postupu a znovu spustit staré dávky.

Neodevzdaná data v paměti, opakovaný sběr téže události více uzly a opětovné spuštění po restartu s novým číslem dávky vyžadují kalibraci ze strany nadřazeného systému. Odhadovaná data se nepoužívají přímo k vyúčtování.

## Příklad načtení

`examples/read_cpu.rs` ukazuje, jak důvěryhodný backend načte již potvrzené časové období. Příklad pouze čte existující prostor klíčů a nevytváří žádné prostředky. Koncoví uživatelé by měli provádět dotazy prostřednictvím autorizovaného rozhraní pro čtení účtenek a neměli by šířit přihlašovací údaje TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Výstup nejprve uvádí postup uzlů, jejichž název začíná na `source`, a následně každý řádek postupně obsahuje číslo uživatele databáze a hodnotu v nanosekundách CPU. Hodnota nula u uživatele znamená, že není přiřazen. Čísla hodin se počítají od epochy Unixu; potvrzený čas v příkladu je třeba nahradit skutečným časem, do kterého všechny zdroje odeslala svá hlášení.
