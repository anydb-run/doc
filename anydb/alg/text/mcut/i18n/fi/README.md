# mcut

Zero-copy, matala muistinkäyttö, korkea läpimeno, tukee monikielistä sekoitusta (yhdennetty kiina, perinteinen kiina, japani, thai jne.) tokenisointikirjastoa, joka on suunniteltu kokoelmatietohakuun, korostuksen paikallistamiseen ja resurssirajoitettuihin ympäristöihin.

Uudet sanat ja nykyaikaiset sosiaalisen median kuumat termit voi jakaa luonnollisesti ilman manuaalisia sääntöjä (esim. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Eriskirjoitusjärjestelmän alakohtaisten termien, kuten `C++`, `Rust语言`, `GPT-4o模型`, tapauksissa ennakkorakennettu `.mdict`-käyttäjäsanakirja voi lukita koko sanat suoraan.

Paljastaa vain yhdenmukaisen monikielisen automaattitunnistusliittymän: valmiiksi toimiva globaali instanssi `MCUT` ja määriteltävä `Cutter::builder()` molemmat toteuttavat nollakustokuluisen staattisen distribuiutin traitin `Cut`. Ydinlogiikan crate `mcut` on täysin irrotettu kielen mukaan jaetuista valinnaisista mallipaketeista (oletuksena upotettu suuri sanasto, vaihtoehtoisesti pienempi sanasto tai täysi poisto ulkoisella liitännällä); kaikki mallit kartoitetaan `&'static [u8]` vain-luku-sirteillä tarvittaessa viettelikartoituksella, kylmän käynnistyksen aikana ei pinoalustuksia, päättelyssä käytetään puhdasta kiinalaismielen merkkien pinopikareittiä + `fearless_simd`-vektoroitua rajapäätöstä, tasapainotilassa `cut_each` ilman pinoalustuksia, koko kirjastossa `#![forbid(unsafe_code)]`.

## Suorituskyvyn arviointi

${ ./bench.md }

## Käyttö ja tokenointimoodit

Seuraava esimerkki noudattaa samaa logiikkaa kuin [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Valmiiksi toimiva globaali instanssi MCUT: esimerkki täsmällisestä, täysjakaumasta ja haku-moodista
  let text = "Nanjingin Jangtse-joen silta";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Automaattinen tunnistus sekakielistä, perinteistä kiinaa sekä englantia, numeroita ja versiotunnuksia
  let mixed = "Qdrant-koodin yksikkötestaus, Rust 1.85 tukee UTF-8:aa ja GPT-4o:ta";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Perinteisen kiinan ja japanin testi sekä Rust 1.85 -yhdistelmähakukone";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Suoratoisto ilman pinoalustuksia, säilyttää välilyöntien ja välimerkkien tavukohdat
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, maailma 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Ennakkorakennetun .mdict-nollakopiokäyttäjäsanakirjan päivitys (tukee Rust-kieltä / GPT-4o-mallia ja muita skriptirajat ylittäviä erikoistermejä)
  let owned = OwnedUserDict::from_word_li(["Rust-kieli", "GPT-4o-malli"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Käytän mielelläni Rust-kieltä GPT-4o-mallin kutsumiseen", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Liitä uusia kieliä LangCut:n kautta ja säilytä sisäänrakennettu monikielinen seka-reititys
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello hei Nanjingin kaupunki!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Tutki nollakopioinnin tyhjän mallin tilastot
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenointimoodit

- `CutMode::Precise`: Yksisuuntainen optimaalinen tokenointi pistemäisten rajapisteiden pistoarvojen perusteella; suojaa thaimaalaisten TCC-ylimääräsuojauksia ja noudattaa käyttäjälauseen kiinteitä rajoja.
- `CutMode::Search`: Täsmällisten sanojen perusteella lisätään yli 2 merkin pituisille sanoille sanastosta löytyvät 2/3 merkin alisanat; sanastosta osumattomat pitkät rekisteröimättömät sanat jaetaan negatiivisen kynnyksen mukaan heikkoihin rajoihin ja tulostetaan alkuperäiset sanat, parantaen hakukoneen käänteisen indeksin löytämistä.
- `CutMode::Full`: Luetellaan kaikki sanaston etuliike-osoitukset (myös kirjoitustapoja ylittävät käyttäjälauseet), sopii sanaston osumien analyysiin; kiinalaismielen merkit ilman sanaston osumaa tokenoidaan yksittäisinä merkkeinä, japaninkieliset hienoina kirjoitustyyppisegmenttejä, thaimaalaisten TCC-ryhminä palautetaan.

Näissä kieliperheissä (korea, englanti, venäjä, arabi, kreikka, heprea, devanagari jne.) täsmällisessä ja haku-moodissa säilytetään automaattisesti sanan sisäiset yhdysviivat, yhdistysviivat, alaviivat sekä tuhannen- ja desimaalimerkkien yhteydet (kuten `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), ja numerot merkitään yhtenäisesti `TokenKind::Number`-tyyppisiksi.

### Sanaston kerrosparkaaminen ja ominaisuuksien leikkaus

Mallipainot jaetaan «kieli × koko» perusteella 6 itsenäiseen `#![no_std]`-datacraateen, jotka hankitaan `dep:`-ovien kautta tarvittaessa; myöhemmin, kun ainoastaan algoritmicrateä päivitetään, sanastodataa ei tarvitse ladata uudelleen. Jos saman kielen suuri/pieni ominaisuus on samanaikaisesti käytössä (kuten `--all-features` tai monien riippuvuuksien seka-analyysi), suuri sanasto valitaan additiivisesti etusijalle ja linkkerin kuollut koodin poisto poistaa pienen sanaston:

| Ominaisuus / sanastopaketti | Sanasto / paikan koko | Alkuperäinen koko | Pakattu ladata (`gz`) | Säilytetyt arvioidut `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, oletus) | 158 000 sanaa / 328 032 slotia | 4.15 MiB | 2.12 MiB | Yksinkertaistettu kiina `0.9804` (raja `0.9930`) · Perinteinen kiina `0.9591` |
| `mcut_ja` (`ja`, oletus) | 60 000 sanaa / 161 960 slotia | 2.09 MiB | 1.03 MiB | Japani `0.9843` (raja `0.9943`) |
| `mcut_th` (`th`, oletus) | 35 000 sanaa / 158 360 slotia | 1.99 MiB | 1.00 MiB | Thai `0.9214` (raja `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48 000 sanaa / 101 360 slotia | 1.35 MiB | 0.68 MiB | Yksinkertaistettu kiina `0.9162` (raja `0.9695`) · Perinteinen kiina `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25 000 sanaa / 60 328 slotia | 0.82 MiB | 0.39 MiB | Japani `0.9816` (raja `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24 000 sanaa / 108 576 slotia | 1.37 MiB | 0.68 MiB | Thai `0.9015` (raja `0.9629`) |

- Oletusominaisuudet: `default = ["global", "lg"]` (kattaa globaalit `MCUT` ja `zh`/`ja`/`th` laajat sanastot, kolmen kielialueen yhteensä `8.23 MiB` alkuperäinen / `4.15 MiB` `gz`-lataus).
- Kevyt reunarakennus: `default-features = false, features = ["global", "sm"]` (kolmen kielen pienet sanastot yhteensä `3.54 MiB` alkuperäinen / `1.76 MiB` `gz`-lataus).
- Kielikohtainen leikkaus ja sekoitus: tuetaan yksittäistä `zh`-käyttöä tai sekoitusta kuten `["global", "zh", "ja-sm"]`.
- Ulkopuolinen nollaupotus: `default-features = false` ei upota malleja eikä `MCUT`:tä, yhdessä `Model::from_slice` / `UserDict::from_slice` suoraan nollakopioinnilla ajonaikaisen `mmap`-sirren kartoittaminen; kun `Cutter::builder().with_model(model)` ohittaa jonkin kielen, vastaava sisäänrakennettu `.rodata`-sivu ei koskaan tarkastella.

## Kiinalaismielen tyypillisten lauseiden tokenointi

Alla on `mcut_bench -- --sample`-testauksen `MCUT` tyypillisissä kiinalaismielen kaksiselitteisissä lauseissa, perinteisissä lauseissa ja monikielisissä sekalauseissa tuottamat tulokset:

| Alkuperäinen | Precise-moodi | Search-moodi |
|---|---|---|
| Nanjingin Jangtse-joen silta | Nanjingin kaupunki / Jangtse-joen silta | Nanjing / Nanjingin kaupunki / Jangtse / suuri silta / Jangtse-joen silta |
| Avioituneet ja avioitumattomat | avioituneet / ja / avioitumattomat | avioituneet / ja / avioitumattomat |
| Elämän alkuperän tutkiminen | tutkimus / elämä / genetiivipartikkeli / alkuperä | tutkimus / elämä / genetiivipartikkeli / alkuperä |
| Pingispallojen huutokauppa on päättynyt | pingispallo / huutokauppa / päättynyt | pingis / pingispallo / huutokauppa / päättynyt |
| Sateinen päivä pidättää vieraan, taivas pidättää ihmisen, minä en | sateinen päivä / pidättää / vieras / taivas / pitää ihmisen / ei pidätä | sataa / sadeilma / sateinen päivä / pidättää / vieras / taivas / pitää ihmisen / ei pidätä |
| Teollisuus- ja tietotekniikkaosaston naisvirkailija antaa joka kuukausi alaosastojen ohi kulkiessaan henkilökohtaisesti ohjeet 24-porttisten kytkinten ja muiden teknisten laitteiden asentamiseksi | teollisuus / tieto / neitsyt / virkailija / joka kuukausi / kulkea ohi / alainen / osasto / kaikki / täytyy / henkilökohtaisesti / ohjeistaa / 24 / porttia / kytkin / jne. / tekninen / laite / genetiivipartikkeli / asennus / työ | teollisuus / tieto / neitsyt / virkailija / joka kuukausi / kulkea ohi / alainen / osasto / kaikki / täytyy / henkilökohtaisesti / ohjeistaa / 24 / porttia / vaihto / kytkin / jne. / tekniikka / tekninen / laite / genetiivipartikkeli / asennus / työ |
| Keskuspankki julisti talletusvarausmääräyksen lasken | Keskuspankki / julisti / laski / talletus / varaus / määrä | Kiina / kiinalainen / kansa / pankki / kiinalainen / Keskuspankki / julisti / laski / talletus / varaus / varausmäärä / määrä |
| Rust 1.85 tukee UTF-8:aa, GPT-4oa ja v1.20.3 tehokasta kokoelmatietohakua | Rust / 1.85 / tukee / UTF-8 / GPT-4o / ja / v1.20.3 / tehokas / kokoelmatietohaku | Rust / 1.85 / tukee / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / ja / v1.20.3 / v1 / 20 / 3 / suorituskyky / tehokas / kokoelmatietohaku |
| Kehitän hakukoneita C++:lla ja Rust-kielellä | minä / käyttäen / C / ja / Rust / kieli / kehittää / hakukone | minä / käyttäen / C / ja / Rust / kieli / kehittää / haku / indeksi / moottori / hakukone |
| Tänään menen Nanjingin Jangtse-joen sillalle. Huomenna testaan Tokiossa. | tänään / mennä / Nanjingin kaupunki / Jangtse-joen silta / huomenna / aihepartikkeli / Tokio / paikallispartikkeli / testi / tehdä / kohteliaisuusmuoto | tänään / mennä / Nanjing / Nanjingin kaupunki / Jangtse / suuri silta / Jangtse-joen silta / huomenna / aihepartikkeli / Tokio / paikallispartikkeli / te / sti / testi / tehdä / kohteliaisuusmuoto |
| Perinteisen kiinan hakukone ja tekoälytietokantajärjestelmä | perinteinen kirjoitus / kiina / haku / moottori / ja / tekoäly / tietokanta / järjestelmä | perinteinen kirjoitus / kiina / haku / moottori / ja / keinotekoinen / äly / tekoäly / aineisto / tietokanta / järjestelmä |
| Taipein kaupunginhallitus edistää suurnopeusrautateitä ja luonnollisen kielen käsittelyteknologiaa | Taipein kaupunki / hallitus / edistää / suurnopeusrautatie / ja / luonnollinen kieli / käsittely / teknologia | Taipei / Taipein kaupunki / hallitus / edistää / suuri nopeus / rautatie / suurnopeusrautatie / ja / luonto / kieli / luonnollinen kieli / käsittely / teknologia |
| Perinteinen kiina ja japani-testi sekä Rust 1.85 -yhdistelmähakukone | Perinteinen / kiina / ja / Japani / kieli / testi / sekä / Rust / 1.85 / yhdistelmä / haku / kone | Perinteinen / kiina / ja / Japani / kieli / Tes / sto / testi / sekä / Rust / 1.85 / yhdistelmä / haku / kone |

Uudet sanat ja nykypäivän sosiaalisen median buzzwords voi jakaa luonnollisesti ilman manuaalisia sääntöjä (esim. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Kirjoitusjärjestelmiä ylittäviä aluetaitoja kuten `C++`, `Rust语言`, `GPT-4o模型` voi lukita kokonaissanoiksi ennalta rakennetuilla `.mdict`-käyttäjäsanastoilla (ks. edellinen osio, vaihe 4).

## Algoritmi ja suunnittelu

- Block-vectorsointiin perustuva pistemäinen lineaarinen luokittelija (PLC): [Vaporetton](https://arxiv.org/abs/2406.17185) innoittamana tokenisaatio mallinnetaan lineaarisena pisteytyksenä jokaisessa merkkivälissä, jolloin Viterbin ruudukko ja kasan dynaamiset taulut poistetaan kokonaan. Tavanomainen polku käyttää kiinteää 128 paikan peräkkäistä kaskuspuffia ja [fearless_simd](https://crates.io/crates/fearless_simd) -kirjaston `i16x8`-vetorointia etuliitteen leikkauksessa erärajien tunnistamisessa; puhtaiden BMP-merkkien lyhyet lauseet ohjautuvat yksinkertaisimpaan kaspikapolkuun, jossa dekoodataan suoraan 3 tavun askeleilla, `HAN4`-tyypin väärinto on ennakkolaskettu ja matemattisesti todistetun `i16`-ylitulien puuttuessa yhden komennon `wrapping_add`-summaus voidaan suorittaa; lisätyömuisti on vakio $O(1)$. `Search`-tila hyödyntää pisteytysvaiheessa `u64`/`u128`-bittimaskeihin tallennettuja 2/3 merkin sanaston osumia, jolloin pitkien sanojen sekundaarinen tauluhaku poistuu.
- 8 paikan SWAR SwissTable -sulautettu etuliitetyö (`FusedTrie`): yksimerkkiset painot, 2/3-gram-painot ja kaksitasoiset sanaston etuliitetunteminen sulautetaan samaan staattiseen kopioimattomaan rakenteeseen, ja latausvaiheessa suoritetaan kiinteiden paikkaryhmien leikkausvalidointi, jotta kuuman polun segmentointia ja jakolaskuja ei tarvita. Kuumalla alueella BMP-kiinankirjainmerkit kuvataan suorahakutaulusta yhdellä askeleella 14-bittisiin kompakteihin merkkikoodiin; 4 tavun yksimerkkiset painotaulut pysyvät L1-välimuistissa; syvyydeltään ≥ 2 siirtopaikat käyttävät 8 paikan ryhmissä `u64`-vetoista varatonta SWAR-teknologiaa 7-bittiset tunnisteet rinnakkaisvertailuun, ja noin 95 % osumattomista kyselyistä lopetetetaan jo yksimerkkisen ohjaustavun latauksen jälkeen päätaulua koskematta; sisäisät solmut sisältävät lisäksi 20-bittisen alisolmun Brouillon-suodattimen ja 2-bittiset sanaston voimakkuustason bittiset, yhdessä 4 merkin ennakoivan ohjelmistoprekäytötietää, jolla piilotetaan muistijouhtumisen viiveet.
- SIMD-lauseen rajan skannaus ja kirjoitusjärjestelmien välillä reititys: Kana-symboleja sisältämättömät dokumentit ohittavat lauseittain jakamisen suoraan `fearless_simd` `u8x16`-kokonaiset kappaleen nopean päätöksen kautta; CJK-välimerkit ja täysleveysymbolit ohittavat Unicode-nolukoiden hakeen välitunnepikapolun kautta; kanaa sisältävät dokumentit yhdistyvät kana- ja 515 Kiinan ja Japanin keskinäisten CJK-merkin (`O(1)` käännösaikainen `[u64; 328]` bittikartan haku) avulla ja tunnista automaattisesti Kiina, Japani tai lauseen sisäinen sekapaketin reititys.
- Yhdenmukainen nollakustokuluisen trait-abstraktio: `Cut` yhdistää `MCUT`, `Cutter` ja `PlcSegmenter`-portit, `LangCut` ja `LangPack` laajentavat uudet kielet käännösaikaisen genetiikkaketjun `LangChain<L, E>` (tai slice/`Vec`) kautta, nollakoon paikanvartija `NoLang::IS_EMPTY` poistaa ylimääräiset haarat käännösaikana.
- `.mcut` ja `.mdict` binäärimuodot: `.mcut` (80 tavun tiedostonsiru sisältää 30 tavun kaksitasoinen sanaston painot + tyyppitaulukko + `FusedTrie`) ja `.mdict` (32 tavun tiedostonsiru + sekakirjoitusmerkit + Daciuk-minimi syllogistinen FST) molemmat sisältävät maagisen numeron, latausvaiheissa rajarikkovien tarkistukset ja `ihash::hash32` tarkistussummat, tarkistuksen läpäisemisen jälkeen nollakopioinnin viittaus on mahdollinen.

## Offline-oppiminen ja ennalta rakennettu sanasto

Ennalta rakennetut sanastot iteroidaan jatkuvasti, ja aineiston päivitys on perinteisiä staattisia sanastoja ajallisempaa: perusaineistojen `Ultra-FineWeb-zh`, `FineWeb-2` ja Universal Dependencies lisäksi [Blueskyyn](https://bsky.network/) liitetään reaaliaikaisia sosiaalisen median buzzword-sanoja, jolloin nykyiset uudet sanat kuten `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` jakaantuvat tarkasti suoraan käytössä.

Kokoelma, robotit ja koulutustyökalut ovat erikseen isännöity osoitteessa [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- PageRank-pohjainen sosiaalinen aineiston keruu (`mcut_train crawl`): yhdistää livestream-virrat ja teemasieleet monikielisen seuraussuhteiden graafin rakentamiseen, suodattaa aktiiviset tilit teemaherkkällä Personalized PageRankilla (oletus `min_follower = 10`, yksinkertaistellulle ja perinteiselle kiinalle ei ylärajaa – kerätään niin paljon kuin mahdollista), suodattaa matalan julkaisemäärän ja seurausbotti-tilet, ja tallentaa kielen mukaisiin hakemustoihin `data/{zh,zh-TW,ja,th}`, joissa jokaisella käyttäjällä on oma [NestedText](https://nestedtext.org/)-tiedosto (`.nt`); kirjoituksen yhteydessä suoritetaan automaattisesti yhden käyttäjän sisäinen alkuperäisten julkaisujen ja SimHash-pohjainen duplikaattien poisto, ja tuetaan `last_rkey`-pohjaista katkonnan jatkamista.
- Semanttinen hajautusduplikaatio (`mcut_train dedup`): käytetään 64-bittistä Charikar SimHashia ja 5-segmenttistä LSH:tä (Hamingin etäisyys enintään 4 määrittää samankaltaisuuden) poissulkeakseen tupliajan ja jakamaan itsenäiset lauseet; tuottaa samanaikaisesti kirjailija-identifioitavan korpukuorman mittaamaan kirjoittajien välistä jakautumista.
- Kaksivirtainen valvomaton uusien sanojen kaivannosto (`mcut_train mine`): yhdistetään monisilmukkaan webikorpukokoelma ja sosiaalisen median monikirjoittajien korpukuorma; käyttää Min-Split -keskinäistä informaatiota (PMI), vasen/oikean haaran entropia ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), naapuri-erilaisuuksien määrä ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) ja C-arvo ali-osajonoabsorptiokorjaus uusien sanojen löytämiseen, suodattaa fragmentit ja kohinat `filter/*.txt`:n ja manuaalisen sanakirjan auditoimisen kautta.
- AutoPhrase-sananluokkarajat + sanatason MDL EM -itseohjautuva destillointi (`mcut_train em-segment`): hyödyntää [AutoPhrase](https://arxiv.org/abs/1702.04457) ja Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) -menetelmiä; vain korkean koesanallisuuden uudet sanat, jotka läpäsevät sananluokkarajojen ja sanatason MDL-kompressiohyödyn tarkistuksen, lisätään sanakirjaan; suoritetaan 3 kierrosta EM Viterbi -uudelleenjako ja OpenCC (`s2twp`/`s2hk`) sekä todellisten perinteisen kiinan sosiaalisen median uusien sanojen yhdistelmän kautta tuotetaan kaksitasoinen ydin/laajennettu sanakirja.
- L1-L2 lineaarinen SVM ja vaikutusasteen leikkaus (`mcut_train train`): koordinaattien nouseminen ratkaisee L1-regularisoitua L2-tappioa lineaarinen SVM; suodattaa korkean hyödyn n-gramit taajuuspainotetulla vaikutusasteella $\sum |w| \cdot \sqrt{f}$ ja kvantifioi pakkauksen `.mcut`-muotoon.

Kun uutta sosiaalisen median korpua on haettava säännöllisesti ja sanakirjaa on uudelleenopetettava päivittääkseen, suorita seuraavat vaiheet:

```bash
# 1. Kloonaa itsenäinen korpukokoelma ja koulutusvarasto
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Hae inkrementaalisesti uusin Bluesky-korpus PageRank-pohjaisesti hakemistoihin data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Semanttinen hajautusduplikaatio, kaksivirtainen uusien sanojen kaivannosto, EM-uudelleenjako ja 6 tason mallin uudelleenopetus mcut_dict:ään
./script/train_all.sh

# 4. Uusien OOV-sanakirjojen auditoiminen ja uusien/vanhien mallien jaksotuksen vertailu (lisää kohinasanat filter/zh.txt-tiedostoon ja aja uudelleen)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Käännä tekstisanakirja zero-copy .mdict binäärisanaksikaksi tai katsomassa malli/sanakirjan tilastotietoja
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Suorituskyvyn arvioinnin yksityiskohdat

${ ./bench/detail.md }
