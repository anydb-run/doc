# Avakirina wêneya konteynerê AnyDB û weşandina wê li ser tora giştî

Pênaseyên wêneyên konteynerê yên pir-arkîtekturnî ji bo AnyDB, mîhengên xizmetên bingehîn û amûrên kompîlasyon û şandina xweber peyda dike.

Wêne li ser bingeheke demjimêrî ya dînamîk a herî sade hatiye avakirin; di kêmkirina qebareyê de jî, kapasîteya barkirina modûlên berfirehker ên derveyî diparêze. Piştî vekirinê dikare rasterast bi komên depokirina mifte-nirxê belavbûyî re têkiliyê dayne û xizmetên bi protokola lihevhatî peyda bike.

## Ravekirina pênînan

- `.dockerignore`: Lîsteya spî ya konteksta avakirinê; tenê berhemên kompîlasyona çaprazî û peldanka mîhengên standard derbas dike.
- `Dockerfile`: Pênaseya wêneya runtime-a sivik ji bo pakêkirina hilberên pir-arkîtekturekî
- `Dockerfile.source`: Pênaseya avakirina çavkanî ya pîşeyên pir-gavê ya serbixwe ji bo hawirdorên bê komîlasyona xweza
- `dist.js`: Skîpta bingehî ya Bun ji bo kompîlasyona pir-arkîtekturnî, şandina depoya giştî û hevdemkirina rûpela danasînê.
- `conf/anydb.nt`: Şablona mîhengên standard ên aliyê serverê ku di wêneyê de tê pakêtkirin.

## Destpêkirina bilez a komeleya konteyneran

Depoya belavkirinê ji bo avakirin û weşandina wêneyên PD û TiKV berpirsiyar e. Wêneyê AnyDB tenê beşa xwe ya serverê, beşa xwe ya clientê û mîhengên xweber dihewîne. Bi klonkirina depoya belavkirinê dikare komik were destpêkirin.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Destpêkirina komika nîşandanê ya herî sade (daneyan di ./data/pd û ./data/tikv de tên hilanîn)
./up.js

# An jî destpêkirina hawîrdoreke pêşxistinê ya yek-klikê ya li ser makîneya xwe, ku panelên pgAdmin û phpMyAdmin ên bê-şîfrê dihewîne (zimanê pergalê xweber tê adaptekirin)
./dev.js
```

Heke nikaribin bigihîjin GitHubê, dikarin bi navnîşana AtomGit klone bikin: `https://atomgit.com/anydb/docker.git`. Ji bo agahiyên zêdetir li ser peldank û vebijarkan, binêre [depoya bicihkirina konteyneran](https://github.com/anydb-run/docker).

## Hilbijartina wêneyê û stratejiya avakirinê

- Bingeha xebitandinê guhertoya bê-desthilat a [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) bi kar tîne; tenê kêmîn kîtabxaneyên demjimêrî û bawernameyan diparêze, şîrovekarên fermanan û rêvebirên pakêtan radibe, lê kapasîteya barkirina berfirehkerên derveyî diparêze.
- Di dema komîlasyonê de optimîzasyona girêdana tevahî, yekînya komîlasyonê ya yekane, stratejiya rawestandina rasterast a xatereyî û birrîna nîşanan têne çalak kirin, piştî çêkirina pelên çalakkirbar ên du-arkîtekturekî bi komîlasyona xweza li ser xweza, rasterast dikeve wêneya bingehîn
- Di aliyê bingeha fermanên prosesorê de, platformên desktop û serveryê piştgiriya komên fermanên AVX2 û AES dixwazin, platformên veavakirî û serverên tîrêjeya bilind jî piştgiriya komên fermanên şifrekevbûnê û vektoran dixwazin

## Kompîlasyon û belavkirina li ser tora giştî

### Şert û mercên hawirperê

