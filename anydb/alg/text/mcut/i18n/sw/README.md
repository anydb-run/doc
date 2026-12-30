# mcut

Kamati ya kugawa maneno ya zero-copy, ukumbushaji wa chini, mabadiliko ya juu, inayolung'ana lugha nyingi pamoja (Kichina cha Msumari, Kichina cha Kifalme, Kijapani, Kithayi, n.k.), kwa utambuzi kamili wa maandishi, kuamua nafasi ya kubwaa na hali za rasilimali zilizoepuka.

Maneno mapya na maneno ya kisasa ya mitandao ya kijamii yanagawanyika kwa asili bila vigezo vya mkono (kama `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Kwa maneno maalum ya mada tofauti kama `C++`, `Rust语言`, `GPT-4o模型` n.k., yanaweza kufungiwa neno kwa neno moja kwa kutumia kamati ya mtumiaji ya `.mdict` iliyoundwa mapema.

Inatoa tu kioo cha kuzungusha lugha nyingi kwa kiotomatiki: mfano wa neno kwa neno `MCUT` unaotumika palepale na `Cutter::builder()` inayoweza kurekebishwa zote zinafanya kazi kwa hali ya zero-cost static dispatch trait `Cut`. Crate ya mantiki kuu `mcut` na pakiti za modeli zinazoweza kuchaguliwa zilizogawanywa kwa lugha zimetenganishwa kabisa (kwa chaguo-msingi kimeunganishwa kamati kubwa ya maneno, pia inawezekana kuchagua kamati ndogo au kutoa nje kabisa); modeli zote zinapita kama `&'static [u8]` kupitia kupima kwa haja, kusimamisha chini kama zero-heap, kugundua kinachotumia njia ya haraka ya stack ya hiyozi peke yake + `fearless_simd` kugawa mipaka ya kudhibitisha, hali ya asili `cut_each` zero-heap, kamati yote `#![forbid(unsafe_code)]`.

## Uthibitishaji wa Ufanisi

${ ./bench.md }

## Matumizi na Hali za Kugawa Maneno

Mfano ufuatao una mantiki inayolingana na [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Mfano wa kutoa MCUT ya neno kwa neno unaoonyesha hali ya usahihi, kugawa maneno yote na hali ya utambuzi
  let text = "Mzigo wa Mto Yangtze wa Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Kutambua kiotomatiki lugha changamano, Kichina cha Kifalme na alama za Kiingereza/namba/toleo la
  let mixed = "Kuchunguza vipengele vya kodi ya Qdrant, Rust 1.85 inaruhusu UTF-8 na GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Kichina cha jadi na Kijapani na ukaguzi na injini ya utafutaji ya Rust 1.85 ya mchanganyiko";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Toleo la mtiririko la zero-heap, likibakisha wakati huo huo nafasi na tofauti ya bati ya alama za mada
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, dunia 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Kufunika kamari ya mtumiaji ya .mdict iliyoundwa mapema bila kuiga data (inaunga mkono maneno maalumu ya skripti mbalimbali kama vile lugha ya Rust / modeli ya GPT-4o)
  let owned = OwnedUserDict::from_word_li(["lugha ya Rust", "modeli ya GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Ninapenda kutumia lugha ya Rust kuita modeli ya GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Kuunganisha lugha mpya kupitia LangCut, ikibakisha wakati huo huo urambahali wa lugha nyingi pamoja
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Kuangalia taarifa ya takwimu za modeli tupu ya zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Hali za Kugawa Maneno

- `CutMode::Precise`: Kugawa neno kwa neno kwa mzunguko mmoja bora kwa alama za mipaka ya point, ikilung'ana lengo la TCC la Kithayi na mipaka ngumu ya kamati ya mtumiaji.
- `CutMode::Search`: Kwenye msingi wa maneno sahihi, kwa maneno yenye urefu zaidi ya herufi 2, kuongeza maneno ya 2/3 herufi yanayopata kamati; maneno mrefu yasiyopatikana katika kamati yanagawanywa kwa mipaka dhaifu baada ya kutenganishwa kwa thamani hasi, kuboresha kutafuta kinyume cha injini ya utambuzi.
- `CutMode::Full`: Kutaja kila usahihi wa prefix katika kamati (pamoja na kamati ya mtumiaji ya skrifi tofauti), inayofaa kwa uchambuzi wa usahihi wa kamati; hiyozi isiyo na usahihi wa kamati yanatambulishwa kwa herufi moja, Kijapani kwa sehemu ndogo za skrifi, Kithayi kwa klasi ya TCC.

Lugha zisizogawanywa kwa nafasi (Kikorea, Kiingereza, Kirusi, Kiarabu, Kigiriki, Kiyahudi, Devanagari, n.k.) katika hali za Precise na Search zinabaki zimebaki na alama za kutoa, dashi, mstari wa chini na muunganisho wa maelfu/desimali (kama `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), namba zote zimefungwa kama `TokenKind::Number`.

### Kugawanya na Kurudisha Pakiti za Kamati kwa Vipimo

Uznuni wa modeli umegawanywa kwa "lugha × ukubwa" kuwa pakiti 6 za data `#![no_std]` isiyothaminiwa, zinazojitokeza kwa kadi ya `dep:` kwa haja; baadaye kwa kupasa crate ya algoridi peke yake, kamati ya data si lazima kusikwa tena. Wakati vipimo vya kubwa/ndogo vya lugha moja vikifunguliwa pamoja (kama `--all-features` au matumizi ya pande mbili), chaguo cha kubwa kinatumiwa kwa kwanza na mshungikishaji anayafuta kodi tupu anaweza kutoa kamati ndogo:

| Vipimo / Pakiti ya kamati | Kamati / Ukubwa wa nafasi | Ukubwa asilia | Paki kwa kutuma (`gz`) | Kubaki kina uchambuzi `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，chaguo-msingi） | maneno 158,000 / visiweo 328,032 | 4.15 MiB | 2.12 MiB | Kisimi `0.9804`（mpaka `0.9930`）· Kijamii `0.9591` |
| `mcut_ja`（`ja`，chaguo-msingi） | maneno 60,000 / visiweo 161,960 | 2.09 MiB | 1.03 MiB | Kijapani `0.9843`（mpaka `0.9943`） |
| `mcut_th`（`th`，chaguo-msingi） | maneno 35,000 / visiweo 158,360 | 1.99 MiB | 1.00 MiB | Kitai `0.9214`（mpaka `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | maneno 48,000 / visiweo 101,360 | 1.35 MiB | 0.68 MiB | Kisimi `0.9162`（mpaka `0.9695`）· Kijamii `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | maneno 25,000 / visiweo 60,328 | 0.82 MiB | 0.39 MiB | Kijapani `0.9816`（mpaka `0.9933`） |
| `mcut_th_sm`（`th-sm`） | maneno 24,000 / visiweo 108,576 | 1.37 MiB | 0.68 MiB | Kitai `0.9015`（mpaka `0.9629`） |

- Sifa chaguo-msingi: `default = ["global", "lg"]` (huwezesha `MCUT` ya kimataifa na orodha kubwa ya maneno za `zh`/`ja`/`th`; jumla ya lugha tatu ni `8.23 MiB` asili / `4.15 MiB` `gz` kwa kupakua).
- Usindikaji mwepesi wa ukingo: `default-features = false, features = ["global", "sm"]` (jumla ya kamati ndogo za lugha tatu `3.54 MiB` asilia / `1.76 MiB` `gz` kutuma).
- Kurudisha na kuchanganya kwa lugha: inaruhusu kufungua `zh` peke yake, au kuchanganya kama `["global", "zh", "ja-sm"]`.
- Kurudisha nje ya mchanganyiko: `default-features = false` kutochanganyisha kabisa modeli na `MCUT`, kwa mshikamano na `Model::from_slice` / `UserDict::from_slice` kutoa moja kwa moja zero-copy kupitia `mmap` kwa muda wa utendaji; kwa kutumia `Cutter::builder().with_model(model)` kufunika lugha fulani, ukurasa wa `.rodata` wako siwa kutembelewa kabisa.

## Matokeo ya Kugawa Maneno kwa Masembo Maalumani ya Kichina

Zifuatazo ni toleo halisi la `MCUT` kwa `mcut_bench -- --sample` katika masembo ya Kichina yenye maana mwingi, masembo ya Kichina cha Kifalme na masembo yenye lugha nyingi pamoja:

| Maandishi ya asili | Hali ya Precise | Hali ya Search |
|---|---|---|
| Mzigo wa Mto Yangtze wa Nanjing | Nanjing / Mzigo wa Mto Yangtze | Nanjing / Nanjing / Mto Yangtze / mzigo / Mzigo wa Mto Yangtze |
| wale wanaoolewa na wasio bado kuolewa | kuoa / -a / na / bado / kuoa / -a | kuoa / -a / na / bado / kuoa / -a |
| Utafiti wa asili ya maisha | utafiti / maisha / -a / asili | utafiti / maisha / -a / asili |
| Maauzo ya mpira wa ping pong yameisha | mpira wa ping pong / maauzo / kumaliza | ping pong / mpira wa ping pong / maauzo / kumaliza |
| Siku ya mvua mgeni -aa siku -aa mgeni -aa si | siku ya mvua / -aa / mgeni / siku / -aa mgeni / -aa si | mvua / siku ya mvua / siku ya mvua / -aa / mgeni / siku / -aa mgeni / -aa si |
| Mzungumzaji mtoto wa MIIT kila mwezi unapita sehemu za wa chini lazima aonyeshe kwa mdomo mwenyewe kazi ya usanisi wa vipuri vya kiufundi kama visanduku 24 na kadhalika | kazi / ujaso / mtoto / shughuli / kila mwezi / kupita / wa chini / tawi / yote / lazima / kwa mdomo mwenyewe / kuonyesha / 24 / kundi / kisanduku / na kadhalika / ya kiufundi / vipuri / ya / usanisi / kazi | kazi / ujaso / mtoto / shughuli / kila mwezi / kupita / wa chini / tawi / yote / lazima / kwa mdomo mwenyewe / kuonyesha / 24 / kundi / kubadilishana / kisanduku / na kadhalika / teknolojia / ya kiufundi / vipuri / ya / usanisi / kazi |
| Benki ya Watu wa China imetangaza kupunguza kiwango cha hisiba ya akiba | Benki ya Watu wa China / kutangaza / kupunguza / akiba / hisiba / kiwango | China / watonzi / watu / benki / watonzi wa China / Benki ya Watu wa China / kutangaza / kupunguza / akiba / hisiba / hisiba / kiwango |
| Rust 1.85 inaruhusu UTF-8, GPT-4o na v1.20.3 ya utafutaji wa maandishi yote wa utendaji wa juu | Rust / 1.85 / inaruhusu / UTF-8 / GPT-4o / na / v1.20.3 / utendaji wa juu / maandishi yote / utafutaji | Rust / 1.85 / inaruhusu / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / na / v1.20.3 / v1 / 20 / 3 / utendaji / utendaji wa juu / maandishi yote / utafutaji |
| Nimetekeleza injini ya utafutaji kwa kutumia C++ na Rust | mimi / kutumia / C / na / Rust / lugha / kutekeleza / injini ya utafutaji | mimi / kutumia / C / na / Rust / lugha / kutekeleza / kutafuta / ndandazo / injini / injini ya utafutaji |
| Naenda Mzigo wa Mto Yangtze wa Nanjing leo. Kesho nitaifanya ukaguzi Tokyo. | leo / kwenda / Nanjing / Mzigo wa Mto Yangtze / kesho / ni / Tokyo / pale / ukaguzi / -a / -a | leo / kwenda / Nanjing / Nanjing / Mto Yangtze / mzigo / Mzigo wa Mto Yangtze / kesho / ni / Tokyo / pale / uk / aguzi / ukaguzi / -a / -a |
| Injini ya utafutaji wa Kichina cha jadi na mifumo ya hifadhi ya data ya akili ya kimetumi | cha jadi / Kichina / kutafuta / injini / na / akili ya kimetumi / hifadhi ya data / mfumo | cha jadi / Kichina / kutafuta / injini / na / akili / utajiri / akili ya kimetumi / data / hifadhi ya data / mfumo |
| Serikali ya mji wa Taipei inasukuma reli ya kasi ya juu na teknolojia ya usindikaji wa lugha asilia | Taipei / serikali / kusukuma / reli ya kasi ya juu / na / lugha asilia / usindikaji / teknolojia | Taipei / mji wa Taipei / serikali / kusukuma / kasi / reli / reli ya kasi ya juu / na / asilia / lugha / lugha asilia / usindikaji / teknolojia |
| Kichina cha Kitradisheni na Kijapani テスト pamoja na injini ya utafutaji mseto ya Rust 1.85 | Kichina cha Kitradisheni / Kichina / na / Japani / lugha / テスト / na / Rust / 1.85 / mseto / utafutaji / injini | Kichina cha Kitradisheni / Kichina / na / Japani / lugha / テス / スト / テスト / na / Rust / 1.85 / mseto / utafutaji / injini |

Maneno mapya na maneno ya sasa ya mitandao ya kijamii pia yanaweza kukatwa kwa asili bila kanuni za mkono (k.m. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Kwa maneno maalum ya kanda zinazofanana na mitunyaji kama `C++`, `Rust语言`, `GPT-4o模型`, unaweza kufunga neno kamili moja kwa moja kwa kutumia kamusi ya mtumiaji ya `.mdict` iliyojengwa awali (tazama hatua ya 4 sehemu iliyouli).

## Algoridi na Ubunifu

- Ufunguo wa mstari wa nukta kwa vekta za kikundi (PLC): inapambanua [Vaporetto](https://arxiv.org/abs/2406.17185) kuunganisha modeli ya kukata maneno kama viwango vya mstari kwenye mipaka kati ya herufi, na kuondoa kabisa mshina wa Viterbi na safu za heap zinazobadilika. Njia ya kawaida inatumia buffer ya stack ya mfululizo yenye nafu 128 saba pamoja na ukatishaji wa prefix kwa kundi la uamuzi wa mipaka wa [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8`; maneno mafupi ya Kanji za BMP tulivu hupitia njia ya haraka ya stack ndogo zaidi, kufafanua moja kwa moja kwa hatua za baiti 3, kubaka mbele biasi ya aina `HAN4`, na kutumia amri moja `wrapping_add` kwa kujumlisha chini ya kiangalizi cha kimahesabu cha kutokuwa na `i16` overflow, na kumbukumbu ya kitaalam ya ziada $O(1)$. Hali ya `Search` inarudisha matumizi ya matokeo ya kutofautisha maneno 2/3 kwenye kamusi yaliyopangwa kwenye bitmask za `u64`/`u128` wakati wa awamu ya uwekaji alama, na kuondoa kutafuta tena kwenye kamusi kwa maneno marefu.
- Mti wa prefix iliyojumuishwa (`FusedTrie`) wa SwissTable SWAR wenye nafu 8: kuchanganya uzito wa herufi moja, uzito wa 2/3-gram, na ukusanyaji wa prefix wa kamusi ya ngazi mbili kwenye muundo mmoja uliosimama usio na kopy, na kukagua kwa vipande vya nafu saba wakati wa kupakia, kukinga gharama ya kupanga sehemu na kugawanya kwenye njia ya moto. Kanji za BMP kwenye eneo la moto hupita kwa array ya direct mapping moja kwa moja ku ID ya herufi ya 14-bit iliyojikoa; jedwali la uzito wa herufi moja la baiti 4 linaloendelea kwenye L1 cache; nafu za uhamisho zenye kina ≥ 2 zinatumia ulinganisho wa pamoja wa lebo za 7-bit za SWAR isiyo na carry ya `u64` kwa kundi la nafu 8, takriban 95% ya utafutaji usio na matokeo huumia baada ya kupakia baiti ya udhibiti ya herufi moja bila kugusa jedwali kuu la nafu; nodi za ndani zinafanya kazi pamoja na bloon filter ya 20-bit ya watoto na biti 2 za ngazi ya nguvu ya kamusi, pamoja na prefetch ya software ya maneno 4 ya mbele ili kuficha uchelewushi wa kufikia kumbukumbu.
- Uchunguzi wa SIMD wa mipaka ya sentensi na usambazaji wa skrifi nyingi: Nyaraka isiyo na kana zinapatikana kupitia `fearless_simd` `u8x16` kwa uhukumu haraka wa sehemu nzima na kutoroka moja kwa moja kugawanya kwa sentensi; alama za CJK na alama za full-width zinatoka njia ya haraka ya mkoa kutoroka utafutaji wa Unicode mnyinginyo; nyaraka zilizomo kana zimechanganywa na kana na herufi 515 za Kichina-Kijapani zisizo na mkusanyiko (`O(1)` wakati wa kutakata `[u64; 328]` bitmap lookup) ikiteulia kiotomatiki njia ya Kichina, Kijapani au mchanganyiko ndani ya sentensi.
- Mfano wa trait ya zero-cost uliowasiliana: `Cut` inawasilisha `MCUT`, `Cutter`, `PlcSegmenter` pamoja; `LangCut` na `LangPack` zinapanua lugha mpya kupitia mnyororo wa generic wa wakati wa kutakata `LangChain<L, E>` (au slice/`Vec`); nafasi tupu ya kukaa `NoLang::IS_EMPTY` inaharibu nyanzi za ziada wakati wa kutakata.
- Muundo wa binary wa `.mcut` na `.mdict`: `.mcut` (kichwa cha faili cha bati 80 kinachomo uznuni wa kamati ya ngazi mbili bati 30 + jedwali la aina + `FusedTrie`) na `.mdict` (kichwa cha faili cha bati 32 + alama za skrifi mchanganyiko + Daciuk FST isiyodunguka ya chini kabisa) zote zimo na magic number, uhakiki wa nje ya mipaka wakati wa kupakia na checksum ya `ihash::hash32`; ukikidhiwa unaweza kutumia zero-copy kwa moja.

## Mafunzo ya nje na Kamati iliyoundwa Mapema

Kamusi iliyojengwa awali inaendelea kufuatilia na kuboreshwa, na maandishi ni ya hivi karibuni zaidi ikilinganishwa na kamusi ya maneno ya kawaida ya kimuongozo: isipokuwa na maandishi msingi ya `Ultra-FineWeb-zh`, `FineWeb-2` na Universal Dependencies, pia inayunganisha maneno ya sasa ya mitandao ya kijamii halisi kwenye [Bluesky](https://bsky.network/), na kuwezesha maneno mapya ya wakati wetu kama `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` kukatwa kwa usahihi mara moja bila mahitaji ya ziada.

Corpora kamili, crawlers na zana za mafunzo zimehifadhiwa peke yake kwa [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Usindikizaji wa maandishi ya kijamii uliofungamana na PageRank (`mcut_train crawl`): kujenga grafu ya ufuatiliaji wa lugha nyingi kwa kuunganisha mtiririko wa moja kwa moja na mbegu za mada, kuchuja akaunti zinazotumika kwa kutumia Personalized PageRank wenye ukweli wa mada (chaguo-msingi `min_follower = 10`, Kichina cha Kisimi na Kijamii hakuna mpaka, chochote kinachopatikana kinachukuliwa), kutoa akaunti zenye ushuhudia mdogo na ufuatiliaji wa wizi kisha kusimbwa kwa makundi ya lugha kama `data/{zh,zh-TW,ja,th}` kwa faili mmoja wa [NestedText](https://nestedtext.org/) (`.nt`) kwa kila mtu; kabla ya kuandika, kupunguzwa kwa mara kwa mara la posta asili na SimHash kwa kila mwandishi inatendeka kisheria na kuhimili sasisho za ziada kwa `last_rkey` katika pointi ya kukomaa.
- Kufuta mara mbili kwa hash ya maana (`mcut_train dedup`): Kutumia Charikar SimHash ya bit 64 na LSH ya sehemu 5 (umbali wa Hamming usiokwama 4 kuteule ushirikiano) kufuta mara mbili kati ya posts na kutenganisha sentensi zisizoweza kufikwa, ikitoa pamoja corpora stream yenye alama ya mwandishi kupima usambazaji kati ya waandishi.
- Kugundua maneno mapya ya stream mbili isiyo na msimamizi (`mcut_train mine`): Kuchanganya corpora za wavuti za shad nyingi na corpora za kijamii za waandishi wengi, kwa kutumia Min-Split ya kiasi (PMI), entropy ya mizingo ya kushoto na kulia ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), idadi ya aina za ukaribu ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) na murekebishaji wa kufuta mabadiliko ya C-value kugundua maneno mapya, na kutoa kupitia `filter/*.txt` na ukaguzi wa kamati ya binadamu kufuta vipande na kelele.
- Mipaka ya aina ya neno ya AutoPhrase + upeo wa neno MDL EM ulezi wa kujitambulisha (`mcut_train em-segment`): Kufuatilia [AutoPhrase](https://arxiv.org/abs/1702.04457) na Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), kwa kuingiza maneno mapya yenye uunganisho wa juu yanayopita ukaguzi wa mipaka ya aina ya neno na faida ya mchapishaji ya MDL ya upeo wa neno tu katika kamati, kufanya mizunguko 3 ya EM Viterbi ya kugawa upya na kuchanganya na maneno mapya ya kijamii ya Kichina cha Kifalme kwa njia ya OpenCC (`s2twp`/`s2hk`) kuzalisha kamati ya ngazi mbili ya msingi/mpanuka.
- L1-L2 SVM ya mstari na kufuta kwa kiwango cha athari (`mcut_train train`): Kutatua SVM ya mstari ya L1-regularized L2-loss kwa kusuka koordinei, kuchuja n-gram za faida ya juu kwa athari iliyopimwa na mzunguko $\sum |w| \cdot \sqrt{f}$ na kuweka kama `.mcut`.

Ukilazima kukusanya corpora za kijamii za hivi karibuni na kufunza upya kamati, fanya hatua zifuatazo:

```bash
# 1. Kuficha repo ya corpora na mafunzo aliyejitenga
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Kukusanya corpora za hivi karibuni za Bluesky kwa PageRank ya kuongezeka hadi data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Kufuta mara mbili kwa hash ya maana, kugundua maneno mapya ya stream mbili, EM ya kugawa upya na kufunza upya modeli 6 hadi mcut_dict
./script/train_all.sh

# 4. Ukaguzi wa kamati mpya ya OOV na ulinganisho wa kugawa maneno kwa modeli ya zamani na mpya (ongeza maneno ya kelele kwenye filter/zh.txt kisha rudi tena)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kutakata kamati ya maandishi kama kamati ya binary ya .mdict ya zero-copy, au kuangalia taarifa za takwimu za modeli/kamati
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Maelezo ya Uthibitishaji wa Ufanisi

${ ./bench/detail.md }
