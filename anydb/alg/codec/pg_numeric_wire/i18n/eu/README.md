# Zenbaki hamartarren kode/deskodetza binarioa

PostgreSQL-en zenbaki-formatu binarioaren eta koefiziente hamartarren artean bihurtzen du. Atalen edukia bakarrik irakurri eta idazten du; luzera-prefikioa deitzaileak kudeatzen du. Zenbaki-osoko koefiziente arruntak pilan zuzenean multzokatzen dira; deskodetzeak sarrera mailegutan hartzen du, eta zenbaki-osoko tartea gainditzen denean bakarrik sortzen da hamartar-katea.

Pakete honek `NUMERIC` kudeatzen du. Datak, orduak eta tarteak lan-eremu bereko [pg_temporal_wire](../../../pg_temporal_wire) moduluan kudeatzen dira. Datu-baseko moten bihurketak eta protokolo-erroreen mapatzeak `db/pg/proto`-n geratzen dira.

## Erabilera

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

Koefizientea hamaren eskala negatiboko potentzia batez biderkatuz lortzen da benetako balioa. `write_i128`-k eskala negatibo-ezak onartzen du; `write_coefficient`-k zeinu aukeragarriko hamartar-osoko katea onartzen du, eskala negatiboak ere onartzen ditu. `Special::write`-k ez-zenbakiak edo plus/minus infinituak idazten ditu. Idazketak dagoeneko badagoen buferrean gehitzen da; parametroak baliogabeak badira, jatorrizko edukia gordetzen da.

`Numeric::decode`-k datu-sekuentzia osoa egiaztatzen du, eta oso-koefizientea eta eskala, hamartar-testu zehatza edo balio berezi bat itzultzen ditu. Erakusten den eskala gehienez 16383 da; pisua oso labur sinatua da, eta multzo-kopurua oso labur sinatu gabea. Byte gehigarriek, multzo baliogabeek eta erakusteko zehaztasuna gainditzen duten zeroez bestelako zenbakiek errorea eragingo dute.
