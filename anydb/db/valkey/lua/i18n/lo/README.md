# anydb_valkey_lua

AnyDB Valkey(Redis) ຮອງຮັບສະກຣິບ Lua 5.1 ແລະ Valkey 9 Function runtime, ອີງໃສ່ virtual machine ແບບ asynchronous ທີ່ບໍ່ໃຊ້ stack/register ແບບ cooperative ເພື່ອຂັບເຄື່ອນຄຳສັ່ງເກັບຂໍ້ມູນ, ເສຣູ thread pool ແລະ ເສຣູ cross-core blocking.

## ດ້ອຍສະເປາະແມ່ນ RESP2 ແລະ `setresp(3)` ເປີດໃຊ້ RESP3

- ອີງໃສ່ມາດຕະຖານ Valkey upstream, ທຸກຄັ້ງທີ່ເອີ້ນ `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` ຈະ initialise ສະພາບແວດລ້ອມດຳເນີນງານສະກຣິບດ້ວຍ RESP2 ເຮັບໂດຍອິດສະຫຼະ, ບໍ່ສືບທອດ ຫຼື ປົນເປື້ອນເວີຊັນໂປຣໂຕຄອລໃນລະດັບການເຊື່ອມຕໍ່ຂອງລູກຄ້າ.
- ພາຍໃນສະກຣິບ ແລະ Function ຈະຕິດຕັ້ງ global interface table ຂອງ `redis` ແລະ `server` ໄວ້ພ້ອມກັນ, ສາມາດໃຊ້ `redis.setresp(3)` ຫຼື `server.setresp(3)` ເພື່ອເປີດໃຊ້ RESP3 ແບບຊັດເຈນ (ສາມາດເອີ້ນ `setresp(2)` ເພື່ອກັບຄືນໃດກໍໄດ້), ຈາກນັ້ນ `call` / `pcall` ແລະ ຄ່າທີ່ສົ່ງຄືນຈະດຳເນີນການປ່ຽນຊະນິດຂໍ້ມູນສອງທິດທາງຕາມເວີຊັນໂປຣໂຕຄອລທີ່ໃໝ່ສຸດ.
- ໃນໂໝດ RESP3 ຮອງຮັບການແມັບຊະນິດພິເສດຄົບຊຸດ ເຊັ່ນ `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` ແລະ `{ set = ... }`; ເມື່ອສົ່ງຄືນໃຫ້ລູກຄ້າ ຈະເຂົ້າລະຫັດ ຫຼື ຫຼຸດລະດັບການສົ່ງອອກໂດຍອັດຕະໂນມັດຕາມເວີຊັນທີ່ສົນທະນາກັນໃນຊ່ວງການເຊື່ອມຕໍ່.
