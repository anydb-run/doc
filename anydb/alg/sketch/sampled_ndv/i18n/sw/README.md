# Hesabu ya Ondoa Udumifu kwa Mtiririko

`sampled_ndv` hupokea hashi za biti 64 zilizogawanywa kwa usawa, na kuhifadhi sampuli kufikia kikomo cha uwezo. Inafaa kwa kuhesabu kwa vipande wageni, ufunguo wa fahirisi, au aina za matukio.

## Matumizi

Vipande viwili vina sehemu ya ufunguo unaofanana. Baada ya kuunganishwa, kila hashi huhesabiwa mara moja tu.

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

## Usahihi na Muunganisho

Kabla ya kufikia kikomo cha uwezo mara ya kwanza, matokeo ni sawa na idadi ya hashi tofauti. Mgongano wa hashi huinganisha ufunguo tofauti. Baada ya kuzidi kikomo, masharti ya ziro mfululizo katika biti za chini huongezwa hatua kwa hatua, na idadi ya msingi hukuruhusiwa kwa kuzidisha idadi iliyohifadhiwa kwa kinyume cha kiwango cha sampuli. Ikiwa uwezo ni mdogo sana, sampuli inaweza kutokuwa na kitu na matokeo pia yanaweza kuwa sifuri. Usiingize moja kwa moja nambari zinazoongezeka.

Vipande hutumia pamoja uwezo, uwekaji wa ufunguo, algoriti ya hashi, na mbegu sawa. `merge` huchukua masharti ya sampuli yenye ukali zaidi kisha huondoa udumifu. Kuunganisha tena tena sampuli ileile hakiingizi hesabu mara mbili.

Tumia `mask()` na `sample()` kuhifadhi hali; mpangilio wa kurudia hauna utaratibu maalum. `Sketch::restore` hukataa maski za biti za chini zisizo mfululizani, hashi zinazorudiwa, hashi zisizokidhi masharti ya sampuli, na picha za haraka zilizozidi uwezo. Mteja ndiye anayehusika kurekodi algoriti, mbegu, na uwezo.
