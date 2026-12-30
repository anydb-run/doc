![Comparáid idir mcut agus príomhleabharlanna deighilte focal Rust ó thaobh úsáid chuimhne agus tréchur ilteangach](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Ardán tástála iarbhír: **Apple M2 Max** (`darwin · arm64 · tástáil áitiúil · próifíl bench (LTO=fat)`), bailítear gach innill go scartha i fho-phróisis neamhspleácha ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Inneán | Túsáil fuar (ms) | Tógán Live tairseach (KB) | RSS is airde (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Dáileachán gach uair i staid chobhsaí |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 uair / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 uair / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 uair / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 uair / 662424 B |

- **Nialas tógán tairseach agus RSS an-íseach**: ní dhéanann `mcut-stream` / `mcut-sm` ach leagan léamh-díreach leathán trí `&'static [u8]`, `Init Heap = 0.0 KB`, ag sábháil ord mhaighre cuimhne fisiciúil i gcomparáid le `jieba-rs`（tógán 32.5 MB）agus `charabia`（tógán 44.7 MB）。
- **Nialas dáileachán tógán ar bhealach te**: dhéanann `cut_each` comhéagarspar sruthúil `0` dáileachán tógán in aghaidh gach roinnteachán doiciméid; glacann `jieba-rs` agus `charabia` `1` uair agus míle uair nó níos mó uair dáileachán tógán in aghaidh gach roinnteacháin, de réir a chéile。
- **Clúdach iomlán ar Shínis Shimplithe agus Theibideach, chomh maith le teangacha iolracha**: tá tacaíocht dhúchasach ag `mcut-stream` agus `mcut-sm` do Shínis Shimplithe, Shínis Theibideach, Seapáinis, Téaváinis agus teacsa measctha seacht dteanga; faoi na gnéithe réamhshocraithe as líne, níl Seapáinis san áireamh in `charabia` — féach [mionsonraí iomlána na dtástálacha](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
