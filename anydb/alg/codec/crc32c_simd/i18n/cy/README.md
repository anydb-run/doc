# crc32c_simd

Llyfrgell wirio Castagnoli gyda chyflymu caledwedd, sy'n cefnogi cyfrifiad cynyddol llifol heb neilltuo a gwrthdaro diogel seiliedig ar dabled mewn amgylchedd heb y llyfrgell safonol.

## Prif nodweddion

- Llwybr cyflym cyfarwyddiadau caledwedd: ar aarch64, defnyddir cyfarwyddiadau CRC tair llwybr yn gyfochrog a chymwystro tabled symudau yn ystod cyfieithu; ar x86_64, defnyddir cyfarwyddiadau SSE4.2 tair llwybr gyda chanfod nodweddion amser rhedeg a dosbarthu awtomatig.
- Gwrthdaro diogel yn ystod cyfieithu: ar dargedau nad ydynt yn cefnogi cyflymu caledwedd neu sy'n analluogi nodwedd std, mae'n gwrthdaro'n awtomatig i weithrediad wyth llwybr holi dabled o dderfynau a gynhyrchir yn ystod cyfieithu.
- Rhyngwyneb llifol heb neilltuo: darpariaeth crc32c ar gyfer gwirio unwaith, crc32c_append ar gyfer parhau yn gynyddol, a Crc32cHasher fel peiriant cyflwr ail-ddefnyddiadwy.

## Dangoswch defnydd

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Cyfrifiad unwaith ar fectorau profi safonol
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Mae canlyniadau parhau fesul darn a'r hashydd llifol yn gyson
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
