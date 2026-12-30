# Kódování a dekódování desítkových čísel do binární podoby

Převádí mezi binárním formátem čísel PostgreSQL a desítkovými koeficienty. Upravuje pouze obsah zapisovatelných polí; předponu délky zpracovává volající strana. Běžné celočíselné koeficienty se přímo seskupují na zásobníku a při dekódování se využívá vstupní data. Desítkový řetězec se vytváří pouze tehdy, překračuje-li hodnota rozsah celých čísel.

Tento balíček zpracovává typ `NUMERIC`. Data typu datum, čas a interval zpracovává [pg_temporal_wire](../../../pg_temporal_wire) ve stejném pracovním prostoru. Převody databázových typů a mapování chyb protokolu zůstávají v `db/pg/proto`.

## Použití

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Skutečnou hodnotu získáte vynásobením koeficientu deseti umocněným zápornou hodnotou skály. `write_i128` přijímá nezápornou škálu, zatímco `write_coefficient` přijímá desetinný řetězec představující celé číslo s volitelným znaménkem a podporuje také zápornou škálu. `Special::write` zapisuje hodnoty, které nejsou čísly, nebo plus či minus nekonečno. Zápis se přidává k již existujícímu vyrovnávacímu paměťovému poli; při neplatných parametrech zůstává původní obsah zachován.

`Numeric::decode` ověří celý datový blok a vrátí celočíselný koeficient a škálu, přesný desetinný text nebo speciální hodnotu. Zobrazovaná škála může mít maximálně 16383; váha je uložena jako znaménkové krátké celé číslo a počet skupin jako bezznaménkové krátké celé číslo. Nadbytečné bajty, neplatné skupiny i nenulové číslice překračující zobrazovanou přesnost vyvolají chybu.
