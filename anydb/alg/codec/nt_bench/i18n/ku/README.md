# nt_bench

Di nirxandina parser û kitiyên seriyekirinê de, hesaba tenê ya demê pestana bîsterê ya ji veberhêna heap-ê nîşan nade.

`nt_bench` ji bo [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) û [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) pîvana berawirdkirinê peyda dike.

Bi [`nested-text`](https://docs.rs/nested-text) wek bingeh, navîniya demê û hejmara veberhêna heap-ê ya her karêkê bi heman demê tê pîvandin.

Beriya dawîbûna baskerekê, encamên gerrê ve-seriyekirin û seriyekirinê bi awayekî xweş têne kontrolkirin da ku yekbûna wateyî ya her du aliyan garantî bibe.

## Bikaranîn

```bash
cargo run --profile bench -p nt_bench
```

Nemoyên di bîsterê de tên çêkirin: 200 peymanên neesteya, her yek du rêzok, lîsteyek sê-elementî û fermaneyek du-klavîyê dihewîne (ku `desc` nirxek sê-rinê ye).

Her karêk berî destpêkê 10 caran tê garmalkirin, paşê 200 dor tê pîvandin, navîniya demê û hejmara veberhêna her karêkê tê çapkirin.

## Berawirdkirina Performansê

`aarch64` pîvana rastîn, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operasyon                 | Keresteyiya vê                 | [`nested-text`](https://docs.rs/nested-text) | Hejmara veqandinan |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Kontrolkirina gramarê     | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| Parçandina bo darê nirxan | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| Dîseriyalîzekirin (xwedî) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| Dîseriyalîzekirin (qarz)  | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| Seriyalîzekirin           | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

Demê mutleq li gorî hardware û parametreyên kompîlasyonê diguhere; berawirdkirina rêjeyan bêtir nûserok e.

## Ravekirin

- Bingeh `loads`、`from_str` û `to_string` yên `nested-text` bikar tîne, bi heman sênaveya avakirina baştirbûyî wek vê ambarê.
- Hejmara veberhênan bi baskera `GlobalAlloc` tê hejmartin; `alloc` û `realloc` her du wek carekê tên hejmartin.
- Nemoyên di bîsterê de tên çêkirin, xwendin û nivîsîn li ser dîskê tune; carûbûna xwendin û nivîsîna pelan tê birîn.
- Beriya dawîbûnê kontrol kirin ku encamên ve-seriyekirina her du armancan wekhev in, versiyona lêbûyî û xwedîtî bi qasî her qatêk wekhev in, û derketina seriyekirinê dikare were gerr-parsekirin.
