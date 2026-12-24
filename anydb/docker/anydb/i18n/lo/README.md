# ການສ້າງພາບຕາດອນ AnyDB ແລະ ການປະກາດສູ່ຮ້ານຂໍ້ມູນສາທາລະນະ

ໃຫ້ການກຳນົດພາບຕາດອນຫຼາຍອຸປະກອນ, ການຕັ້ງຄ່າບໍລິການພື້ນຖານ ແລະ ເຄື່ອງມືການປັບປຸງແບບອັດຕະໂນມັດ ແລະ ການສົ່ງຂໍ້ມູນ ສຳລັບ AnyDB.

ພາບຕາດອນບັນຈຸເທື່ອກັບພື້ນຖານການໃຊ້ງານແບບປ່ຽນທີ່ນ້ອຍທີ່ສຸດ, ຫຼຸດຂະໜາດລົງແຕ່ຍັງຮັກສາຄວາມສາມາດໃນການໂຫຼດໂມດູນຂະຫຍາຍພາຍນອກແບບປ່ຽນ, ໃຊ້ໄດ້ທັນທີເພື່ອເຊື່ອມຕໍ່ກຸ່ມເກັບຂໍ້ມູນບາງຫຼັກແບບກະຈາຍ ແລະ ອຳນວຍບໍລິການໂປຣໂທຄອນທີ່ສອດຄ່ອງ.

## ຄັດແຍກໄຟລ໌

- `.dockerignore`: ລາຍຊື່ເດີມຂອງບັນຍັດການສ້າງ, ໃຫ້ໄດ້ພຽງຜະຜົນການປັບປຸງຂ້າມອຸປະກອນ ແລະ ຕັດທະນາການຕັ້ງຄ່າຕັ້ງພຸ່ນຖານໄດ້ເທົ່ານັ້ນ
- `Dockerfile` : ຫາຍຈອມ image runtime ນ້ອຍສຳລັບຕັ້ງຫຼາຍໂຄງສ້າງ
- `Dockerfile.source` : ຫາຍຈອມ source ທີ່ແຍກຕ່າງໆ ສຳລັບແນວໃດທີ່ບໍ່ມີ cross-compilation
- `dist.js`: ສະບຸຕປຣິດການປັບປຸງຂ້າມອຸປະກອນ, ການສົ່ງສູ່ຮ້ານຂໍ້ມູນສາທາລະນະ ແລະ ການສະແດງເຖີງໜ້າຕົ້ນສະບັບ ທີ່ພັດທະນາເທື່ອກັບ Bun
- `conf/anydb.nt`: ຕົວຢ່າງການຕັ້ງຄ່າດ້ານເຊີເວີເບຣສ໌ ເພື່ອນຳຂຶ້ນສູ່ພາບຕາດອນ

## ເລີ່ມກຸ່ມຕາດອນໆ

ໂຄງການເກັບຂໍ້ມູນການຕິດຕັ້ງຮັບຜິດຊອບການສ້າງ ແລະ ການປ່ອຍອອກມາຂອງໄມ້ເທິງ PD ແລະ TiKV. ໄມ້ເທິງ AnyDB ຈະພາກພຽງແຕ່ສ່ວນບໍລິການ, ສ່ວນລູກຄ້າ ແລະ ການຕັ້ງຄ່າເລີ່ມຕົ້ນຂອງຕົນເອງເທົ່ານັ້ນ. ການຄລອນໂຄງການເກັບຂໍ້ມູນການຕິດຕັ້ງກໍພຽງພໍທີ່ຈະເລີ່ມຕົ້ນຄລັສເຕີໄດ້.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# ເລີ່ມຕົ້ນຄລັສເຕີສາທິດທີ່ງ່າຍທີ່ສຸດ (ຂໍ້ມູນຈະຖືກບັນທຶກໄວ້ໃນ ./data/pd ແລະ ./data/tikv)
./up.js

# ຫຼື ເລີ່ມຕົ້ນສະພາບແວດລ້ອມການພັດທະນາແບບຄລິກດຽວໃນເຄື່ອງທີ່ມີ pgAdmin ແລະ phpMyAdmin ທີ່ບໍ່ຕ້ອງໃຊ້ລະຫັດຜ່ານ (ຈະປັບຕົວເອງຕາມພາສາຂອງລະບົບ)
./dev.js
```

ຖ້າບໍ່ສາມາດເຂົ້າຫາໄດ້ຢ່າງເກີນ GitHub, ສາມາດແກ້ໂຕ້ອັດແຖມ AtomGit ເພື່ອໂຄ້ບໜັງມື: `https://atomgit.com/anydb/docker.git`. ຂໍ້ມູນອື່ນໆກ່ຽວກັບຕັດທະນາ ແລະ ອັບຊັອນ ເບິ່ງ [ຮ້ານຂໍ້ມູນຈັດການຕາດອນໆ](https://github.com/anydb-run/docker).

## ການເລືອກ image ແລະ ຄວາມແຕກຕ່າງການຕັ້ງ

