# anydb_usage

Ipinipirma sa batch ang CPU time at mga pagbabago sa storage ng mga magkakaibang organisasyon patungong TiKV. Ang mga front-end na kahon ay nagpapasa lamang ng mga delta sa lokal na pila. Ang mga serbisyo ng PostgreSQL at Valkey ay gumagamit ng `UsageReceiver::into_metered`, isinusulat lamang ang mga detalye ng billing at ang progress ng commit. Ang mga diagnostic na metric tulad ng login role, network traffic, at bilang ng pagbabasa at pagsulat ay nananatili sa in-memory na view sa admin side.

## Pagbuo ng CPU ayon sa user

Iniaaccu kum ang actual thread CPU nanosecond ayon sa organisasyon, engine, instance ng database, oras na UTC, at database user number. Kapag ginagamit ng maraming koneksyon, role, at node ang iisang user number, pinipigilan ito. Ang magkakaibang organisasyon, engine, o instance ng database na may iisang number ay hiwalay. Ang mga kahon na walang nakabit na user number ay hiwalay na nakalagay. Ang system requests at dedicated admin database ay hindi nababayaran.

Binabasa ng `TiKvUsageStore::cpu_usage` ang buong oras na interval ng isang database ayon sa `UsagePeriod`, kasama ang simula, hindi kasama ang dulo. Sa isang key-range pagbasa, kinukuha ang accu kum na nanosecond ng lahat ng user; ang `None` sa return value ay nangangahulugang hindi nakatala sa isang user ang usage. Kinukuhanan ang kabuuang total ng database mula sa kabuuang detalye, walang dagdag na storage o billing para sa buong database. Pinalitan lamang ang unit sa oras ng paglilipat; dalawang statement na 500 nanosecond bawat isa ay 1 microsecond ang kabuuan.

Ang `cpu_usage`, `storage_usage`, at `database_usage` ay mga low-level na reconciliation interface; ginagamit ang interval na ibinigay ng caller. Para sa pag-release ng account statement, ginagamit ang `confirmed_usage`, kasama ang pagsusuri ng persistent progress.

## Pag-reconcile ng buong database

Ginagamit ng `TiKvUsageStore::database_usage` ang iisang TiKV snapshot upang basahin ang CPU at capacity. Ang CPU ay binabasa lamang ang tinukoy na interval. Ang capacity ay binabasa bilang page ayon sa holder at oras ang history ng pagbabago ng database; ginagamit ang net na pagbabago bago ang simula upang maibalik ang balance. Sa pagitan ng mga page, pinapanatili lamang ang calculation state ng kasalukuyang holder at ang naka-accu kum na user readings.

Halimbawa, kung 24 bytes ang isinulat sa nakaraang buwan, at walang gawin sa unang araw ng kasalukuyang buwan, 24 bytes·day pa rin ang occupancy ng buong araw. Sa oras ng pagbasa ng background, inaaccu kum ang panahong ito; walang kailangang isulat ang oras-pang-oras na tala sa tahimik na database. Ginagamit din ang history ng pagbabago upang maibalik ang simula balance; kailangang ganap na itama bago may carryover record.

Ang return value ay hinahati ayon sa user number para sa `Share`. Ang CPU ay naka-attribute sa executor, ang capacity ay naka-attribute sa holder. Ang hindi naka-attribute ay hiwalay na nakalagay. Ang pagbasa ng usage ay hindi isinusulat sa TiKV; mas maraming history na pagbabago, mas maraming pagbasa ang kailangan sa recomputation.

## Pag-refresh

- Inuulit ng `UsageCollector::flush_in` ang oras hanggang sa susunod na commit. Kapag walang gawing sulat ang naka-register na writer, inaasahan lamang ang susunod na UTC na oras; walang indibidwal na timer para sa bawat organisasyon. Ang lahat ng organisasyon sa iisang collector ay kumikislot sa isang deadline.
- Ang detalye at writing progress ng PostgreSQL ay nasa `<prefix>_pg`, ang Valkey naman ay nasa `<prefix>_valkey`. Ang bawat pagbabago sa target na key space ay naka-sort ayon sa key, pinag-hati sa chunk para sa commit. Kapag nare-repeat ang committed na batch, lalampasan ang completed na chunk. Ang retry interval ay pinakaliit na halaga ng configured cycle at 5 segundo; walang kailangang maghintay ng bagong request.
- Sa mixed deployment, ang PostgreSQL at Valkey ay hiwalay na nagbuo ng usage ng lahat ng core. Nagkasya sila ng admin side view; hiwalay silang naitutula ng commit progress. Ang admin side view ay para sa observation lamang, hindi muling ma-bill.

