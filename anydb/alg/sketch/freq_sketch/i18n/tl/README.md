# Pagtatantya ng Dalas sa Daloy

Ang `freq_sketch` ay gumagamit ng fixed space upang tatantyahin ang bilang ng paglalahad ng mga byte key. Hindi kailangang iimbak ang mga orihinal na key; sumusuporta sa pagpasulat ng repete count sa isang operasyon; at maaaring pagsamahin ang mga ibang shard sa ilalim ng parehong konfigurasyon.

## Paggamit

Ang halimbawa ay nagbubulok ng bilang ng paglalahad ng iisang item sa dalawang shard.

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

## Pagpili ng Mga Parameter

- Binubuo ang `Sketch<W, D>` ng D linya, bawat isa ay may W na unsigned counter, na nagkaka-occupy ng 4 × W × D bytes na counter space. Ang width ng linya ay dapat power of two na mas malaki kaysa sa isang; ang bilang ng linya ay dapat positibo. Ang kabuuang line index ay tumatangi sa 64 bits lamang, at ang mga laki ay na-verify sa compile time.
- Ang `add` at `estimate` ay mag-compute lamang ng hash ng key isang beses. Bawat linya ay gumagamit ng hindi magkakabalot na bit segment upang pumili ng slot; ang query ay kukuha ng minimum count sa mga linya. Ang hash collision ay maaaring magtulak pataas ng result. Sa fixed na bilang ng linya, ang pagpapalawak ng width ay karaniwang nagpapababa ng collision.
- Ang `add_hash` at `estimate_hash` ay nagre-reuse ng existing na uniform hash. Ang consecutive numbering ay hindi direktang maaaring gamitin bilang hash. Lahat ng shard, query, at update ay dapat gumamit ng iisang encoding, hash algorithm, at seed.
- Ang `merge` ay nag-accumulate ng slot-wise; ang mga weight ng iisang key sa mga shard ay mag-aadd. Ang repeated merge ay magdudoble ng count. Kapag naabot ng iisang slot ang `u32::MAX`, humihinto ang paglago; ang mga frequency na lumagpas dito ay maaaring ma-underrate. Ang `total` ay indibidwal na nag-aaccumulate ng total weight, at humihinto sa `u64::MAX`.

Ang update at query ay bawat isa ay nag-a-access ng D na slot; ang merge ay nagta-traverse ng buong count table.

## Pag-save at Pag-restore

Ang `write` ay nag-aappend sa byte buffer ng total weight, count width, at group count. Bawat walong slot ay may isang byte na nagmamarkahan ng mga non-zero position; isinusulat lamang ang mga non-zero value; ang buong table ay pumipili ng 1–4 byte na little-endian encoding base sa maximum value.

Ang `read` ay nagbabasa ng kumpletong snapshot at nagsi-verify ng length at bawat linyang weight. Pagkatapos mag-saturate ang count, ang sum ng mga linya ay maaaring mas mababa kaysa sa total weight. Ang caller ang responsable na i-record ang snapshot boundary at panatilihin ang consistency ng bilang ng linya, width, key encoding, at hash algorithm. Pagkatapos ng restore, maaari pang mag-update at mag-merge.
