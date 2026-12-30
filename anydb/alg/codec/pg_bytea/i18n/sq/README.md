# Kodimi dhe dekodimi tekstual i fushave binare

Lexon tekstin heksadecimal dhe tekstin me evitime të vjetra të fushave binare të PostgreSQL. Për hyrjet e zakonshme përdoret drejtpërdrejt feli origjinale, ndërsa për hyrjet me evitime ripërdoret tamasi i thirrësit. Kur dërgohen vlera sipas protokollit binar, mund të përdoren drejtpërdrejt bajtet origjinale.

## Përdorimi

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

`write` i shton tamasi ekzistues tekstin heksadecimal me shkronja të vogla dhe me parashtesën `\x`. `encode` kthen një varg të ri. Kur parashtesa nuk nevojitet, mund të përdoren `write_hex` ose `encode_hex`. Për t'i shtuar numrave pa parashtesë një vargu ekzistues, përdorni `append_hex`.

`decode` pranon parashtesat `\x` ose `\X` dhe kërkon që çdo bajt të përfaqësohet nga dy shifra heksadecimale radhazi, pa anashkaluar hapësirat. Kur parashtesa mungon, dy pjerrëza përfaqësojnë një pjerrëz, ndërsa evitimet me tre shifra oktale janë vetëm nga `\000` deri në `\377`. Në rast gabimi, përmbajtja e përkohshme zbrihet, por ruhet kapaciteti.

Për të zotëruar rezultatet në mënyrë të pavarur, përdorni `decode_owned`. Për të përpunuar veçmas numrat heksadecimale pa parashtesë, përdorni `decode_hex`. Tabela dhe skedarët e importuar mund të kenë përpunuar tashmë evitimet e shtresës së jashtme, prandaj thirrësi duhet të përcaktojë fillimisht shtresën e kodimit të fushës.

Për të nxjerrë në skedar ose terminal tekst heksadecimal pa parashtesë, `write_hex_to` e kodon atë në grupe në stack, duke shkruar deri në 512 bajta në çdo hap; në rast gabimi gjatë shkrimit, kthehet menjëherë. Kur gjatë analizës lejohen vetëm evitime me një ose dy shifra heksadecimale, përdorni `hex_digit` për të lexuar një karakter të vetëm; janë të pranueshme si shkronjat e mëdha, ashtu edhe të vogla.
