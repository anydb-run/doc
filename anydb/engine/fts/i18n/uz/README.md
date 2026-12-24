# anydb_fts

anydbning uchta ikkinchi darajali imkoniyati: to'liq matnli qidiruv, satr darajasidagi xavfsizlik va klaster voqealari haqida xabarnoma.

Uchta tizim o'zaro mustaqil bo'lib, barchasi yadro egasiga asoslangan arxitekturada ishlab chiqilgan: sessiya, reja keshi va saqlash handle'lari o'zaklararo ulashilmaydi, yadro o'rtasida faqat `hio_mesh` orqali xabarlar uzatiladi.

## To'liq matnli qidiruv

`TsVector` lug'aviy tartibdagi lemmalar, ularning pozitsiyalari va vaznlarni saqlaydi; `TsQuery` esa `&`, `|`, `!` hamda `<->` pozitsion iboralarni qo'llab-quvvatlaydi.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Inglizcha konfiguratsiya bekor qilingan so'zlarni tashlab tashlaydi, biroq pozitsiya hisobi odatdagidek davom etadi; shu sababli bekor qilingan so'zlar orasidagi ibora masofasi PostgreSQLnikiga mos keladi. So'zlarga ajratish faqat ASCII kichik harflarga keltirishni bajaradi; ko'p baytli belgilar esa asl baytlari saqlangan holda qoldiriladi.

Teskari indeks butun posting list'ni bitta kalitga joylamaydi. Barcha satrlar `t{phys}_i{idx}{scope}` prefiksi bilan umumlashtiriladi; `ShardedGin::with_prefix` esa SQL bo'lmagan mexanizmlarga `v{org}{db}V{ver}` mantiqiy prefiksini qo'llash imkonini beradi:

- `\x00 || lemma || \x01 || u48 fragment`: siqilgan fragment; qiymat `roaring::RoaringBitmap` bo'lib, har bir fragmentda ko'pi bilan `2^16` ta hujjat ofseti bo'lishi mumkin.
- `\x02 || doc_id`: hujjatdan handle'gacha bo'lgan ixcham satr; `\x03 || tur || handle`: handle'dan hujjat raqamigacha bo'lgan satr.
- `\x04 || lemma || \x01 || doc_id`: onlayn yozuvlar uchun `+1` / `-1` qo'shimchalar.
- `\x06 || doc_id`: to'liq `tsvector`; u faqat iboralar yoki tartibga solishda aniq tekshiruv talab etilganda o'qiladi.
- `\x07 || doc_id`: BM25 statistika satri; hujjat uzunligi va har bir lemmaning tez-tezlik koeffitsiyenti kodlanadi, shu sababli tartibga solishda to'liq vektorlarni qayta o'qish shart emas.

Hujjat raqamlari `anydb_autoid`ning `GinDoc` ketma-ketligi orqali taqsimlanadi; qayta ishga tushirish, o'chirish va siqish ularning qiymatlarini qaytarmaydi.

Boolean baholash avval so'rovni postfix dasturga kompilyatsiya qiladi, keyin uni iterativ bajaradi va har bir tugun uchun qadoqlangan future yaratmaydi. `Not` hujjat satrlarini oqimli to'ldirish orqali skan qiladi va barcha hujjatlarni avvaldan materiallashtirmaydi; `And`ning manfiy bandlari esa oldingi natijadan bevosita ayiriladi. Iboralarni inkor etish va vaznli inkor etish hali ham pozitsiya yoki vazn bo'yicha aniq tekshiruvni talab qilgani uchun barcha nomzodlar saqlanib qoladi; ular keyin stolga qaytib tekshirish orqali kamaytiriladi. Stolga qaytib tekshirish `SCAN_PAGE` bo'yicha vektorlar va handle'larni sahifalab o'qiydi, shu sababli keng so'rovlarda barcha vektorlar bir vaqtning o'zida xotirada qolmaydi.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Ishlab chiqarish muhitida `TiKvGinStore` `GinStore`ni joriy `SqlTxn`ga bog'laydi; har bir o'qish yoki yozish usuli avval murojaat qiluvchining `TimeoutBudget`ini tekshirib, uni qo'llaydi; muddati o'tgan budget uchun ko'plab so'rovlar yuborilishidan oldin `Error::Timeout` qaytariladi. `GinStore`ning qolgan implementatsiyalari integratsiya va testlar uchun ishlatilishi mumkin.

## Satr darajasidagi xavfsizlik

`RlsPolicy` bitta `pg_policy` satriga mos keladi. `RlsPlanner::compile` bitta `RlsRequest`ni `using`, `check`, xavfsizlik to'sig'i va reja keshi kalitiga kompilyatsiya qiladi.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Qoidalarni birlashtirish PostgreSQLnikiga mos: `PERMISSIVE` siyosatlar avval `OR` orqali, `RESTRICTIVE` siyosatlar esa `AND` orqali birlashtiriladi, bu ikki guruh o'rtasida esa `AND` qo'llanadi. Qo'llanadigan hech qanday yumshoq siyosat bo'lmasa, standart ravishda rad etiladi. Siyosatning `role_li` bo'sh bo'lsa, bu `PUBLIC`ni anglatadi.

