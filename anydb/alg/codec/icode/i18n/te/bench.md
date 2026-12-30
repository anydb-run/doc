[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ఆధారంగా తయారుచేసిన నాలుగు డేటాసెట్‌లు (`log`, `mesh`, `minecraft_savedata`, `mk48`) ఉపయోగించి, [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)లోని మూల్యాంకన కోడ్‌తో Apple M2 Max మరియు AMD EPYC అనే రెండు ప్లాట్‌ఫారమ్‌లపై `bitcode 0.6.9`తో పోల్చిన భాగోత్తర మధ్యమార్గ ఫలితాలు: మూల ఎన్‌కోడింగ్ పరిమాణం 33.2% తగ్గింది (`zlib` 13.4% తగ్గింది, `zstd` 9.2% తగ్గింది), డీసీరియలైజేషన్ వేగం 1.25x పెరిగింది, `zstd`తో చేసే రెండోసారి కంప్రెషన్ వేగం 2.15x పెరిగింది. ప్రతి దృశ్యానికి సంబంధించిన పూర్తి వివరాలు వ్యాసం చివరలోని «పనితీరు మూల్యాంకన వివరాలు»లో ఇవ్వబడ్డాయి.

![ప్లాట్‌ఫారమ్‌ల మధ్య సీరియలైజేషన్, డీసీరియలైజేషన్ మరియు zstd కంప్రెషన్ వేగాల పోలిక](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![కోడింగ్ గాబిందం మరియు రెండవ దశ పీడిత గాబిందం పోలిక](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

రెండు ప్లాట్‌ఫార్మ్‌ల జ్యామితీయ సగటు వేగపెంపు నిష్పత్తి (`bitcode / icode`, `1.00x` కంటే ఎక్కువ అంటే `icode` వేగంగా ఉంటుంది):

| ప్లాట్‌ఫార్మ్ | సీరీలయిజేషన్ | డీసిరీలయిజేషన్ | బోరో డీకోడింగ్ | zstd పీడిత |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
