# Ukodishaji na Ukufunguliwa wa Msimbo wa Binaryi wa Nambili za Desimali

Hubadilishana kati ya muundo wa namba za binaryi wa PostgreSQL na vigawo vya desimali. Inasoma na kuandika maudhui ya uga tu; kiambatisho cha urefu huchunguzwa na upande unaoita. Vigawo vya namba kamili vinavyotumiwa mara kwa mara huvikundiwa moja kwa moja kwenye staki; ukufunguliwa hutumia ingizo, na mfuatano wa desimali huundwa tu ikiwa thamani inazidi upeo wa namba kamili.

Bao hili hushughulikia `NUMERIC`. Siku, wakati na vipindi vinashughulikiwa na [pg_temporal_wire](../../../pg_temporal_wire) katika eneo lilelile la kazi. Ubadilishaji wa aina za hifadhidata na uunganishaji wa makosa ya itifaki hukaa ndani ya `db/pg/proto`.

## Matumizi

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Kigawo huzidishwa kwa kumi kilichoinuliwa kwa nguvu hasi ya kiwango ili kupata thamani halisi. `write_i128` hupokea kiwango kisicho hasi; `write_coefficient` hupokea mfuatano wa herufi wa namba kamili ya desimali wenye alama chanya au hasi inayoweza kuchaguliwa, na pia husaidia viwango vya hasi. `Special::write` huandika thamani ambayo si namba au infinite chanya/hasi. Uandikaji huongezwa kwenye bhafa iliyopo; ikiwa vigezo si halali, maudhui ya awali hubaki.

`Numeric::decode` huthibitisha data yote, kisha hurudisha kigawo cha namba kamili na kiwango, maandishi sahihi ya desimali, au thamani maalumu. Kiwango kinachoonyeshwa hakiwezi kuzidi 16383; uzito ni namba fupi yenye alama, na idadi ya vikundi ni namba fupi isiyo na alama. Baite ziada, vikundi visivyo halali, na tarakimu zisizo sifuri zinazozidi usahihi unaonyeshwa zote zitasababisha hitilafu.
