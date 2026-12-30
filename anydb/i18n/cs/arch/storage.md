# Vrstva objektového úložiště

Vrstva objektového úložiště je trvalým základem celého systému. Používá architekturu s rovnocestnými uzly, bez závislosti na externích službách dosahuje konsensu, ukládá data pomocí korekčních kódů a vrstevnaté průhledné komprese a podporuje online rozšiřování bez výpadku.

## Kompatibilita s protokolem S3

- Standardní rozhraní je připraveno k okamžitému použití:

  Venkovní rozhraní je nativně kompatibilní s protokolem S3; podporuje ověření podpisem, nahrávání ve fragmentech, verzí řízení, šifrování na straně serveru, přístupové politiky, konfiguraci cross-origin a automatické vypršení a úklid dle životního cyklu.

  Stávající S3 klienti a nástroje v jednotlivých jazycích lze připojit bez jakýchkoli úprav.

- Unifikovaná optimalizace velkých i malých objektů:

  Malé objekty se před zápisem automaticky balí a slučují, aby obrovské množství malých souborů nepřekročilo index; velké objekty používají streamované čtení a zápis, takže celý soubor se neukládá do paměti.

  Kontejnery úložiště a metadata objektů využívají distribuovanou vrstvu klíč-hodnota; skutečné datové bloky se píší přímo do vrstvy objektového úložiště.

## Úložiště pomocí korekčních kódů

- Pružná konfigurace podle velikosti clusteru:

  Korekční kód rozdělí jeden soubor dat na `K` datových bloků a vypočte `M` kontrolních bloků; celkem `K+M` fragmentů se rozprostře po různých uzlech nebo pevných discích.

  Nezáleží na tom, zda je poškozen datový nebo kontrolní blok – dokud je současně poškozeno nejvýše `M` fragmentů, z libovolných zbývajících `K` fragmentů lze v plném rozsahu obnovit původní data.

  Například `2+1` představuje celkem 3 fragmenty – při selhání libovolného jednoho fragmentu zbývající dva stačí k obnovení; `4+2` představuje celkem 6 fragmentů – při současném selhání libovolných dvou fragmentů je obnovení také úplné.

  Samostatný režim výchozí píše přímo (`1+0`), bez jakékoli dodatečné redundance.

  Čím více uzlů má cluster, tím více datových bloků mohou kontrolní bloky pokrýt, a tím nižší jsou jednotkové náklady na efektivní úložiště.

  Malý cluster s 3 uzly lze nastavit na `2+1`, což vyžaduje pouze 1,5násobek prostoru – o 50 % méně disků než tři kopie; pro 6 a více disků lze nastavit `4+2`, které při stejném 1,5násobku prostoru zvládne současný selhání dvou disků; velký cluster s 10 a více disky lze nastavit na `8+2` nebo `16+4`, což vyžaduje pouze 1,25násobek prostoru – o více než 58 % méně disků než tři kopie.

- Přeskočování pomalých disků a souběžné čtení:

  Systém sleduje v reálném čase stav každého disku a pomalé či poruchové disky automaticky přeskočí.

  Při čtení se data souběžně načítají z více disků; jakmile jsou shromážděny `K` fragmenty, okamžitě se sestaví kompletní data a žádný jednotlivý pomalý disk nezpomalí celkovou odezvu.

- Pozadová seberegenerace a automatické ustoupení:

  Pozadová rutina pravidelně kontroluje a opravuje poškozené nebo chybějící datové fragmenty.

  Když se detekuje intenzivní čtení/zápis v produkci, seberegenerační úlohy automaticky zpomalí a uvolní šířku pásma, aby nezasahovaly do provozu.

## Vrstevnatá průhledná komprese

- Kompresí dle teploty dat:

  Podkladová vrstva integruje implementaci `mzstd` (Zstandard) čistě v Rustu a LZ4.

  Horká data se komprimují extrémně rychle pro nízkou latenci; teplá a studená data používají vysoce kompresibilní `mzstd` s podporou sdíleného slovníku; u běžných dat jako záznamy databází, JSON, logy a text se typicky ušetří dalších 50 až 75 % prostoru.