`WITH CHECK` `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` va `COPY FROM` amallarini qamrab oladi. Yangilash so'rovida `WITH CHECK` ko'rsatilmagan bo'lsa, `USING`ga qaytiladi. Tekshiruv muvaffaqiyatsiz bo'lsa, `Error::RlsViolation` qaytariladi va SQLSTATE `42501` bo'ladi; xato hisobotida faqat `USING`da ishtirok etgan yoki faqat `SELECT` uchun ishlatilgan siyosat emas, balki `WITH CHECK` ifodasiga haqiqatan hissa qo'shgan birinchi siyosat ko'rsatiladi.

`LEAKPROOF` to'sig'i siyosat predikatini ikki qismga ajratadi:

- `barrier.pushdown` faqat leakproof ifodalarni o'z ichiga oladi va uni saqlash yoki indeks darajasiga xavfsiz ravishda tushirish mumkin;
- `barrier.local` qolgan ifodalarni o'z ichiga oladi va uni faqat to'siqdan yuqorida baholash kerak.

Foydalanuvchi taqdim etgan leakproof bo'lmagan shartlar hech qachon siyosat predikatidan oldin bajarilmaydi; `1 / (secret - 10)` siyosat yashirgan satrlarni ko'ra olmaydi. `AND` har bir bandga ajratiladi; agar `OR` ichida bitta ham leakproof bo'lmagan tarmoq bo'lsa, butun `OR` lokal qismda qoladi.


Reja keshi kaliti `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` ko'rinishidagi ko'rinish xavfsizlik konteksti tahlilidan keyin olingan haqiqiy rolni, shuningdek predikatga qotirilgan A shakli doirasini o'z ichiga oladi. `SECURITY DEFINER` ko'rinishi siyosatni egalovchi rol bo'yicha moslashtiradi va `SecurityMode::definer` orqali egalovchining `bypass_rls`/`is_owner` belgilarini aniq tashiydi; shu sababli `BYPASSRLS` yoki jadval egasi maqomiga ega murojaat qiluvchi ham ushbu funksiya imtiyozlarini oshira olmaydi. `SECURITY INVOKER` esa murojaat qiluvchining o'z belgilaridan foydalanadi.

`INSERT ... ON CONFLICT DO UPDATE` va `MERGE` bitta so'rovda bir nechta tarmoqdan o'tishi mumkin. `RlsPlan::branch_check_li` va `branch_using_li` har bir amal uchun alohida predikatni saqlaydi; `enforce_branch` va `visible_branch` faqat amalda bajarilgan tarmoqlarni tekshiradi, `enforce` esa barcha tarmoqlar uchun ehtiyotkor `AND`ni saqlab qoladi.

`FilterPlan::barrier` siyosat predikatlarini va foydalanuvchi shartlarini birlashtirilgandan keyin ham to'siq kerakmi-yo'qmi, shuni bildiradi; siyosat to'liq leakproof bo'lsa ham, foydalanuvchi sharti leakproof bo'lmasa, bu belgi haqiqat bo'lib qoladi.

## Klaster xabarlari

`NotifyBuffer` tranzaksiya ichida `NOTIFY`larni vaqtincha saqlaydi:

- Yuklama hajmi 8000 baytdan, kanal nomi esa 63 baytdan oshmasligi kerak;
- Bir xil tranzaksiyada `(kanal, yuklama)` juftlari takrorlanmaslikka tekshiriladi;
- `SAVEPOINT` qatlam chuqurligini qayd etadi; `RELEASE` ichki qatlamdagi xabarlarni ota-qatlamga birlashtiradi, `ROLLBACK TO` esa faqat ichki qatlamdagi xabarlarni tashlab tashlaydi;
- `commit_buffer` faqat chaqiruvchi `COMMIT` bajarilganda bir xil tranzaksiyadagi `MutationOverlay`ga tiriklik bildirishnomasini yozadi.

