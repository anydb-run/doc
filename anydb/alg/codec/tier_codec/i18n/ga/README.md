# tier_codec

Leabharlann comhbhrúite agus díchódaithe srathach le haghaidh inneall stórála aonchroí. Roghnaítear coimeád mar atá, comhbhrú LZ4 nó Zstd de réir shaintréithe an ionchuir agus na sraithe stórála.

## Príomhghnéithe

- Ní féidir `LocalTierCodec` a úsáid ach ar an snáithe a chruthaigh é. Nuair a fhaightear ar iasacht den chéad uair le `with_local_tier_codec`, cruthaítear códaitheoir/díchódaitheoir ailínithe ar an gcarn; athúsáidtear é ar an snáithe céanna ina dhiaidh sin, agus scaoiltear é nuair a fhágann an snáithe. Má dhéantar iasacht neadaithe, filleann sé `CodecBusy`. Ní gá an códaitheoir/díchódaitheoir a thúsú chun frámaí amha a dhíchódú.
- Uimhreacha mágacha agus scagadh tapa ard-eantropachta: aithníonn sé go huathoibríoch uimhreacha mágacha comhad comhbhrúite mar JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD agus téann sé thar iad go díreach; déanann sé sampláil ar ionchuir mhóra ag baint úsáide as an dáileadh staitistiúil FearlessSIMD; tacaíonn sé le inherited_high_entropy a phasáil chuig chéile chun athdheiseacht a sheachaint.
- Sochair agus sábháilteacht: má tá an cóimheas comhbhrúite faoi bhun thart ar 3.125% nó má tá an t-ionchur ró-bheag, téann sé ar ais go Raw go huathoibríoch; deimhniú docht ar uasteorainn an díchódaithe agus ar an bhfuinneog dhíchódaithe chun bomaí díchódaithe a chosc.

## Léirithe úsáide

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
