# lexf

Pilno teksto paieškoje, kai vartotojas ieško `cut`, tikimasi, kad bus sutapdyta su `cutting`; ieškant `数据库` turėtų būti sutapdyta su `數據庫`, o ieškant `1000.5` – su `1,000.50`.

`lexf` kiekvieną suardytą žodį išskaido į kelias paieškos formas: pirmiausia pateikia normalizuotą pirminę formą, tada – šaknį ir variantus.

Indeksavimui ir paieškai naudojamos tos pačios skleidimo taisyklės, todėl abi pusės natūraliai suderinamos – rezultatų atitikimas per infliaciją, tradicinius ir supaprastintus hieroglafus, įvairius rašymo formatus.

Visos taisyklės remiasi algoritmų ir vidinių kodų lentelių, žodynų ar modelių neįkelia, išorinių priklausomybių neturi, neturi `unsafe`.

Dizaino požiūriu tai derinama su [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) `CutMode::Search` žodžių skaidymo rezultatais, o išvestį galima tiesiogiai įrašyti į PostgreSQL suderinamą visatekstį indeksą.

## Naudojimas

```rust
//! Išskaidyti paieškos žodį į normalizuotas formas ir stiebą

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeksavimo pusė: kiekvienam žodžiui pateikiama pirminė forma, šaknis ir variantai
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("duomenų bazė", cfg), ["duomenų bazė", "duomenų bazė"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Paieškos pusė: prefiksų paieškoje ir tikslios frazės stiebo neekstrahuoja
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Kartu su mcut: viso teksto fragmento kalba atpažįstama vieną kartą, visi žodžiai naudoja tą patį buferių rinkinį
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Išvestis:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Skleidimo taisyklės

Visi žodžiai pirmiausia pritaikomi bendram normalizavimui: konvertuojama į mažąsias raides, pilnoji raidėlė keičiama į pusės raidelę, dešimtainiai skaičiai visose raštose konvertuojami į ASCII skaitmenis, lankstosios kabliataškes, įvairūs brūkšneliai ir tarpai suvienodinami, pašalinti deriniai papildomi ženklai.

Toliau, pagal žodyje pasitaikantį raštą, taikomas atitinkamas apdorojimas:

| Rastas | Normalizavimas | Stiebas |
|---|---|---|
| Lotyniškos raidės | Pašalinti diakritinius ženklus (`café` → `cafe`); vokiečių dvigubos raidės (`häuser` → `haeuser`); dviem brūkšneliuojami žodžiai sujungiami (`e-mail` → `email`) | Angliškam – Snowball Porter2 ir žodžio formos atkūrimas (`studies` → `study`); vokiškam, prancūziškam, ispaniškam, portugalui, italų, olandų, švedų, turkiškam – supaprastintos Snowball taisyklės |
| Kinų hieroglafai | Tradiciniai keičiami į supaprastintuosius (OpenCC kodų lentelė) | Nėra |
| Japoniški kanna | Pusės raidelės katakana keičiami į pilnoji raidelę, katakana keičiami į hiraganą | Pašalinti mandagumo formas ir žodžio galūnes (`ます`, `ました` ir pan.) |
| Korėjiečių raidės | Nėra | Pašalinti daleliuotes ir žodžio galūnes (`를`, `에서` ir pan.) |
| Kirilicos raidės | `ё` → `е` | „Snowball“ rusų kalba |
| Arabų raidės | Pašalinti balsių ženklus, suvienodinti alef, taa marbuta ir kt. variantus | Light10 priešpriešiai ir užpriešpriešiai |
| Graikų raidės | Pašalinti intonacijos ženklus, `ς` → `σ` | Dažni infliacijos prieskaitytuvos |

Skaitmeniniais ir abėcėliniais-skaitmeniniais žodžiai apdorojami atskirai:

- Tik skaitmenys: pašalinti tūkstantačių kablelis (tik kai po kabliu yra trejų skaitmenų grupės, `3,14` nepakeičiamas), nulius dešimtainės dalies pabaigoje.
- Abėcėliniai-skaitmeniniai (`gpt-4o`, `v1.2.0`): tik normalizavimas, stiebo neekstrahuojama.

Lotyniški žodžiai su brūkšneliais stiebo neekstrahuoja.

## Interfeisas

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Išskaidant žodį – kiekvienai gautai formai vienkartinis `emit` iškvietimas.

Išvesties tvarka fiksuota: pirmiausia normalizuota pirminė forma, tada normalizuoti variantai, pabaigoje – stiebas.

Išvestis iškart deduplikavama, tuščios formos neišvedamos, daugiausiai išvedama `cfg.max_form` formų.

Pradžios ir pabaigos baltos vietos ignoruojamos, tuščiam žodžiui jokia forma neišvedama.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Patogi `expand_each` versija, rezultatai surenkami į `Vec<String>`.

Kiekvienas iškvietimas sukuria naują buferį, apdorojant dideliais kiekiais naudokite `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: kalbos žyma, numatytoji – `LangHint::Auto`. Kinų hieroglafų, kanų, korėjiečių raštų ir pan. atveju apdorojimo būdą nustato pats raštas, o šis laukas pirmiausia įtakoja, kurios kalbos stiebo taisyklės taikomos lotyniškiems žodžiams.
- `max_form`: daugiausiai išvedamų formų skaičius vienam žodžiui, numatytoji – `DEFAULT_MAX_FORM` (6). Kai lygu 0 – neišvedama.
- `mode`: skleidimo gylis, numatytoji – `Mode::NormAndStem`.

Kai `lang` yra `Auto`, lotyniškam žodžiui kalba nustatoma pagal jo diakritinius ženklus žodis po žodžio; kai diakritinių ženklų nėra, taikomi anglų kalbos taisyklės.

Kai `lang` nurodyta kaip kinų, japonų ar kita ne lotyniška kalba, lotyniškam žodžiui taikomi anglų kalbos taisyklės.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: tik normalizavimas. Naudojamas prefiksų paieškoms (pvz., `'cutin':*`) ir tiksliuose frazėse, kad stiebas nepakeistų prefikso.
- `NormAndStem`: normalizavimas ir stiebas, naudojamas indeksavimui ir paprastai paieškai.

### Scratch

```rust
pub struct Scratch
```

Daugkartinio naudojimo darbo buferis.

Cikle kelis kartus perduodamas tas pats `Scratch`, apdorojant kiekvieną žodį nebepriskiriami eikvoriai atminties.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Kalbos žyma.

`LangHint::from_code` priima ISO kodą arba PostgreSQL pilno teksto paieškos konfigūracijos pavadinimą, neatsižvelgiant į raidžių dydį, pvz., `"de"`, `"German"`; atpažinti nepavykus grąžinamas `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Atpažinti pagrindinę teksto dalies kalbą – tinka dokumentui atpažinti vieną kartą, tada rezultatą įrašyti į `LexConfig::lang`.

Ne lotyniškas raštus skaičiuojama pagal Unicode blokus, prie kurių priklauso simboliai, imamas dažniausias. Kai kanų dalis pakankamai didelė, tame pačiame fragmente hieroglafai priskiriami japonų kalbai.

Lotyniškam raštui vertinama pagal kalbai būdingus diakritinius ženklus ir Snowball nutraukta žodžių lentelėje esančius kiekvienai kalbai būdingus funkcinius žodžius.

Kai nepasitaikoma jokių palaikomo rašto raidžių, grąžinamas `LangHint::Other`; kai lotynišką raštą atskirti nepavyksta, grąžinamas `LangHint::En`.
