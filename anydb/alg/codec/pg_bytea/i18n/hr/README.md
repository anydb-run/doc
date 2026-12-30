# Tekstualno kodiranje i dekodiranje binarnih polja

Čitanje heksadecimalnog teksta i zastarjelog teksta s escapiranim znacima iz binarnih polja u PostgreSQLu. Običan ulaz izravno preuzima izvorni slice, a ulaz s escapiranim znacima ponovno koristi predmemoriju pozivatelja. Pri slanju vrijednosti binarnog protokala izravno se mogu proslijediti izvorni bajtovi.

## Upotreba

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` dopisuje heksadecimalni tekst malim slovima s prefiksom `\x` u postojeću predmemoriju. `encode` vraća novi niz znakova. Ako prefiks nije potreban, upotrijebite `write_hex` ili `encode_hex`. Za dopisivanje broja bez prefiksa postojećem nizu znakova upotrijebite `append_hex`.

`decode` prihvaća prefikse `\x` ili `\X` te zahtijeva da svaki bajt bude predstavljen dvjema uzastopnim heksadecimalnim znamenkama; praznine se ne preskaču. Bez prefiksa dvostruki nazadni kosički predstavlja jedan nazadni kosički, a troznamenkasti osamici escapirani znakovi valjani su samo između `\000` i `\377`. Pri pogrešci privremeni se sadržaj briše, ali se zadržava kapacitet.

Kada trebate zasebno posjedovati rezultat, upotrijebite `decode_owned`. Za zasebnu obradu heksadecimalnih brojeva bez prefiksa upotrijebite `decode_hex`. Nizovi i uvezene datoteke možda su već prošle kroz obradu vanjskih escapiranih znakova, pa pozivatelj najprije treba utvrditi sloj kodiranja u kojem se polje nalazi.

Prilikom pisanja heksadecimalnog teksta bez prefiksa u datoteku ili terminal, `write_hex_to` kodira podatke u dijelovima na steku, pri čemu se u svakom koraku upisuje najviše 512 bajtova; pri pogrešci pisanja odmah se vraća pogreška. Pri parsiranju escapiranih znakova u kojima je dopuštena samo jedna ili dvije heksadecimalne znamenke, za čitanje pojedinačnog znaka upotrijebite `hex_digit`; dopušteni su i velika i mala slova.
