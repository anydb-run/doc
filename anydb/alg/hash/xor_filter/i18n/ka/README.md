# xor_filter

სტატიკური Binary Fuse ფილტრი, რომელიც LSM-ის SST პარტიციების ფილტრირების ფენაში გამოიყენება.

ჩაწერისას კლავიშები `u64`-ად ჰაშდება ცხრილის აგებისთვის; კითხვა მხოლოდ „მისაბარად არ არსებობს" ან „შესაძლებელია, რომ არსებობდეს" უპასუხებს — ცრუ-უარყოფითი არ არსებობს. 8-ბიტიანი fingerprint 1 მილიონი კლავიშისთვის ~9 bits/key, ცრუ-დადებითის მაჩვენებელი ~0.4%, თითოეულ ქვეთხვაზე 3 მეხსიერების წვდომა.

`std`-ზე დამოკიდებული არ არის, მხოლოდ `alloc` იყენებს. ფილტრი თვითმხსნელი (self-describing) არ არის: დესკრიპტორი, კლავიშების რაოდენობა, fingerprint მასივი — ეს არის მთელი შიგნით; magic number, header, byte order და checksum გარე SST გვერდის slot-ზეა. კითხვის მხარე პირდაპირ cache ბლოკში fingerprint-ებს borrow-ს, მთელი ფილტრის დაშიფვრას არ სთხოვს.

## შესრულება

1 მილიონი კლავიში, 100 ათასი ქვეთხვა, Apple M2 Max, release build. სისწრაფის ცხრილები throughput-ითაა გამოხატული, ერთეულია მილიონი ოპერაცია წამში — რაც უფრო მაღალი, მით უკეთ; მეხსიერების ცხრილები კვლავ რაც უფრო დაბალი, მით უკეთ. Pre-hash გზა აღმოსაბი `u64`-ს იღებს, ihash key გზა საწყისი კლავიშიდან ჰაშირებას იწყებს.

<!-- BENCH:BEGIN -->

