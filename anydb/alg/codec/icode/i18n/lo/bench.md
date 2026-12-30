ອີງໃສ່ຊຸດຂໍ້ມູນສີ່ຊຸດຈາກ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; ລະຫັດສຳລັບການປະເມີນເບິ່ງໄດ້ທີ່ [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), ເມື່ອທຽບໃສ່ `bitcode 0.6.9` ເທິງສອງແພລດຟອມ Apple M2 Max ແລະ AMD EPYC, ຜົນຄ່າສະເລ່ຍເລຂາຄະນິດທີ່ໄດ້ແມ່ນ: ຂະໜາດຂອງການເຂົ້າລະຫັດດັ້ງເດີມຫຼຸດລົງ 33.2% (`zlib` ຫຼຸດ 13.4%, `zstd` ຫຼຸດ 9.2%), ການຖອດລະຫັດໄວຂຶ້ນ 1.25x, ແລະ ການບີບອັດຮອບທີສອງດ້ວຍ `zstd` ໄວຂຶ້ນ 2.15x; ສຳລັບລາຍລະອຽດຂອງການປະເມີນປະສິດທິພາບໃນແຕ່ລະສະຖານະການ, ເບິ່ງໄດ້ທີ່ທ້າຍບົດນີ້.

![ການທຽບຄວາມໄວຂອງການເຂົ້າລະຫັດ, ການຖອດລະຫັດ ແລະ ການບີບອັດ zstd ຂ້າມແພລດຟອມ](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ການປຽບທຽບຂະໜາດຂໍ້ມູນຫຼັງເຂົ້າລະຫັດ ແລະ ຫຼັງບີບອັດຄັ້ງ 2](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ອັດຕາການເລັ່ງລັດຄ່າສະເລ່ຍເລຂາຄະຕິ 2 ແພລດຟອມ (`bitcode / icode`, ຄ່າສູງກວ່າ `1.00x` ໝາຍຄວາມວ່າ `icode` ໄວກວ່າ):

| ແພລດຟອມ | ການເຂົ້າລະຫັດ | ການຖອດລະຫັດ | ການຖອດລະຫັດແບບຢືມໃຊ້ | ການບີບອັດ zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.3
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
