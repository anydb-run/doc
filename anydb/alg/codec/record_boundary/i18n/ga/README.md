# Im scrúdú teorainneacha taifid idir bloic

Suigh na taifid iomlána as sruthanna báite a roinneadh ar aonair. Coinníonn an scandálaí staid tosaíocht an réimse, na gciallú agus an scapa, ní stóráiltear an t-ionchur, ní dhéantar cuimhne a dháileadh. Oiriúnach do théacs le scaoilteoirí a léamh bloc ar bloc nó taifid chódaithe a sheoladh líne ar líne.

## Úsáid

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

`Scanner::csv` ghlacann sé an scaoilteoir, an ciallú agus an scap in oird. Ní osclaítear ciallú ach amháin nuair atá ciallú ag tosach an réimse. Nuair a bhíonn an ciallú agus an scap mar an gcéanna, léiríonn dhá chiallú leanúnach ciallú litriúil. Déantar é seo a dheisiú go ceart fiú má bhíonn an dá bháite i mboilc shain eile. Léimeann `Scanner::text` thar an mbáite arna dtuairt leis an scap a dhéantach.

Glacann `feed` ach an chuid nach scáinneadh amháin. Filleann fad ó thús an sliseáin iarúil, agus líne deiridh san áireamh. Athshocraíonn an staid go huathoibríoch nuair a léitear teorainn, is féidir an sliseán fágtha a leanúint isteach. Ciallaíonn `None` go bhfuil an bloc reatha éagórtha, coinnigh an staid agus seol an chéad bloic eile. Glaoch ar `reset` chun an taifid reatha a fágáil.

Iompraíonn `split` taifid go díreach ón bhualán iomlán, ag coinneáil deireadh líne agus an t-aonad deireannach gan líne. Ní roinneann sé ach teorainneacha. An bhfacaítear ciallú neamhiomlán ag deireadh an t-ionchuir, agus conas earráideacha réimse a thuairisciú, cinnteoidh an parséir uachtarach é.
