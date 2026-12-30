# Texmînkirina frekansa herikbar

`freq_sketch` bi cihê sabît hejmara derketina mifteyên byteyan texmîn dike. Pêdivî bi parastina mifteyên orîjînal tune; piştgirî dide nivîsandina carên dubarekirinê bi carekê, û herwiha dikare parçeyên cuda yên di bin heman veavakirinê de bike yek.

## Bikaranîn

Nimûne: jimartina carên derketina heman berhemê di du parçeyan de.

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

## Hilbijartina parametreyan

- `Sketch<W, D>` ji D rêzan pêk tê, her rêzek W hejmarên bênîşan ên bênavber dihewîne, û cihê hejmartinê 4 × W × D byte digire. Firehiya rêzê divê hêza du ya ji yekê mezintir be, û hejmara rêzan divê erênî be. Hemû nîşanderên rêzan bi tevahî herî zêde 64 bît bi kar tînin, û mezinahî di dema kompîlkirinê de tê kontrolkirin.
- `add` û `estimate` ji bo mifteyê tenê carekê haş hesab dikin. Her rêz beşên bîtên hev-nekewtkirî ji bo hilbijartina şûnê bi kar tîne, û lêpirsîn kêmtirîn hejmarê ji her rêzekê werdigire. Lihevketina haşê dibe ku encamê bilindtir bike. Di bin hejmara rêzên sabît de, zêdekirina firehiya rêzê bi gelemperî lihevketinê kêm dike.
- `add_hash` û `estimate_hash` haşa yekgirtî ya heyî ji nû ve bi kar tînin. Hejmarên li pey hev rasterast nikarin wekî haş bên bikaranîn. Hemû parçe, lêpirsîn û nûvekirin divê heman kodkirin, algorîtmaya haşê û tovê bi kar bînin.
- `merge` li gorî şûnan zêde dike; giraniya heman mifteyê di nav parçeyan de tê komkirin. Yekkirina dubare dê hejmartinê dubare bike. Dema şûnek bigihîje `u32::MAX` êdî zêde nabe, û frekansên ji vê nirxê mezintir dibe ku kêm bên texmînkirin. `total` bi serbixwe giraniya giştî kom dike, û dema bigihîje `u64::MAX` êdî zêde nabe.

Nûvekirin û lêpirsîn her yek D şûnan digihînin, û yekkirin tevahiya tabloya hejmartinê dişopîne.

## Parastin û vegerandin

`write` giraniya giştî, firehiya hejmartinê û hejmara komê li bafereke byteyan zêde dike. Her heşt şûn bi byteyek cihên ne-sifir nîşan dide; tenê nirxên ne-sifir tên nivîsandin, û tevahiya tablo li gorî nirxa herî mezintir bi kodkirina little-endian ji yek heta çar byteyan tê hilbijartin.

`read` wêneyeke temam dixwîne û dirêjahî û giraniya her rêzê kontrol dike. Piştî têrbûna hejmartinê, koma rêzan dibe ku ji giraniya giştî kêmtir be. Aliyê bangker berpirsiyar e ku sînorên wêneyê tomar bike û hejmara rêzan, firehiya rêzan, kodkirina mifteyan û algorîtmaya haşê li hev bihêle. Piştî vegerandinê jî dikare nûvekirin û yekkirin bidome.
