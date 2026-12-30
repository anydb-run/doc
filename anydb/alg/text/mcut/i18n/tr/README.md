# mcut

Sıfır kopyalama, düşük bellek, yüksek işleme kapasitesi; çoklu dil karışımı (Basit Çince, Geleneksel Çince, Japonca, Tayca vb.) sözlüğü. Tam metin arama, vurgulama konumlandırma ve kaynak kısıtlı senaryolara yöneliktir.

Yeni kelimeler ve güncel sosyal medya terimleri, manuel kural gerektirmeden doğal olarak bölünebilir (ör. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` gibi yazım sistemi arası alan terimleri için, önceden derlenmiş `.mdict` kullanıcı sözlüğüyle kelimenin tamamı doğrudan kilitlenebilir.

Yalnızca birleşik çoklu dil otomatik tanıtma arayüzü sunulur: kutudan çıkan küresel örnek `MCUT` ve yapılandırılabilir `Cutter::builder()` ikisi de sıfır maliyetli statik dağıtım trait'i `Cut`'ü uygular. Çekirdek mantık crate'i `mcut`, dile göre ayrılmış isteğe bağlı model paketlerinden tamamen ayrıştırılmıştır (varsayılan olarak büyük sözlük gömülür; küçük sözlük ya da tamamen dışarıdan bağlama seçilebilir). Tüm modeller, `&'static [u8]` salt-okunur dilimler üzerinden gereksinime göre sayfa haritalamasıyla yüklenir; soğuk açılışta sıfır yığın ataması, çıkarım saf Han karakterleri için yığın üstü hızlı yol + `fearless_simd` vektörel sınır saptaması kullanır; kararlı durumda `cut_each` sıfır yığın ataması yapar, tüm kütüphane `#![forbid(unsafe_code)]` içerir.

## Performans Değerlendirmesi

${ ./bench.md }

## Kullanım ve Kelime Bölme Modları

Aşağıdaki örnek, [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) dosyasındakiyle aynı mantığa sahiptir:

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
  // 1. Kutudan çıkan küresel MCUT örneği; hassas, tam bölme ve arama modlarını gösterir
  let text = "Nanjing Şehri Yangtze Nehri Köprüsü";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Karışık dilleri, Geleneksel Çince'yi ve İngilizce/sayı/sürüm numarası tanımlayıcıları otomatik tanır
  let mixed = "Qdrant kodunda birim testi, Rust 1.85 UTF-8 ve GPT-4o'yu destekler";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Geleneksel Çince ve Japonca testi ile Rust 1.85 karma arama motoru";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Sıfır yığın atamalı akışsal çıktı; boşluk ve noktalama byte ofsetleri korunur
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, Dünya 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. .mdict için önceden derlenmiş sıfır kopya kullanıcı sözlüğü geçersiz kılma (Rust dili / GPT-4o modeli gibi betikler arası özel terimleri destekler)
  let owned = OwnedUserDict::from_word_li(["Rust dili", "GPT-4o modeli"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Rust dilini kullanarak GPT-4o modelini çağırmayı seviyorum", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut üzerinden yeni dil bağlama; yerleşik çoklu dil karışım yönlendirmesi korunur
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Sıfır kopyalama boş model istatistiklerini görüntüle
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Kelime Bölme Modları

- `CutMode::Precise`: Noktasal sınır skorlarına göre tek geçişli optimal bölme; Tayca TCC hece kümesi koruması ve kullanıcı sözlüğü sert sınırları gözetir.
- `CutMode::Search`: Hassas kelimeler temelinde, 2 karakterden uzun kelimeler için sözlükte eşleşen 2/3 karakter alt kelimeler eklenir; sözlük alt kelimesi eşleşmeyen uzun OOV kelimeler, negatif eşikte zayıf sınırlarda bölündükten sonra orijinal kelime çıkarılır ve arama motoru ters dizin geri çağırma oranı artırılır.
- `CutMode::Full`: Tüm sözlük önek eşleşmelerini sayar (yazım sistemi arası kullanıcı sözlükleri dahil); sözlük eşleşme analizi için uygundur. Sözlük eşleşmesi olmayan Han karakterleri tek karakter, Japonca ince yazım sistemi, Tayca TCC kümeleri olarak geri dönüş yapılır.

Boşlukla ayrılmayan dil aileleri (Korece, İngilizce, Rusça, Arapça, Yunanca, İbranice, Devanagari vb.), hassas ve arama modlarında kelime içi apostrof, kısa çizgi, alt çizgi ve binlik/onluk nokta bağlantılarını otomatik olarak korur (ör. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); sayılar tutarlı biçimde `TokenKind::Number` olarak işaretlenir.

### Sözlük Katmanlı Paket Ayrımı ve Özellik Kırpma

Model ağırlıkları «dil × ölçek» temelinde 6 bağımlılıksız `#![no_std]` veri crate'ına ayrılmış olup `dep:` sıkı kontrolüyle gereksinime göre çekilir; yalnızca algoritma crate'i güncellenirken sözlük verisi yeniden indirilmez. Aynı dilin büyük/küçük özellikleri eş zamanlı etkinleştirildiğinde (ör. `--all-features` veya çoklu bağımlılık karma kullanımı), additif öncelik büyük sözlüğü seçer ve derleyicinin ölü kod elemesi küçük sözlüğü kaldırır:

| Özellik / Sözlük Paketi | Sözlük / Yuva Ölçeği | Orijinal Boyut | Sıkıştırılmış İndirme (`gz`) | Korunan Değerlendirme `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, varsayılan) | 158,000 kelime / 328,032 slot | 4.15 MiB | 2.12 MiB | Basitleştirilmiş `0.9804` (sınır `0.9930`) · Geleneksel `0.9591` |
| `mcut_ja` (`ja`, varsayılan) | 60,000 kelime / 161,960 slot | 2.09 MiB | 1.03 MiB | Japonca `0.9843` (sınır `0.9943`) |
| `mcut_th` (`th`, varsayılan) | 35,000 kelime / 158,360 slot | 1.99 MiB | 1.00 MiB | Tayca `0.9214` (sınır `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 kelime / 101,360 slot | 1.35 MiB | 0.68 MiB | Basitleştirilmiş `0.9162` (sınır `0.9695`) · Geleneksel `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 kelime / 60,328 slot | 0.82 MiB | 0.39 MiB | Japonca `0.9816` (sınır `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 kelime / 108,576 slot | 1.37 MiB | 0.68 MiB | Tayca `0.9015` (sınır `0.9629`) |

- Varsayılan özellikler: `default = ["global", "lg"]` (genel `MCUT` ile `zh`/`ja`/`th` büyük sözlüklerini etkinleştirir; üç dil toplam `8.23 MiB` ham / `4.15 MiB` `gz` indirme).
- Hafif uç derleme: `default-features = false, features = ["global", "sm"]` (üç dil küçük sözlük toplam `3.54 MiB` orijinal / `1.76 MiB` `gz` indirme).
- Dile göre daraltma ve karışım: yalnızca `zh` açma veya `["global", "zh", "ja-sm"]` gibi karışım kullanımı desteklenir.
- Dış sıfır gömme: `default-features = false` modeli ve `MCUT`'yu tamamen gömmez; `Model::from_slice` / `UserDict::from_slice` ile çalışma zamanı `mmap` dilimlerini doğrudan sıfır kopyalama haritalama; `Cutter::builder().with_model(model)` ile bir dili üstüne yazarken ilgili yerleşik `.rodata` sayfası hiç erişilmez.

## Tipik Çince Cümlelerde Kelime Bölme Sonuçları

Aşağıda `mcut_bench -- --sample` ile `MCUT`'nun tipik Çince belirsiz cümleler, Geleneksel Çince cümleler ve çoklu dil karışık dizilim cümlelerindeki çıktıları:

| Orijinal | Precise Mod | Search Mod |
|---|---|---|
| Nanjing Şehri Yangtze Nehri Köprüsü | Nanjing Şehri / Yangtze Nehri Köprüsü | Nanjing / Nanjing Şehri / Yangtze / Köprü / Yangtze Nehri Köprüsü |
| Evlenen ve henüz evlenmemiş olan | Evlenen / -ın / ve / henüz / evlenmemiş / -ın | Evlenen / -ın / ve / henüz / evlenmemiş / -ın |
| Yaşamın kökenini araştırmak | Araştırmak / yaşam / -ın / kökeni | Araştırmak / yaşam / -ın / kökeni |
| Masa tenisi raketi satıldı | Masa tenisi / müzayede / bitti | Ping pong / masa tenisi / müzayede / bitti |
| Yağmurlu günde misafiri tut, gök insanı tutmaz | Yağmurlu gün / tut / misafir / gök / insanı tut / tutmaz | Yağmur / yağmurlu gün / yağmurlu gün / tut / misafir / gök / insanı tut / tutmaz |
| Sanayi ve Bilgi Teknolojileri Dairesi'ndeki kadın memur, her ay bağlı birimlerden geçerken 24 portlu anahtar gibi teknik cihazların kurulum işini bizzat talimatlandırmak zorunda | Sanayi / Bilgi / bakire / memur / her ay / geçerken / bağlı / birim / hepsi / -meli / bizzat / talimat vermek / 24 / port / anahtar / gibi / teknik / cihaz / -ın / kurulum / iş | Sanayi / Bilgi / bakire / memur / her ay / geçerken / bağlı / birim / hepsi / -meli / bizzat / talimat vermek / 24 / port / anahtarlama / anahtar / gibi / teknik / teknik / cihaz / -ın / kurulum / iş |
| Çin Halk Bankası mevduat zorunlu karşılık oranını düşüreceğini açıkladı | Çin Halk Bankası / açıkladı / düşürdü / mevduat / zorunlu karşılık / oran | Çin / Çinli / halk / banka / Çinli / Çin Halk Bankası / açıkladı / düşürdü / mevduat / hazırlık / zorunlu karşılık / oran |
| Rust 1.85 UTF-8, GPT-4o ve v1.20.3'ü destekler; yüksek performanslı tam metin arama | Rust / 1.85 / destekler / UTF-8 / GPT-4o / ve / v1.20.3 / yüksek performans / tam metin / arama | Rust / 1.85 / destekler / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / ve / v1.20.3 / v1 / 20 / 3 / performans / yüksek performans / tam metin / arama |
| C++ ve Rust diliyle arama motoru geliştiriyorum | Ben / kullanarak / C / ve / Rust / dil / geliştirmek / arama motoru | Ben / kullanarak / C / ve / Rust / dil / geliştirmek / arama / dizin / motor / arama motoru |
| Bugün Nanjing Şehri Yangtze Nehri Köprüsü'ne gidiyorum. Yarın Tokyo'da test yapacağım. | Bugün / gitmek / Nanjing Şehri / Yangtze Nehri Köprüsü / Yarın / (konu) / Tokyo / -da / test / yapmak / -iyor | Bugün / gitmek / Nanjing / Nanjing Şehri / Yangtze / Köprü / Yangtze Nehri Köprüsü / Yarın / (konu) / Tokyo / -da / tes / to / test / yapmak / -iyor |
| Geleneksel Çince arama motoru ve yapay zekâ veritabanı sistemi | Geleneksel / Çince / arama / motor / ve / yapay zekâ / veritabanı / sistem | Geleneksel / Çince / arama / motor / ve / yapay / zekâ / yapay zekâ / veri / veritabanı / sistem |
| Taipei Şehri Hükümeti yüksek hızlı demiryolu ve doğal dil işleme teknolojisini teşvik ediyor | Taipei Şehri / hükümet / teşvik etmek / yüksek hızlı demiryolu / ve / doğal dil / işleme / teknoloji | Taipei / Taipei Şehri / hükümet / teşvik etmek / yüksek hız / demiryolu / yüksek hızlı demiryolu / ve / doğal / dil / doğal dil / işleme / teknoloji |
| Geleneksel Çince ve Japonca Test ve Rust 1.85 Karışık Arama Motoru | Geleneksel / Çince / ve / Japon / ca / Test / ve / Rust / 1.85 / Karışık / Arama / Motoru | Geleneksel / Çince / ve / Japon / ca / Tes / to / Test / ve / Rust / 1.85 / Karışık / Arama / Motoru |

Yeni kelimeler ve güncel sosyal medya popüler terimleri de manuel kurallar olmadan doğal biçimde bölünebilir (ör. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` gibi betikler arası alan terimleri, önceden oluşturulmuş `.mdict` kullanıcı sözlüğü aracılığıyla doğrudan tam kelime olarak kilitlenebilir (önceki bölümün 4. adımına bakın).

## Algoritma ve Tasarım

- Blok Vektörize Nokta Bazlı Doğrusal Sınıflandırma (PLC): [Vaporetto](https://arxiv.org/abs/2406.17185) esinlenerek kelimelere bölmeyi her karakter aralığındaki doğrusal puanlama olarak modellemekte, Viterbi ızgarasını ve yığın dinamik dizilerini tamamen ortadan kaldırmaktadır. Standart yol, sabit 128 slot'lu ardışık yığın tamponu ile [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` önek kırpma toplu sınır belirlemesi kullanır; saf BMP Çince karakterli kısa cümleler ayrıca minimal yığın hızlı yoluna düşerek doğrudan 3 bayt adımlı kod çözer, `HAN4` tür kaymasını önceden katlar ve matematiksel olarak `i16` taşması olmadığı kanıtlandığında tek talimat `wrapping_add` ile birikimli toplama yapar; ek iş belleği sabiti $O(1)$'dir. `Search` modu, puanlama aşamasında `u64`/`u128` bit maskelerine kaydedilen 2/3 karakter sözlük eşleşme sonuçlarını yeniden kullanarak uzun kelimelerde ikincil tablo sorgulamasını gereksiz kılar.
- 8 Slot SWAR SwissTable Füzyonlu Önek Ağacı (`FusedTrie`): Tek karakter ağırlıklarını, 2/3-gram ağırlıklarını ve çift katmanlı sözlük önek eşleşmelerini aynı statik sıfır kopya yapısında birleştirir; yükleme aşamasında sabit slot grupları dilimleriyle doğrulama yaparak sıcak yol üzerindeki bölümlendirme ve bölme maliyetini ortadan kaldırır. Sıcak bölgedeki BMP Çince karakterleri, doğrudan adresleme dizisi üzerinden tek adımda 14-bit kompakt karakter kimliğine eşlenir; 4 baytlık tek karakter ağırlık tablosu L1 önbellekte sürekli saklanır; derinlik ≥ 2 geçiş slotları, grup başına 8 slot'lu `u64` taşısız SWAR 7-bit etiketleriyle eşzamanlı karşılaştırma gerçekleştirir, yaklaşık %95 isabet etmeyen sorgu tek karakter kontrol baytı yüklendikten sonra ana slot tablosuna dokunmadan sona erer; iç düğümler ayrıca 20-bit alt düğüm Bloom filtresi ve 2-bit sözlük güçlü/zayıf katman biti taşır, 4 karakter ileri yazılım ön-alımı ile bellek erişim gecikmesini maskelemektedir.
- SIMD cümle sınırı taraması ve yazım sistemi arası yönlendirme: Hira kanalı olmayan belgeler, `fearless_simd` `u8x16` tüm paragraf hızlı saptamasıyla cümle bazlı bölme doğrudan atlanır; CJK noktalama ve geniş-derinlik semboller, aralık hızlı yoluyla Unicode yavaş tablo sorgusundan kaçınır; hira kanalı içeren belgeler, hira kanalı ile 515 Çince-Japonca karşılıklı dışlayıcı Han karakterinin (`O(1)` derleme zamanı `[u64; 328]` bit haritası) birleşimiyle Çince, Japonca veya cümle içi karışık bölüm yönlendirmesini otomatik saptar.
- Birleşik sıfır maliyetli trait soyutlaması: `Cut`, `MCUT`, `Cutter`, `PlcSegmenter` girişlerini birleştirir; `LangCut` ve `LangPack`, derleme zamanı genel amaçlı zincir `LangChain<L, E>` (veya dilim/`Vec`) ile yeni dil genişletir; sıfır boyutlu yer tutucu `NoLang::IS_EMPTY`, derleme zamanı gereksiz dallanma ortadan kaldırır.
- `.mcut` ve `.mdict` ikili biçimleri: `.mcut` (30 baytlık çift katmanlı sözlük ağırlığı + tür tablosu + `FusedTrie` içeren 80 baytlık dosya başlığı) ve `.mdict` (32 baytlık dosya başlığı + karışık yazım sistemi işareti + Daciuk minimal döngüsüz FST) her ikisi de sihirli sayı, yükleme aşaması sınır aşımı doğrulaması ve `ihash::hash32` toplam kontrolü taşır; doğrulama geçilirse sıfır kopyalama referans kullanılabilir.

## Çevrimdışı Eğitim ve Önceden Derlenmiş Sözlükler

Önceden oluşturulmuş sözlük sürekli geliştirilir ve derlem, geleneksel statik sözlüklere göre daha günceldir: `Ultra-FineWeb-zh`, `FineWeb-2` ve Universal Dependencies temel derlemlerine ek olarak [Bluesky](https://bsky.network/) gerçek sosyal ağındaki gerçek zamanlı popüler terimler de eklenir; böylece `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` gibi çağdaş yeni kelimeler kutudan çıktığı anda doğru şekilde bölütlenir.

Tam korpus, örümcek ve eğitim araçları ayrı olarak [mcut_train](https://atomgit.com/i18n-site/mcut_train) üzerinde barındırılır:

- PageRank tabanlı sosyal derlem toplama (`mcut_train crawl`): canlı yayın akışları ve konu tohumlarını birleştirerek çok dilli takip ilişkisi grafiği oluşturur; konuya duyarlı Personalized PageRank ile aktif hesapları filtreler (varsayılan `min_follower = 10`, Basitleştirilmiş/Geleneksel Çince için üst sınır yok, ne kadar varsa o kadar çekilir); düşük gönderi sayısına sahip ve takipçi şişiren hesapları eledikten sonra `data/{zh,zh-TW,ja,th}` altında diline göre dizinlere ayırır ve her kişi için bir [NestedText](https://nestedtext.org/) (`.nt`) dosyası olarak saklar; yazmadan önce otomatik olarak tek yazar içindeki orijinal gönderileri ve SimHash yinelenenlerini ayıklar ve `last_rkey` ile kesintili artımlı güncellemeyi destekler.
- Anlamsal hash ile yeniden tekrarlama kaldırma (`mcut_train dedup`): 64 bit Charikar SimHash ve 5 segmentli LSH (Hamming mesafesi ≤ 4 benzerlik eşiği) ile gönderiler arası yeniden tekrarlama kaldırılır ve bağımsız cümlelere bölünür; yazar kimliği taşıyan korpus akışı eşzamanlı çıkarılarak yazarlar arası dağılım ölçülür.
- Çift akışlı gözetimsiz yeni kelime çıkarımı (`mcut_train mine`): Çok shard web korpusu ile sosyal çok yazar korpus akışı birleştirilir; Min-Split karşılıklı bilgi (PMI), sol/sağ dallanma entropisi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), komşu çeşit sayısı ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) ve C-değeri alt dizi emme düzeltmesiyle yeni kelimeler keşfedilir; `filter/*.txt` ve manuel sözlük denetimiyle parçalar ve gürültü filtrelenir.
- AutoPhrase sözcük türü sınırı + kelime düzeyi MDL EM öz-distilasyonu (`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) ve Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) ilhamıyla; yalnızca sözcük türü sınırı ve kelime düzeyi MDL sıkıştırma kazancı testini geçen yüksek tutarlı yeni kelimeler sözlüğe eklenir; 3 tur EM Viterbi yeniden kelime bölme çalıştırılır ve OpenCC (`s2twp`/`s2hk`) ile gerçek Geleneksel Çince sosyal yeni kelimelerle birleştirilerek çift katmanlı çekirdek/genişletilmiş sözlük üretilir.
- L1-L2 doğrusal SVM ve etki derecesi kırpma (`mcut_train train`): Koordinat inişiyle L1 düzenlemeli L2-kayıp doğrusal SVM çözülür; frekans ağırlıklı etki $\sum |w| \cdot \sqrt{f}$ ile yüksek getiri n-gram'ları seçilir ve `.mcut` olarak nicelleştirilip paketlenir.

Düzenli olarak en güncel sosyal korpusu toplayıp sözlüğü yeniden eğiterek güncellemek gerektiğinde aşağıdaki adımları uygulayın:

```bash
# 1. Bağımsız korpus ve eğitim deposunu klonla
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank tabanlı artımlı olarak en güncel Bluesky korpusunu data/{zh,zh-TW,ja,th} klasörlerine topla
./script/crawl.sh

# 3. Anlamsal hash ile yeniden tekrarlama kaldır, çift akış yeni kelime çıkarımı, EM yeniden kelime bölme ve 6 kademeli modeli mcut_dict'e yeniden eğit
./script/train_all.sh

# 4. Yeni OOV sözlüğü denetle ve eski/yeni model kelime bölme karşılaştırması yap (gürültü kelimelerini filter/zh.txt'e ekleyip yeniden çalıştırın yeterlidir)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Metin sözlüğünü sıfır kopyalama .mdict ikili sözlüğe derleyin veya model/sözlük istatistiklerini görüntüleyin
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Performans Değerlendirmesi Ayrıntıları

${ ./bench/detail.md }
