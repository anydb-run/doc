[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) asosidagi to‘rtta ma’lumotlar to‘plami (`log`, `mesh`, `minecraft_savedata`, `mk48`; baholash kodi [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) da mavjud) yordamida Apple M2 Max va AMD EPYC platformalarida `bitcode 0.6.9` bilan taqqoslanganda olingan geometrik o‘rtacha natijalar: dastlabki kodlash hajmi 33.2% ga kamaygan (`zlib` — 13.4%, `zstd` — 9.2%), deserializatsiya tezligi 1.25 baravar oshgan, `zstd` orqali ikkinchi marta siqish tezligi esa 2.15 baravar oshgan; har bir senariy bo‘yicha to‘liq tafsilotlar maqola oxiridagi «Uzayish baholash tafsilotlari» bo‘limida keltirilgan.

![Platformalararo serializatsiya, deserializatsiya va zstd siqish tezligi taqqoslashi](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kodlash hajmi va ikkilamchi siqish hajmi taqqoslashi](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Ikki platformadagi geometrik o'rtacha tezlashish koeffitsiyentlari (`bitcode / icode`; `1.00x` dan yuqori qiymat `icode` tezroq ekanini bildiradi):

| Platforma | Serializatsiya | Deserializatsiya | Qarzli dekoding | zstd siqish |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
