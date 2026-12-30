# ຊັ້ນຖານຂໍ້ມູນແບບສຳພັນ

ເທິງຊັ້ນຈັດເກັບອັບເຈັກ, ສ້າງຖານຂໍ້ມູນແບບສຳພັນແບບກະຈາຍສູງທີ່ເຂົ້າກັນໄດ້ກັບ PostgreSQL ໂດຍກົງ, ໂດຍເອົາໃຈໃສ່ທັງຄວາມເບົາຂອງການໃຊ້ງານໃນເຄື່ອງດຽວ ແລະ ຄວາມສາມາດໃນການຂະຫຍາຍແບບແນວນອນ.

## ຄວາມເຂົ້າກັນໄດ້ກັບ PostgreSQL

- ຄວາມເຂົ້າກັນໄດ້ຂອງໂປຣໂຕຄອລ ແລະ ລະບົບນິເວດໂດຍກົງ:

  ເຂົ້າກັນໄດ້ກັບໂປຣໂຕຄອລແບບເສັ້ນຂອງ PostgreSQL ໂດຍກົງ, ສາມາດໃຊ້ `psql` ແລະ ໄດຣເວີທີ່ມີຢູ່ຂອງພາສາຕ່າງໆເຊື່ອມຕໍ່ໄດ້ຢ່າງລຽບລ້ານ ໂດຍບໍ່ຈຳເປັນຕ້ອງແກ້ໄຂລະຫັດທຸລະກິດ.

  ຮອງຮັບທຸລະກຳແບບຄົບຖ້ວນ, ການປັບປຸງຄວາມໄວໃນການສອບຖາມ, ການປ່ຽນແປງແຜງຂໍ້ມູນແບບອອນລາຍ ແລະ ການກັບຄືນຂໍ້ມູນແບບເຫດຜົນ; ນອກຈາກການເຮັດວຽກເປັນຖານຂໍ້ມູນຫຼັກເອງແລ້ວ, ຍັງສາມາດສັບສະໝັກກັບໄຫຼການກັບຄືນຂໍ້ມູນແບບເຫດຜົນຂອງ PostgreSQL ທີ່ມີຢູ່ ເພື່ອສຳຮອງຂໍ້ມູນ, ການແບ່ງໂຫຼດການອ່ານແບບອ່ານຢ່າງດຽວ ຫຼື ການຍ້າຍຖານຂໍ້ມູນແບບລຽບງ່າຍ.

