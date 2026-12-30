# Measadh tricead sruthach

`freq_sketch` a’ cleachdadh spàs seasmhach gus meastachadh a dhèanamh air cia mheud turas a nochdas iuchraichean baite. Chan fheumar na h-iuchraichean tùsail a stòradh; bidh e a’ toirt taic do sgrìobhadh àireamh nan dùblachaidhean ann an aon ghairm, agus faodaidh e cuideachd earrannan eadar-dhealaichte fon aon rèiteachadh aonachadh.

## Cleachdadh

Eisimpleir a’ cunntadh cia mheud turas a nochdas an aon bhathar ann an dà earrann.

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

## Taghadh pharamadairean

- `Sketch<W, D>` air a dhèanamh suas de D shreathan, le W comadairean gun chomharra anns gach sreath; bidh e a’ cleachdadh 4 × W × D bait de rùm cunntaidh. Feumaidh leud nan sreathan a bhith na chumhachd de dhà nas motha na aon, agus feumaidh àireamh nan sreathan a bhith dearbhach. Chan fhaod suim nan innseachan sreathach uile barrachd air 64 bit a chleachdadh; thèid na meudan a sgrùdadh aig àm co-chruinneachaidh.
- Bidh `add` agus `estimate` a’ dèanamh aon hash a-mhàin airson gach iuchair. Bidh gach sreath a’ cleachdadh earrannan-bit nach eil a’ dol thairis air a chèile gus slota a thaghadh, agus bidh an rannsachadh a’ gabhail a’ chunntais as lugha thar nan sreathan. Faodaidh bualaidhean hash an toradh a dhèanamh ro àrd. Le àireamh stèidhichte de shreathan, mar as trice bidh meudachadh leud nan sreathan a’ lùghdachadh bhualaidhean.
- Bidh `add_hash` agus `estimate_hash` a’ cleachdadh hash cothromach a th’ ann mar-thà. Chan urrainnear àireamhan leantainneach a chleachdadh gu dìreach mar hash. Feumaidh a h-uile earrann, rannsachadh agus ùrachadh an aon chòdachadh, algairim hash agus sìol a chleachdadh.
- Bidh `merge` a’ cur ri chèile a rèir slota; bidh cuideam an aon iuchair ann an earrannan a’ tighinn còmhla. Ma thèid aonachadh dùblach a dhèanamh, thèid cunntadh dùblach. Nuair a ruigeas aon slota `u32::MAX`, sguiridh e a’ fàs; dh’fhaodadh triceadan nas àirde na an luach sin a bhith air am meas ro ìosal. Bidh `total` a’ cruinneachadh a’ chuideim iomlain gu neo-eisimeileach, agus nuair a ruigeas e `u64::MAX`, sguiridh e a’ fàs.

Bidh ùrachadh agus rannsachadh a’ ruigsinn D shlot gach fear, agus bidh aonachadh a’ dol tro chlàr a’ chunntais gu lèir.

## Glèidheadh agus ath-bheothachadh

Bidh `write` a’ cur cuideam iomlan, leud a’ chunntais agus cunntas nam buidhnean ri bufair baite. Airson gach ochd slotaichean, cleachdar aon bhaite gus na h-àiteachan neo-neoni a chomharrachadh; cha tèid ach luachan neo-neoni a sgrìobhadh, agus thèid an clàr gu lèir a chòdachadh ann an cruth little-endian le aon gu ceithir baitean, a rèir an luach as motha.

Bidh `read` a’ leughadh slat-tomhais iomlan agus a’ dearbhadh an fhaid agus cuideam gach sreath. Às dèidh làn-sàthaidh nan cunntasan, faodaidh suim nan sreathan a bhith nas ìsle na an cuideam iomlan. Tha an neach-cleachdaidh an urra ri crìochan na slat-tomhais a chlàradh agus àireamh nan sreathan, leud nan sreathan, còdachadh nan iuchair agus algairim hash a chumail co-chòrdail. Às dèidh ath-bheothachadh, faodar leantainn air adhart le ùrachadh agus aonachadh.
