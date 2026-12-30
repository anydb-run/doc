# Kukadiria Marudio kwa Mtiririko

`freq_sketch` hutumia nafasi thabiti kukadiria marudio ya kufichuka kwa ufunguo wa baiti. Haihitaji kuhifadhi ufunguo asili; unaweza kuandika marudio ya kufichuka mara moja, na pia unaweza kuunganisha vipande tofauti vinavyotumia usanidi uleule.

## Matumizi

Mfano wa kuhesabu marudio ya kufichuka kwa bidhaa ileile katika vipande viwili.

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

## Uchaguzi wa Vigezo

- `Sketch<W, D>` huundwa na mistari D, kila mstari ukiwa na kizidishi kisicho na alama W, na hutumia baiti 4 × W × D za nafasi ya hesabu. Upana wa mstari lazima uwe nguvu ya mbili kubwa kuliko moja; idadi ya mistari lazima iwe chanya. Jumla ya vigezo vya faharasa vya mistari yote haitazidi biti 64, na ukubwa huhakikiwa wakati wa kutungua programu.
- `add` na `estimate` huhesabu hashi ya ufunguo mara moja tu. Kila mstari hutumia sehemu za biti zisizogusana kuchagua nafasi; uchunguzi huchukua hesabu ndogo zaidi kati ya mistari yote. Mgongano wa hashi unaweza kufanya matokeo yawe makubwa kupita kiasi. Kwa idadi ya mistari iliyowekwa, kuongeza upana wa mstari kwa kawaida hupunguza migongano.
- `add_hash` na `estimate_hash` hutumia tena hashi sambamba iliyopo. Nambari zilizofuatiliana hazitumiki moja kwa moja kama hashi. Vipande vyote, uchunguzi na masasisho lazima yatumie msimbo, algoritimu ya hashi na mbegu ileile.
- `merge` hujumlisha kwa kila nafasi; uzani wa ufunguo uleule katika vipande hutajwa pamoja. Kuunganisha mara kwa mara hufanya hesabu irudiwe. Baada ya nafasi moja kufikia `u32::MAX`, huacha kuongezeka, na marudio yaliyozidi thamani hiyo yanaweza kukadiriwa chini. `total` hujumlisha uzani wa jumla kwa kujitegemea; baada ya kufikia `u64::MAX` huacha kuongezeka.

Kila sasisho na uchunguzi hufikia nafasi D, huku muunganisho ukipitia jedwali lote la hesabu.

## Kuhifadhi na Kurejesha

`write` huongeza uzani wa jumla, upana wa hesabu na idadi ya vikundi kwenye kiburudani cha baiti. Baiti moja hutumika kuonyesha nafasi zisizo sifuri kwa kila nafasi nane; huandika thamani zisizo sifuri pekee, na jedwali lote halisha kwa msimbo wa little-endia wa baiti moja hadi nne kulingana na thamani kubwa zaidi.

`read` haisoma picha kamili na kuthibitisha urefu pamoja na uzani wa kila mstari. Baada ya hesabu kufikia kiwango cha juu, jumla ya mistari inaweza kuwa chini ya uzani wa jumla. Mteja ndiye anayehusika kurekodi mipaka ya picha na kudumisha uthabiti wa idadi ya mistari, upana wa mstari, msimbo wa ufunguo na algoritimu ya hashi. Baada ya kurejesha, masasisho na muunganisho vinaweza kuendelea.
