[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) پر مبنی چار ڈیٹا سیٹس (`log`، `mesh`، `minecraft_savedata`، `mk48`، جائزہ کوڈ کے لیے [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) دیکھیں) کے ذریعے Apple M2 Max اور AMD EPYC دونوں پلیٹ فارمز پر `bitcode 0.6.9` کے مقابلے میں حاصل کردہ جیومیٹریکی اوسط نتائج: اصل انکوڈنگ کے حجم میں 33.2% کمی (`zlib` میں 13.4%، `zstd` میں 9.2% کمی)، ڈی سیرلائزیشن میں 1.25x رفتار اضافہ، `zstd` کے ثانوی کمپریشن میں 2.15x رفتار اضافہ؛ مکمل منظرنامہ وار تفصیلات مضمون کے آخر میں موجود "کارکردگی جائزے کی تفصیلات" میں دیکھی جا سکتی ہیں۔

![کثیر پلیٹ فارم سیرلائزیشن، ڈی سیرلائزیشن اور zstd کمپریشن کی رفتار کا موازنہ](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![انکوڈنگ کے حجم اور ثانوی کمپریشن کے حجم کا موازنہ](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

دونوں پلیٹ فارمز پر جیومیٹریکی اوسط رفتار کا تناسب (`bitcode / icode`، جہاں `1.00x` سے زیادہ کا مطلب ہے کہ `icode` تیز تر ہے):

| پلیٹ فارم | سیرلائزیشن | ڈی سیرلائزیشن | بِرو جی ڈیکوڈنگ | zstd کمپریشن |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
