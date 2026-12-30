Oinarritzat hartuta [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-ko datu-multzoak lau (`log`, `mesh`, `minecraft_savedata`, `mk48`; balorazio-kodea: [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), Apple M2 Max eta AMD EPYC bi plataformaetan `bitcode 0.6.9`-ren kontrako geometriko batez besteko emaitzak: kodeketa hutsaren bolumena %33.2 murriztu da (`zlib`-rekin %13.4 murriztu, `zstd`-rekin %9.2 murriztu), deserosketazioa 1.25x azkartu da, `zstd`-ren presio bigarren mailakoa 2.15x azkartu da; eskena-zehazki xehetasun osoak idatziaren amaierako «Errendimendu-ebaluazio xehetasunak» atalean daude.

![Plataforma anitzetako serializazioaren, desserializazioaren eta zstd konpresio-abiaduren alderaketa](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Kodearen bolumenaren eta bigarren mailako konpresioaren bolumenaren alderaketa](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Bi plataformetako batezbesteko geometrikoaren azelerazio-erlazioak (`bitcode / icode`; `1.00x`-etik handiagoak diren balioek `icode` azkarragoa dela adierazten dute):

| Plataforma | Serializazioa | Desserializazioa | Deskodeatzea maileguan | zstd konpresioa |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
