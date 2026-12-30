# mcut

Zero-copy, aşağı yaddaş, yüksək keçiricilik, çoxdilli qarışıq (Sadələşdirilmiş Çin, Ənənəvi Çin, Yapon, Tay və s.) söz bölmə lüğəti; tam mətn axtarışı, vurğulama mövqeləndirməsi və resursdan məhdud senarilər üçün nəzərdə tutulub.

Yeni sözlər və müasir sosial populyar sözlər əl ilə qaydalar olmadan təbii şəkildə bölünə bilər (məs., `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` kimi skriptlərarası sahə xüsusi sözləri üçün öncədən qurulmuş `.mdict` istifadəçi lüğətindən istifadə edərək bütün sözləri birbaşa kilidləmək mümkündür.

Yalnız vahid çoxdilli avtomatik tanıma interfeysi açıq tutulur: "çıxışa hazır" qlobal instans `MCUT` və konfiqurasiya oluna bilən `Cutter::builder()` ikisi də sıfır dəyərli statik paylanma trait `Cut`-i həyata keçirir. Mərkəzi məntiq crate `mcut` və dillərə görə bölünmüş seçili model paketləri tam ayrılır (standart olaraq böyük lüğət daxil edilir, kiçik lüğət və ya tam xarici quraşdırma da seçilə bilər); bütün modellər `&'static [u8]` yalnız-oxu slaysları vasitəsilə tələbə görə səhifə xəritələnməsi ilə yüklənir, soyuq başlanğıcdakı sıfır yaddaş paylanması, inferensiya saf kanji stack sürətli yolu + `fearless_simd` vektorlaşdırılmış sərhəd müəyyətlənməsindən istifadə edir, sabit vəziyyətdə `cut_each` sıfır yaddaş paylaması, bütün kitabxana `#![forbid(unsafe_code)]`.

## Performans qiymətləndirməsi

${ ./bench.md }

## İstifadə və tokenləşdirmə rejimləri

Aşağıdakı nümunənin məntiqi [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) ilə eynidir:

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
  // 1. Hazırda işləyən qlobal instans MCUT dəqiq, tam seqmentasiya və axtarış rejimlərini nümayiş etdirir
  let text = "Nankin Yasınçan Çayı Körpüsü";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Qarışıq dilləri, tradizionale Çin dilini və ingiliscə/rəqəm/versiya nömrəsi identifikatorlarını avtomatik tanıma
  let mixed = "Qdrant kodunda vahid test, Rust 1.85 UTF-8 və GPT-4o-nu dəstəkləyir";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Tradisional Çin, Yaponca test və Rust 1.85 hibrid axtarış motoru";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Sıfır yaddaş paylamalı axın çıxışı, eyni zamanda boşluq və noktalama bayt ofsetlərini saxlama
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, dünya 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Əvvəlcədən qurulmuş .mdict zero-copy istifadəçi lüğət örtüyü (Rust dili / GPT-4o modeli kimi xəttəarası ixtisas terminlərini dəstəkləyir)
  let owned = OwnedUserDict::from_word_li(["Rust dili", "GPT-4o modeli"]).expect("düzgün istifadəçi lüğəti");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Mən Rust dilindən istifadə edərək GPT-4o modelini çağırmağı sevirəm", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut vasitəsilə yeni dilin qoşulması, daxili çoxdilli qarışıq yönləndirmənin qorunması
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nankin şəhəri!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zero-copy boş model statistikasını göstərmək
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenləşdirmə rejimləri

- `CutMode::Precise`: nöqtəvi sərhəd balına əsaslanaraq tək keçid optimal seqmentasiya, eyni zamanda tay dilinin TCC heca qruplarının qorunması və istifadəçi lüğət sərt sərhədləri nəzərə alınır.
- `CutMode::Search`: dəqiq sözlər əsasında, 2 simvoldan uzun sözlər üçün lüğət əlaqəli 2/3 simvollu alt-sözlər əlavə olunur; lüğət alt-sözlərinə uyğun olmayan uzun qeydə alınmamış sözlər mənfi həddə zəif sərhədləri ilə bölündükdən sonra orijinal söz çıxarılır, bu da axtarış motorunun tərs indeks xatırlamasını yaxşılaşdırır.
- `CutMode::Full`: bütün lüğət prefiks uyğunlaşmalarını siyahıya alır (xəttəarası istifadəçi lüğətləri də daxil olmaqla), lüğət əlaqə təhlili üçün uyğun; lüğət əlaqəsi olmayan kanji tək simvol, yapon dili incə skript parçası, tay dili isə TCC qrupuna görə geriyə dönür.

Boşluq ilə ayrılmayan dil qrupları (koreya, ingilis, rus, ərəb, yunan, ibraili, devanagari və s.) dəqiq və axtarış rejimlərində sözdaxili apostrof, tərs çizgi, alt xətt və minlik/kəsr nöqtəsi birləşmələri avtomatik saxlanılır (məs., `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), rəqəmlər bərabər şəkildə `TokenKind::Number` kimi işarələnir.

### Lüğət parçalarının qatla bölünməsi və xüsusiyyət kəsməsi

Model çəkisi «dil × miqyas» əsasından 6 sıfır asılı `#![no_std]` məlumat crate-ə bölünür, `dep:` vasitəsilə ciddi qapı nəzarəti ilə tələbə görə çəkilir; gələcəkdə yalnız alqoritm crate-ənin yeniləndirilməsində lüğət məlumatını yenidən yükləmək tələb olunmur. Eyni dilin böyük/kiçik xüsusiyyətləri eyni vaxtda açılanda (məs., `--all-features` və ya tərəf asılılıqlarının qarışdırılması) üstünlüklü böyük lüğət seçilir və linkerdə ölü kodun kəsməsi kiçik lüğəti aradan qaldırır:

| Xüsusiyyət / lüğət paketi | Lüğət / slot miqyası | Əsl həcm | Syxılmış yükləmə (`gz`) | Qorunan qiymətləndirmə `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`，defolt） | 158 000 söz / 328 032 yuva | 4.15 MiB | 2.12 MiB | Sadıq `0.9804`（sərhəd `0.9930`）· Mürəkkəb `0.9591` |
| `mcut_ja`（`ja`，defolt） | 60 000 söz / 161 960 yuva | 2.09 MiB | 1.03 MiB | Yapon `0.9843`（sərhəd `0.9943`） |
| `mcut_th`（`th`，defolt） | 35 000 söz / 158 360 yuva | 1.99 MiB | 1.00 MiB | Tay `0.9214`（sərhəd `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48 000 söz / 101 360 yuva | 1.35 MiB | 0.68 MiB | Sadıq `0.9162`（sərhəd `0.9695`）· Mürəkkəb `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25 000 söz / 60 328 yuva | 0.82 MiB | 0.39 MiB | Yapon `0.9816`（sərhəd `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24 000 söz / 108 576 yuva | 1.37 MiB | 0.68 MiB | Tay `0.9015`（sərhəd `0.9629`） |

- Defolt xüsusiyyətlər: `default = ["global", "lg"]`（qlobal `MCUT` və `zh`/`ja`/`th` böyük lüğatlərin aktivləşdirilməsi, üç dilin cəmi `8.23 MiB` əsas / `4.15 MiB` `gz` yükləmə）。
- Yüngül kənar quruluşu: `default-features = false, features = ["global", "sm"]` (üç dilin kiçik lüğətlərinin ümumi `3.54 MiB` xam / `1.76 MiB` `gz` yükləmə).
- Dillərə görə kəsmə və qarışdırma: tək `zh` və ya qarışıq kimi `["global", "zh", "ja-sm"]` dəstəklənir.
- Xarici sıfır daxil etmə: `default-features = false` modeli və `MCUT`-ı tam daxil etmir, `Model::from_slice` / `UserDict::from_slice` ilə birbaşa zero-copy runtime `mmap` slayslarının xəritələnməsi; `Cutter::builder().with_model(model)` vasitəsilə bir dilin üzərində dəyişdirilərkən, uyğun daxili `.rodata` səhifələri tam təsirinə məruz qalmır.

## Çin dilində adi cümlələrin tokenləşdirmə effekti

Aşağıdakılar `mcut_bench -- --sample` ilə `MCUT`-un adi Çin dilində bigram cümlələrində, tradisional cümlələrdə və çoxdilli qarışıq cümlələrdəki çıxışlarıdır:

| Orijinal | Precise rejimi | Search rejimi |
|---|---|---|
| Nankin Yasınçan Çayı Körpüsü | Nankin şəhəri / Yasınçan Çayı Körpüsü | Nankin / Nankin şəhəri / Yasınçan Çayı / Böyük körpü / Yasınçan Çayı Körpüsü |
| Evlənmişlər və hələ evlənməyənlər | Evlənmiş / -lər / və / hələ / evlənməmiş / -lər | Evlənmiş / -lər / və / hələ / evlənməmiş / -lər |
| Həyatın kəndirini tədqiq etmək | Tədqiqat / həyat / -ın / kəndir | Tədqiqat / həyat / -ın / kəndir |
| Pinq-ponq açarəsi bitdi | Pinq-ponq / açarəsi / bitdi | Ping / pinq-ponq / açarəsi / bitdi |
| Yağmurlu gün misafir saxla, gün insan saxla, saxlama | Yağmurlu gün / saxla / misafir / gün / insan saxla / saxlama | Yağmur / yağmurlu gün / yağmurlu gün / saxla / misafir / gün / insan saxla / saxlama |
| Sənaye / Kommunikasiya / namus / əməkdaş / hər ay / keçərkən / tabe / şöbə / hər dəfə / tələb / öz ağzı ilə / təhvil / 24 / ədəd / kommutator / v.s. / texniki / komponent / -in / quraşdırma / iş | Sənaye / Kommunikasiya / namus / əməkdaş / hər ay / keçərkən / tabe / şöbə / hər dəfə / tələb / öz ağzı ilə / təhvil / 24 / ədəd / çat / kommutator / v.s. / texnologiya / texniki / komponent / -in / quraşdırma / iş |
| Çin Xalq Bankı depozit ehtiyat normasının aşağı salınacağını elan etdi | Çin Xalq Bankı / elan etdi / aşağı salmaq / depozit / ehtiyat / norma | Çin / millət / xalq / bank / Çinli / Çin Xalq Bankı / elan etdi / aşağı salmaq / depozit / hazırlıq / ehtiyat / norma |
| Rust 1.85 UTF-8, GPT-4o və v1.20.3 yüksək performanslı tam mətn axtarışını dəstəkləyir | Rust / 1.85 / dəstəkləyir / UTF-8 / GPT-4o / və / v1.20.3 / yüksək / performanslı / tam / mətn / axtarışı | Rust / 1.85 / dəstəkləyir / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / və / v1.20.3 / v1 / 20 / 3 / performans / yüksək / performanslı / tam / mətn / axtarışı |
| Mən C++ və Rust dilləri ilə axtarış motoru dəqişdirirəm | Mən / istifadə / C / və / Rust / dil / dəqişdirmək / axtarış motoru | Mən / istifadə / C / və / Rust / dil / dəqişdirmək / axtarış / indeks / motor / axtarış motoru |
| Bu gün Nankin Yasınçan Çayı Körpüsünə gedirəm. Sabah Tokioda test aparacağam. | Bu gün / get / Nankin şəhəri / Yasınçan Çayı Körpüsü / sabah / -ı / Tokio / -də / test / tətbiq / edirəm | Bu gün / get / Nankin / Nankin şəhəri / Yasınçan Çayı / Böyük körpü / Yasınçan Çayı Körpüsü / sabah / -ı / Tokio / -də / te / st / test / tətbiq / edirəm |
| Tradisional Çin axtarış motoru və süni intellekt məlumat bazası sistemi | Tradisional / Çin / axtarış / motor / və / süni intellekt / məlumat bazası / sistem | Tradisional / Çin / axtarış / motor / və / süni / intellekt / süni intellekt / məlumat / məlumat bazası / sistem |
| Taypey şəhər hökuməti sürətlə dəmir yolu və təbii dil emalı texnologiyasını təşviq edir | Taypey şəhəri / hökumət / təşviq / sürətlə dəmir yolu / və / təbii dil / emal / texnologiya | Taypey / Taypey şəhəri / hökumət / təşviq / sürətlə / dəmir yolu / sürətlə dəmir yolu / və / təbii / dil / təbii dil / emal / texnologiya |
| Ənənəvi Çin dili və Yapon dili testi və Rust 1.85 qarışıq axtarış sistemi | Ənənəvi / Çin dili / və / Yapon / dili / test / və / Rust / 1.85 / qarışıq / axtarış / sistemi | Ənənəvi / Çin dili / və / Yapon / dili / Tes / sto / test / və / Rust / 1.85 / qarışıq / axtarış / sistemi |

Yeni sözlər və müasir sosial media populyar ifadələri elə əl ilə qaydalar olmadan da təbii şəkildə parçalana bilir（məsələn `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）。 `C++`, `Rust dili`, `GPT-4o modeli` kimi fərqli skriptlər arasındakı sahə terminləri üçün əvvəlcədən hazırlanmış `.mdict` istifadəçi lüğətləri vasitəsilə tam sözlər birbaşa qeyd oluna bilər（yuxarıda 4-cü addıma baxın）。

## Alqoritm və dizayn

- Blok vektorlaşdırılmış nöqtəvi xətti təsnifat (PLC): [Vaporetto](https://arxiv.org/abs/2406.17185)-dan ilhamlanaraq morfemləştməni hər simvol arası xətti ballandırma kimi modeləşdirir, Viterbi qəlməti və yığın dinamik massivlərini tamamilə aradan qaldırır. Adı yol sabit 128 yuvalı ardıcıl stek buferi və [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix kəsik qrup sərhəd müəyyən etməsindən istifadə edir; təmiz BMP kanca qısa cümlələr daha da minimal stek sürət yoluna düşürülür, birbaşa 3 baytlıq addımla dekodlaşdırılır, `HAN4` növü yerdəşməsi əvvəlcədən qatlanır, riyazi cəhətdən `i16` daşmasının istisna edildiyi qənaətində tək təlimatla `wrapping_add` yığımı edilir, əlavə iş yaddaşı sabit $O(1)$-dir. `Search` rejimi ballandırma mərhələsində `u64`/`u128` bit maskalarına qeyd edilmiş 2/3 hərflik lüğət hit nəticələrini yenidən istifadə edərək uzun sözlər üçün ikinci lüğət sorğusunu ləğv edir.
- 8 yuvalı SWAR SwissTable birləşdirilmiş prefix ağacı (`FusedTrie`): tək hərflərin çəkinləri, 2/3-qram çəkinləri və iki səviyyəli lüğət prefix uyğunluğunu eyni statik sıfır-kopi strukturunda birləşdirir, yükləmə dövründə sabit yuva qrupları üzrə dilimlərlə təsdiqləyərək isti yolda parçalanma və bölmə xərclərindən qaçınır. İsti bölgə BMP kancaları birbaşa giriş massivindən addımla 14-bit sıx simvol ID-yə xəritə olunur; 4 baytlıq tək hərflə çəki cədvəli daim L1 keşdə saxlanılır; dərəcə ≥ 2 keçid yuvaları hər 8 yuvalıq qrup üçün `u64` borumsuz SWAR 7-bit etiketlərlə paralel müqayisə aparır, təxmini 95% miss sorğuları tək hərflə idarə baytının yüklənməsindən sonra dərhal bitərək əsas yuva cədvəlinə toxunmur; daxili düyünlərə əlavə 20-bit qovşaq Bloom filtri və 2-bit lüğət güclü/zəif səviyyə bitləri əlavə olunur, 4 hərflə əvvəlcədən proqram prefetch-lə yaddaş gecikməsi örtülür.
- SIMD cümlə sərhəd skanlanma və xəttəarası yönləndirmə: Kanaqəsiz sənədlər `fearless_simd` `u8x16` bütün parçanın sürətli müəyyətlənməsi ilə cümlə üzrə bölməni birbaşa atlayır, CJK noktalama və tam enli simvollar aralıq sürətli yolu ilə Unicode ləng cədvəl axtarışından qaçır; Kanaqəli sənədlər Kanaqə ilə 515 Çin-Yapon qarşılıqlı müstəqil kanji (`O(1)` tərtibat zamanı `[u64; 328]` bit qrafik axtarışı) ilə avtomatik Çin, Yapon və ya cümlə daxilində qarışıq seqment yönləndirməsi müəyyən edir.
- Vahid sıfır dəyərli trait abstraksionu: `Cut` `MCUT`, `Cutter`, `PlcSegmenter` girişlərini vahidləşdirir, `LangCut` və `LangPack` tərtibat zamanı generic zəncir `LangChain<L, E>` (və ya slayslar/`Vec`) ilə yeni dillər genişləndirilir, sıfır ölçü yer tutan `NoLang::IS_EMPTY` tərtibat zamanı əlavə budaqları aradan qaldırır.
- `.mcut` və `.mdict` binar formatları: `.mcut` (80 bayt fayl başlığı, 30 bayt iki səviyyəli lüğət çəkisi + tip cədvəli + `FusedTrie`) və `.mdict` (32 bayt fayl başlığı + qarışıq skript nişanı + Daciuk minimal tsiklsiz FST) hər ikisi maqik ədəd, yükləmə zamanı çərçivədan kənar yoxlama və `ihash::hash32` yekun yoxlaması ilə təchiz olunub, yoxlama keçdikdə zero-copy istinad mümkündür.

## Oflayn təlim və əvvəlcədən qurulmuş lüğət

Əvvəlcədən hazırlanmış lüğətlər davamlı yenilənir, korpus isə ənənəvi statik söz banklarına nisbətən daha sürətli təzələnir: `Ultra-FineWeb-zh`, `FineWeb-2` və Universal Dependencies əsas korpuslarının xaricində [Bluesky](https://bsky.network/) real sosial şəbəkənin real vaxt populyar sözləri də inteqrasiya olunur, beləliklə `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` kimi müasir yeni sözlər qutudan çıxandan dərhal dəqiq parçalanır.

Tam korpus, veb kriyleri və təlim alətləri [mcut_train](https://atomgit.com/i18n-site/mcut_train) əsasında müstəqil yerləşdirilib:

- PageRank-ə əsaslanan sosial korpus toplusu（`mcut_train crawl`）: birbaşa yayım axınları və mövzu toxumlarından istifadə edərək çoxdilli izləmə əlaqə qrafı qurulur, mövzuya həssas Personalized PageRank vasitəsilə aktiv hesablar seçilir（defolt `min_follower = 10`, sadıq/mürəkkəb Çin dilində yuxarı hədd yoxdur — nə qədər varsa hamı toplanır）; aşağı səviyyədə paylanan və izləmə artırma hesabları filtrlənir, sonra `data/{zh,zh-TW,ja,th}` dil qovuzlarına hər hesab üçün bir [NestedText](https://nestedtext.org/)（`.nt`）faylı kimi saxlanılır; yazılmazdan əvvəl avtomatik olaraq hər müəllif daxilində orijinal mətnlər üzrə SimHash deduplikasiyası aparılır və `last_rkey` əsasında inkremental yeniləmə dəstəklənir.
- Semantik haş təkrar azaltma (`mcut_train dedup`): 64-bit Charikar SimHash və 5-segmentli LSH (Həmming məsafəsi 4-dən çox olmayan bənzər hesab olunur) vasitəsilə postlar arası təkrar azaltma və müstəqil cümlə bölgüsü, müəllif kimliyi ilə əlamətlənmiş korpus axınının eyni anda çıxarılması və müəlliflər arası paylanmanın ölçülməsi.
- İki axınlı nəzarətsiz yeni söz qazma (`mcut_train mine`): çox şard veb korpusu və sosial çox müəllif korpus axınının birləşdirilməsi, Min-Split qarşılıqlı məlumat (PMI), sol-sağ budaq entropiyası ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), qonşu növ sayı ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) və C-value alt-metin udulma düzəldilməsi ilə yeni sözlərin kəşfi, `filter/*.txt` və əl ilə lüğət yoxlaması vasitəsilə parçaların və zərərli məlumatların filtrlənməsi.
- AutoPhrase sözlük sərhədi + söz səviyyəli MDL EM öz-özlüyündə distilli (`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) və Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) -dən istifadə, yalnız sözlük sərhədi və söz səviyyəli MDL sıxılma qazanc yoxlamasından keçən yüksək qoşqunlu yeni sözlərin lüğətə qoşulması, 3 tur EM Viterbi yenidən bölmə və OpenCC (`s2twp`/`s2hk`) vasitəsilə real ənənəvi Çin sosial yeni sözlərlə birləşmə ilə iki səviyyəli əsas/əlavə lüğətlərin generasi.
- L1-L2 xətti SVM və təsir kəsimi (`mcut_train train`): koordinat endmə ilə L1 düzəldici L2-itki xətti SVM-in həll edilməsi, tezlik ağırlıqlı təsir $\sum |w| \cdot \sqrt{f}$ vasitəsilə yüksək gəlirli n-qramların seçilməsi və `.mcut` kimi kəmiyyətləndirilib paketləmə.

Ən son sosial korpusun müntəzəm toplanması və lüğətin yenidən tədrisi tələb olunan zaman aşağıdakı addımları icra edin:

```bash
# 1. Müstəqil korpus və tədris anbarını klonlayın
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank əsaslı artımlı olaraq ən son Bluesky korpusunu data/{zh,zh-TW,ja,th}-ə toplayın
./script/crawl.sh

# 3. Semantik haş təkrar azaltma, iki axınlı yeni söz qazma, EM yenidən bölmə və 6 modelin mcut_dict-ə yenidən tədrisi
./script/train_all.sh

# 4. Yeni OOV lüğət və köhnə/yeni model bölmə müqayisəsinin yoxlaması (zərərli sözləri filter/zh.txt-ə əlavə edib yenidən icra kifayətdir)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Mətn lüğətini zero-copy .mdict binar lüğətə tərcümə etmək və ya model/lüğət statistikasına baxmaq
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Performans qiymətləndirməsi detalları

${ ./bench/detail.md }
