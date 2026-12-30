# xor_filter

Statik Binary Fuse filtri, LSM ning SST partitsiya filtr qatlami uchun mo'ljalangan.

Yozishda kalitlar `u64` ga hashlanib jadval tuziladi; o'qish faqat "aniq mavjud emas" yoki "mavjud bo'lishi mumkin" deb javob beradi, yolg'iz manfiy holat yo'q. 8 bit fingerprint 1 million kalitda ≈ 9 bits/key, xato musbat darajasi ≈ 0.4%, har bir so'rovda 3 marta xotiradan o'qish.

`std` ga bog'liq emas, faqat `alloc` dan foydalanadi. Filtr o'zini tasvirlamaydi: deskriptor, kalitlar soni va fingerprint massivi — buning yagona mazmuni; magic son, sarlavha, bayt tartibi va kontrol summani tashqi SST sahifa sloti ta'minlaydi. O'qish tomoni kesh blokida turgan fingerprint larni to'g'ridan-to'g'ri qariz qilib olishi mumkin, butun filtrni dekodlash shart emas.

## Ilova

1 million kalit, 100 ming so'rov, Apple M2 Max, release build. Tezlik jadvali oqim (throughput) ifodalangan, birligi — soniyasiga million operatsiya, qancha baland shuncha yaxshi; xotira jadvali esa qancha past shuncha yaxshi. Old hash yo'li yuqori qatlam tomonidan allaqachon hisoblangan `u64` ni qabul qiladi; ihash key yo'li asl kalitdan boshlab hashlaydi.

<!-- BENCH:BEGIN -->

