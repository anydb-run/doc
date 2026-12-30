დაყრდნობით [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-ის ოთხ დეტასეტზე (`log`, `mesh`, `minecraft_savedata`, `mk48`; შეფასების კოდი იხ. [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), Apple M2 Max-ისა და AMD EPYC-ის ორ პლატფორმაზე, `bitcode 0.6.9`-თან შედარებით მიღებული გეომეტრიული საშუალო შედეგებია: საწყისი კოდირების მოცულობა შემცირდა 33.2%-ით (`zlib`-ით — 13.4%-ით, `zstd`-ით — 9.2%-ით), დესერიალიზაცია დაჩქარდა 1.25-ჯერ, ხოლო `zstd`-ით მეორეულმა კომპრესიამ 2.15-ჯერ დაჩქარდა. სრული დეტალები თითოეული სცენისთვის მოცემულია სტატიის ბოლოს, „მუშაობის შეფასების დეტალებში“.

![კროსპლატფორმული სერიალიზაციის, დესერიალიზაციისა და zstd კომპრესიის სიჩქარის შედარება](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![კოდირების მოცულობისა და მეორეული კომპრესიის მოცულობის შედარება](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ორი პლატფორმის გეომეტრიული საშუალო დაჩქარების კოეფიციენტები (`bitcode / icode`; `1.00x`-ზე მეტი ნიშნავს, რომ `icode` უფრო სწრაფია):

| პლატფორმა | სერიალიზაცია | დესერიალიზაცია | ჯიმითი დეკოდირება | zstd-ის კომპრესია |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
