# anydb_valkey_server

AnyDB Valkey(Redis) ເຊີບເວີແບບ stateless ໃຊ້ຫຼາຍ core, ສະໜັບສະໜູນການຈັດສັນຄຳຮ້ອງຂໍ, transaction `WATCH`/`MULTI`/`EXEC` ແບບ distributed, ຫ້ອງຈັດເກັບຂໍ້ມູນແບບ sparse ທີ່ບໍ່ມີຂອບເຂດ (`u64`), ACL ສຳລັບຫຼາຍ tenant ແລະ Pub/Sub ພື້ນກອງການແບບ cluster.

## ຍຸດທະສາດໂປຣໂຕຄອລລະດັບການເຊື່ອມຕໍ່ ແລະ ລະດັບສະກຣິບ

- ພອດຂອງ client ໃຫ້ບໍລິການພາຍນອກດ້ວຍ RESP2 ເປັນຄ່າເລີ່ມຕົ້ນ, ຮອງຮັບການສະຫຼັບ `HELLO 2` / `HELLO 3` ແບບ dynamic ແລະ ປັບຕົວໄປພ້ອມກັບ whitelist ຂອງຄຳສັ່ງໃນໂໝດ subscription, ການຕອບກັບແບບ blocking ແລະ ຮູບແບບຂອງ push frame.
- ເສັ້ນທາງການຈັດສັນ Lua ແລະ Function ຕາມລະດັບ server (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) ໃນຄ່າເລີ່ມຕົ້ນຈະເລີ່ມ host bridge ດ້ວຍ RESP2 ໃນແຕ່ລະຄັ້ງ, ເມື່ອສະກຣິບເອີ້ນ `redis.setresp(3)` / `server.setresp(3)` ກໍຈະສະຫຼັບເວີຊັນໂປຣໂຕຄອລຂອງ host, ແລ້ວຂຽນຕອບກັບຂອງ wire protocol ອອກໄປຕາມເວີຊັນທີ່ connection ນັ້ນໄດ້ negotiate ໃນທີ່ສຸດ, ຮອງຮັບຢ່າງຄົບຖ້ວນທັງການທີ່ connection ໃຊ້ RESP2 ດຳເນີນ function ແບບ RESP3 ແລະ ການທີ່ connection ໃຊ້ RESP3 ດຳເນີນ function ແບບ RESP2.
