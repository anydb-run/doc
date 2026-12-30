# mcut_bench

Baliozketa-tresna independentea: korpus eta konpilazio-optimizazio baldintza berdinetan, [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) eta Rusteko hizki-banaketa-liburutegi nagusien ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) fluxua, abiarazte hotzaren pile-memoria eta prozesuaren RSS erabilera zeharkalki alderatzen ditu.

Tresna hau soilik balorazio lokalera eta datu-bilketarako da, ez da publikoki ezarri.

## Exekuzio modua

```bash
# Exekutu motor guztien azpi-prozesu independenteen memoria eta fluxu-tasa balorazioa
cargo run --profile bench -p mcut_bench

# JSON bilketa-emaitzak SVG diagramak eta dokumentu sortzaileak kontsumitzeko
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Konparazio SVG diagramak sortu eta txinera-ingles balorazio dokumentuan idatzi
./bench/bench.js --local

# Inprimatu ohiko txinera sinplifikatua/tradizionala eta nahasitako testuinguruetako Precise / Search tokenizazio emaitzak
cargo run --profile bench -p mcut_bench -- --sample
```

## Balorazio diseinua

- Prozesu-bereizketa: modu nagusian, motor bakoitzarentzat `--worker <engine>` azpi-prozesu independentea abiarazten da, liburutegi bakoitzeko barneko cache estatikoak eta kargatutako hiztegiak elkarren pilaren memorian eta `Max RSS`-an kutsatzea saihesteko.
- Memoria estatistika: `#[global_allocator]` pertsonalizatu bidezko zenbaketa atomikoak erabiliz, pilaren memoria biziak, pilaren goi-maila eta banaketa kopurua erregistratzen da denbora errealean, eta `libc::getrusage` bidez sistema mailako goi-maila erreala neurtzen da (`Max RSS`).
- Eszena estaldura: `mcut-stream` (hiztegi handia, lehenetsita), `mcut-sm` (hiztegi txikia), `mcut-zh` eta oinarrizko lerro nagusiak aldi berean konparatzen dira, txinera sinplifikatua laburra (`zh_short`), txinera sinplifikatua luzea (`zh_doc`), txinera tradizionala luzea (`zht_doc`), txinerako bilaketa modua (`zh_search`), japonera luzea (`ja_doc`), tailandar luzea (`th_doc`) eta zazpi hizkuntzako nahasketako testu luzea (`mixed_doc`) estaltzen dituzte.
- Konparazio eremua: `charabia` offline erabilgarriaren mugen barruan aktibatzen dira `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (ez dira barnekonstruzioan online deskargatutako hiztegi handiak behar dituzten `japanese` eta `korean` ezaugarriak).
