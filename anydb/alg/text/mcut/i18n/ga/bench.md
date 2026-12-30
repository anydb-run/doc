![Comparáid idir mcut agus leabharlanna deighilteoirí Rust príomhshrutha maidir le húsáid chuimhne agus tréchur ilteangach](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Ardán tástála iarbhír: **Apple M2 Max** (`darwin · arm64 · 本机实测 · bench profile (LTO=fat)`), gach innill á bailiú go scartha i bpróisis fho-thráthchórais neamhspleácha ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Inneall | Tosú fuar (ms) | Ghluaisne fhiúsach (KB) | RSS uasta (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Dáileachán sa staid sheasmhach |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 uair / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 uair / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 uair / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 uair / 662424 B |

- **Gluaisme nialasach fiúsach agus RSS an-íseal**: Níl `mcut-stream` / `mcut-sm` ag úsáid ach eipéadú leathanach inléamh amháin trína `&'static [u8]`, `Init Heap = 0.0 KB`, a shábháiltear ord máguirde cuimhne fhiosaigh i gcomparáid le `jieba-rs` (gluaisne 32.5 MB) agus `charabia` (gluaisne 44.7 MB).
- **Nialas dáileacháin ar an mbealach te**: Déanann an chomhéadain sreabhach `cut_each` `0` dáileachán gluaisne gach uair a ghearrtar doiciméad; cruthaíonn `jieba-rs` agus `charabia` `1` uaire agus míle uaire dáileachán gluaisne faoi seach gach comhar.
- **Clúdach iomlán ar Shínis shimplí, thraidisiúnta agus ar iolmheiteanga**: Tacaíonn `mcut-stream` agus `mcut-sm` go dúchasach le Shínis shimplí, Shínis thraidisiúnta, Seapáinis, Téalainnis agus téacs measctha seacht dteanga; ní áirítear Seapáinis le `charabia` faoi na gnéithe réamhshocraithe as líne, féach [mionsonraí iomlána na dtástálacha](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