`SYS_NOTIFY_LOG` kalitlari:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Barcha skanerlash va GC `(org_id, database_id)` prefiksi bilan boshlanadi, tashkilotlararo ko‘rinmaydi. Vaqt idoralari TSO bo‘yicha har 60 soniyada bir fizik millisekundga bo‘linadi; GC faqat butun idorani o‘chiradi, joriy idoraga tegmaydi.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` tuzilishida ishga tushirish uchun `now_tso` qabul qiladi va shu tamg‘adan boshlab obuna bo‘ladi, undan oldingi tarixni qayta yubormaydi. `poll` har safar shu suv sathidan qayta skanerlaydi va doimiy saqlanadigan kalitlar asosida takrorlarni yo‘qotadi: kalitlar `start_ts` bo‘yicha tartiblanadi, biroq tranzaksiyalar tasdiqlanish tartibida ko‘rinadi. Agar suv sathi uchun kalitlar tartibi qo‘llanilsa, kech tasdiqlangan uzoq tranzaksiyalar doimiy ravishda o‘tkazib yuboriladi. Takrorlardan xalos qilish to‘plami aynan shu to‘g‘rilik evaziga olinadi; `advance_since_ts` suv sathini GC uchun xavfsiz tasdiqlangan chegaraga ko‘taradi va bu chegaradan pastdagi barcha kalitlarni tozalaydi, natijada uzoq muddatli obunalar davomida to‘plam hajmi cheklangan bo‘lib qoladi.

`poll` `'A'` ramkasini maqsadli sessiya navbatiga joylaydi, so‘ng `WakeMatrix` dagi `CoreWakeGate` orqali tegishli Worker Core ni uyg‘otadi; ishlayotgan yadro tizim chaqiruvi yozmaydi, faqat uxlab qolish chegarasida haqiqatan uyg‘otiladi. `drain_core_frame_li` bir yadroga tegishli barcha yuborilishi kerak bo‘lgan ramkalarni Infra Core ga topshiradi, u esa ularni mesh orqali yuboradi; oxir-oqibat `SessionNotifyQueue` ni Worker Core o‘zi ushlab turadi va `ready_for_query` ni chaqirib uni bo‘shatadi.

Har bir sessiyaning ramkalari faqat `ReadyForQuery('I')` chegarasida yuboriladi. `T` yoki `E` chegaralarida ular keshda saqlanib qoladi, shu sababli bildirishnomalar ko‘p qatorli `DataRow` orasiga aralashib qolmaydi.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Foydalanish cheklovlari

- Bitta indeks va bitta kanal obunasi to‘plami bitta yadroga tegishli; yozuvchilar xotirani baham ko‘rmaydi, yadroararoq uzatish `hio_mesh` orqali amalga oshiriladi.
- Hujjat ichidagi pozitsiyalar `u16` orqali ifodalanadi; bitta hujjat 16383 ta token pozitsiyasini ko‘rsata oladi.
- Tokenizatsiya faqat ASCII katta-kichik harflarini tenglashtiradi; tokenizator so‘z o‘zaklarini ajratmaydi, `english` konfiguratsiyasi faqat stop-szlarni filtrlaydi.
- Pozitsiyali frazalar operandlari token yoki frazalar zanjiri bo‘lishi shart; bo‘lmas ifodalar `<->` da ishtirok etganda pozitsiya oraliqini ko‘rsata olmaydi.
- `NotifyHub` Hub darajasidagi suv sathi bo‘yicha obuna bo‘ladi va kalitlar asosida takrorlardan xalos qilish orqali kech tasdiqlangan tranzaksiyalar yo‘qolib qolmasligini ta’minlaydi; doimiy saqlanadigan log o‘zi tasdiqlash tartibi navbati emas.
- `drain_core_frame_li` yadroararoq topshirish nuqtasidir: ramkalar Hub tasvirlanishidan chiqib, mesh orqali tegishli sessiyaga ega Worker ga yetib boradi.
- GC butun vaqt idoralarini birlama deb oladi, joriy idora esa oldindan tozalanmaydi.

## Sinovlar

`engine/fts/tests/` quyidagilarni qamrab oladi:

- Sherialararo ko‘p uchraydigan so‘zlar kesishmasi hamda siqish orqali birlashtirish. Sinovda hujjat raqamlari sherialar chegarasidan oldin taqsimlanadi; avtomatik birlashtirish, qo‘lda qo‘shimcha ma’lumotlarni tozalash hamda birlashtirishdan oldingi va keyingi mos kelishlar to‘plamlari bir xilligi tekshiriladi;
- Frazalar `<->`, masofa `<N>`, qabr belgilari va qayta tiklash;
- RLS yengil/qattiq kombinatsiyalari, standart rad etish, `WITH CHECK` dagi `42501`, ON CONFLICT/`MERGE` tarmoqlarini tekshirish, `LEAKPROOF` to‘sg‘ichi, A modeli doirasi va reja keshi kalitlari;
- Bildirishnomalardan xalos qilish, `SAVEPOINT` orqali qaytarish, tasdiqlash/qaytarish paytida log yozish, tashkilotlar va ma’lumotlar omborlarini ajratish, ishga tushirishdagi tarixni qayta yubormaslik, kech tasdiqlangan tranzaksiyalar, yadroararoq ramkalar topshirish, uxlayotgan yadrolarni uyg‘otish, `ReadyForQuery('I')` ramka chegaralari.
