# nt_bench

Nuair a thathar a' measadh pharsairean agus leabharlannan sreathachaidh, chan urrainn do chunntas ùine a-mhàin cuideam cuimhne riarachadh na cruachainn a nochdadh.

`nt_bench` a’ toirt bunait-chomharaich do [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) agus [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Le [`nested-text`](https://docs.rs/nested-text) mar bhun-loidhne, tomhaisear an dà chuid an ùine chuibheasach agus an àireamh riarachaidh cruachainn gach obrachadh.

Mus tig a' bheincmark gu crìch, thèid toraidhean an neo-shreathachaidh agus na cuairt-shreathachaidh a thar-shealladh gus dèanamh cinnteach gu bheil ciall an dà thaobh a' choimeis co-ionann.

## Cleachdadh

```bash
cargo run --profile bench -p nt_bench
```

Ginnte an sampall anns a' chuimhne: 200 faclair neadaichte, le dà shreang, liosta trì eileamaidean agus fo-fhaclair dà iuchair anns gach nì (far a bheil `desc` na luach ioma-loidhne de thrì loidhnichean).

Blàthaichear gach obrachadh 10 turais an toiseach, an uair sin tomaisear 200 cuairt, agus clò-bhuailtear an ùine chuibheasach agus an àireamh riarachaidh gach obrachadh.

## Coimeas coileanaidh

Tomhaiste air `aarch64`, le `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Gnìomh                         | An gnìomhachadh seo            | [`nested-text`](https://docs.rs/nested-text) | Àireamh de riarachaidhean |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Dearbhadh na sintacs           | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849               |
| Parsadh gu craobh luachan      | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849             |
| Dì-shreathachadh（le sealbh）  | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682           |
| Dì-shreathachadh（le h-iasad） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682             |
| Sreathachadh                   | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415               |

Tha an ùine iomlan an urra ri bathar-cruaidh agus paramadairean cruinneachaidh, agus tha barrachd luach iomraidh ann an coimeas iomadan.

## Mìneachadh

- Cleachdar `loads`, `from_str` agus `to_string` bho `nested-text` mar bhun-loidhne, leis an aon rèiteachadh togail as fheàrr aig a' bhun-loidhne 's an stòr seo.
- Cunntar an àireamh riarachaidh tro chòmhdach `GlobalAlloc`, agus cunntar `alloc` agus `realloc` le chèile aon turas.
- Ginnte an sampall anns a' chuimhne, gun leughadh no sgrìobhadh gu diosg, gus buaireadh leughaidh is sgrìobhaidh fhaidhlichean a sheachnadh.
- Mus tig e gu crìch, thèid dearbhadh gu bheil toraidhean neo-shreathachaidh an dà bhuileachadh co-ionann, gu bheil an dreach iasaid agus an dreach seilbh co-ionann a rèir gach raon, agus gu bheil an toradh sreathachaidh comasach air a pharsadh gu cuairteach.
