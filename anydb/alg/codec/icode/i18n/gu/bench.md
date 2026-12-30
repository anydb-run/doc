[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ના ચાર ડેટાસેટ (`log`, `mesh`, `minecraft_savedata`, `mk48`; મૂલ્યાંકન કોડ માટે [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) જુઓ) પર આધારિત, Apple M2 Max અને AMD EPYC બંને પ્લેટફોર્મ પર, `bitcode 0.6.9` સાથેની સરખાવણીનું ભૂમિત્તિય મધ્યમ પરિણામ: મૂળ એન્કોડિંગ કદમાં 33.2% ઘટાડો (`zlib` માં 13.4% ઘટાડો, `zstd` માં 9.2% ઘટાડો), ડિસિરાઇલિઝેશન 1.25x ઝડપી, `zstd` સેકન્ડરી કમ્પ્રેશન 2.15x ઝડપી, સંપૂર્ણ સ્કેન-વાઇઝ વિગતો માટે લેખના અંતે「પ્રદર્શન મૂલ્યાંકન વિગતો」જુઓ.

![વિવિધ પ્લેટફોર્મ પર સીરિયલાઇઝેશન, ડીસીરિયલાઇઝેશન અને zstd કમ્પ્રેશનની ગતિની તુલના](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![એન્કોડિંગ કદ અને દ્વિતીય સંકોચન કદની તુલના](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

બંને પ્લેટફોર્મનો ભૂજક મધ્યાંક વેગવધારા ગુણોત્તર（`bitcode / icode`，`1.00x`થી વધુ હોય તો `icode` વધુ ઝડપી છે）：

| પ્લેટફોર્મ | સીરિયલાઇઝેશન | ડીસીરિયલાઇઝેશન | બોરો ડિકોડિંગ | zstd સંકોચન |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
