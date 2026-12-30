# Kodowanie i dekodowanie tekstowe pól binarnych

Odczytuje tekst w formacie szesnastkowym oraz tekst z tradycyjnymi sekwencjami escape dla pól binarnych w PostgreSQL. Zwykłe dane wejściowe są bezpośrednio przekazywane z oryginalnego slice'a, a dane escape wykorzystują bufor wywołującego. Podczas wysyłania wartości w protokole binarnym można bezpośrednio przekazać oryginalne bajty.

## Sposób użycia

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

`write` dołącza do istniejącego bufora tekst w formacie szesnastkowym w małych literach z prefiksem `\x`. `encode` zwraca nowy ciąg znaków. Gdy prefiks nie jest potrzebny, można użyć `write_hex` lub `encode_hex`. Do dołączania liczb bez prefiksu do istniejącego ciągu znaków służy `append_hex`.

`decode` akceptuje prefiksy `\x` lub `\X` i wymaga, aby każdy bajt był reprezentowany przez dwie kolejne cyfry szesnastkowe, bez pomijania znaków białych. Bez prefiksu podwójny ukośnik odwrotny oznacza jeden ukośnik odwrotny, a trzycyfrowe sekwencje escape w systemie ósemkowym muszą mieścić się w zakresie od `\000` do `\377`. W przypadku błędu tymczasowa zawartość jest czyszczona, a pojemność bufora jest zachowywana.

Jeśli wymagane jest niezależne przechowywanie wyniku, należy użyć `decode_owned`. Do osobnego przetwarzania liczb szesnastkowych bez prefiksu służy `decode_hex`. Tablice i pliki importowane mogą już zawierać przetworzone zewnętrzne sekwencje escape, dlatego wywołujący powinien najpierw określić poziom kodowania, na którym znajduje się dane pole.

Podczas wypisywania tekstu w formacie szesnastkowym bez prefiksu do pliku lub terminala, `write_hex_to` koduje dane partiami na stosie, zapisując za każdym razem maksymalnie 512 bajtów; błąd zapisu powoduje natychmiastowe zwrócenie kontroli. Do parsowania sekwencji escape dopuszczających tylko jedną lub dwie cyfry szesnastkowe służy `hex_digit`, który odczytuje pojedynczy znak, niezależnie od wielkości liter.