Kapag puno ang pila, ang PostgreSQL ay uulitin bago ang susunod na meting. Kapag puno pa rin ang retry, tinatalaga ang bagong statement upang maiwasan ang embedded na caller na maghintay sa sarili niyang task para maluwang ang pila. Ang Valkey, kapag nagpalit ng identity o database, pinanatili ang lumang attribution; inaasahan na may space sa pila bago ma-deliver. Ang hintay ay hindi kinakalkula sa CPU. Kapag nabigo ang persistence at umabot ang pending CPU details sa threshold, susundan ang collector na kumita ng bagong data mula sa pila; uulit ang commit sa orihinal na batch. Kapag naka-stop ang PostgreSQL, hahawakan ang natitira sa pila gamit ang `finish_input`, tapos i-commit ang huling batch. Ang retry ng batch ay maaari lamang paghawakan ang pa-rinay na record; hindi ma-recover ang uncommitted na in-memory data bago ang abnormal exit.

## Isulat lamang ang nagbago na storage usage

Hiwalay na inaaccu kum ng bawat process ang lokal na capacity change. Ang CPU ay default na pinag-batch bawat minuto. Kapag 128 MB na ang net na pagtaas o pagbawas sa storage, i-commit sa minute boundary. Ang ibang pagbabago ay hinihintay ang susunod na UTC na oras. Ang walang pagbabago na database ay hindi gumagawa ng record. Ang normal na exit, explicit na refresh, at capacity pressure ay maaaring mas maagang i-commit.

## De-duplication sa maraming node

Para sa retry ng iisang batch lamang ang de-duplication. Kung 5 milliseconds ang ginugol ng bawat node, kahit magkapareho ang halaga, 10 milliseconds ang kabuuan. Kung 80 MB ang dinagdagan ng bawat node, natitira sa bawat machine para i-commit sa oras; walang cross-node na query upang malaman kung lumampas ng 128 MB.

Kung 128 MB ang dinagdagan ng bawat node, 256 MB ang dapat na total na dagdag. Ang TiKV ay binabasa sa iisang transaction ang commit progress at change rows; pagkahalo, isinusulat nang atomic. Sa timeout retry, ginagamit muli ang orihinal na batch number. Ang committed na chunk ay lalampasin; ang naka-conflict na chunk ay muling babasahin. Kailangan ng independent na node number sa bawat writer; ang iisang business change ay ipinapasa lamang sa isang writer.

- Ang local na estimate ay ginagamit ang net na pagbabago na ired report ng session, inilalagay sa oras ayon sa oras ng pag-collection. Ang PostgreSQL ay provisionally naka-count ang row data; ang index deletion ay walang kumpletong original size. Ang Valkey string override ay inikalkula ang net diff ayon sa lumang haba na nabasa sa write transaction; ang batch set ng iisang key ay binibilang lang ang huling value. Ang hindi malinaw na capacity ay hiwalay na nakalagay. Ang na-cancel na pagbabago bago ang report ng session ay hindi muling maibalik.
- Kapag maaaring kuhanan ang bawat change, ginagamit ang `StorageBatch::record` upang ipasa ang holder, oras ng commit, at byte count bago at pagkatapos ng pagbabago. Ayon sa source na confirmed na minute, tinatawag ang `advance`, pagkatapos tinatawag ang `flush` ng collector. Ang iisang batch na pagbabago ay pinipili ang isang source lamang.
- Ang `TiKvUsageStore::storage_usage` ay, base sa simula capacity at confirmed na buong oras na interval, bumubalik ng period-end capacity at accumulated byte-milliseconds. Hinahati ng query ang tahimik na panahon; direktang inikalkula ayon sa balance at interval. Pagkatapos ng 100 MB na dagdag at nalinang sa loob ng 30 minuto, kung parehong na-report ang dalawang pagbabago, 50 MB·hour ang billing.

## Pagpapatunay na kumpleto ang report

Bawat engine, bawat node ay ginagamit muli ang isang commit progress row. Sa pag-start ng service, tinatawag ang `register_writer`; nirekister ang timestamp ng current na process sa TiKV. Ang worker core ay tumatanggap ng business requests matapos ang pag-rekister. Ang batch sequence ay naka-increment bawat target key space; sa replay ay hindi nakadepende sa processing order ng ibang engine. Sa rolling deployment, kailangan ng independent na node number sa bawat concurrently running writer.