![შესრულების შედარება](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| რეალიზაცია | აგება M keys/s | hit M query/s | miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（წინასწარი ჰეშირება） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（ქეშირებული ხედი） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| რეალიზაცია | bits/key | ცრუ-დადებითი | მეხსიერება |
| --- | ---: | ---: | ---: |
| xor_filter（წინასწარი ჰეშირება） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### კროსპლატფორმული ვექტორული აჩქარების შედარება

Apple M2 Max-ზე `cargo +nightly bench -p xor_filter --bench simd`-ით ჩატარებული რეალური ტესტირება (262144 გასაღები, 100 000 მოთხოვნა; ყველა ვექტორული და სკალარული გზის შედეგები სრულად თანხვედრილია):

- `FastLocalBloom` დამთხვევა: სკალარული 197.35 M query/s, ვექტორული 368.69 M query/s, პაკეტური 405.07 M query/s
- `FastLocalBloom` არამთხვევა: სკალარული 72.76 M query/s, ვექტორული 379.43 M query/s, პაკეტური 429.46 M query/s
- `Ribbon` 7 ბიტიანი დამთხვევა: სკალარული 22.09 M query/s, ვექტორული 93.79 M query/s, პაკეტური 110.89 M query/s
- `Ribbon` 7 ბიტიანი არამთხვევა: სკალარული 22.57 M query/s, ვექტორული 93.92 M query/s, პაკეტური 112.53 M query/s
- `Ribbon` 8 ბიტიანი დამთხვევა: სკალარული 26.56 M query/s, ვექტორული 175.78 M query/s, პაკეტური 247.82 M query/s
- `Ribbon` 8 ბიტიანი არამთხვევა: სკალარული 26.70 M query/s, ვექტორული 175.50 M query/s, პაკეტური 253.93 M query/s
- `Bf8` პაკეტური ძიება: დამთხვევა 1046.87 M query/s, არამთხვევა 982.24 M query/s

„pre-hash" ნიშნავს, რომ შემომავალი მონაცემი უკვე `ihash::hash64`-ის `u64`-ია; ფილტრი მხოლოდ ერთ seed-ით ბიტების ბრუნვას ასრულებს, სრულ ჰაშს აღარ გამოთვლის. `xorf`-ისა და `xorfilter-rs`-თან შედარებისას ეს სტრიქონი უნდა განიხილოს — სამივე მხოლოდ ფილტრს გაზომავს. „ihash key"-ის ხარჯები ყოველ კლავიშის ჰაშირებას მოიცავს და წარმოადგენს საწყისი კლავიშის ბაიტებიდან ფილტრში შესვლის end-to-end დროს.

ქვეთხვის გზა ყოველ კლავიშზე მუდმივად 3 fingerprint წვდომა, 3 XOR და 1 შედარებას ასრულებს — branch-ები არ არსებობს. 4-გზიანი batch ქვეთხვა 12 წვდომას interleave-ს; მცირე პარტიციის L1 cache-ში ჩანებისას, sequential ქვეთხვისას შედარებით დაახლოებით 10% სწრაფი იქნება.

აგებისას fingerprint მასივი ნულოვანად ინიციალიზდება; განუკვეთი slot-ები 0-ზე რჩება, რითაც მასივის სრული შევსება ერთხელ აღმოიფხვრება. აგების გაქვვისას retry მაქსიმუმ 1000ჯერ; ყოველჯერ მხოლოდ count მასივი, slot დაკავების მონიშნები და fingerprint მასივი ინიციალიზდება — რეალოკაცია არ ხდება.

პარტიციის აგებისას: 4K კლავიში ~11 bits/key, 32K კლავიში ~9.75 bits/key, 64K კლავიში ~9.5 bits/key, 1M კლავიში ~9.0 bits/key; 4K-დან 64K-მდე ქვეთხვის throughput-ი პრაქტიკულად უცვლელია. Contiguous განთავსებისას 64K კლავიში შესაძლებელია; 4 KiB slot-ებში განთავსებისას 32K კლავიშია — 3 KiB probe ფანჯარა მაქსიმუმ 2 slot-ს კვეთს, 64K კი ყოველთვის 2 slot-ს.

შედარების ობიექტებია [xorf 0.13](https://crates.io/crates/xorf) და [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 და `xorfilter-rs` ერთსა და იმავე კრატის სახელს იყენებენ; `fusefilter` 0.1.0 მიმდინარე nightly-ზე კომპილაციაში ვერ ჩავაგდება — ორივე ავტომატური benchmark-დან გამორიცხულია.

`./bench.sh` Criterion-ს გაშვებს, `target/criterion`-ს წვდის, SVG-ს აგებს და ზემოთ მოყვანილ ცხრილებსა და სურათებს ამცვლის. upload-ის გაქვვისას `i18n/zh/bench.svg` ლოკალური ფაილი ინახება.

## გამოყენება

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

ერთი და იგივე კლავიში ჩაწერისა და ქვეთხვისას ერთსა და იმავე ჰაშირების ფუნქცია უნდა გამოიყენოს. კლავიშის ინტერფეისი `ihash::hash64`-ზეა დაბოჭილი. თუ აღმოსაბმა ეს ჰაში უკვე გამოთვალო, pre-hash ინტერფეისი უნდა გამოიყენოს, მეორე ჰაშირების თავიდან ასაცილებლად.

## ინტერფეისი

### აგება

- `Bf8::from_keys(&keys)`: საწყისი კლავიშების მიღება; შიგნით `ihash::hash64`-ით ჰაშირება, სორტირება და დუბლების მოცილება.
- `Bf8::try_from_hashes(&hash_li)`: ნებისმიერი თანმიმდევრობის hash-ების მიღება; შიგნით სორტირება და დუბლების მოცილება — შესაფერისია იმ შემთხვევაში, თუ აღმოსაბმა hash-ი უკვე გამოთვალო.
- `Bf8::from_sorted_hashes(&hashes)`: მკაცრად ზრდადობას ითხოვს, სორტირებას და კოპირებას იშვრიებს — შესაფერისია SST აგების ეტაპზე უკვე დალაგებული hash-ებისთვის.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: მომწოდებლის მიერ მფლობილი დესკრიპტორიდან და fingerprint-ებიდან owned ფილტრის აღდგენა. მომწოდებელი ჯერ უნდა შეამოწმოს გარე crc32 და სიგრძე.
- `Scratch::with_capacity(key_n)` მზადებს ხელახლა გამოყენებადი scratch memory-ს. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ერთსა და იმავე scratch-ს იყენებენ, რითაც თითოეულ პარტიციაზე peeling მასივის ხელახლა ალოკაციას აცილებენ. Scratch არ სერიალიზდება; სუფთა აგების მასივი ~26 B/key, hash ბუფერთან ერთად ~34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ან `with_key_count_and_bits`): ნაკადურ, ერთპასუხიან აგებაზე მორგებული, 64-ბაიტიანად გასწორებული ბლოკური ბლუმის ფილტრის აგებელი; `push_hash`-ის გამოძახება პირდაპირ აყენებს ბიტებს და არ ინახავს ჰეშების სრულ მასალას, `finish()` ცარიელი შეყვანისას `None`-ს აბრუნებს, განაწილებისთვის საჭირო ბაიტების რაოდენობის წინასწარ შეფასება შესაძლებელია `byte_len_for_keys`-ით.

### ქვეთხვა

- `contains(hash)`: უკვე ჰაშირებული `u64`-ის ქვეთხვა; მეორედ ჰაშირება არ ხდება.
- `contains_key(key)`: საწყისი კლავიშის ქვეთხვა; შიგნით `ihash::hash64`-ით ჰაშირება.
- `contains_keys(keys, out)`: batch ქვეთხვა საწყის კლავიშებზე — თითოეული კლავიში მხოლოდ ერთხელ ჰაშდება, 4-გზიანი interleave.
- `contains_batch(hashes, out)`: batch ქვეთხვა pre-hash მნიშვნელობებისთვის; შედეგი `out`-ში ეწერება.
- `contains_batch_vec(hashes)`: batch ქვეთხვა pre-hash მნიშვნელობებისთვის; ახალ `Vec<bool>`-ს აბრუნებს.

Batch ინტერფეისები მხოლოდ `keys`-სა და `out`-ს საერთო წინადასრულს ამუშავებენ; ზედმეტი ელემენტები საწყის მნიშვნელობას შეინახავენ.

### borrow და აღდგენა

- `as_ref()`: ნულოვანი copy borrow ფილტრის.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: cache ბლოკში დესკრიპტორიდან და fingerprint slice-დან ხედის აღდგენა; მხოლოდ layout-ისა და სიგრძის შემოწმება.
- `Filter::from_parts` `Vec`-ს იღებს, `Ref::from_parts` slice-ს; პირველი fingerprint-ებს ფლობს, მეორე borrow-ს.
- `desc()` `Desc`-ს აბრუნებს, `fingerprint_li()` საწყის fingerprint მასივს.

`Bf8`, `Bf16`, `Bf32`, `Bf64` — fingerprint სიგანის ოთხი alias-ია. ნადაუშვრი `Bf8`; უფრო დაბალი ცრუ-დადებითის მაჩვენებლისთვის `Bf16` — ~18 bits/key, ცრუ-დადებითი ~0.0015%.

### slot-ებზე probing

SST-ის fingerprint მასივი არა-contiguous 4 KiB raw slot-ებში შეიძლება იყოს შენახული. ამ შემთხვევაში `Ref` არ ქმნის; პირდაპირ `Desc`-ით probing:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }`-ს აბრუნებს; სამი ინდექსი სამი მომიდებნო სეგმენტში ვარდება, ფანჯარა `3 * seg_len`-ია.
- სახსოვრის ფენა `index * size_of::<T>()`-ით ბაიტის offset-ს ითვლის, შემდეგ `slot_bytes`-ზე ყოფს, რითაც slot ნომერსა და slot-ში offset-ს იღებს; მხოლოდ ფანჯარას ფარავ slots-ებს იტვირთავს (32K-ს ჩვეულებრივ 1–2, 64K-ს მაქსიმუმ 3), slot crc-ის შემოწმების შემდეგ სამ fingerprint-ს წვდის და XOR-ს ასრულებს.
- `Desc::fingerprint_len()` fingerprint-ების სრულ რაოდენობას აბრუნებს, slot დაფარვის დიაპაზონის შემოწმებისთვის.

Bf8-ით: 32K კლავიშის პარტიციის `seg_len` 1024-ია, ფანჯარა 3 KiB, მაქსიმუმ 2 × 4 KiB slot-ს კვეთს; 64K კლავიშის პარტიციის ფანჯარა 6 KiB, ყოველთვის 2 slot-ს კვეთს (Bf16 ფანჯარა 12 KiB, 3 slot-ს კვეთს).

### მეტაცნობა

- `len()`: ჩასმული hash-ების რაოდენობა.
- `is_empty()`: ფილტრი ცარიელია თუ არა.
- `bits_per_key()`: თითოეულ კლავიშზე fingerprint ბიტების რაოდენობა.
- `bytes()`: fingerprint მასივის ბაიტების რაოდენობა, გარე header-ისა და checksum-ის გარეშე.

## გამოქვეყნებული ფორმატი

ფილტრი არც header-ს წერს, არც magic number-ს. გარე SST გვერდის slot kind-ზე, პარტიციის ნომერზე, სიგრძეზე და crc32-ზე პასუხობს, ამიტომ ერთი და იგივე fingerprint SST გვერდში, cache-ში ან mmap-ში შეიძლება განთავსდეს, ხელახლა დაშიფვრის გარეშე.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: ჩასმული hash-ების რაოდენობა
- fingerprint მასივი: `seg_count_len + 2 * seg_len` ელემენტი, სიგანე 8, 16, 32 ან 64 ბიტი
- ბაიტის endianness და მთლიანობა: გარე ფენა განისაზღვრავს; ჩაწერა და კითხვა ერთნაირი უნდა იყოს

fingerprint მასივის სიგრძე დესკრიპტორის მიერ ერთმნიშვნელოვნად განისაზღვრება. `seg_len` 2-ის ხარისხია, ≥4, მაქსიმუმი 1048576; `seg_count_len` `seg_len`-ის მთელი რიცხვის ჯერდაა.

ცარიელ ფილტრში `n` 0-ია, fingerprint მასივი ცარიელია, ქვეთხვა მაინც შესაძლებელია.

## აგების შეცდომა და დაზიანება

Binary Fuse აგება ექსტრემალური შემომავლისას შეიძლება ვერ წარმატდეს და `Error::BuildFailed`-ს დააბრუნებს, panic-ს არ აკეთებს. პარტიციის აგების შეცდომისას პარტიცია ორ ნაწილად იყოფა და ხელახლა იაგება; კვლავ ვერ წარმატდებოდა, ამ პარტიციას ფილტრი არ შეიქმნის, კითხვის გზა პირდაპირ მონაცემთა გვერდს შეცნობს. Bloom-ზე უკან არ მიდის.

fingerprint სარჩევის დაზიანება მხოლოდ layout-ის შემოწმებით ვერ გამოიკვლევა. კითხვის მხარე ჯერ უნდა შეამოწმოს გარე crc32, შემდეგ `Ref::from_parts` გამოიწვიოს; შემოწმების გამოტოვებამ არსებული კლავიში არარსებულად შეიძლება მიიჩნიოს. Layout-ის არათანხვედრილობა `Error::InvalidLayout`-ს ან `Error::LengthMismatch`-ს დააბრუნებს.

რეალიზაცია დამოკიდებულია [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) და [ihash](https://crates.io/crates/ihash)-ზე; ყველა მათგანი გამოყენებადია `no_std`-ში. `std`-ის მახასიათებლის ჩართვისას `FastLocalBloom`, `FastBloom` და `Ribbon` `fearless_simd`-ის მეშვეობით ავტომატურად აქტიურებენ კროსპლატფორმულ ვექტორულ აჩქარებას; მისი არჩართვისას კი სკალარულ რეალიზაციაზე გადადიან.
