[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) वर आधारित चार डेटासेट संचयांचा (`log`, `mesh`, `minecraft_savedata`, `mk48`; मूल्यांकन कोडसाठी [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) पाहा) Apple M2 Max आणि AMD EPYC या दोन्ही प्लॅटफॉर्मवर `bitcode 0.6.9` शी तुलना करून काढलेले भूमितीय सरासरी निष्कर्ष: मूळ एन्कोडिंगचा आकार 33.2% कमी झाला (`zlib` ने 13.4% आणि `zstd` ने 9.2% कमी केला), डीसीरियलायझेशनमध्ये 1.25x वेगवाढ झाली, तर `zstd` च्या द्वितीय-क्रमांकीय संपीडनात 2.15x वेगवाढ झाली. प्रत्येक परिदृश्याचा संपूर्ण तपशील लेखाच्या शेवटी दिलेल्या 「कार्यक्षमता मूल्यांकनाचा तपशील」 विभागात पाहा.

![प्लॅटफॉर्म-व्यापी सीरियलायझेशन, डीसीरियलायझेशन आणि zstd संपीडन वेगांची तुलना](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![एन्कोडिंग आकार आणि द्वितीय संपीडनाच्या आकाराची तुलना](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

दोन्ही प्लॅटफॉर्मवरील भूमितीय सरासरी वेगवाढीचे गुणोत्तर (`bitcode / icode`; `1.00x` पेक्षा जास्त असल्यास `icode` अधिक वेगवान आहे):

| प्लॅटफॉर्म | सीरियलायझेशन | डीसीरियलायझेशन | बॉरोड डिकोडिंग | zstd संपीडन |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
