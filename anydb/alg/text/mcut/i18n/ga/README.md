# mcut

Leabharlann deighilte focal gan chóipeáil, le húsáid íseal cuimhne, le tríscaireacht ard, agus le tacaíocht do mheascán teangacha (Sínis Shimplithe, Sínis Thraidisiúnta, Seapáinis, Téalainnis, etc.), dírithe ar chuardach lántéacs, suiteomh aibhsithe agus cásanna ina bhfuil acmhainní teoranta.

Ní gá rialacha láimhe chun focail nua agus téarmaí teo sóisialta comhaimseartha a dheighilt go nádúrtha (m.sh. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). I gcás téarmaí speisialaithe tras-scripte ar nós `C++`, `Rust语言`, `GPT-4o模型`, is féidir an focal iomlán a shocrú go díreach trí fhoclóir úsáideora réamhthógtha `.mdict`.

Is suíomh aonair uathúil iolrúch-teanga atá á nochtadh: feidhmíonn an sampla iomráideach `MCUT` atá réidh chun úsáide agus `Cutter::builder()` in-choráilte araon an trait seachadta statach gan chostas `Cut`. Tá an crate loighic lárnach `mcut` dí-bheagaithe go hiomlán ó phacáisteacha samhaltúil roghnach a bhaineann le teanga (cód leabhair mhór leabaithe go bhonn, is féidir leabhar bheag a roghnú nó iad a bhaint amach go hiomlán le cónaí seachtrach); máipítear gach samhalt trína `&'static [u8]` gearrán léamh-amháin de réir iarraithe leathanach-easaimh, gan aon dháileáil stapa ag tosú fuar, úsáideann an réasúnaíocht slí gasta stuap fhíorhanach + `fearless_simd` chun teorainneacha a chinntiú go veictearáilte, gan aicheadh stapa in `cut_each` ag cobhsaíocht, agus `#![forbid(unsafe_code)]` ar fud an leabhair.

## Measúnáin Fheidhmiúcháin

${ ./bench.md }

## Úsáid agus Módanna Eitleánaithe

