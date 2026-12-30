[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-ৰ চাৰিটা ডেটাছেট গোটৰ (`log`、`mesh`、`minecraft_savedata`、`mk48`；মূল্যায়ন ক’ডৰ বাবে [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) চাওক) ভিত্তিত, Apple M2 Max আৰু AMD EPYC—দুয়োটা প্লেটফৰ্মত `bitcode 0.6.9`-ৰ সৈতে তুলনা কৰা জ্যামিতিক গড়ৰ ফলাফল: মূল এনক’ডিংৰ আকাৰ 33.2% হ্ৰাস পাইছে (`zlib`-এ 13.4% আৰু `zstd`-এ 9.2% হ্ৰাস কৰিছে), ডিক’ডিং 1.25x দ্ৰুত হৈছে, আৰু `zstd`-ৰ দ্বিতীয়বাৰৰ কম্প্ৰেছন 2.15x দ্ৰুত হৈছে; প্ৰতিটো পৰিস্থিতিৰ সম্পূৰ্ণ বিৱৰণী লেখাৰ শেষত থকা 「কাৰ্যক্ষমতা মূল্যায়নৰ বিৱৰণী」ত চাওক।

![বহু-প্লেটফৰ্ম চেৰিয়ালাইজেশ্যন, ডি-চেৰিয়ালাইজেশ্যন আৰু zstd কম্প্ৰেছনৰ গতিৰ তুলনা](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![এনক'ডিংৰ আকাৰ আৰু দ্বিতীয়বাৰৰ কম্প্ৰেছনৰ আকাৰৰ তুলনা](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

দুয়োটা প্লেটফৰ্মৰ জ্যামিতিক গড় ত্বৰণ অনুপাত (`bitcode / icode`, `1.00x`-তকৈ বেছি হ'লে `icode` অধিক দ্ৰুত বুলি বুজায়):

| প্লেটফৰ্ম | সেৰিয়ালাইজেচন | ডিচেৰিয়ালাইজেচন | ব'ৰ'ড ডিকোডিং | zstd কম্প্ৰেছন |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
