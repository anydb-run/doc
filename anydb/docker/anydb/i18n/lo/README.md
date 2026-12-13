# AnyDB ການຕິດຕັ້ງແບບກ່ອງ ແລະ ການສະແດງເມືອກ

ໃຫ້ເມືອກກ່ອງຫຼາຍໂຄງສ້າງສຳລັບ AnyDB, ຄລັສເຕີຈອມຈຳລອງທ້ອງຖິ່ນ ແລະ ເຄື່ອງມືສະແດງເຣສເບີທາງຜູກ.

ເມືອກເອົາຈາກ runtime ດີນແບບນ້ອຍສຸດ, ຄຸ້ມຄ່ວງຂະໜາດແນວນັ່ງ ແລະ ຄວາມສາມາດຮັບຜັງຢ່າງ, ແປ້ນປ່ອງສາມາດຜູກກັບຄລັສເຕີ TiKV ເພື່ອໃຊ້ສານທາງ PostgreSQL, MariaDB ແລະ Valkey.

## ຄັດແຍກໄຟລ໌

- `.dockerignore` : ສາຣະປີດ build context, ຕັດຜ່ານແຕ່ຜະລັດ compile ແລະ ແປັດເດຳ directory
- `.env` : ສ້າງ image ກ້ອຍ ແລະ port ຕັ້ງໃນ host ສຳລັບຈອມຈຳລອງ
- `Dockerfile` : ຫາຍຈອມ image runtime ນ້ອຍສຳລັບຕັ້ງຫຼາຍໂຄງສ້າງ
- `Dockerfile.source` : ຫາຍຈອມ source ທີ່ແຍກຕ່າງໆ ສຳລັບແນວໃດທີ່ບໍ່ມີ cross-compilation
- `dist.js` : ສັກຮູ້ Bun ສຳລັບການ compile ຫຼາຍໂຄງສ້າງ ແລະ ສົ່ງໃສ່ເຣສເບີທາງຜູກ
- `docker-compose.yml` : ໄຟລຈອມຈຳລອງຄລັສເຕີ single-node, ຕັ້ງ data directory ສະແດງໃຫ້ເຫັນ
- `conf/anydb.nt` : ສ້າງ config ສານຫຼັງໃນກ່ອງ, ຕັ້ງໄວ້ຜູກກັບ PD node ໃນເຣສເບີດຽວ
- `conf/pd.toml` : ສ້າງ config PD service ສະເໜືອ single-copy
- `conf/tikv.toml` : ສ້າງ config ຕັ້ງເມັມສາກ TiKV ທີ່ເປີດ API ເຮືອນທີ 2 ແລະ TTL

## ການເລືອກ image ແລະ ຄວາມແຕກຕ່າງການຕັ້ງ

