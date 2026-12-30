ផ្អែកលើសំណុំទិន្នន័យចំនួនបួនពី [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`、`mesh`、`minecraft_savedata`、`mk48` ដែលកូដវាយតម្លៃស្ថិតនៅក្នុង [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)) លើវេទិកាទាំងពីរ Apple M2 Max និង AMD EPYC បើប្រៀបធៀបជាមួយ `bitcode 0.6.9` លទ្ធផលមធ្យមធម្មជាតិបង្ហាញថា៖ ទំហំកូដបឋមថយចុះ 33.2% (`zlib` ថយចុះ 13.4% ហើយ `zstd` ថយចុះ 9.2%) ល្បឿនដេសេរីយ៉ាល់ឡាយកើន 1.25x ហើយការបង្កប់ជាលើកទីពីរដោយ `zstd` ក៏លឿនជាងមុន 2.15x។ សម្រាប់ព័ត៌មានលម្អិតតាមស្ថានភាពប្រើប្រាស់ទាំងមូល សូមមើលផ្នែក «លម្អិតការវាយតម្លៃប្រសិទ្ធភាព» នៅចុងអត្ថបទ។

![ការប្រៀបធៀបល្បឿនកូដកម្ម ដកកូដកម្ម និងបង្កប់ zstd ឆ្លងវេទិកា](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ការប្រៀបធៀបទំហំកូដ និងទំហំកូដក្រោយការបង្កត់ជាលើកទីពីរ](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

អត្រាបង្កើនល្បឿនមធ្យមធម្មជាតិលើវេទិកាទាំងពីរ（`bitcode / icode` ធំជាង `1.00x` មានន័យថា `icode` លឿនជាង）៖

| វេទិកា | សេរីយ៉ាល់ | ដកសេរីយ៉ាល់ | ដកកូដប្រើការយืม | ការបង្កត់ zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
