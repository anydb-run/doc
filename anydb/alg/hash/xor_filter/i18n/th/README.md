# xor_filter

ตัวกรอง Binary Fuse แบบสถิต สำหรับเลเยอร์กรองพาร์ทิชัน SST ของ LSM

ตอนเขียนจะแฮชคีย์เป็น `u64` เพื่อสร้างตาราง; ตอนอ่านตอบได้เพียง "ไม่มีแน่นอน" หรือ "อาจมี" ไม่มี false negative ฟingerprint 8 บิตเมื่อมีคีย์ 1 ล้านตัวจะใชประมาณ 9 bits/key อัตรา false positive ประมาณ 0.4% แต่ละ query เข้าถึงหน่วยความจำ 3 ครั้ง

ไม่ depend `std` ใช้เฉพาะ `alloc` ตัวกรองไม่ได้ self-describe: descriptor, จำนวนคีย์, แถว fingerprint คือเนื้อหาทั้งหมด เลข magic, header, endianness และ checksum เป็นหน้าที่ของ SST page slot ชั้นนอก ฝั่งอ่านสามารถ borrow fingerprint จาก cached block ได้โดยตรง ไม่ต้อง decode ตัวกรองทั้งก้อน

## ประสิทธิภาพ

คีย์ 1 ล้านตัว, query 100,000 ครั้ง, Apple M2 Max, build แบบ release ตารางความเร็วใช้ throughput เป็นหน่วย คือล้าน op ต่อวินาที ยิ่งสูงยิ่งดี; ตารางหน่วยความจำยิ่งต่ำยิ่งดี เส้นทาง pre-hash รับ `u64` ที่ชั้นบนคำนวณไว้แล้ว เส้นทาง ihash key เริ่มแฮชจากคีย์ดิบ

<!-- BENCH:BEGIN -->

