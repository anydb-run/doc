# Smíði og almenningarbirting AnyDB-ílataímynda

Veitir skilgreiningar á margs konar arkitektúru ílataímynda fyrir AnyDB, uppsetningu grunnþjónustu og verkfæri fyrir sjálfvirka smíði og sendingu.

Ímyndin byggist á einföldu grunni með kvikri keyrslu. Hún minnkar stærðina en varðveitir samt getuna til að hlaða ytri viðbótareiningum kviklega. Hún er tilbúin til að tengjast dreifðum lykil-gildi-geymsluþrjóti og veita þjónustu með samhæfðum samskiptareglum um leið og hún er tekin í notkun.

## Mappaskilgreining

- `.dockerignore`: Leyfislisti fyrir smíðarýmið; aðeins niðurstöður þverþýðingar og sjálfgefna uppsetningarmöppurnar eru leyfðar
- `Dockerfile`: Létt keyrslutíma-myndskilgreining fyrir fjölarkitektúrframleiðslupakka
- `Dockerfile.source`: Sjálfstæð fjölþrautarafróðuruppbyggingarskilgreining fyrir umhverfi án kryssþýðingar
- `dist.js`: Skrift fyrir Bun sem sér um þverarkitektúrþýðingu, sendingu til almenningarvöruhúss og samstillingu kynningarsíðunnar
- `conf/anydb.nt`: Sjálfgefinn stillingarsniðmát fyrir þjóninn sem er pakkað inn í ímyndina

## Fljótleg ræsing á ílátahópi

Dagleg notkun, sýningaruppsetning og einföld staðbundin þróunarumhverfi með stjórnunartöflu hafa verið skipt yfir í aðskild undirvörslu. Klónið einfaldlega þetta uppsetningarvörslu til að ræsa hana:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Ræsið létt sýningarhóp (./data/pd og ./data/tikv eru fest sjálfkrafa)
mkdir -p data/pd data/tikv
docker compose up -d

# Eða notið einn klíkju-þróunar- og villuleitarskriftu til að ræsa fullt staðbundið umhverfi með innbyggðri stjórnunartöflu
cd dev && ./up.js
```

Ef ekki er hægt að nálgast GitHub má klóna með AtomGit-adressunni: `https://atomgit.com/anydb/docker.git`. Frekari upplýsingar um möppur og valkosti má finna í [ílátuppsetningarvörslunni](https://github.com/anydb-run/docker).

## Myndval og byggjastrategia

- Keyrslugrunnurinn notar óheimilda útgáfu af [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless). Aðeins minnstu kviku keyrslubókasöfnin og vottorðin eru varðveitt; skipulýsirinn og pakkastýringin eru fjarlægðar, en getan til að hlaða ytri viðbótareiningum kviklega er samt varðveitt
- Í þýðingartíma er alþrengd tengioptímerun, ein þýðingarútfærsla, bein afbrotspolítík og táknaskurð virkt. Eftir kryssþýðingu á gærvertjónustunni eru tvennir arkitektúrtímakeyrslufærslur beint settar í grundvallsmyndina
- Í vísunum til viðvörunartáknasöfnunar er krafist AVX2- og AES-táknasöfnunum fyrir borð- og þjónustuvélarsvæðin, en stækkuð einkryptunar- og vigursamantakstáknasöfnun fyrir innfelld og þéttbýðandi þjónustuvélarsvæði

## Iðna og birta almennt

### Umhverfiskröfur

- Bun-vinnumátturinn sem nauðsynlegur er til að keyra birtingarskrána
- Tólreifyrið skilgreinir völdu nóttargögn Rust-iðnan og staðalaðalvinnukerfið
- Zig og umvaf-iðnanurinn fyrir tvíflótt
- Container-vélumáttur með fyrirfram gerðri auðkenni á aðalgagnaböku

### Ein-skrá birtingarleið

Eftir að hafa farið inn í möppu ímyndarpökkunarinnar má, eftir þörfum, keyra forskoðun, formlega sendingu til almenningarvöruhúss, uppfæra aðeins kynningarsíðuna eða framkvæma staðbundna athugun fyrir eina arkitektúr:

```bash
cd anydb/docker/anydb

# Undirbúningsathugun á óttunum, vörunafni, útgáfunúmeri og skipanirnar sem á að keyra
./dist.js --dry-run

# Þverþýðið niðurstöður fyrir tvo arkitektúra, búið til ímynd með blönduðum skráningarskrá, sendið hana til almenningarvöruhúss og samstillið ensku kynningarsíðuna
./dist.js

# Samstillið aðeins ensku kynningarsíðu vöruhússins við Docker Hub án þess að ræsa smíði eða sendingu ímynda
./dist.js --readme-only

# Smíða aðeins núverandi arkitektúr mynd staðbundið fyrir prófun, engin almennt birting
./dist.js --no-push --platforms linux/arm64
```

Almennt valmöguleikar:

- `--image`: Yfirskref aðalgagnaböku nafn; ef ekki skráð, lesa umhverfisfærslu eða sjálfgefnu vöru skráðingsins
- `--tag`: Bæta við valinn birting merkimiða; sjálfgefið birta útgáfa merkimiða, útgáfa + samkvæmdasamantekt merkimiða og sjálfgefan nýjusta merkimiða
- `--platforms`: Yfirskref markaðararkitektúra lista; sjálfgefið einkum almennt tölvu og skyverðarkitektúr
- `--glibc`: Yfirskref lágmarks samhæfð glibc útgáfa afturhluta
- `--context`: Skilgreina skýrt container-vél óttu nafn; ef ekki skráð, skoða sjálfkrafa lifandi hnúta einn og einn
- `--builder`: Yfirskref fjölarkitektúr iðnara nafn
- `--skip-build`: Skipta yfir iðna skref, nota beint staðbundnar útbúnar vörur fyrir endurpakka
- `--no-push`: Slökkva almennt birting; ein-arkitektúr smíð beint á inn í staðbundna myndarskrá
- `--readme`: Tilgreinir skýrt slóð að skjalinu sem á að uppfæra kynningarsíðu Docker Hub-vöruhússins (sjálfgefið er fyrst að nota skjalið í rót uppsetningarvörlunnar; ef það er of stórt er farið yfir í innbyggða, eingöngu enska upprunaskjalið)
- `--readme-only`: Samstillir og uppfærir aðeins kynningarsíðu Docker Hub-vöruhússins og sleppir smíði og sendingu ímynda
- `--no-readme`: Sleppir samstillingu kynningarsíðu Docker Hub-vöruhússins eftir að ímyndinni hefur verið sent
- `--dry-run`: Prenta aðeins greiningar niðurstöður og skipunaráætlu, ekkert raunverulegt iðna eða myndabirting

### Sjálfstæður fjölstuks upprunakóðaviðgerð

Í samfelldri samþættingarumhverfi þar sem engin þverþýðingarforrit eru fyrirfram uppsett má keyra staðlaða lýsingu fyrir fleiri stig í rót aðalkóðavinnusvæðisins til að ljúka pökkun og sendingu:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
