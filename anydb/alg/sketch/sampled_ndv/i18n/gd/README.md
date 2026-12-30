# Àireamhachd eadar-dhealaichte sa shruth

Ghabhaidh `sampled_ndv` hashes 64-bit air an sgaradh gu cothromach, a' cumail samplachan suas ri cinn-uidhe comais. Freagarrach airson staitistig roinnneach de luchd-tadhail, eòinean innleachd no seòrsaichean tachairtean.

## Cleachdadh

Tha dà roinn a' roinn cuid den aon eòinean. An dèidh an aonachd, chan eil gach hash air a chunntadh ach aon uair.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Mìneachd is aonachd

Mus tèid an comas thar a' chinn-uidhe airson a' chiad uair, tha an toradh co-ionann ri àireamh nan hashes eadar-dhealaichte. Bheir bualadh hash eòinean eadar-dhealaichte ri chèile. An dèidh a bhith a' dol thar a' chinn-uidhe, bidh e a' cur àirde air an iarraidh air cèizean leantainneach anns na bitichean ìosal, a' meòrachadh suim le àireamh chùraim air an iarrtas mu ìre samplachaidh. Nuair a tha an comas glè bheag, faodaidh an samplach a bhith falamh, agus faodaidh an toradh a bhith neoni cuideachd. Na cuir a-steach àireamhan a' dol am meud gu dìreach.

Tha na roinnean a' roinn an aon chomas, an aon chòd eòinean, an aon algorithm hash is an aon shiorcainn. Bheir `merge` an cumha samplachaidh nas sine as a' deach agus bidh e a' toirt air falbh dùblachadh. Chan eil a' bhaileadh a' toirt air falbh aon samplach iomlan a' toirt air falbh an àireamhachd dhà uair.

Cleachd `mask()` is `sample()` airson staid a shàbhaladh; chan eil an t-òrdugh ath-thur stèidhichte. Dhiùltas `Sketch::restore` maidean ìosal a thoir air falbh, hashes a tha a' dol air falbh, hashes nach urrainn an cumha samplachaidh a choileadheadh, is snap-shots a tha a' dol thar a' choimhead. Tha am prionnair a' gabhail uidheamachd airson an algorithm, an siorcainn is an comas a chlàradh.
