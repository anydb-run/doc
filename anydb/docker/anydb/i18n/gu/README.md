# AnyDB કન્ટેનર ઇમેજનું નિર્માણ અને જાહેર નેટવર્ક પર પ્રકાશન

AnyDB માટે બહુ-આર્કિટેક્ચર કન્ટેનર ઇમેજ વ્યાખ્યાઓ, મૂળભૂત સેવા કૉન્ફિગરેશન અને સ્વચાલિત કમ્પાઇલ-પુશ ટૂલ્સ પૂરા પાડે છે.

ઇમેજ અત્યંત સરળ ડાયનેમિક રનટાઇમ આધાર પર પેકેજ કરવામાં આવી છે; કદમાં ઘટાડો કરવાની સાથે બાહ્ય એક્સ્ટેન્શન મોડ્યુલ ડાયનેમિક રીતે લોડ કરવાની ક્ષમતા પણ જાળવી રાખે છે. તૈયાર થતાં જ વિતરિત કી-વેલ્યુ સ્ટોરેજ ક્લસ્ટર સાથે જોડાઈ સુસંગત પ્રોટોકોલ સેવાઓ પૂરી પાડે છે.

## Directory વર્ણન

- `.dockerignore` : બિલ્ડ કન્ટેક્સ્ટ વ્હાઇટલિસ્ટ, માત્ર ક્રોસ-કમ્પાઇલ કરેલા આઉટપુટ અને ડિફૉલ્ટ કૉન્ફિગરેશન ડિરેક્ટરીને જ અનુમતિ આપે છે
- `Dockerfile` : cross-architecture artifacts packaging માટેના lightweight runtime image ની definition
- `Dockerfile.source` : cross-compilation environment વગરના standalone multi-stage source code build ની definition
- `dist.js` : Bun પર આધારિત ક્રોસ-આર્કિટેક્ચર કમ્પાઇલેશન, જાહેર રિપોઝિટરીમાં પુશ અને સંક્ષિપ્ત વિવરણ પૃષ્ઠ સિંકિંગ સ્ક્રિપ્ટ
- `conf/anydb.nt` : ઇમેજમાં પેક કરવામાં આવતું ડિફૉલ્ટ સર્વર-સાઇડ કૉન્ફિગરેશન ટેમ્પ્લેટ

## કન્ટેનર ક્લસ્ટર ઝડપથી શરૂ કરો

રોજિંદા અનુભવ, ડેમો ઑર્કેસ્ટ્રેશન અને મેનેજમેન્ટ કન્સોલ સહિતનું સ્થાનિક વન-ક્લિક ડેવલપમેન્ટ એન્વાયર્નમેન્ટ અલગ સબ-રિપોઝિટરીમાં વિભાજિત કરવામાં આવ્યું છે. શરૂ કરવા માટે સીધું આ ડિપ્લોયમેન્ટ રિપોઝિટરી ક્લોન કરો:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# હળવું ડેમો ક્લસ્ટર શરૂ કરો (સ્વચાલિત રીતે ./data/pd અને ./data/tikv માઉન્ટ કરે છે)
mkdir -p data/pd data/tikv
docker compose up -d

# અથવા અંતર્નિહિત કન્સોલ સહિતનું સંપૂર્ણ સ્થાનિક એન્વાયર્નમેન્ટ શરૂ કરવા માટે વન-ક્લિક ડેવલપમેન્ટ-ડીબગિંગ સ્ક્રિપ્ટનો ઉપયોગ કરો
cd dev && ./up.js
```

GitHub સુલભ ન હોય ત્યારે AtomGit એડ્રેસથી ક્લોન કરી શકાય છે: `https://atomgit.com/anydb/docker.git`. વધુ ડિરેક્ટરી અને વિકલ્પોની માહિતી માટે [કન્ટેનર ડિપ્લોયમેન્ટ રિપોઝિટરી](https://github.com/anydb-run/docker) જુઓ.

## Image selection અને build strategy

- રનટાઇમ આધાર તરીકે [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless)નું નોન-પ્રિવિલેજ્ડ વેરિઅન્ટ ઉપયોગમાં લેવાય છે, જેમાં માત્ર લઘુત્તમ રનટાઇમ ડાયનેમિક લાઇબ્રેરીઓ અને સર્ટિફિકેટ્સ જ રાખવામાં આવ્યા છે; કમાન્ડ ઇન્ટરપ્રિટર અને પેકેજ મેનેજર દૂર કરવામાં આવ્યા છે, જોકે બાહ્ય એક્સ્ટેન્શન ડાયનેમિક રીતે લોડ કરવાની ક્ષમતા જાળવી રાખવામાં આવી છે
- Compilation દરમિયાન full link-time optimization, single compilation unit, direct abort exception strategy અને symbol stripping activate કરવામાં આવે છે; host પર cross-compilation થઈ dual-architecture binaries બન્યા પછી તેને સીધી base image માં load કરવામાં આવે છે
- Processor instruction baseline ની બાબતે, desktop અને server platforms માટે AVX2 અને AES instruction sets નો સમર્થન ફરજિયાત છે, embedded અને high-density server platforms માટે extended crypto અને vector instruction sets નો સમર્થન ફરજિયાત છે