- Rûniştina Bun a ji bo mebesta skripta belavkirinê
- Pêkhateya zincîra amrê ji bo versiyona destnîşankirî ya kompîlerê Rust ê şevê û komponentên çavkaniya karta xweber
- Zig û amûrê çêkirina piband ji bo kompîlasyona pirtî di navbera pîvanan de
- Hûrbûna motorê konteynerê ku di berê de peyva bûyara navçeya wêneyê giştî ya hedefkirî temam bibe

### Pêvajoya belavkirina bi teqezekê

Piştî ketina peldanka pakêtkirina wêneyê, dikarin li gorî hewcedariyê pêşdîtin, şandina fermî ya giştî, tenê nûvekirina rûpela danasînê an jî piştrastkirina herêmî ya yek-arkîtekturnî pêk bînin:

```bash
cd anydb/docker/anydb

# Pêşbîn a konteksta nasbûyî, navê qereya, hejmara wersiyona û rêzika emirên ji bo mebestê
./dist.js --dry-run

# Berhemên kompîlasyona çaprazî yên du-arkîtekturnî çêkin, wêneyek bi lîsteya tevlihev ava bikin, wê bişînin depoya giştî û rûpela danasînê ya Îngilîzî hevdem bikin
./dist.js

# Tenê rûpela danasînê ya Îngilîzî ya depoyê bişînin Docker Hub; kompîlasyon û şandina wêneyê nekevin
./dist.js --readme-only

# Tenê li herêmê wêneya pîvana heyî ji bo piştrastkirinê bide, li ser tora giştî ve neke
./dist.js --no-push --platforms linux/arm64
```

Şiroveya vebijarkên skriptên gelemperî:

- `--image`: Navê qereya wêneya hedefkirî biguherîne, dema nehatibê dane, guherbarê hawirperê an qereya bingehîn a hevkêşeya nûkirî bigire
- `--tag`: Etîketa wêneya belavkirinê zêde bike, bi bingehîn etîketa wersiyona, etîketa wersiyonê bi kurtasiya bişîlêkirinê û etîketa nû ya bingehînê bi hev re belav bike
- `--platforms`: Lîsteya pîvanên çêkirina hedefkirî biguherîne, bi bingehîn pîvanên processorên computerên kesane û hostên meynê yên gelemperî vedigire
- `--glibc`: Dawîya nîşana versiyona kêm a li hevhatina karta bingehîn a hedefkirî biguherîne
- `--context`: Navê konteksta motorê konteynerê bi awayekî zelal nîşan bike, dema nehatibê dane, bi xweber goşe bi goşe nodeyên serbilind bibîne
- `--builder`: Navê nûmûneya amûrê çêkirina pirtîya pîvane biguherîne
- `--skip-build`: Gava çêkirina kompîlerê derbas bide, bi rasterast hilberînên belavkirinê yên di pirtoka herêmî de hebe bikarîne û ji nû ve pîvake
- `--no-push`: Kariya veguherîna li ser tora giştî bigire, dema tenê yek pîvan çêkirin be, rasterast di karta wêneya herêmî de deyne
- `--readme`: Rêya belgeya ku dê ji bo nûvekirina rûpela danasînê ya depoya Docker Hub were bikaranîn bi awayekî eşkere diyar dike (bi standard, belgeya kokê ya depoya bicihkirinê tê tercîhkirin; dema ku sînor derbas bibe, vegere belgeya çavkaniyê ya hundirîn a tenê bi Îngilîzî).
- `--readme-only`: Tenê rûpela danasînê ya depoya Docker Hub hevdem û nûve bike; kompîlasyon û şandina wêneyê derbas bike.
- `--no-readme`: Piştî şandina wêneyê, hevdemkirina rûpela danasînê ya depoya Docker Hub derbas bike.
- `--dry-run`: Tenê encama analîzê û plana emirê çap bike, kompîlasyona rastîn an veguherîna wêneyê mebesta neke

### Çêkirina pir-pêla çavkaniya serbixwe

Di jîngehên yekparekirinê yên bê kompîlatorên çaprazî yên pêş-avkirî de, dikarin di peldanka kokê ya cihê xebata kodê de dosyeya standard a pênaseya gelek-qonaxan bixebitînin da ku pakêtkirin û şandinê temam bikin:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
