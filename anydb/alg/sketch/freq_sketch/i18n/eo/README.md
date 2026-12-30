# Takso de fluaj frekvencoj

`freq_sketch` taksas per fiksa spaco la aperokvantojn de bajtaj ŝlosiloj. Ne bezonas konservi la originalajn ŝlosilojn; permesas unufoje skribi la ripeton, kaj povas kunigi diversajn fragmentojn kun la sama agordo.

## Uzo

La ekzemplo kalkulas la aperokvanton de la sama produkto en du fragmentoj.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Elektado de parametroj

- `Sketch<W, D>` konsistas el D vicoj, el kiuj ĉiu enhavas W sensignajn nombrilojn, kaj okupas 4 × W × D bajtojn da nombrila spaco. La vica larĝo devas esti potenco de du pli granda ol unu; la nombro de vicoj devas esti pozitiva. La sumo de ĉiuj vicaj indeksoj povas okupi maksimume 64 bitojn; la grandeco estas kontrolata dum kompilado.
- `add` kaj `estimate` kalkulas la haŝon de la ŝlosilo nur unufoje. Ĉiu vico uzas neinterkovriĝantajn bitsegmentojn por elekti fendojn; la serĉo prenas la minimuman nombron el ĉiuj vicoj. Haŝaj kolizioj povas kaŭzi tro altan rezulton. Ĉe fiksa nombro de vicoj, pli granda vica larĝo kutime malpliigas koliziojn.
- `add_hash` kaj `estimate_hash` reuzas jam ekzistantan unuforman haŝadon. Sinsekvaj nombroj ne povas esti rekte uzataj kiel haŝoj. Ĉiuj fragmentoj, serĉoj kaj ĝisdatigoj devas uzi la saman kodadon, haŝan algoritmon kaj semon.
- `merge` sumas la valorojn laŭ fendoj; la pezaroj de la sama ŝlosilo en diversaj fragmentoj estas aldonataj. Ripetaj kunigoj kaŭzas duoblan nombradon. Kiam fendo atingas `u32::MAX`, ĝi ĉesas kreski; frekvencoj super tiu valoro povas esti subtaksataj. `total` sendepende akumulas la totalan pezaron kaj ĉesas kreski, kiam ĝi atingas `u64::MAX`.

Ĝisdatigoj kaj serĉoj aliras D fendojn; kunigo trairas la tutan nombrilan tabelon.

## Konservado kaj restarigo

`write` aldonas al la bajta bufero la totalan pezaron, la nombrilan larĝon kaj la nombron de grupoj. Ĉiu ok fendoj estas markitaj per unu bajto, kiu indikas la poziciojn kun nenulaj valoroj; nur nenulaj valoroj estas skribataj, kaj la tuta tabelo estas kodita en malgrandendian formon per unu ĝis kvar bajtoj laŭ la maksimuma valoro.

`read` legas kompletan momentbildon kaj kontrolas ĝian longon kaj la pezaron de ĉiu vico. Post nombrila saturiĝo, la sumo de vicoj povas esti malpli granda ol la totala pezaro. La alvokanto respondecas pri registrado de la limoj inter momentbildoj kaj pri konservado de konstanta nombro de vicoj, vica larĝo, ŝlosila kodado kaj haŝa algoritmo. Post restarigo oni povas plu ĝisdatigi kaj kunigi.
