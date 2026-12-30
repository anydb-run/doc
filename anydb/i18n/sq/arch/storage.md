# Shtresa e ruajtjes së objekteve

Shtresa e ruajtjes së objekteve është baza e perëndimit për të gjithë sistemin, përdor një dizajn me nyje barabar, vendos konsensus pa varësi nga shërbime të jashtme, ruaj të dhënat duke u bazuar te kodet e korrigimit dhe komprimimi transparent i hierarkizuar, dhe mbështet zgjerim online pa ndërprerje shërbimit.

## I bashkëpërshtatshëm me protokolën S3

- Interface standard i gatshëm për përdorim menjëherë:

  Natyralisht i bashkëpërshtatshëm me protokolën S3 nga jashtë, mbështet autentifikim me firmë, ngarkim në fragmente, kontroll versionesh, enkriptim në anën e serverit, politika qasjeje, konfigurim ndërkorsor dhe pastrim automatik me skadencë sipas ciklit të jetës.

  Klientët dhe mjetet ekzistuese S3 në gjuhët e ndryshme mund të lidhen drejtpërdrejt pa ndryshime.

- Optimizim i integruar për objekte të vogla dhe të mëdha:

  Objektet e vogla paketohen dhe bashkohen automatikisht para shkruarjes, për të evituar që një numër i madh skedarësh të vegjël të mbushë indeksin; objektet e mëdha përdorin lexim/shkrim në rrjedhë, pa ruajë në memorie të gjithë skedarin.

  Mete-datenat e enëve ruajtjeje dhe objektet përdorin sërish shtresën e shpërndarë çelës-vlerë, ndërsa blloqet e të dhënave reale shkruhen drejtpërdrejt në shtresën e ruajtjes së objekteve.

## Ruajtje me kode korrigimi

- Konfigurim i fleksibël sipas madhësisë së klasterit:

  Kodat e korrigimit ndajnë një njësi të dhënash në `K` blloqe të dhënash dhe llogarisin `M` blloqe verifikimi, me gjithsej `K+M` fragmente të shpërndara në nyje apo dysqe të ndryshme.

  Pavarësisht se a është i dëmtuar një bllok dhënash apo një bllok verifikimi, sa kohë numri i fragmenteve të dëmtuara njëkohësisht nuk e kalojë `M`, çdo grup prej `K` fragmentesh të mbetura mjafton për t'u rikthyer plotësisht të dhënat origjinale.

  Për shembull, `2+1` gjithsej 3 fragmente: nëse dëmtohet çdo 1, 2 fragmentet e mbetura mjaftojnë për rikuperim; `4+2` gjithsej 6 fragmente: edhe nëse dëmtohen njëkohësisht çdo 2, rikuperimi i plotë mbetet i mundur.

  Në një nyje i vetëm, rregullimi është shkruarje e drejtpërdrejtë (`1+0`), pa asnjë redundancë shtesë.

  Sa më shumë nyje në klaster, aq më shumë blloqe të dhënash mund të mbajë çdo bllok verifikimi, dhe kostoja për njësi ruajtjeje efektive bie.

  Një klaster i vogël me 3 nyje mund të konfigurohet `2+1`, kërkon vetëm 1.5 herë hapësirë, kursen 50% dysqe krahasuar me tri kopje; me 6 dysqe ose më shumë mund të konfigurohet `4+2`, me të njëjtën 1.5 herë hapësirë toleron njëkohësisht dëmtimin e dy dysqeve; klasteret e mëdha me 10 dysqe ose më shumë mund të konfigurohen `8+2` ose `16+4`, kërkojnë vetëm 1.25 herë hapësirë, kursen më shumë se 58% dysqe krahasuar me tri kopje.

- Anashkalimi i dysqeve të ngadaltë dhe lexim me konkurrencë:

  Sistemi ndjek në kohë reale gjendjen e shëndetit të çdo disku; kur përballen me dysqe të ngadalta ose të dëmtuara, i anashkalojë automatikisht.

  Gjatë leximit, shumë dysqe marrin të dhëna paralelisht; sapot mblidhen `K` fragmente, të dhënat e plota përkohen menjëherë, pa u ngadaluar nga një disk i vetëm i ngadaltë.

- Rikuperim në sfond dhe anashkalim automatik:

  Në sfond, inspektim i rregullt dhe rregullim i fragmenteve të të dhënave të dëmtuara ose të munguara.

  Kur detektohet trafik i dendur leximi/shkrimi online, detyrat e rikuperimit zvogëlojnë automatikisht shpejtësinë për t'i bërë rrugë, pa zënë gjerësinë e bandës së biznesit.

## Komprimim transparent i hierarkizuar

- Komprimim sipas nxehtësisë së të dhënave:

  Në nivel të ulët janë integruar `mzstd` (Zstandard) i shkruar plotësisht në Rust dhe LZ4.

  Të dhënat e nxehta përdorin komprimim me shpejtësi maksimale për të ruajtur vonimin; të dhënat e ngrohta/frota përdorin `mzstd` me raporte komprimimi të larta dhe mbështesin fjalor të përbashkët; për të dhëna të zakonshme si regjistra baze të dhënash, JSON, regjistra dhe tekst, zakonisht mund të kursen edhe 50% deri në 75% hapësirë.

