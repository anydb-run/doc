# mcut_bench

Inneal-deuchainn bhun-loidhne neo-eisimeileach, fo na h-aon chumhachan airson corpora agus optamachadh co-dhèanta, airson coimeas còmhnard a dhèanamh eadar [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) agus prìomh leabharlannan sgoltadh-facal Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) a thaobh toradh-obrach, cuimhne-ruisgeachaidh nuair a thèid a chur air bhog às an fhuar, agus cleachdadh RSS a’ phròiseis.

Chan eil an inneal seo ach airson deuchainn is cruinneachadh dàta gu h-ionadail; chan eil e air a lìbhrigeadh do dh'àrach.

## Dòighean ruith

```bash
# Ruith deuchainnean cuimhne is tomhas srutha airson gach innle ann an fo-phròiseas ùr neo-eisimeileach
cargo run --profile bench -p mcut_bench

# Sgaoil toraidhean cruinneachaidh JSON airson clàran SVG is gnìomhaichear docamaid
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Cruthaich clàran coimeis SVG is sgrìobh do dh'docamaid deuchaind Sìonaise-Beurla
./bench/bench.js --local

# Prìntig toraidhean roinneadh-facail Precise / Search airson teagmhannean deuchaind a' bhrùth-Sìonaidh (shimplidh is tràidiseanta) is mì-lana a tha cumanta
cargo run --profile bench -p mcut_bench -- --sample
```

## Dealbh deuchainn

- Giùlan pròiseise: 'S e suirbhidh a tha san mhodh smachd-maor a th' ann mar àbhaist, a' ginteachadh fo-phròiseas ùr neo-eisimeileach `--worker <engine>` airson gach innle, gus seachnadh gun do gach leabharlann a' toirt a' churramachaidh statach taobh a-staig no fàclairean air an luchdachadh a phuinnseadh air cuimhne stac is `Max RSS`.
- Staitistig cuimhne: Le àireamhaire atomach tro `#[global_allocator]` sònrachail, a' clàradh gu fìor-ùine bith-earrannan beò stac, mullaich stac is àireamh sgeulachd, is tro `libc::getrusage` a' cruinneachadh caitheamh RSS as àirde aig an t-siostam (`Max RSS`).
- Cruth-ùrlair: A' coimeas `mcut-stream` (fàclaire mòr mar àbhaist), `mcut-sm` (fàclaire beag), `mcut-zh` is bonlagh prìomh-shruth, a' còmhdach eachdraidhean giorra Sìonaidh shimplidh (`zh_short`), teacsa fada Sìonaidh shimplidh (`zh_doc`), teacsa fada Sìonaidh thràidiseanta (`zht_doc`), modh lorg Sìonaidh (`zh_search`), teacsa fada Cèin (`ja_doc`), teacsa fada Tai (`th_doc`) is teacsa fada mì-lana seachd chànan (`mixed_doc`).
- Raon coimeis: Tha `charabia` a' cur an cèill `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` sa raon a tha ri fhaigh gun lìon, gun `japanese` is `korean` (feartan a dh'fheumas fàclaire mòr a luchdachadh bho lìon an-dràsta).
