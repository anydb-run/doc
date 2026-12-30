# Dopasowywanie symboli wieloznacznych dla bajtów

Dopasowuje bezpośrednio dowolny ciąg bajtów, w tym zerowy bajt i nieprawidłowe sekwencje UTF-8, bez konieczności dekodowania znaków. Nadaje się do filtrowania kluczy, reguł hostów i operacji `LIKE` w SQL. Dopasowanie obejmuje całe dane wejściowe i nie wymaga alokacji pamięci.

## Symbole wieloznaczne dla bajtów

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` rozróżnia wielkość liter. `*` dopasowuje dowolną długość, a `?` dopasowuje jeden bajt. `[a-z]` i `[z-a]` oznaczają ten sam zakres, a `^` na początku odwraca zbiór. Ukośnik odwrotny ekranuje następny bajt; niezamknięty nawias lewy jest traktowany literalnie.

## Operacja LIKE w SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % dopasowuje dowolną liczbę znaków, a _ dopasowuje jeden znak, a nie jeden bajt.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Składanie wielkości liter dotyczy wyłącznie liter alfabetu angielskiego.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' przekształca bezpośrednio następujący znak procentu w znak literalny.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Wzorzec nie może kończyć się znakiem ekranującym.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: rozróżnia wielkość liter; domyślnie używa ukośnika odwrotnego do ekranowania.
- `like_match_ci`: nie rozróżnia wielkości liter alfabetu angielskiego; domyślnie używa ukośnika odwrotnego do ekranowania.
- `like_match_with`: własny znak ekranujący; przekazanie `None` wyłącza ekranowanie, a `Fold::Ascii` składa litery alfabetu angielskiego.

`_` liczy punkty kodowe Unicode; jeden znak chiński lub jedna emotikona zajmują po jednym `_`. Sprawdzanie ekranowania poprzedza rozpoznawanie symboli wieloznacznych, dlatego `ESCAPE '%'` może dopasować literalny znak procentu. W przypadku potrzeby pełnego składania wielkości liter Unicode należy najpierw przekonwertować oba ciągi na małe litery, a następnie użyć `like_match`.

## Kompromisy

`LIKE` zapisuje jedynie pozycję cofnięcia dla ostatniego `%`; cofanie postępuje wyłącznie do przodu. Przy stałym wzorca czas wykonania rośnie liniowo z długością tekstu, a w najgorszym przypadku nie przekracza iloczynu długości tekstu i długości wzorca. Literał na początku jest porównywany za pomocą pojedynczego porównania wycinka, a po `%` ciągły literał z uwzględnieniem wielkości liter jest lokalizowany przez jedno wyszukiwanie znaków.

Symbole wieloznaczne dla bajtów również zapisują jedynie pozycję ostatniego symbolu o zmiennej długości, ale cofanie może prowadzić do powtarzającego się porównywania końcówki wzorca; długie wzorce i powtarzające się dane zwiększają czas wykonania.

Obie metody są przeznaczone dla krótkich wzorców i krótkich tekstów. Jeśli ten sam wzorzec ma być wielokrotnie dopasowywany do bardzo długiego tekstu, należy zastosować indeks odwrócony lub prekompilowane wyrażenie regularne.
