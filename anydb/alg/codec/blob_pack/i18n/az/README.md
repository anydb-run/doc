# blob_pack

Kütləvi kiçik fayl obyektlər saxlaması və açar-qiymət jurnalları üçün qeyri-deyişən paketləşdirilmiş cild kitabxanası, təhlükəsiz Rust implementasiyası, `no_std` dəstəyi ilə. [ptr_mph](https://crates.io/crates/ptr_mph) və [eliasfano](https://crates.io/crates/eliasfano) birləşdirilərək kompakt kuyruk indeksi qurulur; dual CRC32C vasitəsilə tək diapazon oxunuşunun bütövlüyü və sıfır yalan müsbət təmin olunur.

On minlərlə kiçik fayl hizalama sərhədləri üzrə yalnız-oxuma paketləşdirilmiş cildlərə birləşdirilir; alt fayl sistemindəki kütləvi inode xərcləri aradan qaldırılır və tam vəziyyətsiz fəza böyütməsi geri qaytarma cild seçmə planlayıcısı təqdim olunur.

## Xüsusiyyətlər

- Hizalama əlavə yazma: `PackBuilder` 64 baytdan 64 KiB-dək qüvvət hizalamasını dəstəkləyir;
- Kompakt künclə index: [ptr_mph](https://crates.io/crates/ptr_mph) minimal mükəmməl hash və [eliasfano](https://crates.io/crates/eliasfano) monoton ofset kodlamasından istifadə olunur, 48 baytlıq `PackTrailer` ilə ikiqat slicing-by-8 CRC32C yoxlaması
- Tək interval oxumada sıfır yalan müraciət: `PackIndexRef::locate` və vektorlaşdırılmış partiya interfeysi `locate_batch` konstant vaxtda namizəd interval oxuma sahələrini verir, `decode_needle_record` nömrəni, uzunluğu və CRC32C-ni qəti yoxlayır; mövcud olmayan
- Sıfır kopyalama tam həcm görünüşü: `PackView` nömrəyə görə oxuma və ardıcıl təsdiq iteratorı təmin edir
- Dəqiq geri qaytarma planlaşdırması: `CompactionPicker` IO büdcəsi çərçivəsində canlılıq nisbətinə görə artan, geri qaytarıla bilən baytlara görə azalan və həcm nömrəsinə görə artan sırada həcm seçir
- Sıfır `unsafe` implementasiya, `no_std` + `alloc` dəstəyi

## İstifadə nümunəsi

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 bayta uyğunlaşdıraraq kiçik obyektləri paketləmək.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Yadda sıfır kopyalama tam həcm görünüşü sorğusu.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Treyler bloku və indeks əsasında uzaq sahədə tək əhatəli oxumanın simulyasiyası.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Dəqiq surətdə geri qaytarılmaq üçün sıxışdırılacaq paketlənmiş həcm seçimi.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## İnterfeys təsviri

- `PackBuilder`: kiçik obyektləri əlavə edən və əsas mətn, sonda yerləşən indeks və treyler bloku ehtiva edən dəyişməz bayt ardıcıllığı yaradan
- `PackTrailer`: 48 bayt sabit treyler bloku kodlama/dekodlama, maqik nömrə, versiya, qorunan bitlər, uyğunlaşma və CRC32C yoxlanışı
- `PackIndexRef`: yalnız treyler bloku və sonda yerləşən indeksi istismar edən sıfır kopyalama görünüşü, `locate` və `span_at_phys` təmin edir
- `PackView` və `PackIter`: tam paketlənmiş həcm üçün sıfır kopyalama görünüşü və ardıcıl təsdiq iteratorı
- `decode_needle_record`: tək uzaq əhatəli oxumadan qayıdan nömrə, uzunluq və CRC32C-yi yoxlamaq
- `CompactionPicker`, `CompactionPolicy` və `PackStat`: vəziyyətsiz geri dönüşüm həcm seçimi planlaşdırıcısı
- `Error`: qurma, ayırdetmə və yoxlama üçün xəta enumu, `Display` və `core::error::Error`-in reallaşdırılması
