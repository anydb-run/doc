# AnyDB ની containerized deployment અને image publishing

AnyDB માટે multi-architecture container images, local demo orchestration cluster અને public publishing tools પ્રદાન કરે છે.

Image minimal dynamic runtime wrapper પર આધારિત છે, જે compact size અને external extensibility બંનેનું સંતુલન જાળવે છે; unboxing પર જ TiKV cluster સાથે connect થઈ PostgreSQL, MariaDB અને Valkey protocol servicesનો ઉપયોગ શરૂ કરી શકાય છે.

## Directory વર્ણન

- `.dockerignore` : build context ની whitelist, જે ફક્ત compiled artifacts અને default configuration directories માત્ર allow કરે છે
- `.env` : demo orchestration માટે વપરાતી default image tags અને host mapped port ના environment variables
- `Dockerfile` : cross-architecture artifacts packaging માટેના lightweight runtime image ની definition
- `Dockerfile.source` : cross-compilation environment વગરના standalone multi-stage source code build ની definition
- `dist.js` : Bun પર આધારિત cross-architecture compilation અને public repository push script
- `docker-compose.yml` : single-node demo cluster orchestration file, explicit persistent data directory mount સાથે
- `conf/anydb.nt` : container અંદરના main service configuration template, default માટે same network અંદરના PD node સાથે connect થાય છે
- `conf/pd.toml` : એક કોપિયા PD સેવા કન્ફિગરેશન
- `conf/tikv.toml` : second-generation interface અને TTL enable કરેલ TiKV storage configuration

## Image selection અને build strategy

- Runtime base માં [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ની non-privileged variant નો ઉપયોગ થયો છે, જેમાં ફક્ત minimal runtime shared libraries અને certificates જ રાખવામાં આવ્યા છે, command interpreter અને package manager દૂર કરવામાં આવ્યા છે, જેથી size ઘટાડવાની સાથે external PostgreSQL extensions ને dynamic load કરવાની સક્ષમતા પણ જાળવી રાખે છે
- Compilation દરમિયાન full link-time optimization, single compilation unit, direct abort exception strategy અને symbol stripping activate કરવામાં આવે છે; host પર cross-compilation થઈ dual-architecture binaries બન્યા પછી તેને સીધી base image માં load કરવામાં આવે છે
- Processor instruction baseline ની બાબતે, desktop અને server platforms માટે AVX2 અને AES instruction sets નો સમર્થન ફરજિયાત છે, embedded અને high-density server platforms માટે extended crypto અને vector instruction sets નો સમર્થન ફરજિયાત છે

## Demo cluster શરૂ કરવું

નીચેની orchestration metadata scheduling node, distributed key-value storage node અને main service એકસાથે શરૂ કરશે, અને persistent data directory ને host ના working directory માં direct mount કરશે, જેથી disk writes નો અવલોકન કરી શકાય અને container નું rebuild થયા પછી પણ state ટકી રહે.

1. Host ની persistent mount directory બનાવો અને cluster ને background માં શરૂ કરો:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Host અને container ના વચ્ચે data volume mapping નીચે મુજબ છે:

- `./data/pd` ને scheduling node ના `/pd-data` માં mount કરવામાં આવે છે, જે cluster topology અને timestamp allocation state ને persistent રીતે save કરવા માટે છે
- `./data/tikv` ને storage node ના `/tikv-data` માં mount કરવામાં આવે છે, જે underlying key-value અને log data ને persistent રીતે save કરવા માટે છે

3. Cluster ની health status અને built-in probe probes તપાસો:

```bash
# Container ની running અને health check status જુઓ
docker compose ps

# Built-in diagnostic tool ચલાવો, metadata node, storage engine અને protocol listener ની connectivity verify કરો
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Management endpoint ની health અને liveness probe તરફ જાઓ
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. વિવિધ protocol listener ports સાથે connect થઈ read/write અનુભવ કરો:

```bash
# PostgreSQL protocol port સાથે connect થો
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protocol port સાથે connect થો
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protocol port સાથે connect થો
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Persistent directory જુઓ, data નો stop અને reset કરો:

```bash
# Host ની mounted directory અંતરના persistent data files તપાસો
ls -lh data/tikv data/pd

# ફક્ત container નો stop અને unmount કરો, host ના disk data ને next recovery માટે save રાખો
docker compose down

# કોઈપણ નવી cluster initialization જરૂરી હોય ત્યારે local data directory ની cleanup કરો
rm -rf data/pd data/tikv
```

જો host પર independent named daemon context enable હોય, તો `--context` parameter જોડો અથવા correspondence environment variable export કર્યા પછી orchestration command ચલાવો.

## Compile કરો અને public પર publish કરો

### Environment requirements

- Publish script ચલાવવા માટે જરૂરી Bun runtime
- Toolchain માં specified version ના nightly Rust compiler અને standard library source components configure કરવામાં આવ્યા છે
- Cross-architecture compilation માટે Zig અને wrapper builder નો ઉપયોગ
- Target public image repository ની authentication login પહેલેથી complete કરેલ container engine environment

### એક-ક્લિક પબ્લિશિંગ પ્રક્રિયા

Container directory માં દાખલ થયા પછી, જરૂર પ્રમાણે preview, official public push અથવા local single-architecture validation ચલાવી શકાય:

```bash
cd anydb/docker/anydb

# Identify થયેલ context, repository name, version number અને execute થવાના command sequence ની preview
./dist.js --dry-run

# Dual-architecture artifacts ને cross-compile કરો, mixed manifest image બનાવો અને public repository માં push કરો
./dist.js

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
- `--dry-run` : ફક્ત parse results અને command plan print કરે છે, actual compilation અથવા image push trigger ન થાય

### સ્વતંત્ર સોર્સ કોડ મલ્ટી-પગલું બિલ્ડ

Pre-installed cross-compiler વગરના continuous integration environment માં, code workspace ના root directory માં standard multi-stage descriptor file ચલાવી packaging અને push complete કરી શકાય:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
