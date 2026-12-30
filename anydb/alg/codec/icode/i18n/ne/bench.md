[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) का चार समूह डेटासेट (`log`, `mesh`, `minecraft_savedata`, `mk48`; मूल्यांकन कोड [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) में देखें) के आधार पर, Apple M2 Max र AMD EPYC दुवै प्लेटफर्ममा `bitcode 0.6.9` सँग तुलना गर्दाको ज्यामितीय औसत परिणाम: मूल एन्कोडिङको आकार 33.2% घटेको (`zlib` ले 13.4% र `zstd` ले 9.2% घटाएको), डिजेरियलाइजेसन 1.25x तीव्र, `zstd` को दोस्रो चरणको कम्प्रेसन 2.15x तीव्र; सम्पूर्ण परिदृश्यअनुसारको विस्तृत विवरण लेखको अन्त्यमा रहेको «प्रदर्शन मूल्यांकनको विस्तृत विवरण» मा हेर्नुहोस्।

![प्लेटफर्म-पार सिरियलाइजेसन, डि-सिरियलाइजेसन र zstd कम्प्रेसन गति तुलना](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![एन्कोडिङ आकार र द्वितीय कम्प्रेसन आकार तुलना](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

द्वि-प्लेटफर्म ज्यामितीय औसत गति-वृद्धि अनुपात (`bitcode / icode`, `1.00x` भन्दा बढी भएमा `icode` छिटो छ):

| प्लेटफर्म | सेरियलाइजेसन | डिसेरियलाइजेसन | बोर-डिकोडिङ | zstd कम्प्रेसन |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