![Ilova taqqoslashi](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementatsiya | Qurilish M keys/s | Tref M query/s | Tref emas M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (oldindan xeshlash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (kesh koʻrinishi) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementatsiya | bits/key | Xato musbat darajasi | Xotira |
| --- | ---: | ---: | ---: |
| xor_filter (oldindan xeshlash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Ko‘p platformali vektor tezlatishini taqqoslash

`cargo +nightly bench -p xor_filter --bench simd` yordamida Apple M2 Max’da amalda sinovdan o‘tkazildi (262144 ta kalit, 100 mingta qidiruv; barcha vektor va skalyar yo‘llar natijalari to‘liq mos):

- `FastLocalBloom` mos keldi: skalyar 197.35 M qidiruv/s, vektor 368.69 M qidiruv/s, to‘plamli 405.07 M qidiruv/s
- `FastLocalBloom` mos kelmadi: skalyar 72.76 M qidiruv/s, vektor 379.43 M qidiruv/s, to‘plamli 429.46 M qidiruv/s
- `Ribbon` 7 bitli mos kelish: skalyar 22.09 M qidiruv/s, vektor 93.79 M qidiruv/s, to‘plamli 110.89 M qidiruv/s
- `Ribbon` 7 bitli mos kelmaslik: skalyar 22.57 M qidiruv/s, vektor 93.92 M qidiruv/s, to‘plamli 112.53 M qidiruv/s
- `Ribbon` 8 bitli mos kelish: skalyar 26.56 M qidiruv/s, vektor 175.78 M qidiruv/s, to‘plamli 247.82 M qidiruv/s
- `Ribbon` 8 bitli mos kelmaslik: skalyar 26.70 M qidiruv/s, vektor 175.50 M qidiruv/s, to‘plamli 253.93 M qidiruv/s
- `Bf8` to‘plamli tekshiruv: mos kelish 1046.87 M qidiruv/s, mos kelmaslik 982.24 M qidiruv/s

"Old hash" — kiritma allaqachon `ihash::hash64` ning `u64` qiymati ekanini bildiradi; filtr faqat seed asosida bitta marta bit burilishini bajaradi va to'liq hashni qayta hisoblamaydi. `xorf`, `xorfilter-rs` bilan taqqoslashda aynan shu qatordan foydalaning — uchala ham faqat filtrning o'zini o'lchaydi. "ihash key" har bir kalit uchun hash xarajatini o'z ichiga oladi va asl kalit baytlaridan filtrga kirishgacha bo'lgan uchdan uchga (end-to-end) vaqtni ifodalaydi.

So'rov yo'li har bir kalit uchun doimiy ravishda 3 marta fingerprint o'qish, 3 marta XOR, bitta taqqoslashni bajaradi, shoxlanish yo'q. 4 yo'nalishli to'plam so'rov 12 ta o'qishni almastirib joylashtiradi; kichik partitsiya L1 da bo'lganda alohida so'rovga nisbatan taxminan 10% tezroq.

Qurilishda fingerprint massivi nolga ishlab qo'yiladi, ajratilmagan slotlar 0 da qoladi — butun massivni to'ldirish bekor qilinadi. Qurilish xatolikda ko'pi bilan 1000 marta takrorlanadi; har safar faqat hisob massivi, slot bandi belgisi va fingerprint massivi qayta ishlanadi, qayta ajratilish bo'lmaydi.

Partitsiya qurilishida: 4K kalit ≈ 11 bits/key, 32K kalit ≈ 9.75 bits/key, 64K kalit ≈ 9.5 bits/key, 1M kalit ≈ 9.0 bits/key; 4K dan 64K gacha bo'lgan so'rov oqimi deyarli o'zgarmaydi. Uzluksiz saqlashda 64K kalit olinadi; 4 KiB slot bo'yicha saqlashda 32K kalit olinadi, 3 KiB so'rov oynasi ko'pi bilan 2 ta slotni qamrab oladi, 64K doim 2 ta slotni qamrab oladi.

Taqqoslash obyektlari: [xorf 0.13](https://crates.io/crates/xorf) va [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 va `xorfilter-rs` bir xil kutubxona nomidan foydalanadi; `fusefilter` 0.1.0 joriy nightly da kompilyatsiya qilinmaydi, ikkalasi avtomatik me'yorlarga kiritilmagan.

`./bench.sh` Criterion ni ishga tushiradi, `target/criterion` ni o'qiydi, SVG ni yaratadi va yuqoridagi jadval hamda rasmni almashtiradi. Yuklash xatoligida `i18n/zh/bench.svg` lokal fayli saqlanib qoladi.

## Ishlatish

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

Bir xil kalit yozish va so'rovda bir xil hash funksiyasidan foydalanishi shart. Kalit interfeysi doimiy ravishda `ihash::hash64` dan foydalanadi. Agar yuqori qatlam bu hashni allaqachon hisoblagan bo'lsa, old hash interfeysi orqali qayta ishlatiladi — ikkinchi marta hash hisoblanmaydi.

## Interfeys

### Qurilish

- `Bf8::from_keys(&keys)`: asl kalitlarni qabul qiladi, ichida `ihash::hash64` orqali hashlaydi, tartiblaydi va takrorlanishlarni olib tashlaydi.
- `Bf8::try_from_hashes(&hash_li)`: ixtiyoriy tartibdagi hash larni qabul qiladi, ichida tartiblash va takrorlanishlarni olib tashlash bajariladi; yuqori qatlam hashni allaqachon hisoblagan holatlarga mos.
- `Bf8::from_sorted_hashes(&hashes)`: qat'iy o'suvchi tartibni talab qiladi, tartiblash va nusxalashni bekor qiladi; SST qurilish bosqichida allaqachon tartiblangan hash uchun mos.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: chaqiruvchiga tegishli deskriptor va fingerprint asosida owned filtrni qayta tiklaydi. Chaqiruvchi avval tashqi crc32 va uzunlikni tekshirishi kerak.
- `Scratch::with_capacity(key_n)`: qayta ishlatiladigan vaqtinchalik joy ajratadi. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` bir xil vaqtinchalik joydan qayta foydalanadi, har bir partitsiya uchun peeling massivi qayta ajralib tushilishidan saqlaniladi. Vaqtinchalik joy serializatsiya qilinmaydi; sof qurilish massivi ≈ 26 B/key, hash buferi bilan ≈ 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (yoki `with_key_count_and_bits`): oqimli bir o‘tishli qurish uchun mo‘ljallangan, 64 baytga moslashtirilgan blokli Blum filtri qurilmasi; `push_hash` chaqiruvi to‘liq xesh massivini keshlamay, bitlarni bevosita belgilaydi, `finish()` esa bo‘sh kirishda `None` qaytaradi. Ajratiladigan bayt sonini oldindan baholash uchun `byte_len_for_keys` dan foydalanish mumkin.

### So'rov

- `contains(hash)`: allaqachon hashlangan `u64` ni so'raydi, qayta hashlanmaydi.
- `contains_key(key)`: asl kalitni so'raydi, ichida `ihash::hash64` orqali hashlaydi.
- `contains_keys(keys, out)`: asl kalitlarni to'plam sifatida so'raydi, har bir kalit faqat bitta marta hashlanadi, 4 yo'l almashinimli.
- `contains_batch(hashes, out)`: oldindan hashlangan qiymatlarni to'plam sifatida so'raydi, natija `out` ga yoziladi.
- `contains_batch_vec(hashes)`: oldindan hashlangan qiymatlarni to'plam sifatida so'raydi, yangi ajratilgan `Vec<bool>` qaytaradi.

To'plam interfeysi faqat `keys` va `out` ning umumiy old qismini qayta ishlaydi; ortiqcha elementlar asl qiymatini saqlaydi.

### Qariz va qayta tiklash

- `as_ref()`: nusxasiz filtrni qariz qilib beradi.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: kesh blokida turgan deskriptor va fingerprint kesimi asosida ko'rinishni qayta tiklaydi, faqat layout va uzunlikni tekshiradi.
- `Filter::from_parts` `Vec` ni qabul qiladi, `Ref::from_parts` kesimni qabul qiladi; birinchisi fingerprint ga ega, ikkinchisi qariz qilinadi.
- `desc()` `Desc` ni qaytaradi, `fingerprint_li()` asl fingerprint massivini qaytaradi.

`Bf8`, `Bf16`, `Bf32`, `Bf64` — to'rt xil fingerprint eni aliaslari. Standart ravishda `Bf8` ishlatiladi; pastroq xato musbat darajasi kerak bo'lsa `Bf16` ishlatiladi, ≈ 18 bits/key, xato musbat darajasi ≈ 0.0015%.

### Slot asosidagi so'rov

SST fingerprint massivi uzluksiz bo'lmagan 4 KiB xom slotlarga joylashtirilishi mumkin. Bunda `Ref` tuzilmaydi, to'g'ridan-to'g'ri `Desc` orqali so'rov bajariladi:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` ni qaytaradi; uchta indeks uch uzluksiz segmentda joylashadi, oyna `3 * seg_len`.
- Saqlash qatlami `index * size_of::<T>()` orqali bayt siljishini hisoblaydi, so'ngra `slot_bytes` ga bo'lib slot raqami va slot ichidagi siljishni topadi; faqat oynani qamrab oluvchi slotlarni yuklaydi (32K odatda 1 dan 2 tacha, 64K ko'pi bilan 3 tacha), slot crc ni tekshirgach uchta fingerprint ni o'qib XOR qiladi.
- `Desc::fingerprint_len()`: fingerprint lar sonini qaytaradi, slot qamrov doirasini tekshirish uchun ishlatiladi.

Bf8 bo'yicha: 32K kalitli partitsiya uchun `seg_len` = 1024, oyna 3 KiB, ko'pi bilan 2 ta 4 KiB slotni qamrab oladi; 64K kalitli partitsiya oynasi 6 KiB, doim 2 ta slotni qamrab oladi (Bf16 oynasi 12 KiB, 3 ta slotni qamrab oladi).

### Meta ma'lumot

- `len()`: kiritilgan hash lar soni.
- `is_empty()`: filtr bo'sh yoki yo'q.
- `bits_per_key()`: har bir kalitga to'g'ri keladigan fingerprint bitlari soni.
- `bytes()`: fingerprint massivining bayt hajmi, tashqi sarlavha va kontrol summasi kiritilmagan.

## Ochiq format

Filtr sarlavha ham, magic son ham yozmaydi. Tashqi SST sahifa sloti tur, partitsiya raqami, uzunlik va crc32 ni ta'minlaydi; shu sababli bir xil fingerprint SST sahifaga, keshga yoki mmap ga joylashtirilib qayta dekodlash talab qilinmaydi.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: kiritilgan hash lar soni
- Fingerprint massivi: `seg_count_len + 2 * seg_len` ta element, eni 8, 16, 32 yoki 64 bit
- Bayt tartibi va butunlik: tashqi qatlam tomonidan belgilanadi, yozish va o'qish bir xil bo'lishi shart

Fingerprint massivi uzunligi deskriptor tomonidan noyob ravishda belgilanadi. `seg_len` — 4 dan kichik bo'lmagan 2 ning darajasi, maksimum 1048576; `seg_count_len` — `seg_len` ning butun son ko'paytuvchisi.

Bo'sh filtr uchun `n` = 0, fingerprint massivi bo'sh; shuning bilan ham so'rov bajarilishi mumkin.

## Qurilish xatoliklari va buzilish

Binary Fuse qurilishi cheklovli kiritmalarda xatoga uchraydi va `Error::BuildFailed` ni qaytaradi, panic bo'lmaydi. Partitsiya qurilishi xatoligida, partitsiya yarmiga bo'lib qayta quriladi; yana xatolikka kelsa, shu partitsiyaga filtr qurilmaydi va o'qish yo'li to'g'ridan-to'g'ri ma'lumot sahifasidan qidiradi. Bloom ga orqaga qaytish bo'lmaydi.

Fingerprint mazmunidagi buzilish layout tekshiruvi orqali aniqlanmaydi. O'qish tomoni avval tashqi crc32 ni tekshirishi, so'ngra `Ref::from_parts` ni chaqirishi kerak; tekshiruv o'tkazib yuborilsa mavjud kalit "mavjud emas" deb xato aniqlanishi mumkin. Layout mos bo'lmasa `Error::InvalidLayout` yoki `Error::LengthMismatch` qaytariladi.

Ishlab chiqish [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) va [ihash](https://crates.io/crates/ihash) ga bog‘liq bo‘lib, ularning barchasidan `no_std` muhitida foydalanish mumkin. `std` xususiyati yoqilganda, `FastLocalBloom`, `FastBloom` va `Ribbon` `fearless_simd` orqali ko‘p platformali vektor tezlatishini avtomatik ravishda yoqadi; u o‘chirilganda esa skalyar amalga oshirishga o‘tadi.
