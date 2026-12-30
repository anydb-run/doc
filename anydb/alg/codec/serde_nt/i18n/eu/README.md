# serde_nt

[NestedText](https://nestedtext.org) konfigurazio-fitxategietarako eta eskuz editatzeko testuetarako.

[serde](https://serde.rs) ekosistemarekin integratzean, tarteko zuhaitza eraiki eta gero bihurtzeak heap esleipen eta kopiatze kostuak gehitzen ditu.

`serde_nt`-ek [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) oinarritzat hartuta, fluxuko desserializazioa eta serializazioa eskaintzen ditu.

Deserializazioak zero-kopia maileguan hartzea onartzen du `&str` eta `Cow<str>`-rekin, hosto-balioak kate gisa mapatzen dira zenbaki, boolear, karaktere eta enumetara.

## Erabilera

Demo-kodea [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) fitxategian dago.

Exekutatzeko komandoa: `cargo run -p serde_nt --example conf`

```rust
//! NestedText egitura batera deserializatu eta gero testura serializatu

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Interfazea

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Pasaldi bakarrean fluxu bidez deserializatzen du NestedText testua `T`-ra, tarteko zuhaitzik eraiki gabe; zuzenean mailega daitezke `&str` edo `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Dagoeneko analizatutako `nt_syntax::Value` balio-zuhaitzetik `T`-ra deserializatzen du.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Pasaldi bakarrean fluxu bidez serializatzen du NestedText testura, tarteko `Value` zuhaitzik esleitu gabe; irteeraren amaieran lerro-jauzia du.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` jabetza duen `nt_syntax::Value<'static>`-ra serializatzen du.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` balio-zuhaitza testura idazten du, `to_string`-en formatu-arau berberekin.

### Error eta Result

`Error`-k `Syntax(nt_syntax::SyntaxError)` eta `Msg(String)` ditu, eta `Error::msg` eskaintzen du errore semantikoak eraikitzeko.

`Result<T>` `Result<T, Error>`-ren aliasa da.

## Moten mapaketa

- Kateak bere horretan mapatzen dira; zenbakiak, boolearrak (`true`/`yes` eta `false`/`no`, maiuskula/minuskulak bereizi gabe), `char` eta `FromStr` motak kate gisa interpretatzen dira
- `Option<T>`: balio hutsa `None`-ri dagokio, eta balio ez-hutsa `Some`-i.
- Zerrendak, tuplak, mapak eta egiturak NestedText zerrenda eta hiztegiei dagozkie.
- Enumak kate edo gako bakarreko hiztegiei dagozkie; unitate-aldaerak eta datua duten aldaerak onartzen ditu.
- `#[serde(untagged)]` eta `#[serde(borrow)]` onartzen ditu; maileguan oinarritutako deserializazioa zero-kopia da.

## Atzera-idazketaren arauak

- Koska 2 zuriune finkoa da; lerro-jauzia edo hasiera/amaierako zuriuneak dituzten kateak `>` lerro anitzeko bloke gisa idazten dira.
- Lerro bakarrean idatz ezin daitezkeen gakoak (`: `, hasiera/amaierako zuriuneak, lerro-jauzia dituztenak edo sintaxi-aurrizki batekin hasten direnak) `: ` lerro anitzeko gako gisa berridazten dira.
- Zerrenda hutsa `[]` gisa idazten da, hiztegi hutsa `{}` gisa, eta kate hutsa `key:` gisa.
- `\r\n` eta `\r` soila `\n` gisa idazten dira beti.

## Erroreak

NestedText-ek ez du eskema-murrizketarik; sintaxi-erroreak lerroz lerro ematen dira.

Mezuak ofizialarekin hitzez hitz bat datoz, adibidez `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` eta `from_value`-ren mota-desadostasunak `Error::Msg` gisa sailkatzen dira, lerro-zenbakirik gabe.

## Errendimendua

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) tresnaren proba errealak: 200 hiztegi nestkatu, `aarch64` arkitektura, `--profile bench` aukera, operazio bakoitzaren iraupena eta heap esleipen kopurua.

| Eragiketa                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Banaketa-kopurua |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaxia-egiaztapena            | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849      |
| Balio-zuhaitz gisa deskribatzea | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849    |
| Deskiriazibazioa (jabetza)      | 130 µs                   | 379 µs                                       | 2,438 vs 17,682  |
| Deskiriazibazioa (mailean)      | 101 µs                   | 379 µs                                       | 638 vs 17,682    |
| Sirializazioa                   | 40 µs                    | 289 µs                                       | 2 vs 10,415      |

## Mugak

- Ez ditu byte-multzoak onartzen; NestedText-ek ez du mota bitarrarik.
- Hiztegi-gakoak kate gisa serializatu behar dira; zerrenda edo hiztegia gako gisa erabiltzeak errorea ematen du.

Bateragarritasun-probak ofizialeko 148 kasu estaltzen ditu; dokumentu baliozkoak berridatzi eta berriro analizatzean, balio-zuhaitza ez da aldatzen.

Errore-mezuen eta lerro-zenbakien hitzez hitzeko alderaketa `nt_syntax` probetan dago.
