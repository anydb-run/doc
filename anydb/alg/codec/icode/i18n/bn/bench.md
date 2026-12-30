[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-এর চারটি ডেটাসেট (`log`, `mesh`, `minecraft_savedata`, `mk48`) ভিত্তিকভাবে (মূল্যায়ন কোড দেখুন [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), Apple M2 Max ও AMD EPYC—দুটি প্ল্যাটফর্মে `bitcode 0.6.9`-এর সঙ্গে তুলনা করে প্রাপ্ত জ্যামিতিক গড়ের ফলাফল: মূল এনকোডিং আকার 33.2% কমেছে (`zlib`-এ 13.4%, `zstd`-এ 9.2% কমেছে), ডিকোডিং গতি 1.25x বেড়েছে, `zstd` দ্বিতীয়বার কম্প্রেস করার গতি 2.15x বেড়েছে; পূর্ণাঙ্গ পরিস্থিতিভিত্তিক বিস্তারিত তথ্য নিবন্ধের শেষে “পারফরম্যান্স মূল্যায়নের বিস্তারিত” অংশে দেখুন।

![বিভিন্ন প্ল্যাটফর্মে সিরিয়ালাইজেশন, ডিসিরিয়ালাইজেশন ও zstd কমপ্রেশনের গতি তুলনা](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![এনকোডিংয়ের আকার ও দ্বিতীয়বার কম্প্রেশনের পরের আকারের তুলনা](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

দুটি প্ল্যাটফর্মের জ্যামিতিক গড় গতিবৃদ্ধির অনুপাত (`bitcode / icode`; `1.00x`-এর বেশি হলে `icode` দ্রুত):

| প্ল্যাটফর্ম | সিরিয়ালাইজেশন | ডিসিরিয়ালাইজেশন | বোরো-ডিকোডিং | zstd কম্প্রেশন |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
