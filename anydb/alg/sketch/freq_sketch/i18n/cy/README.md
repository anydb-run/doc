# Amcangyfrif Amledd Llif

Mae `freq_sketch` yn amcangyfrif nifer y digwyddiadau allweddau byth mewn gofod sefydlog. Nid oes angen cadw allweddau gwreiddiol, mae'n cefnogi ysgrifennu amledd mewn un cam, ac mae'n gallu cyfuno darniau gwahanol o dan yr un cyfluniad.

## Defnydd

Mae'r enghraifft yn cyfrif amledd yr un eitem ar draws dau darn.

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

## Dewis Paramedrau

- Mae `Sketch<W, D>` wedi'i gyfansoddi o D rhes, pob un â W cyfrifydd anarwydd, yn cymryd 4 × W × D o bythau o ofod cyfrif. Rhaid i lled y rhes fod yn bŵer o ddau sy'n fwy na un, ac rhaid i nifer y rhain fod yn bositif. Mae cyfanswm yr holl ddangosfeydd rhain yn defnyddio hyd at 64 o benthmau ar y mwyaf, a maint yn cael ei wirio ar gyfnod crynhoad.
- Mae `add` a `estimate` yn cyfrifo hash allwedd unwaith. Mae pob rhes yn defnyddio segmentau o benthmau sy'n anghyson â'i gilydd i ddewis slotiau, ac mae'r ymholiad yn cymryd y cyfrif mwyaf bach o'r rhain. Gall tarwo hash wneud y canlyniadau fod yn uchel. Gyda nifer y rhain sefydlog, mae cynyddu lled y rhes fel arfer yn lleihau tarwo.
- Mae `add_hash` a `estimate_hash` yn aildefnyddio hash cyfartalog sydd eisoes yn bodoli. Nid yw rhifau dilynol yn gallu eu defnyddio'n uniongyrchol fel hash. Rhaid i bob darn, ymholiad a diweddari ddefnyddio'r un codiad, yr un algorithm hash a'r un had.
- Mae `merge` yn ychwanegu yn ôl slot, a phwysau yr un allwedd mewn darn yn cael eu hadasu. Bydd cyfuno ailadroddus yn ail-gyfrif. Ar ôl i slot unigol gyrraedd `u32::MAX`, mae'n stopio cynyddu, ac gall amledd uwch na'r gwerth hwn fod yn is-amcangyfrifedig. Mae `total` yn cyfansymu cyfanswm pwysau'n annibynnol, ac ar ôl cyrraedd `u64::MAX`, mae'n stopio cynyddu.

Mae diweddari a ymholiad pob un yn cyffwrdd â D slot, ac mae cyfuno yn troi drwy'r tabl cyfrif cyfan.

## Cadw a Adfer

Mae `write` yn ychwanegu cyfanswm pwysau, lled codiad cyfrif a chyfrifau grŵp i bffwr bythau. Mae pob wyth slot yn defnyddio un byt i nodi lleoliadau nad ydynt yn sero, yn ysgrifennu dim ond gwerthoedd nad ydynt yn sero, ac yn dewis codiad pen-lleiaf o un i bedwar byt ar gyfer y tabl cyfan yn seiliedig ar y gwerth mwyaf.

Mae `read` yn darllen snap-shot llawn ac yn gwirio hyd a phwysau pob rhes. Ar ôl i gyfrifau sathuro, gall swm y rhain fod yn is na chyfanswm pwysau. Mae'n gyfrifol i'r galwr gofnodi ffiniau'r snap-shot, a chadw nifer y rhain, lled y rhain, codiad allwedd ac algorithm hash yn gyson. Ar ôl adfer, gellir parhau â diweddari a chyfuno.