- ພື້ນຖານການໃຊ້ງານນຳໃຊ້ [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ເປັນແບບປ່ຽນທີ່ບໍ່ມີໂຮກ, ຮັກສາພຽງແຕ່ສະໝອງແບບປ່ຽນໃນການໃຊ້ງານ ແລະ ແຖບປະພັດພຽງແຕ່, ຫານຕົວຜິດປັບຄູ່ ແລະ ການຈັດການເປັກ, ພ້ອມທັງຮັກສາຄວາມສາມາດໃນການໂຫຼດໂມດູນຂະຫຍາຍພາຍນອກແບບປ່ຽນ
- ໃນການ compile, ປັດໄວ້ link-time optimization ມັນເນີ້, single compilation unit, exception abort policy ແລະ ຕັດ symbol, ທີ່ host ຜ່ານ cross-compilation ເພີ້ງຫຼາຍໂຄງສ້າງ executable ແລ້ວໃສ່ image ຕົ້ນໄປ
- ໃນ aspect ຂອງ processor instruction baseline, ໂຄງສ້າງ desktop ແລະ server ຕ້ອງຮັບ AVX2 ແລະ AES instruction set, ໂຄງສ້າງ embedded ແລະ ເພືອດີ server ຕ້ອງຮັບ extended encryption ແລະ vector instruction set

## Compile ແລະ ສະແດງໃສ່ເຣສເບີທາງຜູກ

### ການຂໍ້ຕ້ອງການ

- Bun runtime ທີ່ຕ້ອງການສຳລັບໃຊ້ publish script
- Toolchain config ສ້າງ night-build Rust compiler ແລະ std library source component
- Zig ແລະ wrapper builder ສຳລັບ cross-compilation
- Container engine environment ທີ່ເຮັດ authentication login ໃສ່ public image repository ຫຼັງແລ້ວ

### ແຜງ flow ສະແດງ

ເຂົ້າສູ່ຕັດທະນາທີ່ຈັດພາບຕາດອນແລ້ວ, ສາມາດປະກອບການດຶງສະບາຍ, ສົ່ງສູ່ຮ້ານຂໍ້ມູນສາທາລະນະແບບທ້ອງຖິ່ນ, ພຽງແຕ່ປັບເຖີງໜ້າຕົ້ນສະບັບ ຫຼື ກວດສອບຄວາມຖືກຕ້ອງໃນທ້ອງຖິ່ນສຳລັບອຸປະກອນດຶງດ້ວຍກັນ:

```bash
cd anydb/docker/anydb

# ຕັ້ງ context, repository name, version number ແລະ command sequence ທີ່ຈະ execute
./dist.js --dry-run

# ປັບປຸງຂ້າມອຸປະກອນສອງຮູບແບບ, ສ້າງພາບຕາດອນສະເກາະ, ສົ່ງສູ່ຮ້ານຂໍ້ມູນສາທາລະນະ ແລະ ສະແດງເຖີງໜ້າຕົ້ນສະບັບສາມາງອັງກິດ
./dist.js

# ພຽງແຕ່ສະແດງເຖີງໜ້າຕົ້ນສະບັບສາມາງອັງກິດຂອງຮ້ານຂໍ້ມູນ Docker Hub, ບໍ່ທັນເສື່ອການປັບປຸງ ແລະ ການສົ່ງພາບຕາດອນ
./dist.js --readme-only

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
- `--readme`: ປັບໃຊ້ໂຕ້ແຖມໂດດເດັ່ນ ເພື່ອໃຊ້ໃນການປັບເຖີງໜ້າຕົ້ນສະບັບຂອງຮ້ານຂໍ້ມູນ Docker Hub (ໂດດເດັ່ນໃຊ້ໂຕ້ແຖມຕົ້ນສະບັບຮ້ານຂໍ້ມູນຈັດການໄປກ່ອນ, ຖ້າເກີນຂີດຈໍກັດຈະກັບຄືນສູ່ຕົ້ນສະບັບສະເພາະອັງກິດທີ່ແກ້ໄວ້)
- `--readme-only`: ພຽງແຕ່ສະແດງເຖີງໜ້າຕົ້ນສະບັບຂອງຮ້ານຂໍ້ມູນ Docker Hub, ຄວາມເສື່ອການປັບປຸງ ແລະ ການສົ່ງພາບຕາດອນ
- `--no-readme`: ຫຼັງຈາກສົ່ງພາບຕາດອນແລ້ວ, ຄວາມສະແດງເຖີງໜ້າຕົ້ນສະບັບຂອງຮ້ານຂໍ້ມູນ Docker Hub
- `--dry-run` : ຕັ້ງ parsing results ແລະ instruction plan, ບໍ່ trigger ເນີ້ compile ຫຼື image push

### ເອກະສານ source ເອກະສານ multi-stage build

ໃນສະພາບການດວງວຽກທີ່ບໍ່ມີຄູ່ປັບປຸງແບບຂ້າມອຸປະກອນໃສ່, ສາມາດປະກອບການລາຍລະອຽດຕັ້ງພຸ່ນຖານສາມາດ ໃນຕັດທະນາຕົ້ນແມ່ ເພື່ອຈັດພາບ ແລະ ສົ່ງ:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
