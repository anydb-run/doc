[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) के चार डेटासेट समूहों (`log`, `mesh`, `minecraft_savedata`, `mk48`) के आधार पर (मूल्यांकन कोड के लिए [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) देखें), Apple M2 Max और AMD EPYC दोनों प्लेटफ़ॉर्मों पर `bitcode 0.6.9` की तुलना में ज्यामितीय औसत परिणाम: मूल एन्कोडिंग का आकार 33.2% कम हुआ (`zlib` से 13.4% और `zstd` से 9.2% कम), डीसीरियलाइज़ेशन 1.25 गुना तेज़ हुआ, और `zstd` के साथ द्वितीयक कंप्रेशन 2.15 गुना तेज़ हुआ। सभी परिदृश्यों का विस्तृत विवरण लेख के अंत में "प्रदर्शन मूल्यांकन का विस्तृत विवरण" अनुभाग में दिया गया है।

![क्रॉस-प्लेटफ़ॉर्म सीरियलाइज़ेशन, डीसीरियलाइज़ेशन और zstd कंप्रेशन गति की तुलना](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![एन्कोडेड आकार और द्वितीयक संपीडन आकार की तुलना](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

दोनों प्लेटफ़ॉर्म पर ज्यामितीय माध्यन गति अनुपात (`bitcode / icode`, `1.00x` से अधिक का अर्थ है कि `icode` तेज़ है):

| प्लेटफ़ॉर्म | सीरियलाइज़ेशन | डीसीरियलाइज़ेशन | लोन डिकोडिंग | zstd संपीडन |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
