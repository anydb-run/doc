# Įrašų ribų skenavimas per blokus

Nustato visus įrašus bet kuriuo suskaidytu baitų sraute. Skenavimas išsaugo laukų pradžios, citavimo ir eskalavimo būsenas, neįrašo įvesties ir neskiria atminties. Tinka atskirais blokais skaitomam atskirtuvu teksto ar eilutėmis siųstamams koduotiems įrašams.

## Naudojimas

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` iš eilės priima atskirtuvą, kabutes ir eskalavimo simbolį. Citavimas įjungiamas tik tada, kai kabutė stovi lauko pradžioje. Kai kabutė ir eskalavimo simbolis sutampa, dvi iš eilės einančios kabutės reiškia literalinę kabutę. Tai teisingai nustatoma net tada, kai šie du baitai priklauso skirtingiems duomenų blokams. `Scanner::text` praleidžia vieną baitą po eskalavimo simbolio.

`feed` priima tik dar nenuskaitytą dalį. Grąžinamas ilgis skaičiuojamas nuo einamojo pjūvio pradžios ir apima baigiamąjį naujos eilutės simbolį. Pasiekus ribą, būsena automatiškai atnaujinama, o likusį pjūvį galima toliau perduoti. `None` reiškia, kad einamasis blokas baigtas; būsena išsaugojama ir perduodama į kitą bloką. Atsisakant einamojo įrašo, iškviečiamas `reset`.

`split` tiesiogiai pasitelkia visą buferio įrašą, išsaugodamas eilutės pabaigą ir paskutinę dalį be naujos eilutės. Jis tik skaido ribas. Ar įvesties pabaigoje priimami nebaigti citavimai ir kaip pranešama apie laukų klaidas, nusprendžia aukštesnio lygio analizatorius.
