# Byggning och offentlig publicering av AnyDB-containerimages

Tillhandahåller containerimage-definitioner med flera arkitekturer för AnyDB, konfigurationer av grundläggande tjänster samt verktyg för automatiserad kompilering och pushning.

Imagefilen är baserad på ett minimalistiskt dynamiskt runtime-basystem som minskar storleken samtidigt som förmågan att dynamiskt ladda externa tilläggsmoduler bibehålls; den kan direkt anslutas till distribuerade nyckel-värde-lagringskluster och tillhandahålla protokollkompatibla tjänster.

## Katalogbeskrivning

- `.dockerignore`: Vitlista för byggkontexten som endast tillåter korskompilerade artefakter och standardkonfigurationskataloger
- `Dockerfile`: Lättviktig runtimebilddefinition för paketning av multiarkitekturartefakter
- `Dockerfile.source`: Fristående flerstegskällkodsbyggnadsdefinition för miljöer utan korskompilerare
- `dist.js`: Skript baserat på Bun för arkitekturoberoende kompilering, pushning till offentliga registri och synkronisering av introduktionssidan
- `conf/anydb.nt`: Standardmall för serverkonfiguration som paketeras in i imagefilen

## Snabbstart av containerkluster

Miljöer för daglig användning, demonstrationsorkestrering samt enlo-klicks-utvecklingsmiljöer med administrativ konsol har separerats till ett eget delarkiv. Klona direkt detta driftsättningsarkiv för att starta:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Starta ett lättviktsdemonstrationskluster (monterar automatiskt ./data/pd och ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Eller använd skriptet för enlo-klicks-utveckling och felsökning för att starta en komplett lokal miljö med inbyggd kontrollpanel
cd dev && ./up.js
```

Om GitHub inte är tillgängligt kan du istället klona via AtomGit-adressen: `https://atomgit.com/anydb/docker.git`. Se [containerdriftsättningsarkivet](https://github.com/anydb-run/docker) för mer information om kataloger och alternativ.

## Bildval och byggstrategi

- Runtime-basen använder den icke-privilegierade varianten [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), som endast behåller de minsta dynamiska runtime-biblioteken och certifikaten, tar bort kommandotolk och pakethanterare, men bibehåller förmågan att dynamiskt ladda externa tillägg
- Vid kompiletiden aktiveras fullständig länketidsoptimering, en kompilerenhet, direktavbrytande undantagsstrategi och symbolbeskärning; efter korskompilening på värdmaskinen för att producera dual-arkitektur-exekverbart installeras det direkt i basbilden
- När det gäller processorinstruktionsbaslinjer kräver skrivbords- och serverplattformar stöd för AVX2- och AES-instruktionsuppsättningar, medan inbäddade och högdensitets serverplattformar kräver stöd för utökade krypterings- och vektorinstruktionsuppsättningar

## Kompilering och publicering till publika nätverk

### Miljökrav

- Bun-runtime som krävs för att köra publiceringsskriptet
- Verktygskedjan är konfigurerad med angiven version av nattbygg Rust-kompilerare samt standardkällkodskomponenter
- Zig och wrap-byggare för multiarkitekturkorskompilening
- Containermotorsmiljö där autentisering mot måltjänstens publika bildrepo redan har genomförts

### Enklickspublikationsflöde

När du har gått in i imagefilens paketeringskatalog kan du vid behov utföra förhandsgranskning, officiell pushning till offentliga registri, endast uppdatera introduktionssidan eller utföra en lokal validering för en enskild arkitektur:

```bash
cd anydb/docker/anydb

# Förhandsgranska identifierade sammanhang, reponamn, versionsnummer och kommandosekvens att exekvera
./dist.js --dry-run

# Korskompilera artefakter för två arkitekturer, skapa en image med blandad manifestlista, pusha till offentliga registri och synkronisera den engelska introduktionssidan
./dist.js

# Synkronisera endast den engelska introduktionssidan till Docker Hub utan att trigga kompilering eller pushning av imagefilen
./dist.js --readme-only

# Bygg endast lokal enarkitekturbild för validering, utan push till publika nätverk
./dist.js --no-push --platforms linux/arm64
```

Vanliga skriptalternativ förklaras nedan:

- `--image`: Åsidosätt målbildsrepot; läser annars först miljövariabeln eller inloggade kontots standardrepo
- `--tag`: Lägg till angiven publiceringsbildetikett; standard publicerar versions etikett, versions med commitsammanfattningetikett samt standard senaste etikett
- `--platforms`: Åsidosätt målbiggplattformslistan; standarden omfattar vanliga persondator- och cloudserverprocessorkretsarkitekturer
- `--glibc`: Åsidosätt minimalkompatibel glibc-versionssuffix för målet
- `--context`: Specificera explicit containermotorsammanhangsnamn; detekterar annars automatiskt levande noder
- `--builder`: Åsidosätt multiarkitekturbyggarns instansnamn
- `--skip-build`: Hoppa över kompilersteget och återanvänd befintliga distributionsartefakter i lokal målkatalog för omnypacketering
- `--no-push`: Avaktivera publik push; enplattforms byggnad installeras direkt i lokal bildbibliotek
- `--readme`: Ange explicit sökvägen till dokumentationen som ska användas för att uppdatera Docker Hub-arkivets introduktionssida (som standard prioriteras dokumentationen i driftsättningsarkivets rotkatalog, men om storleksgränsen överskrids återgår systemet till den inbyggda enbart engelska källdokumentationen)
- `--readme-only`: Synkronisera och uppdatera endast Docker Hub-arkivets introduktionssida, utan att kompilera eller pusha imagefilen
- `--no-readme`: Hoppa över synkroniseringen av Docker Hub-arkivets introduktionssida efter att imagefilen har pushats
- `--dry-run`: Visa endast tolkningsresultat och kommandoplan, utan att utlösa faktisk kompilering eller bildpush

### Fristående flerstegskällkodsbyggnad

I en CI-miljö utan förinstallerade korskompilatorer kan du köra standardbeskrivningsfilen för flera steg i rotkatalogen för huvudkodbasen för att slutföra paketering och pushning:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
