# AnyDB konteineripildi koostamine ja avalikku võrgu avaldamine

Tagab AnyDB jaoks mitme arhitektuuriga konteineripiltide määratlused, põhiteenuste konfiguratsiooni ning automaatse kompileerimise ja tõstmise tööriistad.

Pilt põhineb minimaalsel dünaamilisel käitusalusel, säilitades väiksema mahu juures võimaluse dünaamiliselt laadida väliseid laiendusmooduleid. Kohe kasutusele võttes saab see ühenduda hajutatud võtm-väärtuse salvestusklasteriga ning pakkuda ühilduvaid protokolliteenuseid.

## Kaustade selgitus

- `.dockerignore`: koostamise konteksti lubade nimekiri, mis lastab läbi ainult ristkompileerimise tulemid ja vaikeseadekausta
- `Dockerfile`: mitme arhitektuuri tulemuste pakendamiseks mõeldud kerge käituskeskkonna pildi määratlus
- `Dockerfile.source`: sõltumatu mitmeastmelise lähtekoodi koostamise määratlus ristkompileerimiskeskkonnata
- `dist.js`: Bunil põhinev skript mitme arhitektuuri kompileerimiseks, avaliku hoidla tõstmiseks ja tutvustuslehe sünkroonimiseks
- `conf/anydb.nt`: pildile pakendatav vaikese serverikonfiguratsioonimall

## Konteineriklastri kiire käivitamine

Paigaldusrepo vastutab PD ja TiKV konteineripiltide koostamise ning avaldamise eest. AnyDB konteineripilt sisaldab ainult omaenda serverikomponendi, kliendikomponendi ja vaikeseadeid. Klastriga käivitamiseks piisab paigaldusrepo kloonimisest.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Käivita minimaalne demoklaster (andmed salvestatakse kaustadesse ./data/pd ja ./data/tikv)
./up.js

# Või käivita kohalik üheklõpsuga arenduskeskkond, mis sisaldab paroolivaba pgAdmini ja phpMyAdmini konsoole (kohandub automaatselt süsteemikeelega)
./dev.js
```

Kui GitHubi ei pääse, kloonige kasutades AtomGit-i aadressi: `https://atomgit.com/anydb/docker.git`. Rohkem kaustade ja valikute selgitusi leiate [konteinerite paigaldamise hoidlast](https://github.com/anydb-run/docker).

## Pildi valiku ja ehituse strateegia

- Käitumispõhjaks kasutatakse [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) privileegivaba varianti, mis sisaldab vaid minimaalseid töötusaja dünaamilisi teegid ja sertifikaate, eemaldab käsutäitjad ja paketihaldurid ning säilitab võimaluse dünaamiliselt laadida väliseid laiendusi
- Kompilatsiooniehel aktiveeritakse täielik sidumisaegne optimeerimine, ühe kompilatsioonimooduli režiim, otseane erandkatkestamise strateegia ja sümbolite kärpimine; võõrustajamasinas ristkompilamisel toodud kahe arhitektuuri täitmiskõlblikud failid paigutatakse otse põhjapilti
- Protsessori juhiste baaslinja mõttes on töölaua- ja serveriplatvormide nõue toetada AVX2- ja AES-juhiste komplekte, sisseehitatud ja suure tihedusega serveriplatvormide nõue toetada laiendatud krüptograafia ja vektorjuhiste komplekte

## Kompilamine ja avalikku võrku avaldamine

### Keskkonnanõuded

- Avaldamisskripti käitamiseks vajalik Buni töötuskaaslane
- Tööriistakett määrab kindlale versioonile Rusti ööseversioonikompileeri ja standardteegi lähtekoodi komponendid
- Eriarhitektuuridevaheliseks ristkompilamiseks kasutatav Zig ja wrapper-ehitaja
- Konteinerimootori keskkond, milles sihtasutuse avaliku pildihoidla autentimine ja sisselogimine on ette tehtud

### Üheklõpsuline avaldamise käik

Pildi pakendamisest kataloogi sisenemisel saab vajadusel teha eelvaatle, ametliku avaliku võrgu tõukamise, ainult lühikirjelduse lehe uuendamise või kohaliku ühearhitektuuri kontrolli:

```bash
cd anydb/docker/anydb

# Eelvaatlusel tuvastatud kontekst, hoiu nimi, versiooninumber ja täitmist ootavate käskude jada
./dist.js --dry-run

# Ristkompilamisel toodud kahe arhitektuuri väljundite baasil mitme arhitektuuri manifestipildi loomine, avalikku hoiu tõukamine ja ingliskeelse lühikirjelduse lehe sünkroonimine
./dist.js

# Ainult hoiu ingliskeelse lühikirjelduse lehe sünkroonimine Docker Hubiga, ilma pildi kompilamist ja tõukamist algatamata
./dist.js --readme-only

# Ainult kohaliku arhitektuuri pildi ehitamine kontrollimiseks, ilma avalikku võrku tõukamata
./dist.js --no-push --platforms linux/arm64
```

Levinud skriptivälikute selgitus:

- `--image`: asendab sihtpildi hoiu nime; kui seda ei edastata, eelistatakse keskkonnamuutujat või praeguse sisselogitud konto vaikimisi hoidu
- `--tag`: lisab määratud pildi avaldamissildi; vaikimisi antakse välja korraga versioonisilt, versiooni ja kinnituse kokkuvõttega silt ning vaikimisi uusim silt
- `--platforms`: asendab sihtehituse platvormide nimekirja; vaikimisi hõlmab levinud isikliku arvuti ja pilvevõlgu protsessoriarhitektuure
- `--glibc`: asendab sihtbaasteegi minimaalse ühilduvusversiooni lisamärgi
- `--context`: määrab selgelt konteinerimootori konteksti nime; kui seda ei edastata, tuvastatakse automaatselt üksteise järel elusad sõlmed
- `--builder`: asendab mitme arhitektuuriga ehitaja instantsi nime
- `--skip-build`: jätab kompilaatori ehituseta vahele ja kasutab uuesti pakendamiseks otse kohaliku sihtkataloogi olemasolevaid levitustooteid
- `--no-push`: keelab avaliku võrgu tõukamise; üheplatvormilise ehituse korral paigutatakse pilt otse kohalikku pildihoidu
- `--readme`: määrab selgelt Docker Hubi hoiu lühikirjelduse lehe uuendamiseks kasutatava dokumendi asukoha (vaikimisi eelistatakse levitushoiu juurdokumenti; piiri ületamisel tagastatakse sisseehitatud puhtalt ingliskeelne lähtedokument)
- `--readme-only`: sünkroonib ja uuendab ainult Docker Hubi hoiu lühikirjelduse lehte, jättes kompilamise ja pildi tõukamise vahele
- `--no-readme`: jätab pärast pildi tõukamist Docker Hubi hoiu lühikirjelduse lehe sünkroonimata
- `--dry-run`: kuvab ainult analüüsitulemused ja käskude plaani, algatamata tegelikku kompilamist ega pildi tõukamist

### Sõltumatu lähtekoodi mitmeetapiline ehitus

Jooksuv integratsiooni keskkonnas, kus eelinstallitud ristkompilaator puudub, saab pealkoodi tööruumi juurkataloogis standardse mitmeetapilise kirjeldusfaili käivitamisel pakendamise ja tõukamise lõpule viia:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
