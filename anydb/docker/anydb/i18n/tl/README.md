# Pagbuo ng AnyDB Container Image at Pampublikong Pag-publish

Nagbibigay ng multi-architecture na container image definition, pangunahing serbisyo configuration, at automated na compile-at-push tool para sa AnyDB.

Nakabase ang image sa isang minimal na dynamic runtime base; habang pinapaliit ang laki, pinapanatili nito ang kakayahang mag-load ng mga external extension module. Handa na itong ikonekta sa distributed key-value storage cluster at magbigay ng compatible protocol service.

## Mga Paliwanag ng Directory

- `.dockerignore`: whitelist para sa build context; pinapayagan lamang ang mga cross-compiled na produkto at ang default na configuration directory
- `Dockerfile`: magaan na runtime imuhe definition para sa pagpakpak ng mga cross-architecture na produkto
- `Dockerfile.source`: independent na multi-stage na source code build definition para sa mga kapaligiran na walang cross-compile
- `dist.js`: script na nakabase sa Bun para sa cross-architecture na pag-compile, pag-push sa pampublikong repository, at pag-sync ng pahina ng buod
- `conf/anydb.nt`: default na server-side configuration template na isinasama sa image

## Mabilis na Pag-start ng Container Cluster

Ang pang-araw-araw na karanasan, demo orchestration, at one-click na local development environment na may management console ay inhiwalay na sa isang hiwalay na sub-repository. I-clone ang deployment repository na ito para magsimula:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Simulan ang magaan na demo cluster (awtomatikong i-mount ang ./data/pd at ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# O gamitin ang one-click na dev-debug script para simulan ang kumpletong local environment na may built-in na console
cd dev && ./up.js
```

Kung hindi ma-access ang GitHub, maaaring i-clone gamit ang AtomGit address: `https://atomgit.com/anydb/docker.git`. Para sa karagdagang detalye sa mga directory at opsyon, tingnan ang [Container Deployment Repository](https://github.com/anydb-run/docker).

## Pagpipili ng imahen at estratehiya sa pagbuo

- Gumagamit ang runtime base ng non-privileged variant ng [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), na nagpapanatili lamang ng pinakamaliit na runtime dynamic libraries at mga certificate; inaalis ang command interpreter at package manager, ngunit pinapanatili ang kakayahang mag-load ng mga external extension
- Sa compile time, ginagana ang full na link-time optimization, single compilation unit, immediate exception policy, at symbol stripping; pagkatapos i-cross-compile sa host para lumabas ang dual-architecture executable files, direkta itong ilalagay sa base imahen
- Sa processor instruction baseline, kinakailangan ng desktop at server platforms ang suporta sa AVX2 at AES instruction set, habang ang embedded at high-density server platforms ay kinakailangan ng suporta sa extended cryptographic at vector instruction set

## Kompilasyon at pagpapatupad sa public network

### Mga kinakailangan ng environment

- Bun runtime na kailangan ng publish script
- Toolchain configuration na nagse-specify ng pinned na nightly Rust compiler at standard library source components
- Zig at wrapper builder para sa cross-architecture cross-compilation
- Kontainer engine environment na may completed na authentication login sa target public image registry

### Isang-click publish flow

Pagkatapos pumasok sa image packaging directory, maaaring isagawa ang preview, opisyal na pampublikong pag-push, pag-update lamang ng pahina ng buod, o lokal na single-architecture na pag-verify ayon sa pangangailangan:

```bash
cd anydb/docker/anydb

# I-preview ang detected na context, repository name, version number, at command sequence na gagawin
./dist.js --dry-run

# I-cross-compile ang mga produkto para sa dual architecture, gumawa ng mixed-manifest na image, i-push sa pampublikong repository, at i-sync ang English na pahina ng buod
./dist.js

# I-sync lamang ang English na pahina ng buod ng repository sa Docker Hub; hindi isasagawa ang pag-compile at pag-push ng image
./dist.js --readme-only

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
- `--readme`: tahasang tinutukoy ang path ng dokumento para i-update ang pahina ng buod ng Docker Hub repository (sa default, uunahin ang root document ng deployment repository; kapag lumampas sa limitasyon, gagamit ng built-in na purong English na source document)
- `--readme-only`: i-sync at i-update lamang ang pahina ng buod ng Docker Hub repository; lalaktawan ang pag-compile at pag-push ng image
- `--no-readme`: pagkatapos i-push ang image, lalaktawan ang pag-sync ng pahina ng buod ng Docker Hub repository
- `--dry-run`: Print lamang ang parse results at instruction plan, walang actual na compilation o image push

### Standalone source multi-stage build

Sa isang CI environment na walang naka-install na cross-compiler, maaaring patakbuhin ang standard na multi-stage description file sa root ng pangunahing code workspace para makumpleto ang packaging at pag-push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
