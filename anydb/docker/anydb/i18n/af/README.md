# Die bou en openbare netwerkpublisering van AnyDB-kontainerbeelde

Bied multiargitektuur-kontainerbeelddefinisië, basiese dienskonfigurasies en outomatiese vertaal- en stoothulpmiddels vir AnyDB.

Die beeld is om ’n uiterst minimale dinamiese tydraamwerkbasis ingepak. Dit verminder die omvang terwyl die vermoë om eksterne uitbreidingsmodules dinamies te laai behoue word, en kan dadelik aan ’n verspreide sleutel-waardebergingkluster gekoppel word om versoenbare protokoeldienste te bied.

## Gidsverklaring

- `.dockerignore`: ’n Whitelist vir die boukonteks wat slegs gekruis-vertaalde uitvoerprodukte en die verstekkonfigurasiekatalogus toelaat
- `Dockerfile`: ligte runtime-beelddefinisie vir kruis-arkitektuurprodukpakkete
- `Dockerfile.source`: onafhanklike multiduie bronkode-kompilieringdefinisie vir omgewings sonder kruiskompilering
- `dist.js`: ’n Bun-gebaseerde skrip vir multiargitektuur-vertaling, stooting na ’n openbare argief en sinchronisering van die oorsigblad
- `conf/anydb.nt`: Die verstekbedienerkonfigurasiesjabloon wat in die beeld ingepak word

## Vinnige opstart van ’n kontainerkluster

Die implementeeringsrepo is verantwoordelik vir die bou en bekendstelling van PD- en TiKV-beelde. Die AnyDB-beeld pak slegs sy eie bediener-, kliënt- en verstekkonfigurasies in. Kloon die implementeeringsrepo om die kluster te begin.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Begin die eenvoudigste demonstrasiekluster (data word in ./data/pd en ./data/tikv bewaar)
./up.js

# Of begin 'n plaaslike een-klik-ontwikkelingsomgewing met pgAdmin- en phpMyAdmin-konsoles sonder wagwoord (pas outomaties by die stelseltaal)
./dev.js
```

As GitHub nie toeganklik is nie, kan die AtomGit-adres gebruik word om te kloon: `https://atomgit.com/anydb/docker.git`. Vir meer inligting oor katalogusse en opsies, sien [Kontainerimplementeringsargief](https://github.com/anydb-run/docker).

## Beeldkeuse en boustrategie

- Die uitvoerbasis gebruik die nie-privilegieerde variant van [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless). Dit behou slegs die minimum dinamiese tydraamwerkbiblioteeke en sertifisate, verwyder die opdragvertaler en pakkethanteraar, en behou terselfdertyd die vermoë om eksterne uitbreidings dinamies te laai.
- Tydens kompilering word voltydse skakeltyd-optimalisering, enkele kompileringseenheid, direkte onderbrekingsstrategie en simboolafsnit aktief; die dubbel-arkitektuur uitvoerbare lêers wat op die hostmasien deur kruiskompilering geproduseer word, word direk in die basisbeeld gelaa
- Op prosessorinstruksie-baseline-vlak vereis desktop- en bedienerplatforms ondersteuning vir AVX2- en AES-instruksiegroepe, terwyl ingesluit en hoëdigte bedienerplatforms uitgebreide enkripsie- en vektorinstruksiegroepe vereis

## Kompilering en publikasie op die publieke netwerk

### Omgewingsvereistes

- Die Bun-runtime wat nodig is om die publikasieskryf te laat loop
- Die gereedskatketting-konfigurasie wat 'n gespesifieerde weergawe van die nagbou-Rust-kompilier en standaardbibliotek-bronkodekomponente instel
- Zig en die omskakelbouwer vir kru-argitektuur-kompilering
- 'n Konteinermoteer-omgewing waar die outentisering-inlogging by die teikenpublieke beelddepot reeds voltooi is

### Een-klik-publikasiestroom

Nadat jy die beeld se inpakkatalogus betree het, kan jy na gelang van die behoeftes ’n voorskou uitvoer, dit amptelik oor die openbare netwerk stoot, slegs die oorsigblad opdateer of plaaslike enkelargitektuurverifikasie uitvoer:

```bash
cd anydb/docker/anydb

# Voorskou die herkende konteks, depotnaam, weergaenummer en die op te uitvoer opdragreeks
./dist.js --dry-run

# Vertaal gekruis na twee argitektuurprodukte, skep ’n gemengde manifestbeeld, stoot dit na die openbare argief en sinchroniseer die Engelse oorsigblad
./dist.js

# Sinchroniseer slegs die Engelse oorsigblad van die argief na Docker Hub, sonder om beeldvertaling en -stoting te aktiveer
./dist.js --readme-only

# Bou slegs die huidige argitektuurbeeld plaaslik vir verifikasie, stoot nie na die publieke netwerk nie
./dist.js --no-push --platforms linux/arm64
```

Verduidelikings van algemene skryfopsies:

- `--image`: Oorsteek die teikenbeelddepotnaam; indien nie oorgedra word nie, word die omgewingsveranderlike of die tipes depot van die tans aangemelde rekening gelees
- `--tag`: Voeg die gespesifieerde publikasiebeeldetiket by; as geen opgegee word nie, word die weergave-etiket, die weergawe-plussamentvatting-etiket en die tipes nuutste etiket gelyktydig gepubliseer
- `--platforms`: Oorsteek die teikenboulplatformlys; tipes dek algemene persoonlike rekenaars en wol-gasheer-prossessorargitekture
- `--glibc`: Oorsteek die teikenbasisbiblioteek se minimum-kompatibiliteitsweerga-suffiks
- `--context`: Wyses die konteinermoteer-kontekstnaam eksplisiet; indien nie oorgedra word nie, word aktiewe knoppes outomaties een vir een opgespoor
- `--builder`: Oorsteek die multi-argitektuur-bouwer-instantienaam
- `--skip-build`: Slaan die kompilierbou-stap oor en hergebruik direk die bestaande versie-artefakte in die plaaslike teikengids om te repak
- `--no-push`: Deaktiveer die publiek-netwerkstoot-aksie; by enkelplatformbou word die beeld direk in die plaaslike beeldmagasyn gelaai
- `--readme`: Spesifiseer eksplisiet die dokumentasiepad wat gebruik word om die Docker Hub-argiefoorsigblad op te dateer (verstek gebruik eers die dokumentasie in die implementeringsargief se wortel; wanneer die beperking oorskry word, val dit terug op die ingeboude Engelse brondokumentasie)
- `--readme-only`: Sinchroniseer en werk slegs die Docker Hub-argiefoorsigblad by, en slaan vertaling en beeldstoting oor
- `--no-readme`: Slaan die sinchronisering van die Docker Hub-argiefoorsigblad oor nadat die beeld gestoot is
- `--dry-run`: Druk slegs die ontbindingsresultate en opdragplan, aktiveer geen werklike kompiling of beeldstoot nie

### Onafhanklike bronkode-meestapsbou

In ’n deurlopende-integrasieomgewing sonder vooraf geïnstalleerde kruisvertalers, kan die standaard multi-fase-beskryfingslêer in die wortel van die hoofkode-werkruimte uitgevoer word om die inpakking en stoting te voltooi:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
