# Sganadh crìochan chlàran thar bhlocaichean

Lorg clàran slàn ann an sruth bhithichean air a roinn ann an dòigh sam bith. Cumaidh an sganaiche staid toiseach raointean, iomraidh agus sàrachadh; chan eil e a’ cumail an t-inntrigeadh, chan eil e a’ sgaradh cuimhne. Tha e freagarrach airson teacsa sgaraidh a leughadh bloca air bhloca, no clàran còdaichte a chur loidhne air loidhne.

## Cleachdadh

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

Gabhaidh `Scanner::csv` an t-sgaradair, an comharra-iomraidh agus an comharra-sàrachaidh ann an òrdugh. Chan eil comharra-iomraidh aig toiseach raoin ach a’ cur iomradh an gnìomh. Nuair a tha an comharra-iomraidh agus an comharra-sàrachaidh co-ionann, tha dà chomharra-iomraidh an dèidh a chèile a’ riochdachadh comharra-iomraidh fhìor. Nì e an dearbhadh ceart fiù ’s ma tha an dà bhith a’ buntainn ri blocaichean dàta eadar-dhealaichte. Leigidh `Scanner::text` aon bhith às dèidh an comharra-sàrachaidh seachad.

Chan eil `feed` a’ gabhail ach am pàirt nach deach a sganadh fhathast. Tha an fhaid a thilleas air a tomhas bho thoiseach an t-sleamhnain làithrich, a’ gabhail a-steach an loidhne-nuadhachaidh aig an deireadh. Nuair a ruigear crìoch, ath-shuidhichear an staid gu fèin-obrachail, agus faodar an t-sleamhainn a tha air fhàgail a chur a-steach a-rithist. Ma thilleas `None`, tha am bloca làithreach air a chleachdadh; cumar an staid agus cuiribh am bloca atharrachaidh. Gus an clàr làithreach a leigeil dheth, glaodh `reset`.

Gabhaidh `split` clàran dìreach bhon bhùfar slàn, a’ cumail deireadh na loidhne agus am pàirt mu dheireadh gun loidhne-nuadhachaidh. Chan eil e ach a’ sgaradh nan crìochan. Nuair a thig an t-inntrigeadh gu crìch, bidh an parser àrd-ìre a’ co-dhùnadh an gabh ri comharra-iomraidh neo-chruinn agus ciamar a chaidh mearachdan raoin a thaisbeanadh.
