# Gildarúmasetningar og myndútgáfa AnyDB

Veitir fjölarkitektúrsgildarúmamyndir fyrir AnyDB, staðbundinn sýnishagnýtingarútur og alnetsútgáfuverkfæri.

Myndin byggist á lágmarksdýnamískri keyrslutíma-þjöfnun, jafnvægið þétt rúmmál við ytri útþenslugettu. Tilbúin án frekari uppsetningar til að tengjast TiKV klústra og nýta PostgreSQL-, MariaDB- og Valkey-staðlaþjónustu.

## Mappaskilgreining

- `.dockerignore`: Hlýstafall fyrir byggjarástand, opnar aðeins fyrir byggjarafvörur og sjálfgefnar stillingarmappur
- `.env`: Sjálfgefnar myndmerki og gærvertjónusturammi umhverfissnið fyrir sýnishagnýtingarskipulag
- `Dockerfile`: Létt keyrslutíma-myndskilgreining fyrir fjölarkitektúrframleiðslupakka
- `Dockerfile.source`: Sjálfstæð fjölþrautarafróðuruppbyggingarskilgreining fyrir umhverfi án kryssþýðingar
- `dist.js`: Fjölarkitektúrþýðingar- og alnetsvélhúsgjafskiptiskrá fyrir Bun
- `docker-compose.yml`: Einn knattasýnishagnýtingarútur, með greinilegra varahlutdeiling á viðvarandi gögnamappa
- `conf/anydb.nt`: Aðalþjónustustillingarsnið innan gildarúms, sjálfgefið tengist PD knotti í sömu neti
- `conf/pd.toml`: Einn knattarPD þjónustustilling
- `conf/tikv.toml`: TiKV gagnauppgeislun með annarri kynslóðar inngöngum og TTL virkt

## Myndval og byggjastrategia

- Keyrslutíma-Grundurinn notar óvaldalauka útgáfu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), með aðeins lágmarksdýnamískum tölum og vottum, án skiputúlkunar og pakkastýringar, minnkar rúmmál en geymir getu dýnamískrar innlesningar ytri PostgreSQL-utstækta
- Í þýðingartíma er alþrengd tengioptímerun, ein þýðingarútfærsla, bein afbrotspolítík og táknaskurð virkt. Eftir kryssþýðingu á gærvertjónustunni eru tvennir arkitektúrtímakeyrslufærslur beint settar í grundvallsmyndina
- Í vísunum til viðvörunartáknasöfnunar er krafist AVX2- og AES-táknasöfnunum fyrir borð- og þjónustuvélarsvæðin, en stækkuð einkryptunar- og vigursamantakstáknasöfnun fyrir innfelld og þéttbýðandi þjónustuvélarsvæði

## Ræsa sýnishagnýtingarútar

Nefndur upp skipulag mynda samstundis gögnaskipulagnokk, dreifinn lykil-gildisgagnastöð og aðalþjónustu, og bindur varahlutdeiling á viðvarandi gögnamappa beint í gærvertjónustustöðvarmappa, til að auðveldast skynjun á diskaskriftum og varðveita stöðu eftir endurgerð gildarúms.

1. Búa til viðvarandi varahlutdeilingarmappa fyrir gærvertjónustu og ræsa útvarp í bakgrunni:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Varahlutdeilingarvarp milli gærvertjónustu og gildarúms er eftirfarandi:

- `./data/pd` er bundin við skipulagnokk `/pd-data`, til varandi geymslu klústarskila og tímastimpladagsetningarskila
- `./data/tikv` er bundin við gagnauppgeislunarstak `/tikv-data`, til varandi geymslu grundvallarlykil-gilda- og skráa

3. Athuga heilsu klústars og innbyggða skynja:

```bash
# Athuga keyrslu og heilsuskra gildarúms
docker compose ps

# Keyra innbyggða sjúktækni, staðfesta tengingu gögnaskipulagnokks, gagnauppgeislunar- og staðlaorðabókar
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Áganga stýrikerfis- og lifandi-skynja
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Tengjast staðlaþjónusturammi til lesa- og skrifaupplifaðis:

```bash
# Tengjast PostgreSQL-staðlaorðabók
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Tengjast MaríaDB gátt
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Tengjast Valkey gátt
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Skoðaðu varanlegan skráasvæð, stöðvaðu og endurræstu gögnin:

```bash
# Athugaðu varanleg gögn í gærveitinn afmáls möppunni
ls -lh data/tikv data/pd

# Stöðvaðu og afmölðu container-ið aðeins, varðveittu gærveita diskskrána fyrir næstu endurgerð
docker compose down

# Hreinsaðu staðbundna gögnamöppuna þegar ný hópfrumvirkun er nauðsynleg
rm -rf data/pd data/tikv
```

Ef gærveitan notar óháðan, nafngreiddan þjónustuhátt, bættu við `--context` eða skráðu viðeigandi umhverfisfærslu áður en safnaður skipan er keyrkt.

## Iðna og birta almennt

### Umhverfiskröfur

- Bun-vinnumátturinn sem nauðsynlegur er til að keyra birtingarskrána
- Tólreifyrið skilgreinir völdu nóttargögn Rust-iðnan og staðalaðalvinnukerfið
- Zig og umvaf-iðnanurinn fyrir tvíflótt
- Container-vélumáttur með fyrirfram gerðri auðkenni á aðalgagnaböku

### Ein-skrá birtingarleið

Eftir að komið er inn í container-möppuna, er hægt að keyra undirbúning, almennt birting eða staðbundna einn-arkitektúr prófun:

```bash
cd anydb/docker/anydb

# Undirbúningsathugun á óttunum, vörunafni, útgáfunúmeri og skipanirnar sem á að keyra
./dist.js --dry-run

# Tvíflótt tvíarkitektúr vörur, útbúa fleiri mynd og birta á almennt vöru
./dist.js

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
- `--dry-run`: Prenta aðeins greiningar niðurstöður og skipunaráætlu, ekkert raunverulegt iðna eða myndabirting

### Sjálfstæður fjölstuks upprunakóðaviðgerð

Í CI-umhverfi án fyrirfram setti tvíflótti, keyra stórs fjölstoko lýsif í staðarskrótt og klára pakka og birting:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
