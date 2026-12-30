# ec_simd

Kodên sererastkirinê yên Reed–Solomon ên pergalî ji bo depokirina ber bi objeyan ve. Dema nivîsandinê parçeyên daneyên orîjînal tên parastin û parçeyên kontrolê tên çêkirin. Dema daxwaza xwendinê rastî dîskeke derketî ji torê tê, tenê navbera byteyan a pêwîst dikare were vegerandin. Tamîrkirina paşperdeyê dikare hemû parçeyên kêm carekê temam bike.

## Bikaranîn

Parçeyan li gorî rêza parçeyên daneyan berî parçeyên kontrolê tên derbas kirin. Di mînakê de, parçeya daneyan `b` û parçeya kontrolê `q` neberdest in.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Xwendina asta kêm tenê navbera daxwazkirî vedigere û parçeyên kontrolê yên kêm derbas dike.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Tamîrkirina paşperdeyê her du parçeyan temam dike.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Nivîsandin û xwendin

- `Codec::new(k, p)` hejmara parçeyên daneyan û parçeyên kontrolê diyar dike; her du jî divê hejmarên erênî bin û koma wan ji 255 zêdetir nebe. Mînak dikare di navbera şerîdan de ji nû ve were bikaranîn.
- `encode` daxwaz dike ku hemû parçe wekhev dirêj bin. Heke di dawiyê de şerîdek temam nebe, aliyê bangker dagirtinê dike û dirêjahiya orîjînal tomarkir.
- `reconstruct_data` ji bo xwendina asta kêm tê bikaranîn. Hemû parçeyên berdest û bafêra armanc divê heman navbera hundirê parçeyê bipêçin. Parçeyên nexwendî an yên ku kontrola wan têk çûye wek `false` tên nîşankirin. Ji bo parçeyên kêm ên ku vegerandina wan ne hewce ye, slice-ek vala tê derbas kirin; parçeyên kontrolê bêguher dimînin.
- `reconstruct` ji bo tamîrkirinê tê bikaranîn; ji bo hemû parçeyên kêm divê bafêrên nivîsbar ên wekhev dirêj bên peyda kirin. Heke hejmara giştî ya parçeyên kêm ji `p` zêdetir be, her du înterfêsên vegerandinê `TooManyMissing` vedigerînin.

Kodên sererastkirinê nikarin parçeyên xirab ên bi xeletî wek berdest hatine nîşankirin nas bikin. Dema xwendinê, pêşî koma kontrola parçeyan tê tomarkirin; xwendina navberê divê yekeyên kontrolê yên têkildar bipêçe.

## Formata depokirinê

GF(2⁸) tê bikaranîn, polînomê bingehîn jî `0x11d` e. Koordînatê stûna daneyan `j` wek `z = p + j` e, koefîsyanta rêza kontrolê `i` jî wek `z / (i XOR z)` e; dabeşkirin di qada sînordar de tê kirin, û rêz û stûn ji sifirê dest pê dikin.

Parçeya kontrolê ya yekem XOR-a hemû parçeyên daneyan e. Ev format bi parçeyên kontrolê yên kevn ên ne-normalîzekirî re ne lihevhatî ye. Metadaneyên objeyê divê formata kodkirinê, rêzkirina parçeyan û mezinahiya şerîdan tomar bikin. Di dema koçberiyê de, divê parçeyên kontrolê bi daneyên temam ji nû ve bên çêkirin.

## Bara hesabkirinê

Di avakirin, kodkirin û vegerandinê de tu veqetandina heapê tune ye. Rêça vegerandinê ya giştî bi rêya rêzikeke stekê ya bi mezinahiya sabît koordînat û giraniyan diparêze û koefîsyentên vegerandinê rasterast li gorî cihê parçeyên kêm hesab dike.

Her parçe `L` bytean pêk tîne; `d` parçeyên daneyan kêm in û `r` parçe tên derxistin.

- Demê kodkirinê O(k + p + kpL) e.
- Demê vegerandinê O(k + p + kd + krL) e. Heke tenê yek parçeya daneyan kêm be û parçeya kontrolê ya yekem berdest be, vegerandina wê parçeyê tenê XOR dixwaze.
- [fearless_simd](https://crates.io/crates/fearless_simd) hesabkirina vektoran peyda dike. Navrûyên bindest `mul_slice`, `mul_add_slice` û `xor_slice` tenê pêşgirên di navbera dirêjahiya hevgirtî ya têketin û derketinê de derdixin.