- Automatické přeskočení nekompresovatelných dat:

  Automaticky identifikuje již zkomprimované formáty (JPEG, PNG, WebP, MP4, GZIP aj.) a šifrovaná data s vysokou entropií – pokud komprese nepomůže, ukládá data nezměněna na disk, aniž by plýnl CPU; při minimálním kompresním přínosu se automaticky ukládá původní text.

- Kumulativní snížení nákladů:

  Kombinace korekčních kódů s průhlednou kompresí oproti tradičnímu nekomprimovanému řešení s třemi kopiemi snižuje typickou spotřebu disků pro běžné textové a strukturální data na jednu čtvrtinu až osminu.

## Online rozšiřování a elegantní odstavení

- Online upgrade nového poolu (např. z `2+1` na `8+2`):

  Podíl `K+M` stávajících úložištních poolů je na disku zamčen; rozšiřování nevyžaduje likvidaci starých disků a přepočet dat.

  Po rozšíření clusteru z menší na větší konfiguraci stačí nové stroje zařadit do nového poolu s úspornějším poměrem (např. `8+2`); po předběžné kontrole, že všechny nové uzly jsou online, počet disků odpovídá a adresy se nekolidují, lze pool atomicky spustit – celý proces probíhá bez výpadku.

  Uzly na pozadí neustále sledují změny topologie clusteru; při přidání, odebrání uzlu nebo změně adresy se spojení automaticky průběžně obnoví bez nutnosti restartu služby.

- Směrování nových dat podle váhy:

  Každý pool má nezávisle nastavitelnou váhu zápisu. Po spuštění nového poolu zvýšením váhy se nová data automaticky přesměrují do úspornějšího poolu; stará data zůstávají v původním poolu a nadále se čtou bez omezení.

- Omezený odtok a bezpečné odstavení starého poolu:

  Když je třeba odstavit starý pool `2+1` nebo vyřadit staré stroje, nastaví se váha starého poolu na 0 a přejde do režimu odtoku.

  Pozadový proces s omezenou rychlostí migruje stará data do nového poolu, podporuje obnovení po přerušení (checkpoint) a kontrolu integrity obsahu; po přepnutí indexu se stará data smažou. Při detekci souběžného zápisu automaticky ustoupí – po dokončení migrace lze starý pool bezpečně odstavit nebo uvolnit staré stroje.

## Konzensusový protokol a konzistentní routing

- QuePaxa witness konsensus:

  Na základě vlastního [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) spravuje členství v clusteru, přiřazení fragmentů a přepínání primární/sekundární – bez závislosti na samostatném clusteru metadat.

  V normálních podmínkách stačí jedna síťová zpětná cesta k potvrzení commitu; při síťových výkyvech nebo poruchách uzlů se automaticky přepne a konverguje, čímž se zabrání stavu brain split.

- MementoHash konzistentní routing:

  Na základě [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) fragmenty rovnoměrně mapuje na jednotlivé uzly bez nutnosti údržby těžké kruhové struktury virtuálních uzlů.

  Při přidání nebo odebrání uzlu se migruje pouze omezená část dotčených dat, čímž se zabrání masivní migraci dat při rozšiřování celého clusteru.

## Lokální adresář a přímý zápis na syrový disk pod Linuxem

Pro vývoj a lehká nasazení lze číst a zapisovat přímo do lokálního adresáře, bez jakékoli konfigurace.

Produkční cluster pod Linuxem může přímo převzít syrový pevný disk, obejde souborový systém a eliminuje další režijní náklady.

## Další kroky

- [Vrstva relacionální databáze](./db.md): Seznámení s distribuovaným klíč-hodnotovým engine postaveným nad objektovým úložištěm, dvoustupňovou cache a implementací kompatibilní s PostgreSQLem.
- [Vytvoření a nasazení objektového úložiště](../storage/provision.md): Konfigurace úložištních poolů a přístupových klíčů.
- [Čtení, zápis a napojení klientů](../storage/usage.md): Práce s objekty pomocí AWS CLI a SDK.
- [Online rozšiřování a provoz](../storage/ops.md): Předběžná kontrola, připojení nového poolu, směrování podle váhy a odtok starého poolu.
- [Reference konfiguračních souborů](../deploy/config.md): Úplný popis konfiguračních položek `obj.nt` a `s3.nt`.
