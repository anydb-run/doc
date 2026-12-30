# Jafndýpisstaplalita

`equi_depth` þjappar tölulegum sýnum niður í skipulagða hópum til að meta þéttleika einstakra punkta, hlutfall bilanna og tölfræði sameindaðra skipta. Hver hópur skráir efri mörk og telningu; staplalitan geymir lágmarksgildið að einu.

## Samþætting skipta

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Valt viðmót

- `build` tekur við óskipuðum sýnum, fjarlægir óendanleg gildi og skipar á staðnum. `from_sorted` notar fyrirfram vaxandi, endanleg sýni. Hópar með sömu efri mörk eru sameinaðir, svo raunverulegur fjöldi hópa getur verið minni en hámarkið.
- `merge` notar tvo vísa sem framhalda í röð eftir efri mörkunum. Innan hópa er safnað telningu metin út frá jafndreifingu og síðan reiknaðir mismunarnir milli aðliggjandi hópa. Samþættingartími eykst línulega með fjölda innkomuhópa; aðeins pláss fyrir úttak er úthlutað. Heildarfjöldinn helst óbreyttur, endurskipun hópa dregur úr nákvæmni og samþættingarröð getur haft áhrif á dreifinguna.
- `selectivity_eq` finnur með tvíundarleit í hvaða hóp gildið fellur. Einstakur punktahópur samsvarar aðeins því punkti, en ef gildið er utan marka er þéttleiki jaðarhópsins notaður. `selectivity_range` metur hlutfall lokaðs bils sem er náð yfir; vantar annar endinn merkir að bilið er ótakmarkað.
- Með `lower()` og `bucket_li()` er lesið lágmarksgildi og hópar. Tómt staplalita er búið til með `Histogram::default()`. Þegar ótómt staplalita er endurheimtað sannar `restore` að efri mörkin séu vaxandi, telningarnar séu jákvæðar og að heildarfjöldinn valdi ekki yfirruni.
