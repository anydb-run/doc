# Streymandi fjöldatölun án tvítekninga

`sampled_ndv` tekur við 64 bita hlykkjum með jafnri dreifingu og varðveitir úrtak að getumörkum. Hentar til skiplinga til að telja gesta, vísilykla eða atburðategundir.

## Notkun

Tveir skiplingar hafa sumir sömu lykla. Eftir samruna er hver hlykk talinn aðeins einu sinni.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Nákvæmni og samruni

Fyrir það sem getan er yfirstigin í fyrsta sinn er niðurstaðan jöfn fjölda ólíkra hlykkja. Hlykkjabúrgar sameina ólíka lykla. Eftir að getan er yfirstigin er krafan um samfellda núlla í neðri bitum hæfð smám saman og grunnfjöldi metinn með því að margfalda fjölda varðveittu úrtaka við öfugt úrtakshlutfall. Þegar getan er mjög lítil getur úrtakið verið autt og niðurstaðan einnig verið núll. Ekki færa inn vaxandi tölur beint.

Skiplingar deila sömu getu, lyklakóðun, hlykkjaaðferð og fræ. `merge` beitir strangari úrtaksskilyrðum og fjarlægir síðan tvítekningar. Endurtekinn samruni sömu úrtaks skilar ekki tvítekinni talningu.

Notaðu `mask()` og `sample()` til að vista ástand; endurtekningarörd er ekki föst. `Sketch::restore` hafnar ósamfelldum neðri bitaskilum, endurteknim hlykkjum, hlykkjum sem uppfylla ekki úrtaksskilyrðin og skjámyndum sem fara yfir getuna. Kallandi ber ábyrgð á að skrá aðferð, fræ og getu.
