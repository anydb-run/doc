# Danîna konteynerî ya AnyDB û belavkirina wêneyan

Wêneyên konteynerê yên pir-arkîtekturekî ji bo AnyDB, kûlusterên orkestrasyona nîşanderê yên herêmî û amûrên belavkirina ser torê giştî pêşkêş dike.

Wêne li ser pakêkirina runtime-dînamîk a herî biçûk hatî avakirin, hem qebareya teng û hem jî karûbaza firehbûna derve diparêze, ji destpêkê ve bi kûlusterê TiKV ve girêdayî ye ji bo tecrûbeya xizmetkarên protokolên PostgreSQL, MariaDB û Valkey.

## Ravekirina pênînan

- `.dockerignore`: Lîsteya spendokê ya konteksta avakirinê, tenê hilberên komîlasyonê û pênîna konfigurasyona bingehîn derbas dike
- `.env`: Guherbarên hawirdorê yên nîşankirina wêneyê bingehîn û portên nîşankirî yên xweza ji bo orkestrasyona nîşanderê
- `Dockerfile`: Pênaseya wêneya runtime-a sivik ji bo pakêkirina hilberên pir-arkîtekturekî
- `Dockerfile.source`: Pênaseya avakirina çavkanî ya pîşeyên pir-gavê ya serbixwe ji bo hawirdorên bê komîlasyona xweza
- `dist.js`: Skripta komîlasyona pir-arkîtekturekî û bişandina depoya torê giştî li ser Bun
- `docker-compose.yml`: Doseka orkestrasyona kûlusterê nîşanderê yek-nodê, pênîna daneyên domdar bi awayekî rast ve girêdayî ye
- `conf/anydb.nt`: Şablona konfigurasyona xizmetkarê sereke di nav konteynerê de, bingehîn bi noda PD ya di heman torê de girêdayî ye
- `conf/pd.toml`: Konfigurasyona xizmetkarê PD yek-kopyayî
- `conf/tikv.toml`: Konfigurasyona emrarê ya TiKV bi navbera nifşa duyemîn û TTL ve vekirî

## Hilbijartina wêneyê û stratejiya avakirinê

- Bingeha çalakkirinê guherîna bê-îxtîyar a [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) bikar tîne, tenê ktabivkên dînamîk ên runtime-a herî biçûk û basketeyan diparêze, bersivdêra fermanan û rêvebera pakêtan jê derdixe, di heman demê de qebareyê kêm dike û karûbaza barkirina dînamîk a firehbûnên PostgreSQL ên derve diparêze
- Di dema komîlasyonê de optimîzasyona girêdana tevahî, yekînya komîlasyonê ya yekane, stratejiya rawestandina rasterast a xatereyî û birrîna nîşanan têne çalak kirin, piştî çêkirina pelên çalakkirbar ên du-arkîtekturekî bi komîlasyona xweza li ser xweza, rasterast dikeve wêneya bingehîn
- Di aliyê bingeha fermanên prosesorê de, platformên desktop û serveryê piştgiriya komên fermanên AVX2 û AES dixwazin, platformên veavakirî û serverên tîrêjeya bilind jî piştgiriya komên fermanên şifrekevbûnê û vektoran dixwazin

## Destpêkirina kûlusterê nîşanderê

Orkestrasyona jêrîn di heman demê de noda plansaziya metadata, noda emrarê ya key-value-yê belavkirî û xizmetkarê sereke dikişîne, û pênîna daneyên domdar rasterast li ser pênîna kar a xweza ve girêdayî dike, da ku şopandina nivîsandina dîskê hêsan be û rewş piştî nûavakirina konteynerê were parastin.

1. Pênîna girêdana domdar a xweza çêbike û kûlusterê di paşperde de dest pê bike:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Têkiliya nîşankirina cildên daneyê yên xweza û konteynerê wiha ye:

- `./data/pd` li noda plansaziyê `/pd-data` ve girêdayî ye, ji bo parastina domdar a topolojiya kûlusterê û rewşa dabeşkirina destpêka demê
- `./data/tikv` li noda emrarê `/tikv-data` ve girêdayî ye, ji bo parastina domdar a daneyên key-value yên binasorê û logan

3. Rewşa tenduristiya kûlusterê û probe-yên bingehîn kontrol bike:

```bash
# Rewşa çalakiya konteynerê û kontrola tenduristiyê bibîne
docker compose ps

# Amûra teşxîsa bingehîn bimeşîne, girêdana noda metadata, motorê emrarê û navîsera protokolan kontrol bike
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Probe-yên tenduristî û jiyan a aliyê rêveberiyê bigihîje
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Bi portên navîserên her protokolê ve girêbidin ji bo tecrûbeya xwendin-û-nivîsînê:

```bash
# Bi portê protokola PostgreSQL ve girêbidin
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Girêdana bi portê protokolê MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Girêdana bi portê protokolê Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Pirtokê daîmî, rawestandina û nûkirina daneyan bibînin:

```bash
# Peywendiyên daneyên daîmî yên di pirtoka hostê de bibînin
ls -lh data/tikv data/pd

# Tenê konteynerê bisekinîne û rake, daneyên diskê hostê ji bo veguherîna paşê bimîne
docker compose down

# Dema klaster nû hatiye avakirin, pirtoka daneyên herêmî paqij bike
rm -rf data/pd data/tikv
```

Eger host li guhertina serbixwe yê konteksta xizmetkarî (daemon) bikaribe, parametra `--context` zêde bike an guherbarê hawirperê yê têkildar derxe û paşê emirê rêvebirinê bimeşîne.

## Kompîlasyon û belavkirina li ser tora giştî

### Şert û mercên hawirperê

- Rûniştina Bun a ji bo mebesta skripta belavkirinê
- Pêkhateya zincîra amrê ji bo versiyona destnîşankirî ya kompîlerê Rust ê şevê û komponentên çavkaniya karta xweber
- Zig û amûrê çêkirina piband ji bo kompîlasyona pirtî di navbera pîvanan de
- Hûrbûna motorê konteynerê ku di berê de peyva bûyara navçeya wêneyê giştî ya hedefkirî temam bibe

### Pêvajoya belavkirina bi teqezekê

Piştî têketina pirtoka konteynerê, li gorî hewce pêşbînin, veguherîna fermî li ser tora giştî an piştrastkirina pîvaneke herêmî bimeşîne:

```bash
cd anydb/docker/anydb

# Pêşbîn a konteksta nasbûyî, navê qereya, hejmara wersiyona û rêzika emirên ji bo mebestê
./dist.js --dry-run

# Kompîlasyona pirtî ya du pîvane, çêkirina wêneya rêzika tevlihev û veguherîna li qereya giştî
./dist.js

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
- `--dry-run`: Tenê encama analîzê û plana emirê çap bike, kompîlasyona rastîn an veguherîna wêneyê mebesta neke

### Çêkirina pir-pêla çavkaniya serbixwe

Di hawirpera entegrasiya berdewayî de ku kompîlera pirtî nehatî bûyerkirin, di bingeha qada koda de dosyeya standard a pir-pêla vegotinê bimeşîne da ku pîvake û veguherîne:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