- Anashkalim automatik i të dhënave jo komprimueshme:

  Idenifikon automatikisht format e komprimuara si JPEG, PNG, WebP, MP4, GZIP si dhe të dhëna të enkriptuara me entropi të lartë; nëse nuk kompresohen, shkruhen siç janë në disk pa harxhuar CPU; edhe kur përfitimi nga komprimimi është ekstremisht i vogël, ruan automatikisht origjinalin.

- Kursim me shtesë:

  Kodat e korrigimit në kombinim me komprimimin transparent, krahasuar me qasjet tradicionale me tri kopje jo komprimuara, zënia e dysqeve për të dhëna tekstuale dhe strukturore të zakonshme zakonisht mund të ulen nga një e katërta deri në një e tetë.

## Zgjerim online pa ndërprerje dhe pensionim i butë

- Ngritje online e enëve të reja (p.sh. nga `2+1` në `8+2`):

  Parametrat `K+M` të enëve ekzistuese të ruajtjes janë të fiksuar në disk; zgjerimi nuk kërkon ripunim të dysqeve të vjetra dhe rregullim të të dhënave.

  Pasi klasteri zgjerohet nga shkallë e vogël, mjafton të bashkohen makinat e reja në enë të re me raport më të ngushtë (p.sh. `8+2`); sistemi kryen parakontroll se të gjithë nyjet e reja janë online, numri i dysqeve përputhet dhe adresat nuk konfliktu, pastaj e nxerr në veprim atomicisht, pa ndërprerje shërbimi gjatë gjithë procesit.

  Çdo nyje në sfond ndjek vazhdueshëm ndryshimet e topologjisë së klasterit; kur shtohen, heqin apo ndryshojnë adresat e nyjeve, lidhjet rifreskohen automatikisht me ngrohje, pa rinisje shërbimi.

- Tërheqje e të dhënave të reja sipas peshës:

  Çdo enë mund të rregullojë peshën e shkruarjes në mënyrë të pavarur. Pasi ena e re nxihet, rritja e peshës bën që të dhënat e reja të rrjedhin automatikisht te ena e re me hapësirë më të ngushtë, ndërsa të dhënat e vjetra mbeten në enën e vjetër dhe lexohen si më parë.

- Zbrazje me kufizim shpejtësie dhe pensionim i sigurt i enëve të vjetra:

  Kur duhet të pensionohet ena e vjetër `2+1` ose të eliminojë makina të vjetra, vish peshën zero te ena e vjetër për të hyrë në gjendje zbrazjeje.

  Sfondi kufizon shpejtësinë për t'iu zhvendosur të dhënat e vjetra te ena e re, mbështet ripërsëritje nga pikat e ndalimit dhe verifikim përmbajtjeje; pas ndërrimit të indeksit, fshihen të dhënat e vjetra; kur përballen me shkruarje me konkurrencë, anashkalojnë automatikisht; pas zbrazjes së plotë, ena e vjetër mund të pensionohet me siguri ose makina të vjetra të rikuperohen.

## Protokol konsensusi dhe rrugëzim koherent

- Konsensus i dëshmitarëve QuePaxa:

  Me bazë [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) të zhvilluar brenda, menaxhon anëtarësi të klasterit, përcaktimin e fragmenteve dhe kalimin kryesor/mbështetje, pa varësi nga një klaster meta-datenash i pavarur.

  Në raste normale, një rrugim i vetëm rrjeti mjafton për të konfirmuar dërgesën; kur hasin të lutur rrjeti ose dëmtim nyje, kalimi konvergjohet automatikisht, duke shmangur split-brain.

- Rrugëzim koherent MementoHash:

  Me bazë [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentet mbesojnë në mënyrë të barabartë te nyjet e ndryshme, pa nevojë për të mirëmbajtur një unazë të rëndë nyjesh virtuale.

  Kur shtohen ose heqin nyje, migrohet vetëm ajo pjesë e vogël e të dhënave që ndikohen, duke shmangur se zgjerimi të shkaktojë zhvendosje masive të të dhënave në të gjithë rrjetin.

## Direktori lokal dhe shkruarje direkte në disk të palëpunuar Linux

Zhvillimi dhe deploy-imi i lehtë lexojnë/shkruajnë direkt te direktori lokal, gati për përdorim menjëherë.

Klasteret produktive Linux mund të marrin direkt diskat e palëpunuar, duke kaluar anash sistemin e skedarëve për të ulur koston shtesë.

## Hapat tjetër

- [Shtresa e bazës së të dhënave relacionale](./db.md): Zbuloni motorin e shpërndarë çelës-vlerë të ndërtuar mbi ruajtjen e objekteve, keshin dy-nivelesh dhe implementim i bashkëpërshtatshëm me PostgreSQL.
- [Aktivimi dhe deploy-imi i ruajtjes së objekteve](../storage/provision.md): Konfiguro enët e ruajtjes dhe çelësit e qasjes.
- [Leksim/shkrim dhe lidhje e klientit](../storage/usage.md): Përdorni AWS CLI dhe SDK për lexim/shkrim objekte.
- [Zgjerim online dhe operacioni](../storage/ops.md): Parakontroll, montim i enëve të reja, tërheqje sipas peshës dhe zbrazja e enëve të vjetra.
- [Referenca e skedës së konfigurimit](../deploy/config.md): Shqyrtoni specifikimin e plotë të parametra të `obj.nt` dhe `s3.nt`.
