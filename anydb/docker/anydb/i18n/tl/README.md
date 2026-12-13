# Kontainer na Pag-deploy at Paglalapad ng Imuhe para sa AnyDB

Naglalaan ng multi-arkitektura na kontainer na imuhe, lokal na demo orkestrasyon cluster, at pampublikong paglalapad na mga kasangkapan para sa AnyDB.

Ang imuhe ay nakabatay sa minimum na dynamic runtime encapsulation, na pagsasama ng compact na laki at kakayahan ng external extension; agad na maaaring kumonekta sa TiKV cluster para maranasan ang PostgreSQL, MariaDB, at Valkey protocol services.

## Mga Paliwanag ng Directory

- `.dockerignore`: putih na listahan ng build context, pinapayagan lamang ang mga produkto ng pag-compile at default na directory ng konfigurasyon
- `.env`: default na imuhe tag at host-mapped na port na mga environment variable para sa demo orkestrasyon
- `Dockerfile`: magaan na runtime imuhe definition para sa pagpakpak ng mga cross-architecture na produkto
- `Dockerfile.source`: independent na multi-stage na source code build definition para sa mga kapaligiran na walang cross-compile
- `dist.js`: cross-architecture na compilation at pampublikong repository push na script na nakabatay sa Bun
- `docker-compose.yml`: single-node na demo cluster orkestrasyon file, na may eksplisitong pag-mount ng persistent na data directory
- `conf/anydb.nt`: template ng pangunahing serbisyo sa loob ng kontainer, default na kumokone
- `conf/pd.toml`: Konfigurasyon ng iisang-replica na PD serbisyo
- `conf/tikv.toml`: TiKV storage konfigurasyon na may ginagana na ikalawang henerasyong interface at TTL

## Pagpipili ng imahen at estratehiya sa pagbuo

- Ang runtime base ay gumagamit ng unprivileged variant ng [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), pinananatili lamang ang minimum na runtime dynamic libraries at sertipiko, tinanggal ang command interpreter at package manager, upang mapaliit ang laki habang pinapanatili ang kakayahang dynamic na mag-load ng external PostgreSQL extensions
- Sa compile time, ginagana ang full na link-time optimization, single compilation unit, immediate exception policy, at symbol stripping; pagkatapos i-cross-compile sa host para lumabas ang dual-architecture executable files, direkta itong ilalagay sa base imahen
- Sa processor instruction baseline, kinakailangan ng desktop at server platforms ang suporta sa AVX2 at AES instruction set, habang ang embedded at high-density server platforms ay kinakailangan ng suporta sa extended cryptographic at vector instruction set

## Pagsimula ng demo cluster

Ang sunod na orkestrasyon ay sabay-sabay na ilalayo ang metadata scheduling node, distributed key-value storage node, at primary service, at direktang i-mount ang persistent na data directories sa host working directory, upang madaling obserbahan ang disk writes at manatili ang state pagkatapos i-rebuild ang kontainer.

1. Gumawa ng host persistent mount directories at i-launch ang cluster sa background:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Narito ang pagkakamit ng host-to-container data volume:

- `./data/pd` ay i-mount sa scheduling node `/pd-data`, para sa permanenteng pag-iimbak ng cluster topology at timestamp allocation state
- `./data/tikv` ay i-mount sa storage node `/tikv-data`, para sa permanenteng pag-iimbak ng base key-value at log data

3. Suriin ang cluster health status at built-in probe endpoints:

```bash
# Suriin ang kontainer runtime at health check status
docker compose ps

# I-run ang built-in diagnostic tools para i-verify ang konektibidad ng metadata node, storage engine, at protocol listener
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# I-access ang admin health at liveness probes
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Konektahan ang bawat protocol listener port para sa read/write experience:

```bash
# Konektahan ang PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Konektahan ang MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Konektahan ang Valkey protocol port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Tingnan ang persistent directories, itigil at i-reset ang data:

```bash
# Suriin ang persistent na data files sa ilalim ng host mount directories
ls -lh data/tikv data/pd

# I-stop at i-unmount lamang ang mga kontainer, panatilihin ang host disk data para sa susunod na pag-restore
docker compose down

# Kung kailangan ng ganap na bagong cluster initialization, linisin ang local na data directories
rm -rf data/pd data/tikv
```

Kung may enabled na independently named na daemon context sa host, dagdagan ang `--context` parameter o i-export ang corresponding na environment variable bago i-run ang orkestrasyon commands.

## Kompilasyon at pagpapatupad sa public network

### Mga kinakailangan ng environment

- Bun runtime na kailangan ng publish script
- Toolchain configuration na nagse-specify ng pinned na nightly Rust compiler at standard library source components
- Zig at wrapper builder para sa cross-architecture cross-compilation
- Kontainer engine environment na may completed na authentication login sa target public image registry

### Isang-click publish flow

Pagkatapos pumasok sa kontainer directory, maaaring i-run ang preview, pormal na public push, o local single-architecture verification ayon sa kailangan:

```bash
cd anydb/docker/anydb

# I-preview ang detected na context, repository name, version number, at command sequence na gagawin
./dist.js --dry-run

# I-cross-compile ang dual-architecture artifacts, gumawa ng multi-arch manifest imahen at i-push sa public registry
./dist.js

# I-build lamang ang current-architecture imahen locally para sa verification, walang public push
./dist.js --no-push --platforms linux/arm64
```

Mga karaniwang script options:

- `--image`: I-override ang target image repository name; kung hindi naibigay, prioridad ang pagbasa ng environment variable o default repository ng kasalukuyang logged-in account
- `--tag`: Idagdag ang specified na release image tag; sa default ay sabay na ipapabalik ang version tag, version-plus-commit-sha tag, at default latest tag
- `--platforms`: I-override ang target build platform list; sa default ay saklaw ang karaniwang personal computer at cloud host processor architectures
- `--glibc`: I-override ang minimum compatibility version suffix ng target base library
- `--context`: I-specify ang kontainer engine context name; kung hindi naibigay, awtomatikong i-probe ang bawat live node
- `--builder`: I-override ang multi-architecture builder instance name
- `--skip-build`: Laktawin ang compiler build step, direkta i-reuse ang existing na release artifacts sa local target directory para sa repackaging
- `--no-push`: I-disable ang public push action; sa single-platform build, direkta ilagay sa local image library
- `--dry-run`: Print lamang ang parse results at instruction plan, walang actual na compilation o image push

### Standalone source multi-stage build

Sa CI environment na walang pre-installed na cross-compiler, maaaring i-run ang standard multi-stage description file sa code workspace root directory para matuparan ang pagpackaging at push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