![เปรียบเทียบประสิทธิภาพ](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| การนำไปใช้ | สร้าง M keys/s | ตรง M query/s | ไม่ตรง M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（แฮชล่วงหน้า） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（วิวแคช） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementation | bits/key | อัตรา false positive | หน่วยความจำ |
| --- | ---: | ---: | ---: |
| xor_filter（แฮชล่วงหน้า） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### การเปรียบเทียบการเร่งความเร็วด้วยเวกเตอร์ข้ามแพลตฟอร์ม

ทดสอบจริงบน Apple M2 Max โดยใช้ `cargo +nightly bench -p xor_filter --bench simd` (คีย์ 262144 รายการ, การค้นหา 100,000 ครั้ง, ผลลัพธ์ของทุกเส้นทางทั้งแบบเวกเตอร์และแบบสเกลาร์เหมือนกันทุกประการ):

- `FastLocalBloom` เมื่อพบคีย์: สเกลาร์ 197.35 M query/s, เวกเตอร์ 368.69 M query/s, แบบกลุ่ม 405.07 M query/s
- `FastLocalBloom` เมื่อไม่พบคีย์: สเกลาร์ 72.76 M query/s, เวกเตอร์ 379.43 M query/s, แบบกลุ่ม 429.46 M query/s
- `Ribbon` 7 บิต เมื่อพบคีย์: สเกลาร์ 22.09 M query/s, เวกเตอร์ 93.79 M query/s, แบบกลุ่ม 110.89 M query/s
- `Ribbon` 7 บิต เมื่อไม่พบคีย์: สเกลาร์ 22.57 M query/s, เวกเตอร์ 93.92 M query/s, แบบกลุ่ม 112.53 M query/s
- `Ribbon` 8 บิต เมื่อพบคีย์: สเกลาร์ 26.56 M query/s, เวกเตอร์ 175.78 M query/s, แบบกลุ่ม 247.82 M query/s
- `Ribbon` 8 บิต เมื่อไม่พบคีย์: สเกลาร์ 26.70 M query/s, เวกเตอร์ 175.50 M query/s, แบบกลุ่ม 253.93 M query/s
- `Bf8` การสำรวจแบบกลุ่ม: เมื่อพบคีย์ 1046.87 M query/s, เมื่อไม่พบคีย์ 982.24 M query/s

"pre-hash" หมายถึง input เป็น `u64` จาก `ihash::hash64` แล้ว ตัวกรองทำเพียง bit rotation ตาม seed หนึ่งครั้ง ไม่คำนวณ hash เต็ม เมื่อเปรียบเทียบกับ `xorf` กับ `xorfilter-rs` ให้ดูบรรทัดนี้ ทั้งสามวัดเฉพาะตัวกรองเอง "ihash key" รวมค่า hash ต่อคีย์ เป็นเวลา end-to-end ตั้งแต่คีย์ดิบเข้าตัวกรอง

เส้นทาง query ต่อมึงคีย์อ่าน fingerprint 3 ครั้งคงที่, XOR 3 ครั้ง, เปรียบเทียบ 1 ครั้ง ไม่มี branch query batch 4 ทางจะ interleave การอ่าน 12 ครั้ง พาร์ทิชันเล็กที่อยู่ใน L1 จะเร็วขึ้นประมาณ 10% เมื่อเทียบกับการ query ทีละตัว

ตอน build แถว fingerprint ถูก init เป็นศูนย์ สล็อตที่ไม่ได้ใช้งานคงที่ 0 ประหยัดการ fill ทั้งแถวหนึ่งครั้ง build ล้มเหลวจะ retry สูงสุด 1000 ครั้ง แต่ละครั้ง reset เฉพาะแถว count, flag ครอบครองสล็อต และแถว fingerprint เท่านั้น ไม่จัดสรรใหม่

ตอน build พาร์ทิชัน คีย์ 4K ใช้ประมาณ 11 bits/key, 32K ประมาณ 9.75, 64K ประมาณ 9.5, 1M ประมาณ 9.0; throughput การ query ตั้งแต่ 4K ถึง 64K แทบไม่เปลี่ยน การเก็บแบบต่อเนื่องใช้คีย์ 64K ได้; เก็บแบบสล็อต 4 KiB ใช้คีย์ 32K, probe window 3 KiB ข้ามสล็อตได้สูงสุด 2 ตัว, 64K ข้าม 2 สล็อตเสมอ

ตัวเปรียบเทียบคือ [xorf 0.13](https://crates.io/crates/xorf) กับ [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) `Xorfilter` 0.2.2 และ `xorfilter-rs` ใช้ชื่อ crate เดียวกัน, `fusefilter` 0.1.0 compile บน nightly ปัจจุบันไม่ได้ ทั้งสองจึงไม่ได้เข้าร่วม benchmark อัตโนมัติ

`./bench.sh` จะรัน Criterion, อ่านจาก `target/criterion`, สร้าง SVG แล้วแทนที่ตารางและรูปด้านบน ถ้า upload ไม่สำเร็จจะคงไฟล์ท้องถิ่น `i18n/zh/bench.svg` ไว้

## การใช้งาน

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

คีย์ตัวเดียวกันต้องใช้ฟังก์ชันแฮชเดียวกันทั้งตอนเขียนและ query ไนเทอร์เฟซคีย์ใช้ `ihash::hash64` ถ้าชั้นบนคำนวณแฮชนี้ไว้แล้ว ให้นับไปใช้ไทนเทอร์เฟซ pre-hash เพื่อหลีกเลี่ยงการแฮชครั้งที่สอง

## ไหนเทอร์เฟซ

### การ build

- `Bf8::from_keys(&keys)`: รับคีย์ดิบ ด้านในใช้ `ihash::hash64` แฮช, sort, กำจัดซ้ำ
- `Bf8::try_from_hashes(&hash_li)`: รับ hash ลำดับใดก็ได้ ด้านใน sort และกำจัดซ้ำ เหมาะกับกรณีที่ชั้นบนคำนวณ hash ไว้แล้ว
- `Bf8::from_sorted_hashes(&hashes)`: ต้องเป็นลำดับเพิ่มอย่างเคร่งครัด ประหยัดการ sort และ copy เหมาะกับ hash ที่ sort ไว้แล้วในขั้นตอน build SST
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: สร้าง filter owned ขึ้นใหม่จาก descriptor กับ fingerprint ของ caller caller ต้องตรวจสอบ crc32 กับความยาวของชั้นนอกก่อน
- `Scratch::with_capacity(key_n)` สำรองพื้นที่ scratch ที่ reuse ได้ `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ใช้ scratch ชุดเดียวกัน หลีกเลี่ยงการจัดสรร peeling array ซ้ำทุกพาร์ทิชัน scratch ไม่ serialize แถว build ล้วนประมาณ 26 B/key รวม hash buffer ประมาณ 34 B/key
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (หรือ `with_key_count_and_bits`): ตัวสร้างบลูมฟิลเตอร์แบบบล็อกที่จัดเรียง 64 ไบต์สำหรับการสร้างแบบสตรีมมิงในหนึ่งรอบ; เมื่อเรียก `push_hash` จะตั้งค่าบิตโดยตรงโดยไม่เก็บแคชอาร์เรย์แฮชทั้งหมด, `finish()` จะคืนค่า `None` เมื่อไม่มีข้อมูลนำเข้า, และสามารถใช้ `byte_len_for_keys` เพื่อประมาณจำนวนไบต์ที่ต้องจัดสรรล่วงหน้า。

### Query

- `contains(hash)`: query ค่า `u64` ที่แฮชไว้แล้ว ไม่แฮชซ้ำ
- `contains_key(key)`: query คีย์ดิบ ด้านในใช้ `ihash::hash64` แฮช
- `contains_keys(keys, out)`: query คีย์ดิบแบบ batch แต่ละคีย์แฮชครั้งเดียว interleave 4 ทาง
- `contains_batch(hashes, out)`: query ค่า pre-hash แบบ batch ผลลัพธ์เขียนลง `out`
- `contains_batch_vec(hashes)`: query ค่า pre-hash แบบ batch คืนกลับ `Vec<bool>` ที่จัดสรรใหม่

ไหนเทอร์เฟซ batch ประมวลผลเฉพาะ prefix مشترกของ `keys` กับ `out` รายการที่เกินคงค่าเดิม

### การ borrow และสร้างใหม่

- `as_ref()`: borrow filter แบบ zero-copy
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: สร้าง view ใหม่จาก descriptor กับ fingerprint slice ใน cached block ตรวจสอบเฉพาะ layout และความยาว
- `Filter::from_parts` รับ `Vec`, `Ref::from_parts` รับ slice; ตัวแรกครอบครอง fingerprint, ตัวหลัง borrow
- `desc()` คืนค่า `Desc`, `fingerprint_li()` คืนค่าแถว fingerprint ดิบ

`Bf8`, `Bf16`, `Bf32`, `Bf64` เป็น alias ของความกว้าง fingerprint 4 ระดับ ค่าเริ่มต้นใช้ `Bf8`; ต้องการอัตรา false positive ต่ำกว่าให้ใช้ `Bf16` ประมาณ 18 bits/key, อัตรา false positive ประมาณ 0.0015%

### การ probe แบบสล็อต

แถว fingerprint ของ SST เก็บในสล็อตดิบ 4 KiB ที่ไม่ต่อเนื่องกันได้ กรณีนี้ไม่ต้องสร้าง `Ref` ใช้ `Desc` probe โดยตรง:

- `Desc::probe::<T>(hash)` คืนค่า `Probe { fingerprint, index_li }` สาม index อยู่ในสามเซกเมนต์ต่อเนื่องกัน window คือ `3 * seg_len`
- ชั้นจัดเก็บใช้ `index * size_of::<T>()` แปลงเป็น byte offset แล้วหารด้วย `slot_bytes` ได้ slot number กับ in-slot offset โหลดเฉพาะสล็อตที่ครอบคลุม window (32K โดยทั่วไป 1-2 ตัว, 64K สูงสุด 3 ตัว) ตรวจสอบ slot crc ก่อนอ่าน fingerprint สามตัวแล้ว XOR
- `Desc::fingerprint_len()` คืนค่าจำนวน fingerprint ทั้งหมด ใช้ตรวจสอบ coverage ของสล็อต

คำนวณจาก Bf8 พาร์ทิชันคีย์ 32K มี `seg_len` 1024, window 3 KiB, ข้ามสล็อต 4 KiB สูงสุด 2 ตัว; พาร์ทิชันคีย์ 64K window 6 KiB, ข้าม 2 สล็อตเสมอ (Bf16 window 12 KiB, ข้าม 3 สล็อต)

### เมตาข้อมูล

- `len()`: จำนวน hash ที่แทรก
- `is_empty()`: ว่าเป็นตัวกรองเปล่าหรือไม่
- `bits_per_key()`: จำนวน bit ของ fingerprint ต่อคีย์
- `bytes()`: จำนวนไบต์ของแถว fingerprint ไม่รวม header กับ checksum ของชั้นนอก

## รูปแบบที่เปิดเผย

ตัวกรองไม่เขียน header และไม่เขียน magic number ชั้นนอก SST page slot รับผิดชอบ kind, หมายเลขพาร์ทิชัน, ความยาว และ crc32 จึงนำ fingerprint ชุดเดียวกันไปใส่ใน SST page, cache หรือ mmap ได้โดยไม่ต้อง decode ซ้ำ

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: จำนวน hash ที่แทรก
- แถว fingerprint: `seg_count_len + 2 * seg_len` องค์ประกอบ ความกว้าง 8, 16, 32 หรือ 64 บิต
- Endianness และความสมบูรณ์: กำหนดโดยชั้นนอก การเขียนและอ่านต้องตรงกัน

ความยาวแถว fingerprint กำหนดได้จาก descriptor อย่างเดียว `seg_len` เป็นกำลัง 2 ที่มากกว่าหรือเท่ากับ 4 สูงสุด 1048576; `seg_count_len` เป็นจำนวนเต็มคูณของ `seg_len`

ตัวกรองเปล่า `n` เท่ากับ 0, แถว fingerprint ว่าง ยัง query ได้

## การ build ล้มเหลวและข้อมูลเสียหาย

การ build Binary Fuse อาจล้มเหลวเมื่อ input สุดขั้m, คืนค่า `Error::BuildFailed`, ไม่ panic เมื่อ build พาร์ทิชันล้มเหลว ให้แบ่งพาร์ทิชันครึ่งแล้ว build ใหม่ ถ้ายังล้มเหลว พาร์ทิชันนั้นไม่สร้างตัวกรอง เส้นทางอ่านจะ query data page โดยตรง ไม่ fallback ไปเป็น Bloom

ความเสียหายของเนื้อหา fingerprint ตรวจไม่พบได้จากการ validate layout อย่างเดียว ฝั่งอ่านต้องตรวจสอบ crc32 ของชั้นนอกก่อน แล้วค่อยเรียก `Ref::from_parts`; ถ้าข้ามการตรวจสอบอาจทำให้คีย์ที่มีอยู่ถูกตัดสินว่าไม่มี layout ไม่ตรงกันคืนค่า `Error::InvalidLayout` หรือ `Error::LengthMismatch`

โค้ดต้องพึ่งพา [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) และ [ihash](https://crates.io/crates/ihash) ซึ่งทั้งหมดสามารถใช้งานใน `no_std` ได้ เมื่อเปิดใช้งานฟีเจอร์ `std` ตัว `FastLocalBloom`, `FastBloom` และ `Ribbon` จะเปิดใช้งานการเร่งความเร็วด้วยเวกเตอร์ข้ามแพลตฟอร์มโดยอัตโนมัติผ่าน `fearless_simd` หากไม่เปิดใช้งานจะกลับไปใช้โค้ดแบบสเกลาร์แทน。
