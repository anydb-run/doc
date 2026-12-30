# blob_pack

ספריית כרכים ארוזים בלתי־שינויים לאחסון אובייקטים של קבצים קטנים בכמויות ענק ולוגי מפתח־ערך, ב־Rust בטוח טהור עם תמיכה ב־`no_std`. משלבת [ptr_mph](https://crates.io/crates/ptr_mph) ו־[eliasfano](https://crates.io/crates/eliasfano) לבניית אינדקס־זנב דחוס, ומבטיחה שלמות וטויות שגויים אפס לקריאות טווח יחידות באמצעות CRC32C כפול.

מאחד עשרות אלפי קבצים קטנים לפי גבולות יישור לכרכים ארוזים לקריאה בלבד, מבטל את עלות ה־inode העצומה במערכת הקבצים הבסיסית, ומספק תוכנית בחירת כרכים טהורה ללא מדינה להגברת ניצולת מרחב.

## מאפיינים

- כתיבה נוספת מיושרת: `PackBuilder` תומך ביישור בחזקות של שמונה, מ־64 בתים ועד 64 KiB, ומאטם כל רשומה בראש הכולל מספר סידורי, אורך ו־CRC32C
- אינדקס־זנב דחוס: מנצל Hash מושלם מינימלי מ־[ptr_mph](https://crates.io/crates/ptr_mph) וקידוד סטות מונוטוני מ־[eliasfano](https://crates.io/crates/eliasfano), בשילוב CRC32C כפול של slicing-by-8 בתוך `PackTrailer` של 48 בתים
- קריאת טווח יחידה ללא טויות שגויות: `PackIndexRef::locate` ו־`locate_batch` (ממשק צבירי וקטורי) מספקים בטווח זמן קבוע תחומי קריאת טווח קנדידטיים; `decode_needle_record` מאמת באופן מחמיר את המספר הסידורי, האורך ו־CRC32C, ומפתח שאינו קיים לא ייחשב תוצאה חיובית כוזבת
- תצוגת כרך מלא ללא העתקה: `PackView` מספק קריאה לפי מספר סידורי ומפעיל סידורי עם בדיקת שלמות
- תכנון איסוף קבוע (deterministic): `CompactionPicker` בוחרת כרכים בתוך תקציב IO לפי אחוז נשיאה עולה, בתים ניתנים לאיסוף יורד, ומספר כרך עולה
- יישום ללא `unsafe` במלואו, עם תמיכה ב־`no_std` בשילוב `alloc`

## הדגמת שימוש

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // אריזת אובייקטים קטנים ביישור 64 בתים.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // שאילתת תצוגת כרך מלא בזיכרון ללא העתקה.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // סימולציה של קריאת טווח יחידה מרחוק המבוססת על בלוק הזנב והאינדקס.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // בחירה קבועה (deterministic) של כרכים ארוזים המתויידים לאיסוף והצמצום.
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

## תיאור ממשקים

- `PackBuilder`: מוסיף אובייקטים קטנים ומייצר רצף בתים בלתי־שינוי הכולל תוכן, אינדקס־זנב ובלוק זנב
- `PackTrailer`: קידוד ופירוק של בלוק זנב קבוע באורך 48 בתים, עם בדיקת magic number, גרסה, ביטים שמורים, יישור ו־CRC32C
- `PackIndexRef`: תצוגה ללא העתקה המבוססת אך על בלוק הזנב והאינדקס־זנב, מספקת `locate` ו־`span_at_phys`
- `PackView` ו־`PackIter`: תצוגה ללא העתקה של כרך ארוז במלואו ומפעיל סידורי עם בדיקת שלמות
- `decode_needle_record`: בדיקת המספר הסידורי, האורך ו־CRC32C שהוחזרו מקריאת טווח יחידה מרחוק
- `CompactionPicker`, `CompactionPolicy` ו־`PackStat`: תוכנית בחירת כרכים לאיסוף ללא מדינה (stateless)
- `Error`: אגרת שגיאות לבנייה, פרסוי ובדיקה, המיישמת `Display` ו־`core::error::Error`