## Compile કરો અને public પર publish કરો

### Environment requirements

- Publish script ચલાવવા માટે જરૂરી Bun runtime
- Toolchain માં specified version ના nightly Rust compiler અને standard library source components configure કરવામાં આવ્યા છે
- Cross-architecture compilation માટે Zig અને wrapper builder નો ઉપયોગ
- Target public image repository ની authentication login પહેલેથી complete કરેલ container engine environment

### એક-ક્લિક પબ્લિશિંગ પ્રક્રિયા

ઇમેજ પેકેજિંગ ડિરેક્ટરીમાં પ્રવેશ્યા પછી, જરૂરિયાત મુજબ પ્રીવ્યૂ, સત્તાવાર જાહેર રિપોઝિટરીમાં પુશ, માત્ર સંક્ષિપ્ત વિવરણ પૃષ્ઠ અપડેટ અથવા સ્થાનિક એકલ-આર્કિટેક્ચર સત્યાપન કરી શકાય છે:

```bash
cd anydb/docker/anydb

# Identify થયેલ context, repository name, version number અને execute થવાના command sequence ની preview
./dist.js --dry-run

# બે આર્કિટેક્ચર માટે ક્રોસ-કમ્પાઇલ કરેલા આઉટપુટ તૈયાર કરો, હાઇબ્રિડ મેનિફેસ્ટ ઇમેજ બનાવો, જાહેર રિપોઝિટરીમાં પુશ કરો અને અંગ્રેજી સંક્ષિપ્ત વિવરણ પૃષ્ઠ સિંક કરો
./dist.js

# માત્ર રિપોઝિટરીનું અંગ્રેજી સંક્ષિપ્ત વિવરણ પૃષ્ઠ Docker Hub પર સિંક કરો; ઇમેજ કમ્પાઇલેશન અને પુશ શરૂ ન કરો
./dist.js --readme-only

# ફક્ત local માં current architecture ની image build કરી validation માટે વપરો, public પર push ન કરો
./dist.js --no-push --platforms linux/arm64
```

Common script options નું વર્ણન:

- `--image` : target image repository ના name ને override કરે છે; pass ન થાય ત્યારે environment variable અથવા currently logged-in account ની default repository પહેલાં read થાય છે
- `--tag` : specified publishing માટે image tag add કરે છે; default માં version tag, version + commit summary tag અને latest tag એકસાથે publish થાય છે
- `--platforms` : target build platforms ની list ને override કરે છે; default માં common PC અને cloud host ના processor architectures સામેલ છે
- `--glibc` : target base library ની minimum compatibility version suffix override કરે છે
- `--context` : container engine context ના name ને explicitly specify કરે છે; pass ન થાય ત્યારે live nodes ને automatically sequential probe કરે છે
- `--builder` : multi-architecture builder ના instance name override કરે છે
- `--skip-build` : compiler build step ને skip કરે છે, local target directory માં already existing release artifacts ને reuse કરી ફરીથી package કરે છે
- `--no-push` : public push action ને disable કરે છે; single-platform build માં direct local image repository માં load કરે છે
- `--readme` : Docker Hub રિપોઝિટરીના સંક્ષિપ્ત વિવરણ પૃષ્ઠને અપડેટ કરવા માટે ઉપયોગમાં લેવાના દસ્તાવેજનો પાથ સ્પષ્ટપણે નિર્દિષ્ટ કરો (ડિફૉલ્ટ રીતે ડિપ્લોયમેન્ટ રિપોઝિટરીના રૂટ દસ્તાવેજને પ્રાથમિકતા આપવામાં આવે છે; સમયસીમા પૂરી થાય તો અંતર્નિહિત સંપૂર્ણ અંગ્રેજી સ્રોત દસ્તાવેજ પર પાછા ફરે છે)
- `--readme-only` : માત્ર Docker Hub રિપોઝિટરીનું સંક્ષિપ્ત વિવરણ પૃષ્ઠ સિંક અને અપડેટ કરો; કમ્પાઇલેશન અને ઇમેજ પુશ છોડી દો
- `--no-readme` : ઇમેજ પુશ કર્યા પછી Docker Hub રિપોઝિટરીના સંક્ષિપ્ત વિવરણ પૃષ્ઠનું સિંકિંગ છોડી દો
- `--dry-run` : ફક્ત parse results અને command plan print કરે છે, actual compilation અથવા image push trigger ન થાય

### સ્વતંત્ર સોર્સ કોડ મલ્ટી-પગલું બિલ્ડ

ક્રોસ-કમ્પાઇલર પહેલેથી ઇન્સ્ટોલ કરેલા ન હોય તેવા સતત ઇન્ટિગ્રેશન એન્વાયર્નમેન્ટમાં, મુખ્ય કોડ વર્કસ્પેસના રૂટ ડિરેક્ટરીમાં સ્ટાન્ડર્ડ મલ્ટિ-સ્ટેજ ડિસ્ક્રિપ્શન ફાઇલ ચલાવીને પેકેજિંગ અને પુશ પૂર્ણ કરી શકાય છે:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