Bawat oras, ang `flush_metered` ay unang pinroseso ang naka-queue na data; pagkatapos na ang lahat ng chunk ay naka-commit, pa-updated ang progress. Kahit walang usage ang node, i-updated lang ang row na ito. Ang collector ay kumpirmado ayon sa delivered na increment. Ang CPU na dumating matapos ang period close ay ilalagay sa wala pang period close na oras; ang capacity estimate ay base sa oras ng collection. Hindi maibalik ang hindi pa-deliver o na-cancel na pagbabago.

Ang `source_progress` ay bumubalik ng node number at status. Ang oras ay cutoff na hindi kasama sa confirmed na interval.

- `Starting` ay nangangahulugang nakarekister ang node number, nagsisiguro pa ang confirmed time ng bawat node ng engine. Sa yong panahon, hindi pwedeng mag-write ng usage. Kapag nabigo ang reconciliation, maaaring i-retry gamit ang iisang node number; hindi mawawalan ang gap.
- `Active` ay nangangahulugang pinapayagan na mag-write. Kapag nawala ang node, ang progress ay nakatigil sa huling confirmed na position.
- Ang `Closed` ay nangangahulugang tapos na ang pagsusumite ng shutdown. Habang mayroon pang mga write source, hindi na kailangang hintayin ang mga naka-close na node. Kapag naka-close na ang lahat, ang huling nakumpirmang buong oras ang maximum na maaaring basahin.
- Ang `Gap` ay nangangahulugang abnormal na pag-ako, hindi pa na-drain ang shutdown, o nawala ang talaan ng kapasidad. Pwede ipagpatuloy ang pag-collect pagkatapos nito, ngunit hindi awtomatikong mawawala ang puwang kapag nag-restart.
- Ang `Unknown` ay nangangahulugang may mga write na hindi pa naka-register. Kung walang talaan ng pagpaparehistro o may hindi kilalang pinagmulan, ayaw kumpirmahin.

Binabasa ng `confirmed_usage` ang lahat ng node ng engine na ito at ang paggamit ng iisang database sa loob ng iisang TiKV snapshot. Kinukuha ang oras ng kumpirmasyon mula sa minimum ng mga active at missing-report na node. Maaari lamang ang mga naka-register na node na mag-limit ng oras na ito; hindi sila maaaring magpatunay nang mag-isa na zero ang paggamit. Ang puwang sa isang node ay pipigil sa lahat ng organisasyon sa parehong engine na mag-release ng mga sunod na yugto. Sa pag-troubleshoot, unang suriin ang node number, oras, at orihinal na detalye; panatilihin ang progreso ng pagsusumite, at itigil ang settlement para sa mga apektadong yugto. Hindi pa konektado ang pag-aayos ng puwang at muling kumpirmasyon.

Binago sa pagkakataong ito ang binary format ng progreso ng pagsusumite. Ginagamit ng prototype joint debugging ang walang laman na test key space. Magkakaroon ng error kung babasahin ang lumang format, kaya hindi maaaring direktang burahin ang mga linya ng progreso at i-replay ang lumang batch.

Ang hindi pa naka-commit na memory data, ang paulit-ulit na pag-collect ng iisang event ng maraming node, at ang pag-replay gamit ang bagong batch number pagkatapos ng restart — lahat ng ito ay nangangailangan ng calibration mula sa upstream. Hindi direktang isasama sa settlement ang tinantayang data.

## Halimbawa ng pagbasa

Ipinapakita ng `examples/read_cpu.rs` ang pagbasa ng isang mapagkakatiwalaang backend para sa isang nakumpirmang yugto. Binabasa lamang ng halimbawa ang umiiral na key space at hindi lumilikha ng resource. Dapat gumamit ang mga downstream user ng awtorisadong read-only billing interface para sa pag-query, at huwag ipamahagi ang mga TiKV credential.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Inililista muna ng output ang progreso ng mga node na nagsisimula sa `source`, at pagkatapos, bawat linya ay sunod-sunod: database user number at CPU nanosecond. Ang zero sa user number ay nangangahulugang hindi pa naitatalaga. Nagsisimula ang hour number mula sa Unix epoch; ang oras ng kumpirmasyon sa halimbawa ay dapat palitan ng aktwal na deadline na kung kailan kumpleto na ang ulat ng source.