- ພລັກອິນສ້າງຕັ້ງທີ່ໃຊ້ງານໄດ້ທັນທີ:

  ພວກເຮົາໄດ້ຂຽນພລັກອິນ PostgreSQL ທີ່ນິຍົມໃຊ້ຕໍ່ໄປນີ້ຂຶ້ນມາໃໝ່ດ້ວຍ Rust, ແລ້ວປະກອບເຂົ້າມາໃນເອນຈິນໂດຍກົງ ໂດຍບໍ່ຈຳເປັນຕ້ອງຕິດຕັ້ງໄລບຣາຣີໄດນາມິກພາຍນອກ; ພຽງແຕ່ເຮັດ `CREATE EXTENSION` ກໍສາມາດເປີດໃຊ້ໄດ້:

  - [pgvector](https://github.com/pgvector/pgvector): ການຈັດເກັບເວັກເຕີ ແລະ ການຄົ້ນຫາຄວາມຄ້າຍຄືກັນ, ໃຊ້ສຳລັບຄວາມຈຳຂອງເອເຈນທີ່ສະຫຼາດ ແລະ ການຄົ້ນຫາແບບຄວາມໝາຍ.
  - [pg_cron](https://github.com/citusdata/pg_cron): ງານຕາມເວລາທີ່ສ້າງຕັ້ງໃນຖານຂໍ້ມູນ, ໃຊ້ໂຄງສ້າງ Cron ມາດຕະຖານເພື່ອດຳເນີນ SQL ເປັນໄລຍະ.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): ການຈັບຄູ່ຂໍ້ຄວາມແບບບໍ່ແນ່ນອນ ແລະ ການຄົ້ນຫາຄວາມຄ້າຍຄືກັນໂດຍອີງໃສ່ໄຕຣແກຣມ.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): ຟັງຊັນການເຂົ້າລະຫັດ ແລະ ການແກ້ລະຫັດທີ່ນິຍົມໃຊ້ ເຊັ່ນ: ການຫາຮາຊ, ການເຂົ້າລະຫັດ ແລະ ສະຫຼຸບລະຫັດຜ່ານ.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): ສ້າງ UUID ທີ່ເປັນເອກະລັກທົ່ວໂລກໃນຫຼາຍຮູບແບບມາດຕະຖານ.
  - [citext](https://www.postgresql.org/docs/current/citext.html): ປະເພດສະຕຣິງທີ່ບໍ່ສັງເກດຕົວພິມໃຫຍ່-ນ້ອຍ, ມັກໃຊ້ສຳລັບອີເມວ ແລະ ຊື່ຜູ້ໃຊ້.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): ກຳຈັດສັນຍາລັກກຳກັບສຽງຂອງຕົວອັກສອນຫຼາຍພາສາ ເພື່ອໃຫ້ການຄົ້ນຫາເປັນໜຶ່ງດຽວກັນ.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): ຄຳນວນໄລຍະແກ້ໄຂຂອງສະຕຣິງ ແລະ ຄວາມຄ້າຍຄືກັນດ້ານການອອກສຽງ.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): ຈັດເກັບຊຸດຄູ່ຄີ-ຄ່າແບບເບົາໆໃນແຜງດຽວ.

  ນອກຈາກນີ້, ເອນຈິນຍັງຮອງຮັບການຄົ້ນຫາຂໍ້ຄວາມຄົບຖ້ວນໃນພາສາຈີນ ແລະ ຫຼາຍພາສາໂດຍກົງ, ພ້ອມທັງມີຊັ້ນເຂົ້າກັນໄດ້ຂອງ C ເພື່ອໃຫ້ສາມາດໂຫຼດພລັກອິນ PostgreSQL ພາຍນອກໄດ້ຕາມຄວາມຕ້ອງການ.

## ເອນຈິນຄີ-ຄ່າທີ່ສ້າງເທິງຈັດເກັບອັບເຈັກ

- ເອນຈິນແບບກະຈາຍສູງທີ່ອີງໃສ່ຈັດເກັບອັບເຈັກ (ອ້າງອີງ [SlateDB](https://github.com/slatedb/slatedb)):

  ຖານຂໍ້ມູນແບບດັ້ງເດີມຈະຂຽນແຜງ ແລະ ດັດຊະນີລົງໃນຊຸດໄຟລ໌ພາຍໃນເຄື່ອງໂດຍກົງ, ເຊິ່ງຖືກຈຳກັດໂດຍຄວາມຈຸຂອງເຄື່ອງດຽວ ແລະ ຈຳນວນຟາຍໄຟລ໌.

  AnyDB ອ້າງອີງແນວຄິດຂອງ [SlateDB](https://github.com/slatedb/slatedb), ໂດຍສ້າງເອນຈິນ LSM ແບບກະຈາຍສູງໂດຍກົງເທິງຊັ້ນຈັດເກັບອັບເຈັກ: ການຂຽນຈະລົງໃນບັນທຶກການຂຽນລ່ວງໜ້າກ່ອນ, ຫຼັງຈາກຂໍ້ມູນຖືກບັນທຶກລົງດິສແລ້ວຈະກາຍເປັນໄຟລ໌ຂໍ້ມູນແບບອັນດັບທີ່ບໍ່ສາມາດປ່ຽນແປງໄດ້ ແລະ ບັນຊີລາຍເວີຊັນ, ແລ້ວຈັດເກັບໄວ້ທັງໝົດໃນຊັ້ນຈັດເກັບອັບເຈັກ.

  ເມື່ອທຽບກັບຖານຂໍ້ມູນແບບກະຈາຍສູງທີ່ມີສາມສຳຮອງແບບດັ້ງເດີມ (ຂໍ້ມູນຖືກຈັດເກັບສາມສຳຮອງ ແລະ ທັງສາມຕ້ອງຖືກລວມເຂົ້າກັນຊ້ຳ), ການຈັດເກັບໂດຍກົງເທິງຊັ້ນຈັດເກັບອັບເຈັກຈະໄດ້ຮັບຂໍ້ດີຂອງຮັດແກ້ໄຂຄວາມຜິດພາດ ແລະ ການບີບອັດແບບໂປ່ງໃສໂດຍທຳມະຊາດ, ຊ່ວຍປະຢັດພື້ນທີ່ດິສໄດ້ຫຼາຍກວ່າເຄິ່ງໜຶ່ງ ແລະ ຍັງກຳຈັດການສູນເສຍພະລັງການຂຽນ ແລະ ການຄຳນວນທີ່ເກີດຈາກການລວມສຳຮອງຫຼາຍເທື່ອ.

  ການລວມໄຟລ໌ຂໍ້ມູນ ແລະ ການກຳຈັດຂໍ້ມູນທີ່ບໍ່ໃຊ້ແລ້ວໃນພື້ນຫຼັງຈຳເປັນຕ້ອງດຳເນີນພຽງເທື່ອດຽວ, ທັງຍັງສາມາດແບ່ງໄປໃຫ້ໂປຣເຊສແຍກຕ່າງຫາກ `anydb-compactd` ທີ່ຕິດຕັ້ງໄວ້ໃນເຄື່ອງລາຄາຖືກເຮັດແບບອະຊິງໂຣນໄດ້, ເພື່ອບໍ່ໃຫ້ຍຶດຊັບພະຍາກອນ CPU ແລະ ຄວາມກວ້າງແຖວຂອງດິສຈາກການສອບຖາມແບບອອນລາຍ.

- ການລວມຈັດເກັບອັບເຈັກ ແລະ ເອນຈິນຖານຂໍ້ມູນເຂົ້າກັນ ຊ່ວຍຫຼຸດຄ່າໃຊ້ຈ່າຍຈາກການເອີ້ນໄລຍະໄກ:

  ວິທີການ "ຖານຂໍ້ມູນບວກກັບຈັດເກັບອັບເຈັກເທິງຄລາວ" ທີ່ພົບເຫັນທົ່ວໄປໃນຕະຫຼາດ, ໃນທຸກຄັ້ງທີ່ບັນທຶກໄລຍ໌ລົງດິສ ຫຼື ດຶງຂໍ້ມູນເຢັນກັບຄືນ, ຈະຕ້ອງເອີ້ນໃຊ້ບໍລິການ S3 ພາຍນອກຜ່ານ HTTPS, ເຊິ່ງຕ້ອງຜ່ານການແກ້ໄຂ DNS, ການຈັບມືເພື່ອເຂົ້າລະຫັດ, ການຢັ້ງຢືນຕົວຕົນດ້ວຍລາຍເຊັນ ແລະ ການສົ່ງຕໍ່ຜ່ານเกตเวย์; ການຂໍຮ້ອງແຕ່ລະເທື່ອມັກໃຊ້ເວລາ 10 ຫາ 50 ມິລລິວິນາທີ, ແລະ ເວລາສ່ວນທ້າຍທີ່ຍາວອອກໄປມັກເຖິງ 50 ຫາ 150 ມິລລິວິນາທີຂຶ້ນໄປ, ພ້ອມທັງການຂຽນທີ່ເກີດຂຶ້ນເລື້ອຍໆຍັງສ້າງຄ່າໃຊ້ຈ່າຍຈາກການເອີ້ນ API ທີ່ສຳຄັນອີກດ້ວຍ.

  AnyDB ໄດ້ລວມຈັດເກັບອັບເຈັກ ແລະ ເອນຈິນຖານຂໍ້ມູນເຂົ້າກັນໃນລະບົບດຽວ, ເຊິ່ງຊ່ວຍຫຼີກລ່ຽງເສັ້ນທາງเกตเวย์ S3 ພາຍນອກໄດ້ຢ່າງສົມບູນ:

  ໃນເຄື່ອງດຽວ ຫຼື ເສີີບເນີທີ່ລວມການຄຳນວນ ແລະ ການຈັດເກັບເຂົ້າກັນ, ເອນຈິນຖານຂໍ້ມູນຈະເອີ້ນໃຊ້ຊັ້ນຈັດເກັບອັບເຈັກໂດຍກົງພາຍໃນໂປຣເຊສດຽວກັນ, ບໍ່ມີຄ່າໃຊ້ຈ່າຍຈາກການຫັນຂໍ້ມູນເປັນໄຣຕູຣໄຊແບບຜ່ານເຄືອຂ່າຍ, ແລະ ໃຊ້ການອ່ານ-ຂຽນ NVMe ພາຍໃນເຄື່ອງໂດຍກົງ, ເຮັດໃຫ້ການໄປ-ກັບແຕ່ລະເທື່ອໃຊ້ເວລາປະມານ 0.1 ຫາ 0.5 ມິລລິວິນາທີ.

  ໃນຄລັສເຕີຫຼາຍໂນດ, ເຖິງແມ່ນວ່າຈະອ່ານ-ຂຽນຂ້າມເຄື່ອງ, ໂນດຕ່າງໆກໍຍັງໃຊ້ການເຊື່ອມຕໍ່ໂຄງສ້າງ QUIC ແບບໄບນາຣີທີ່ເບົາໆເພື່ອສື່ສານກັນໂດຍກົງ (ໃນເຄືອຂ່າຍພາຍໃນຈະສົ່ງຂໍ້ມູນໂດຍກົງໂດຍບໍ່ເຂົ້າລະຫັດ ແລະ ໃຊ້ CRC32C ເພື່ອກວດສອບ, ສ່ວນຂ້າມເຄືອຂ່າຍສາທາລະນະຈະເປີດໃຊ້ TLS ເຂົ້າລະຫັດສອງທາງຕາມຄວາມຕ້ອງການ), ເຊິ່ງໃນເຄືອຂ່າຍທ້ອງຖິ່ນການໄປ-ກັບມັກໃຊ້ເວລາປະມານ 0.5 ຫາ 2 ມິລລິວິນາທີ.

  ຈາກການປະເມີນລວມ, ເມື່ອທຽບກັບສະຖາປັດຕະຍະກຳທີ່ເຊື່ອມຕໍ່ຈັດເກັບອັບເຈັກເທິງຄລາວພາຍນອກ, AnyDB ສາມາດຫຼຸດຄວາມຊັກຊ້າໃນສອງເສັ້ນທາງຫຼັກຄືການສົ່ງບັນທຶກທຸລະກຳລົງດິສ ແລະ ການດຶງຂໍ້ມູນເຢັນກັບຄືນໄດ້ປະມານ 10 ຫາ 50 ເທົ່າ (ຈາກຫຼາຍສິບມິລລິວິນາທີຫຼຸດລົງເຫຼືອຕ່ຳກວ່າໜຶ່ງມິລລິວິນາທີ ຫຼື 1 ຫາ 2 ມິລລິວິນາທີ), ພ້ອມທັງກຳຈັດຄ່າໃຊ້ຈ່າຍຈາກການຂໍຮ້ອງຕໍ່ຈັດເກັບອັບເຈັກພາຍນອກໄດ້ທັງໝົດ.

  ໃນການທົດສອບມາດຕະຖານ YCSB ດ້ວຍ CPU 8 ແກນ, ຄວາມຊັກຊ້າມາດຕະຖານກາງຂອງການສອບຖາມຈຸດ SQL ແບບຕົ້ນທາງ-ປາຍທາງຢູ່ທີ່ປະມານ 0.13 ມິລລິວິນາທີ, ສ່ວນຄວາມຊັກຊ້າມາດຕະຖານກາງຂອງບາດລົດທີ່ປະສົມທັງການອ່ານ ແລະ ການຂຽນຢູ່ທີ່ປະມານ 0.86 ມິລລິວິນາທີ, ເຊິ່ງປະສິດທິພາບການຕອບກັບໂດຍລວມໃກ້ຄຽງກັບຖານຂໍ້ມູນພາຍໃນເຄື່ອງ.

## ແຄຊສອງຊັ້ນແບບປະສົມ ແລະ ການອ່ານແບບເຢັນຕາມຄວາມຕ້ອງການ

- ແຄຊສອງຊັ້ນແບບປະສົມລະຫວ່າງໜ່ວຍຄວາມຈຳ ແລະ ດິສພາຍໃນເຄື່ອງ (ອ້າງອີງ [foyer](https://github.com/foyer-rs/foyer)):

  ເພື່ອໃຫ້ໄດ້ທັງຕົ້ນທຶນຕ່ຳ ແລະ ຄວາມຈຸບໍ່ຈຳກັດຂອງຈັດເກັບອັບເຈັກ, ພ້ອມທັງຄວາມຊັກຊ້າຕ່ຳຄືກັບຖານຂໍ້ມູນພາຍໃນເຄື່ອງ, ເອນຈິນຈຶ່ງໄດ້ນຳແນວຄິດຂອງ [foyer](https://github.com/foyer-rs/foyer) ມາໃຊ້ສ້າງແຄຊສອງຊັ້ນແບບປະສົມທີ່ບໍ່ຕ້ອງໃຊ້ລັອກສຳລັບແຕ່ລະແກນ.

  ຊັ້ນທຳອິດໃຊ້ແຄຊ `S3-FIFO` ໃນໜ່ວຍຄວາມຈຳ, ສ່ວນຊັ້ນທີສອງໃຊ້ແຄຊດິສ NVMe ໃນເຄື່ອງ, ແລະ ໃຊ້ຕົວກອງກັດຄວາມຖີ່ເພື່ອໃຫ້ມີແຕ່ບລັອກຂໍ້ມູນທີ່ຖືກເຂົ້າເຖິງຊ້ຳໆເທົ່ານັ້ນທີ່ຈະຖືກບັນທຶກລົງດິສ, ຫຼີກລ່ຽງບໍ່ໃຫ້ການສະແກນແຜງຂໍ້ມູນຂະໜາດໃຫຍ່ທີ່ເກີດຂຶ້ນບາງຄັ້ງບາງຄາວເຮັດໃຫ້ແຄຊທີ່ໃຊ້ງານເລື້ອຍໆເຕັມໄວ.

  ການຂໍຮ້ອງເພື່ອດຶງຂໍ້ມູນກັບຄືນຂອງບລັອກດຽວກັນທີ່ເກີດຂຶ້ນພ້ອມກັນຈະຖືກລວມ ແລະ ກຳຈັດຄວາມຊ້ຳໂດຍອັດຕະໂນມັດ, ເພື່ອປ້ອງກັນບໍ່ໃຫ້ການລົ້ມເຫຼວຂອງຂໍ້ມູນທີ່ນິຍົມໃຊ້ເຮັດໃຫ້ເກີດການພັງທະລາຍຂອງແຄຊ.

- ການອ່ານແບບເຢັນຕາມຄວາມຕ້ອງການແບບລະອຽດ:

  ເມື່ອການສອບຖາມແບບເຢັນບໍ່ພົບຂໍ້ມູນໃນແຄຊ, ບໍ່ຈຳເປັນຕ້ອງດຶງໄຟລ໌ຂໍ້ມູນທັງໝົດ.

  ສຳລັບການສອບຖາມຈຸດ, ຈະດຶງຂໍ້ມູນຢ່າງແມ່ນຍຳຕາມຂອບເຂດຂອງບລັອກຂໍ້ມູນມາດຕະຖານ 16 KB (ສາມາດປັບໄດ້ຈາກ 4 KB ຫາ 64 KB); ເມື່ອອ່ານສ່ວນທ້າຍຂອງໄຟລ໌ທີ່ຍັງບໍ່ເຄີຍອ່ານເປັນຄັ້ງທຳອິດ, ຈະດຶງດັດຊະນີ ແລະ ຕົວກອງກັດກັບຄືນພ້ອມກັນໃນຄັ້ງດຽວໃນຂະໜາດ 64 KB.

  ສ່ວນການສະແກນແບບຂອບເຂດຈະລວມບລັອກທີ່ຢູ່ຕິດກັນເປັນການອ່ານຕໍ່ເນື່ອງທີ່ມີຂະໜາດສູງສຸດ 1 MB, ເພື່ອປະສານຄວາມຊັກຊ້າໃນການເລີ່ມຕົ້ນແບບເຢັນ ແລະ ປະສິດທິພາບການສົ່ງຂໍ້ມູນແບບຕໍ່ເນື່ອງ.

## ການຄຳນວນແບບບໍ່ມີສະຖານະ ແລະ ການຮັບປະກັນການບັນທຶກຄົງຄັງ

- ຊັ້ນຄັດຄວາມບໍ່ມີສະຖານະ, ສາມາດຂະຫຍາຍ/ຫຍໍ້ໄດ້ທຸກເວລາ, ຕົກຕ່າງບໍ່ມີໜ້າທີ່:

  SQL gateway ທີ່ຮັບຜິດຊອບການເຊື່ອມຕໍ່ ແລະ ການ execute query ເປັນ stateless ແບບສົມບູນ, ບໍ່ຈັດ persistent data ໃດໆໃນ local, ສາມາດເພີ່ມ/ຫຼຸດ node ຕາມ traffic ທຸກເວລາ.

  KV compute nodes ທີ່ອ່ານ-ຂຽນ shard ກໍ່ບໍ່ອາໄສ local disk ເພື່ອຈັດ authoritative data: in-memory write buffer, two-level cache ແມ່ນແບ້ cache layer ທີ່ສາມາດຖອນໄດ້ທຸກເວລາ, node ບໍລິການ shard ໂດຍອາໄສ exclusive lease ເທົ່ານັ້ນ.

  ໂຊ້ດ compute ໃດໆຖືກຕັດໄຟຟ້າ, ຖືກ kill ຫຼືຢຸດບໍລິການໂດຍກົງ, ບໍ່ຕ້ອງການກູ້ໄພຕົນເອງ ຫຼື copy local disk.

  ຫຼັງຈາກ lease ຂອງ node ເກົ່າເຖິງກຳນົດ (default 15 ວິນາທີ, ສາມາດປັບຕາມຕ້ອງການ) ຫຼືຢຸດຕົນເອງແລ້ວສົ່ງຕໍ່, node ອື່ນໃນ cluster ຈະ auto-takeover shard: ກ່ອນຂຶ້ນ increment epoch number ໂດຍ atomic ໃນ object storage layer ເພື່ອຕັ້ງ fence, ຍືດຫາ delayed writes ທີ່ node ເກົ່າອາດເຫຼືອຢູ່ໂດຍກົງ ເພື່ອກັນ split-brain; ຈາກນັ້ນອ່ານ latest manifest ຈາກ object storage ແລະ replay unflushed logs, ກໍ່ສາມາດຟື້ນ service ໄດ້ໄວ.

- ການຮັບປະກັນ persistence (zero loss ຂອງ committed transactions):

  ການ commit transaction ທັງໝົດໃນ relational DB — ງ່າຍໆ single-shard ຫຼື cross-shard — ຖືກກົດດັນໃຫ້ໄປຜ່ານ synchronous group commit path: WAL ຈາກ multiple concurrent transactions ຖືກ merge ເປັນ batch, ຕ້ອງ wait ທັງ persistent write ເຂົ້າ object storage layer ແລະ receive confirmation ເຈົ້າ, ຈຶ່ງສາມາດສົ່ງ commit success ກັບ client ໄດ້.

  ໃນ multi-node cluster, logs ຈະຜ່ານ multi-machine redundancy ເຂົ້າ disk; ທັງໜ້າ client ຮັບ `COMMIT` success, ຕະກົ່ວ compute node ຕັດໄຟຟ້າໃນ millisecond ຕໍ່ໄປ, committed data ກໍ່ບໍ່ຫາຍໄປ (zero data loss), uncommitted transactions ຈະ auto-rollback ຫຼັງ fault recovery.

  KV engine ລຸ່ມລຸ່ມຍັງ hold optional asynchronous batch flush mode, ສູບສໍາລັບ cache-type scenarios ທີ່ສາມາດ tolerate ກາລັງເວລາສັ້ນໆຂອງ data loss ແລະ pursue maximum throughput, ໃນຂະນະທີ່ standard SQL transactions default ກັບ strict synchronous flush.

## ການຈັດການ distributed transactions

- ບໍ່ມີ central time server ແລະ multi-version snapshots:

  AnyDB ບໍ່ອາໄສ central time server ທີ່ແຍກ, ຕົ້ອງຕົວ central single-point bottleneck ແລະ extra round-trip ສໍາລັບ cross-node timestamp retrieval.

  ໂຊ້ດທຸກໂຕ້ໃຊ້ Hybrid Logical Clocks (HLC) ເພື່ອ generate globally monotonically increasing version timestamps, ການທັງໝົດເກັບເປັນ multi-version ໂດຍ key + timestamp, read requests ອ່ານ snapshot version ໂດຍກົງ, ອ່ານ-ຂຽນບໍ່ block ກັນ.

- local write buffer ແລະ lightweight savepoints:

  ການດັດແກ້ໃນ transaction execution ຖືກ cache ໃນ local overlay layer ກ່ອນ, ບໍ່ pollute underlying storage ກ່ອນ commit.

  nested `SAVEPOINT` ແລະ partial rollback ສົ່ງກັບ keys ທີ່ sub-transaction ເຈົ້າດັດແກ້, overhead ແມ່ນ proportional ກັບ sub-transaction change volume, ກິດຄໍາສໍາລັບ complex business logic ແລະ exception handling.

- ທາງດ່ວນບໍ່ຕ້ອງປະສານງານສຳລັບ shard ເອກະລັກ:

  ການສ່ວນໃຫຍ່ຂອງ single-DB ຫຼື single-shard transactions ບໍ່ຕ້ອງ trigger complex two-phase commit.

  ໃນ commit, ຖ້າ modifications ທັງໝົດຢູ່ໃນ shard ເກນກັນ, engine ຈະ validate write conflicts ແລະ preconditions serially ໃນ shard, ຂຽນ log ໂດຍ synchronous group commit ເທື່ອດຽວກໍ່ atomic effective, ບໍ່ມີ additional transaction state records, ບໍ່ມີ cross-node coordination overhead.

- ການ commit ສອງຂັ້ນຕາມຕ້ອງການສຳລັບ cross-shard:

  ເມື່ອ transaction ໃດໜຶ່ງ modify multiple shards ຮ່ວມກັນ, ຈະ auto-upgrade ເປັນ two-phase commit ທີ່ໃຊ້ primary key ເປັນ single atomic commit point:

  phase 1 (prepare): concurrently ຂຽນ persistent intent locks (record primary key location ແລະ expiration time) ແລະ pending records ເຂົ້າ participating shards ທັງໝົດ ແລະ sync flush to disk; ຖ້າ shard ໃດໜຶ່ງ detect conflict ຈະ immediate abort ແລະ clean up intent locks.

  phase 2 (primary key atomic commit): ຂຽນ committed status ແລະ commit timestamp ເຂົ້າ shard ທີ່ primary key ຢູ່ ແລະ sync flush to disk. ຂັ້ນຕອນນີ້ຖ້າສຳເລັດ, distributed transaction ທັງໝົດຈະ atomic effective; ຕະກົ່ວ coordinator node crash ໃນເວລານີ້, subsequent requests ທີ່ເຫັນ residual intent locks ຈະ auto-query primary key status, advance commit ຫຼື clean up expired locks.

  phase 3 (follower shard activation): concurrently ປ່ຽນ intent locks ຂອງ other participating shards ເປັນ formal data versions ແລະ clean up lock records.

- isolation levels ແລະ pessimistic row locks ທັງໝົດ:

  natively support PostgreSQL-standard `READ COMMITTED` (default, ກາວເມື່ອຍ sentence ອ່ານ latest committed snapshot), `REPEATABLE READ` (transaction-level snapshot isolation) ແລະ distributed `SERIALIZABLE` (commit ເວລາ validate read sets ແລະ predicate epochs, ກັນ write skew).

  ກໍ່ support `SELECT ... FOR UPDATE` ແລະ `FOR SHARE` pessimistic row locks, high-contention hot row updates ຈັດ queue ເພື່ອ lock ໂດຍກົງ, ຕົ້ອງຕົວ optimistic retry spinning.

## databases ແລະ tables ບໍ່ຈໍາກັດ

native PostgreSQL ທຸກໆ DB ຫຼື table ທີ່ສ້າງ, ຕ້ອງ create ກ່າວໂດຍໃໝ່, multiple physical files ແລະ copy system catalogs ໃນ file system, ໃຊ້ several MB ຂອງ disk ແລະ notable resident memory ແລະ file handles, ສ້າງເຖິງ tens of thousands ຈະ overwhelm nodes.

ໃນ AnyDB, ແຕ່ລະ organization, database ແລະ table ແມ່ນແບ້ lightweight numbered prefix ໃນ unified ordered key space, ການທັງໝົດ row data, indexes ແລະ system catalogs ເກັບເປັນ unified key-value encoding.

ການສ້າງ DB ແລະ tables ບໍ່ create physical files, ບໍ່ allocate ແຍກ process ຫື fixed memory pools: ສ້າງ empty organization ຫຼື empty database ໃໝ່, disk ເພີ່ມແຕ່ about 1 KB ຂອງ metadata; ສ້າງ empty table ໃໝ່, ເພີ່ມແຕ່ few hundred bytes ຂອງ table structure metadata.

runtime metadata ແລະ data blocks ເກັບ on demand, idle ແລ້ວ auto-evict. ຕະກົ່ວ cluster ມີ ລ້ານ of databases ແລະ tables ທີ່ agents ສ້າງ ແລະ ຢູ່ dormant ດົງ, ທີ່ບໍ່ມີ requests ອາດ be nearly zero memory overhead, ທີ່ມີ requests ຈະ response immediately, ທີ່ business surge ກໍ່ same underlying sharding mechanism auto scale out.

## roadmap ໄກໄປ

ໄປໜ້າຈະ expand Valkey, MariaDB ແລະ Oracle protocol support ທີ່ same foundation.

ນີ້ບໍ່ແມ່ນແບ້ ສັງບໍ່ multiple databases ເຂົ້າ same process, ແຕ່ແມ່ນ ສາມາດ ຈາກ underlying decoupled design:

- protocol ແລະ storage execution ທີ່ decoupled:

  object storage, distributed transaction KV, indexes, full-text search ແລະ general SQL query planner ແລະ executor, ທັງໝົດ decoupled ຈາກ specific database wire protocol.

  ເມື່ອ onboarding new database protocol, ຕ້ອງ implement ເມື່ອຍ network protocol ແລະ syntax dialect adaptation, ຈາກນັ້ນ reuse proven storage ແລະ execution engine ໂດຍກົງ.

- unified multi-tenancy ແລະ key space isolation:

  network listening, organization isolation, permission validation ແລະ real-time usage metering ຖືກ abstract ຕາມ engine type ຕັ້ງແຕ່ initial design, different protocols ເກັບ data ໃນ independent key space prefixes, ບໍ່ interfere ກັນ.

  ໄປໜ້າເມື່ອ enable multiple database protocols, ຍັງຕ້ອງ maintain ເມື່ອຍ storage cluster ແລະ operations system ເດື່ອນດຽວ, ບໍ່ຕ້ອງ deploy ແລະ backup ແຍກສໍາລັບ each database.

## ຂັ້ນຕອນຕໍ່ໄປ

- [function runtime ແລະ extension services](./runtime.md): ຈັບຕາມ same-process serverless functions, scheduled tasks ແລະ website backend infrastructure.
- [PostgreSQL provisioning ແລະ permissions](../pg/provision.md): ສ້າງ organizations, databases, roles ແລະ enable built-in extensions.
- [connections ແລະ daily usage](../pg/usage.md): ໃຊ້ `psql`, language drivers, vector search, scheduled tasks ແລະ billing queries.
- [production cluster](../deploy/cluster.md): ແຜ່ງ three-node high-availability ຫຼື storage-compute separated cluster.
