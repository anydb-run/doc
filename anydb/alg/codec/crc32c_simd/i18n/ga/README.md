# crc32c_simd

Leabharlann deimhnithe Castagnoli le luasghéarú crua-earraí, ag tacú le ríomh méadaitheach sruthaithe gan leithdháileadh agus le cúltaca sábháilte bunaithe ar tháblaí in éagmais stádasleabharlann.

## Príomhghnéithe

- Bealach tapa treoracha crua-earraí: ar aarch64, úsáidtear treoracha CRC trí shnáitheanna comhthráthacha agus táblaí sraithe a fhilltí ag am compaiteála; ar x86_64, úsáidtear treoracha SSE4.2 trí shnáitheanna agus déantar aispéireas uathoibríoch trí bhrath ar ghnéithe ag am rite.
- Cúltaca sábháilte ag am compaiteála: ar spriocanna nach dtacaíonn le luasghéarú crua-earraí nó a dhí-ghníomhachtaíonn gné std, déantar cúltaca go huathoibríoch go dtí cur i bhfeidhm cuimsithe táblaí ocht-snáitheanna a ghintear ag am compaiteála.
- Comhéadan sruthaithe gan leithdháileadh: cuireann sé ar fáil deimhniú aon-uaire crc32c, ríomh méadaitheach leanúnach crc32c_append, agus meaisín stádais in-athúsáidte Crc32cHasher.

## Léirithe úsáide

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Veicteoir tástála caighdeánach le haghaidh ríomh aon-uaire
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Is ionann toradh an ríomh méadaitheach ina gcodanna agus toradh an hashálaí sruthaithe
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
