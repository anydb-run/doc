# Estimarea frecvenței în flux

`freq_sketch` estimează numărul de apariții ale cheilor de octeți folosind un spațiu fix. Nu este necesară stocarea cheilor originale; suportă scrierea unică a numărului de repetiții, precum și combinarea diferitelor fragmente care folosesc aceeași configurație.

## Utilizare

Exemplu de numărare a aparițiilor aceluiași produs în două fragmente.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Alegerea parametrilor

- `Sketch<W, D>` este format din D rânduri, fiecare cu W contoare nesignate, ocupând un spațiu de contorizare de 4 × W × D octeți. Lățimea rândului trebuie să fie o putere a lui doi mai mare decât unu, iar numărul de rânduri trebuie să fie pozitiv. Suma tuturor indicienților de rând poate folosi cel mult 64 de biți, iar dimensiunea este verificată la compilare.
- `add` și `estimate` calculează un singur hash pentru cheie. Fiecare rând folosește segmente de biți care nu se suprapun pentru a selecta sloturile, iar interogarea preia valoarea minimă a contoarelor din toate rândurile. Coliziunile de hash pot duce la rezultate mai mari. La un număr fix de rânduri, creșterea lățimii rândului reduce de obicei coliziunile.
- `add_hash` și `estimate_hash` reutilizează un hash uniform existent. Numerele consecutive nu pot fi folosite direct ca hash. Toate fragmentele, interogările și actualizările trebuie să utilizeze aceeași codificare, același algoritm de hash și aceeași sămânță.
- `merge` adună valorile pe sloturi, iar ponderile aceleiași chei din fragmente se adună. Combinările repetate duc la contorizare duplicată. Când un slot atinge `u32::MAX`, acesta încetează să mai crească, iar frecvențele care depășesc această valoare pot fi subestimate. `total` acumulează independent ponderea totală și încetează să mai crească la atingerea `u64::MAX`.

Actualizările și interogările accesează fiecare câte D sloturi, iar combinarea parcurge întreaga tabelă de contorizare.

## Salvare și restaurare

`write` adaugă la un buffer de octeți ponderea totală, lățimea contorului și numărul de grupuri. Fiecare opt sloturi sunt marcate într-un octet cu pozițiile nenule; se scriu doar valorile nenule, iar întreaga tabelă este codificată little-endian folosind între unu și patru octeți, în funcție de valoarea maximă.

`read` citește o instantanee completă și verifică lungimea și ponderea fiecărui rând. După saturația contoarelor, suma rândurilor poate fi mai mică decât ponderea totală. Apelantul este responsabil pentru înregistrarea limitelor instantaneelor și pentru menținerea coerenței numărului de rânduri, a lățimii rândurilor, a codificării cheilor și a algoritmului de hash. După restaurare, actualizările și combinările pot continua.