Tá an sampla seo thíos ag teacht go loighciúil le [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Taispeána ar an sampla iomráideach MCUT a fheidhmiú beacht, eitleánú iomlán agus mód seachra
  let text = "Droichead Mór an Chang Jiang i mBaile Naníng";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Aithint uathoibríoch teangacha measctha, Sinois fhormhéadaithe agus aithitheoirí Béarla/uimhreacha/leaganúin
  let mixed = "Tástáil aonaid le cód Qdrant, tacaíonn Rust 1.85 le UTF-8 agus GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Inneall lorgaigh measaíochta Cíneais Thuaslagtha, Seapaisis agus Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Aschur sráideach gan aicheadh stapa, ag coinníollacht spásanna agus tairseacha uimhriúla peirteáin
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Haló, an domhan 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Clúdach foclóire úsáideora .mdict préamhthógtha gan chóipeáil (tacaíocht do thearimí speisialta tras-scriobhtha amhail teanga Rust / samhail GPT-4o)
  let owned = OwnedUserDict::from_word_li(["teanga Rust", "mún GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Is maith liom teanga Rust a úsáid chun mún GPT-4o a ghlao", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Cuir teanga nua isteach trí LangCut, agus coinneáil an rútaigh mhalartach iolrúch-teanga leabaithe
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Haló, ສະບາຍດີ, Baile Naníng!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Féach ar staitisticí samhla fhalamh gan aicheadh
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Módanna Eitleánaithe

- `CutMode::Precise`: eitleánú uaslíne aon-threimhsiúil bunaithe ar scór teorainneacha phointí, le cosaint chluastíonch TCC Tealaigh agus teorainneacha crua dlíthe úsáideora.
- `CutMode::Search`: bunaithe ar fhocail bheachta, cúpláiltear foclóir-ábhar 2/3 theanga do fhocail níos faide ná 2 theanga; scaoiltear focail mhóra neamh-ghabhtha de réir tairseach diúltach mar theorainn láidir sula n-aistrítear an focal bunaidh, ag feabhsú gairde ctionach aird-inneach searchaigh.
- `CutMode::Full`: eolaíocht gach leithligh dhúblacha (lena n-áirítear dlíthe úsáideora idir-ghrúpa), oiriúnach do anailís ghabhála dlíthe; meath leathanach amháin do theanga Hans, meath eangach ginearálta do theanga Shasana, meath cluastíonch TCC do theanga Theilge.

I gcúigiúil gan suntas spásúil (Cóiréise, Béarla, Rúsais, Aarabach, Gréigis, Ebreach, Devanagari, srl.), coinnítear go huathoibríoch sa mhód beachta agus sa mhód seachra siosúil, caighdiúin, línte fada agus ceangail míleáin/deicheán in fhocail (m.sh. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), agus comharthaítear uimhreacha go aonruath mar `TokenKind::Number`.

### Peiceáil Cód Leabhair Deighilte agus Glanadh Gné

Peiceáiltear meáchain samhaltúil de réir "teanga × méid" ina 6 chrate sonraí `#![no_std]` gan spleacaí, faoi ghéataíocht ghéar `dep:` de réir iarraithe; sa todhchaí, nuair a fheabhsófar an crate algartaim amháin, ní gá donnchód dlíthe a ath-thochail. Nuair a bhíonn gné mhór/bheag an teanga chéanna ar siúl ag an am céanna (m.sh. `--all-features` nó meascán spleacaí iolracha), roghnaítear an leabharlann mhór go cuimsíoch agus cuirtear an leabharlann bheag in éag ag an nascadh:

| Gné / Pacáiste Cód | Méid Cód / Sliotáin | Méid Bhunaidh | Roinnt Comhbhrúite (`gz`) | Measúnú Coinnít `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, réamhshocraithe) | 158,000 focal / 328,032 slad | 4.15 MiB | 2.12 MiB | Simplithe `0.9804` (teorainn `0.9930`) · Traidisiúnta `0.9591` |
| `mcut_ja` (`ja`, réamhshocraithe) | 60,000 focal / 161,960 slad | 2.09 MiB | 1.03 MiB | Seapáinis `0.9843` (teorainn `0.9943`) |
| `mcut_th` (`th`, réamhshocraithe) | 35,000 focal / 158,360 slad | 1.99 MiB | 1.00 MiB | Téalainnis `0.9214` (teorainn `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 focal / 101,360 slad | 1.35 MiB | 0.68 MiB | Simplithe `0.9162` (teorainn `0.9695`) · Traidisiúnta `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 focal / 60,328 slad | 0.82 MiB | 0.39 MiB | Seapáinis `0.9816` (teorainn `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 focal / 108,576 slad | 1.37 MiB | 0.68 MiB | Téalainnis `0.9015` (teorainn `0.9629`) |

- Gnéithe réamhshocraithe: `default = ["global", "lg"]` (cumasaíonn sé `MCUT` domhanda agus na mórfhoclóirí `zh`/`ja`/`th`, iomlán trí theanga `8.23 MiB` amh / `4.15 MiB` `gz` íoslódáilte).
- Tógáil imeallach éadrom: `default-features = false, features = ["global", "sm"]` (iomlán foclóirí beaga na dtrí theanga `3.54 MiB` amh / `1.76 MiB` de `gz` le híoslódáil).
- Glanadh de réir teanga agus meascadh: tacaíonn le `zh` aonair amháin, nó meascú mar `["global", "zh", "ja-sm"]`.
- Gan aon leabaithe seachtrach: `default-features = false` gan aon leabaithe samhalt nó `MCUT`, le `Model::from_slice` / `UserDict::from_slice` chun gearráin `mmap` rianaíochta a mháipéad go díreach gan aicheadh; nuair a chuirtear teanga ar leith chun a bhfeidhmíonn `Cutter::builder().with_model(model)`, ní bhaintear le leathanaigh `.rodata` leabaithe achomhair.

## Éifeachtaí Eitleánaithe Ar Dhéantaí Comóin Bealaigh

Is é seo aschur `MCUT` a dhearbhóidh `mcut_bench -- --sample` i ngnáthchúigiúil amhailbearta, déantaí formhéadaithe agus déantaí iolrúch-teanga:

| Bunfhocal | Mód Beachta | Mód Seachra |
|---|---|---|
| Dross Bheanbhá Naonǰín | Bhaile Naonǰín / Dross na Ghean | Naonǰín / Bhaile Naonǰín / an Ghean / an Dross / Dross na Ghean |
| iad siúd atá pósta agus iad siúd nach bhfuil fós pósta | pósadh / de / agus / fós gan / pósadh / de | pósadh / de / agus / fós gan / pósadh / de |
| Taighd ar fhoinse na beatha | Taighd / ar / beatha / -a / foinse | Taighd / ar / beatha / -a / foinse |
| Gléas ping-pong ar díolachán: críochnaithe | Gléas ping-pong / díolachán / críochnaithe | Ping / pong / gléas ping-pong / díolachán / críochnaithe |
| Lá deataigh, iad a choinneáil, lá, iad a choinneáil, nach iad a choinneáil | Lá deataigh / choinneáil / a / lá / a choinneáil / nach iad a choinneáil | Déan / lá deataigh / lá deataigh / choinneáil / a / lá / a choinneáil / nach iad a choinneáil |
| Gach mí, caithfidh an t-foireann phríomhúil ar rann chomhaimseach a thuar go pearsanta obair suiteála 24 bhabhta agus gearraigh teicniúla eile don roinn fho-stiúirthe | Foirne / chomhaimseach / príomhúil / foireann / gach mí / trasna / fo-roinn / roinn / gach / caithfidh / pearsanta / tuar / 24 / bhabhta / gearraigh / etc. / teicniúil / gearraigh / -na / suiteála / obair | Foirne / chomhaimseach / príomhúil / foireann / gach mí / trasna / fo-roinn / roinn / gach / caithfidh / pearsanta / tuar / 24 / bhabhta / gearr / gearraigh / etc. / teicneolaíocht / teicniúil / gearraigh / -na / suiteála / obair |
| Fógraíonn Banc Muintir na Síne íslithe an ráta cúlchiste taisce | Banc Muintir na Síne / fógraíonn / ísligh / taisce / cúlchiste / ráta | An tSín / muintir / pobal / banc / Síneach / Banc Muintir na Síne / fógraíonn / ísligh / taisce / ullmhú / cúlchiste / ráta |
| Tacaíonn Rust 1.85 le UTF-8, GPT-4o agus v1.20.3 le cuardach lántéacs ardfheidhmíochta | Rust / 1.85 / tacaíocht / UTF-8 / GPT-4o / agus / v1.20.3 / ardfheidhmíocht / lántéacs / cuardach | Rust / 1.85 / tacaíocht / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / agus / v1.20.3 / v1 / 20 / 3 / feidhmíocht / ardfheidhmíocht / lántéacs / cuardach |
| Forbraím inneall lorgaigh i nC++ agus Rust | mé / in / C++ / le / Rust / teanga / forbraí / inneall lorgaigh | mé / in / C++ / le / Rust / teanga / forbraí / lorgaí / innéil / inneall lorgaigh |
| Imighinn inniu go Dross Bheanbhá Naonǰín. Déanfaidh mé tástáil sa Tokyo amárach. | inniu / imigh / Bhaile Naonǰín / Dross na Ghean / amárach / は / an Tokyo / で / tástáil / déanfaidh / mé | inniu / imigh / Naonǰín / Bhaile Naonǰín / an Ghean / an Dross / Dross na Ghean / amárach / は / an Tokyo / で / tást / tástáil / déanfaidh / mé |
| Inneall lorgaigh Cainte Tradáin agus córas sonraí ealaíon inntinn | Cainte Tradáin / lorg / in / in / inneall lorgaigh / le / ealaíon inntinn / sonraí / córas | Cainte / Tradáin / lorg / in / in / ealaíon / inntinn / ealaíon inntinn / sonraí / sonraí / córas |
| Cuimiltíonn Rialtas Baile Taipei iarrachd ard-leictreach agus teicneolaíocht próiseála teanga nádúrtha | Baile Taipei / Rialtas / cuimilte / ard-leictreach / le / teanga / nádúrtha / próiseáil / teicneolaíocht | Taipei / Baile Taipei / Rialtas / cuimilte / ard / leictreach / ard-leictreach / le / teanga / nádúrtha / teanga nádúrtha / próiseáil / teicneolaíocht |
| Inneall cuardaigh measctha Sínis Traidisiúnta agus Seapáinis テスト agus Rust 1.85 | Traidisiúnta / Sínis / agus / Seapán / teanga / テスト / agus / Rust / 1.85 / measctha / cuardach / inneall | Traidisiúnta / Sínis / agus / Seapán / teanga / テス / スト / テスト / agus / Rust / 1.85 / measctha / cuardach / inneall |

Is féidir focail nua agus téarmaí móréilimh shóisialta comhaimseartha a dheighilt go nádúrtha gan rialacha láimhe freisin (mar shampla `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Le haghaidh téarmaí sainise a thrasnaíonn scripteanna éagsúla ar nós `C++`, `Rust语言`, `GPT-4o模型`, is féidir iad a shocrú mar fhocail iomlána go díreach trí fhoclóir úsáideora réamhthógtha `.mdict` (féach céim 4 sa chuid roimhe seo).

## Algartam agus Deighilt

- Rogha sreabhach vectaithe poncúil líneach (PLC): Ag glacadh leideanna ó [Vaporetto](https://arxiv.org/abs/2406.17185), a mhúnlaíonn tokenaíocht mar scóráil líneach do gach bearna idir carachtair, agus a gcealaíonn go hiomlán grida Viterbi agus sraithe dinimiciúla stóip. Ar an mbealach ginearálta, úsáidtear buafair staca leanúnacha 128 slot seasta agus comhionannas imill bainte faoi `i16x8` de [fearless_simd](https://crates.io/crates/fearless_simd); téann frasaí gearra Han charactair BMP iomlána go dtí bealach tapa staca mhinimil, á gcódáil díreach le céim 3 bhit, le hleathnú `HAN4` tosaigh, agus á gcur in aghaidh le hufráthú aon-ordair `wrapping_add` faoi dheimhniú matamaiticiúil nach n-éiríonn `i16` thar bhlión, le cuimhne oibre bhreise tairiseach $O(1)$. Athúsáidtear, sa mhód `Search`, toradh bua díniméire 2/3-focail a chaighníúltar i scáthán bith `u64`/`u128` le linn céad scórála, agus seachaint ag glaoch an dara huair ar thábla le focail fhada.
- Crainn réimhe shuibhaithe 8 slot SWAR SwissTable (`FusedTrie`): A chuingíonn meáchain aonair, meáchain 2/3-gram, agus maaitseáil réimhe dháimhne díniméire san ábhar staiticiúil as-cópú céanna, agus a sheiceáil de réir mhionscagánna grúpa seasta slot le linn ré na nódála, seachaint roghnú agus costais roinnte ar an mbealach te. Léimtar carachtair Han BMP sa réim thé chuig ID carachtair chomhbhrúite 14 bhit trí chéim amháin sa chumraí dhíreach; tá cainte meáchain aonair 4 bhít buan sa chosán L1; úsáideann slóta aistrithe do dhíomhá ≥ 2 comparáid comhaimseach leibéil 7 bhit SWAR `u64` as-inbheadaithe 8 slot in aghaidh ghrúpa, agus deirtear go sroichtear ~95% de cheisteanna mí-thuara tar éis an tairim rialaithe aonair a lódáil gan an príomh-chomhad slóta a theagmáil; leathnaíonn gach nod inbhraite cláir Bloom 20 bhit do shíodhonnóid agus 2 bhít leibéil láidir/cosúil an diniméire, le préab-ghlasú bochtánach 4 fhocail chun an mhíniú cuimhne a chur ar an suíomh.
- Scanadh teorainneacha abairte SIMD agus rútaíocht idir-scriopta: a dheimhníonn `fearless_simd` `u8x16` an doiciméad gan Katakana i ngnáthchadhnas, téann sé thar lear codáip abairte gan athrú; íontróid CJK agus comharthaí lánchéimhe trí shlí ghasta eangacha, ag seachaint lorgánach Unicode mall; a dheimhníonn doiciméid le Katakana ar choinníoll Katakana in éine le 515 carachtar Hanach Sín-Seanaimhiúil (tábla bithmhíne `[u64; 328]` le `O(1)` ag am comhail), agus rútaíonn go huathoibríoch codáip mínmheasaithe, Siopais nó measctha laistigh d'abairt.
- Abstract trait ghinearálta gan chostas: aonraíonn `Cut` ionsaithreamhachta `MCUT`, `Cutter`, `PlcSegmenter`, agus a fheabhsaíonn `LangCut` agus `LangPack` teangacha nua tríd an gcadhnán ganearach comhail `LangChain<L, E>` (nó gearrán/`Vec`), agus scriobhann an áile nialas `NoLang::IS_EMPTY` braonacha breise ag am comhail.
- Formáidí biniúir `.mcut` agus `.mdict`: tá `.mcut` (ceannachad 80 bhyt a bhfuil meacnaí dlíthe dhá-ábhair 30 bhyt + tábla cineálacha + `FusedTrie` ann) agus `.mdict` (ceannachad 32 bhyt + comharthaí scriopta measctha + FST Daciuk is lú gan lúb) ar an dá cheann le huimhir mhaga, seiceáil as-chrioch ag barráil agus suim sheiceála `ihash::hash32`; nuair a rithann an seiceáil, is féidir tagairt gan aicheadh a dhéanamh.

## Traenáil As-Líne agus Dlís Roimhe

Coinnítear na foclóirí réamhthógtha á nuashonrú go leanúnach, agus bíonn an chorpas níos tráthúla ná na stór focal statacha traidisiúnta: seachas bunchorpas `Ultra-FineWeb-zh`, `FineWeb-2` agus Universal Dependencies, nasctar freisin le téarmaí móréilimh fíor-ama ó líonra sóisialta fíor [Bluesky](https://bsky.network/), ionas go ndéantar focail nua chomhaimseartha ar nós `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` a dheighilt go cruinn amach ón mbosca.

Tá an corpas iomlán, na cróiléirí agus na huirlisí oiliúna faoi óstáil neamhspleách ag [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Bailiú corpas sóisialta bunaithe ar PageRank (`mcut_train crawl`): ag comhcheangal sruthanna beo agus síolta téama chun graf caidrimh leanúna ilteangach a thógáil, trí Personalized PageRank atá íogair do théama a scagadh cuntais ghníomhacha (réamhshocraithe `min_follower = 10`, gan uasteorainn do Shínis Shimplithe agus Thraidisiúnta, a oiread agus atá ann a bhailiú), tar éis cuntais a bhfuil líon íseal postálacha acu agus cuntais a dhéanann spam ar leanúint a scagadh amach, de réir eolaire teanga `data/{zh,zh-TW,ja,th}` a stóráil mar chomhad [NestedText](https://nestedtext.org/) (`.nt`) amháin in aghaidh an duine; roimh scríobh, déantar díbhreithniú go huathoibríoch ar phoist bhunaidh laistigh de údar amháin agus ar SimHash, agus tacaítear le nuashonrú incriminteach ó phointe briseadh `last_rkey`.
- Dí-dhúbláil hais shéimeantaigh (`mcut_train dedup`): úsáidtear Charikar SimHash 64-giotán agus LSH 5 mhír (measfar cosúlacht nuair nach mó ná 4 an t-achar Hamming) chun dí-dhúbláil a dhéanamh trasna postálacha agus chun abairtí neamhspleácha a dheighilt; cuirtear amach san am céanna sruth corpais le haitheantóir údair chun an dáileadh trasna údar a thomhas.
- Mianadóireacht focal nua gan mhaoirseacht ar dhá shreabh (`mcut_train mine`): comhtháthaítear corpas gréasáin il-shard le sruth corpais shóisialta il-údar; aimsítear focail nua trí chomhfhaisnéis Min-Split (PMI), eantrópacht brainse clé/deas ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), líon na gcineálacha cóngarach ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) agus ceartú ionsú fo-théarmaí C-value a chomhcheangal; ansin déantar blúirí agus torann a scagadh trí `filter/*.txt` agus trí iniúchadh le liosta focal láimhe.
- Teorainneacha páirtchainte AutoPhrase + féindriogáil EM MDL ag leibhéal focal (`mcut_train em-segment`): ag tarraingt ar [AutoPhrase](https://arxiv.org/abs/1702.04457) agus Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), ní ionchorpraítear sa fhoclóir ach focail nua ard-chomhtháite a n-éireoidh leo sa tástáil ar theorainneacha páirtchainte agus ar ghnóthachan comhbhrúite MDL ag leibhéal focal; rithtear 3 bhabhta d’athdheighilt EM Viterbi agus, trí OpenCC (`s2twp`/`s2hk`) agus focail nua fhíorúla ó Shínis Thraidisiúnta na meán sóisialta a chomhtháthú, gintear foclóirí croí/leathnaithe dhá leibhéal.
- SVM líneach L1-L2 agus bearradh tionchair (`mcut_train train`): réitítear SVM líneach L2-chaillteanas le rialtacht L1 trí shliocht comhordanáidí; scagtar n-gramanna ardtorchair de réir tionchair ualaithe de réir minicíochta $\sum |w| \cdot \sqrt{f}$ agus déantar iad a chainníochtú agus a phacáistiú mar `.mcut`.

Nuair is gá an corpas sóisialta is déanaí a bhailiú go tráthrialta agus na foclóirí a athoiliúint agus a nuashonrú, lean na céimeanna seo a leanas:

```bash
# 1. Clónáil an corpas neamhspleách agus an stór oiliúna
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Bailigh go hincriminteach an corpas Bluesky is déanaí atá bunaithe ar PageRank chuig data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Dí-dhúbláil hais shéimeantaigh, mianadóireacht focal nua ar dhá shreabh, athdheighilt EM agus athoiliúint 6 mhúnla chuig mcut_dict
./script/train_all.sh

# 4. Déan iniúchadh ar an liosta focal OOV nua agus ar chomparáid deighilte focal idir mhúnlaí nua agus seana (cuir focail torainn leis an gcomhad filter/zh.txt agus rith arís)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Tiomsaigh an foclóir téacs ina fhoclóir dénártha `.mdict` gan chóipeáil, nó féach ar staitisticí na múnlaí/na bhfoclóirí
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Mionsonraí Measúnáin Fheidhmiúcháin

${ ./bench/detail.md }