- ເງິນກີນໃຊ້ runtime ທີ່ເອົາຈາກ [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ສະເໜືອ non-privileged, ເອົາໄວ້ແຕ່ runtime library ແລະ certificate ນ້ອຍສຸດ, ຕັດ command interpreter ແລະ package manager ອອກ, ກະທຳຂະໜາດນ້ອຍລົງ ແຕ່ຍັງຮັບຜັງ PostgreSQL extension ທາງນອກໄດ້
- ໃນການ compile, ປັດໄວ້ link-time optimization ມັນເນີ້, single compilation unit, exception abort policy ແລະ ຕັດ symbol, ທີ່ host ຜ່ານ cross-compilation ເພີ້ງຫຼາຍໂຄງສ້າງ executable ແລ້ວໃສ່ image ຕົ້ນໄປ
- ໃນ aspect ຂອງ processor instruction baseline, ໂຄງສ້າງ desktop ແລະ server ຕ້ອງຮັບ AVX2 ແລະ AES instruction set, ໂຄງສ້າງ embedded ແລະ ເພືອດີ server ຕ້ອງຮັບ extended encryption ແລະ vector instruction set

## ເປີດຄລັສເຕີຈອມຈຳລອງ

ການຈອມຈຳລອງຕໍ່ໄປຈະເປີດ metadata scheduling node, distributed key-value storage node ແລະ ສານຫຼັງ ຮ່ວກັນ, ແລະ ຕັ້ງ persistent data directory ຕັ້ງໄວ້ໃນ host working directory, ເພື່ອໃຫ້ເຫັນ disk write ແລະ ຮັບສະຖານະຫຼັງຈາກ ຕັ້ງຄືນ.

1. ສ້າງ host persistent mount directory ແລະ ເປີດຄລັສເຕີ background:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. ສຳພັນຂອງ host ແລະ ກ່ອງ data volume:

- `./data/pd` ຕັ້ງໄວ້ໃນ scheduling node `/pd-data`, ສຳລັບຈຳລັງ cluster topology ແລະ timestamp allocation state
- `./data/tikv` ຕັ້ງໄວ້ໃນ storage node `/tikv-data`, ສຳລັບຈຳລັງ key-value ແລະ log data

3. ກວດສອບ cluster health status ແລະ built-in probe:

```bash
# ດົງເບີ່ງກ່ອງ ແລະ ສະຖານະ health check
docker compose ps

# ໃຊ້ diagnostic tool ທີ່ມີແຖວ, ກວດ metadata node, storage engine ແລະ protocol listening connectivity
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# ເຂົ້າເຣສເບີ management health ແລະ liveness probe
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. ສ້າງຂະນະຜູກສ້າງ protocol ports ທີ່ມີ:

```bash
# ຜູກ PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# ຜູກ MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# ຜູກ Valkey protocol port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. ດົງເບີ່ງ persistent directory, ຫຼິ້ນ ແລະ ຕັ້ງຄືນ data:

```bash
# ກວດ persistent data files ທີ່ມີໃນ host mount directory
ls -lh data/tikv data/pd

# ຫຼິ້ນ ແລະ ແຍກ ກ່ອງ ການ, ຮັບ host disk data ເພື່ອຄັ້ງຕໍ່ໄປ
docker compose down

# ບໍ່ຕ້ອງການ cluster ການໃໝ່, ຕັດຖາງ local data directory
rm -rf data/pd data/tikv
```

ຖ້າ host ມີ standalone named daemon context, ກະລຸນາ add `--context` parameter ຫຼື export ສ້າງ env variable ກ່ອນໃຊ້ command.

## Compile ແລະ ສະແດງໃສ່ເຣສເບີທາງຜູກ

### ການຂໍ້ຕ້ອງການ

- Bun runtime ທີ່ຕ້ອງການສຳລັບໃຊ້ publish script
- Toolchain config ສ້າງ night-build Rust compiler ແລະ std library source component
- Zig ແລະ wrapper builder ສຳລັບ cross-compilation
- Container engine environment ທີ່ເຮັດ authentication login ໃສ່ public image repository ຫຼັງແລ້ວ

### ແຜງ flow ສະແດງ

ເຂົ້າ container directory ຫຼັງ, ສາມາດ execute preview, ສະແດງເຣສເບີທາງຜູກ ຫຼື local single-arch verification:

```bash
cd anydb/docker/anydb

# ຕັ້ງ context, repository name, version number ແລະ command sequence ທີ່ຈະ execute
./dist.js --dry-run

# Cross-compile ຫຼາຍໂຄງສ້າງ artifacts, ສ້າງ hybrid manifest image ແລະ ສົ່ງໃສ່ public repository
./dist.js

# ຕັ້ງ current architecture image ທ້ອງຖິ່ນ ສຳລັບ verify, ບໍ່ສົ່ງໃສ່ public
./dist.js --no-push --platforms linux/arm64
```

ຄັດແຍກສັກຮູ້ options ທີ່ໃຊ້ມັນ:

- `--image` : ຕັ້ງ image repository name ທີ່ຕ້ອງການ, ຖ້າບໍ່ໃຫ້ຈະອ່ານ env variable ຫຼື default repository ຂອງ account ທີ່ login ແລ້ວ
- `--tag` : ຕົກ tag image ສະແດງ, ຖ້າບໍ່ໃຫ້ຈະສະແດງ version tag, version + commit summary tag ແລະ default latest tag ເນີ້ກັນ
- `--platforms` : ຕັ້ງ target build platform list, ພື້ນຖານມີ common PC ແລະ cloud server processor architectures
- `--glibc` : ຕັ້ງ minimum compatibility version suffix ຂອງ target base library
- `--context` : ຕັ້ງ container engine context name, ຖ້າບໍ່ໃຫ້ຈະ auto-detect ວ່າໂດດລ້າງ nodes ທີ່ມີ
- `--builder` : ຕັ້ງ multi-arch builder instance name
- `--skip-build` : ຕັດ compile step, ໃຊ້ local target directory ທີ່ມີ release artifacts ເພື່ອ re-package
- `--no-push` : ຕັດ public push action, single-platform build ເພື່ອໃສ່ local image registry ຕົ້ນໄປ
- `--dry-run` : ຕັ້ງ parsing results ແລະ instruction plan, ບໍ່ trigger ເນີ້ compile ຫຼື image push

### ເອກະສານ source ເອກະສານ multi-stage build

ໃນ CI environment ທີ່ບໍ່ມີ pre-installed cross-compiler, ສາມາດ execute ເອກະສານ multi-stage ທີ່ standard ໃນ code workspace root directory ເພື່ອ complete ການ ຕັ້ງ ແລະ push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
