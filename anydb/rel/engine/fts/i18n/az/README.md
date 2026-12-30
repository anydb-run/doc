# anydb_fts

anydb-nin üç ikincil qabiliyyəti: tam mətn axtarışı, sətr səviyyəli təhlükəsizlik və klaster hadisələri haqqında bildirişlər.

Üç alt sistem bir-birindən müstəqildir və hamısı tək nüvə mülkiyyəti prinsipi ilə hazırlanıb: sessiya, plan keşişi və saxlama tutacaqları axınlar arasında paylaşılmır, nüvələr arası isə yalnız `hio_mesh` vasitəsilə mesaj ötürülür.

## Tam mətn axtarışı

`TsVector` lüğət sırasına görə düzülmüş tokenləri, mövqeləri və çəkiləri saxlayır; `TsQuery` isə `&`, `|`, `!` və `<->` mövqe ifadələrini dəstəkləyir.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

İngilis dili konfiqurasiyası stop sözləri atır, lakin mövqe sayımı normal davam edir; buna görə stop sözlər arasındakı ifadə aralığı PostgreSQL ilə eynidir. Sözlərə bölünmə zamanı yalnız ASCII kiçik hərflərə çevirmə aparılır; çoxbaytlı simvollar isə ilkin baytları ilə saxlanılır.

Ters indeks bütün posting siyahısını bir açarda toplamır. Bütün sətrlər `t{phys}_i{idx}{scope}` prefiksini paylaşır; `ShardedGin::with_prefix` isə SQL olmayan mühərriklərə `v{org}{db}V{ver}` məntiqi prefiksindən istifadə etməyə imkan verir:

- `\x00 || token || \x01 || u48 fragmanı`: sıxılmış fragment; dəyər `roaring::RoaringBitmap` tipindədir və hər fragmentdə ən çox `2^16` sənəd ofseti ola bilər.
- `\x02 || doc_id`: sənəddən tutacağa yığcam sətr; `\x03 || tip || tutacaq`: tutacaqdan sənəd nömrəsinə.
- `\x04 || token || \x01 || doc_id`: onlayn yazma zamanı əlavə olunan `+1` / `-1` artımları.
- `\x06 || doc_id`: tam `tsvector`; yalnız ifadələrin və ya sıralamanın dəqiq yoxlanılması zamanı oxunur.
- `\x07 || doc_id`: BM25 statistik sətri; sənəd uzunluğunu və hər tokenin tezliyini kodlaşdırır, buna görə sıralama zamanı tam vektoru yenidən oxumağa ehtiyac qalmır.

Sənəd nömrələri `anydb_autoid`-in `GinDoc` ardıcıllığı ilə təyin olunur; yenidən başladılma, silmə və sıxılma hallarında nömrələr geri qaytarılmır.

Boolean qiymətləndirmə əvvəlcə sorğunu postfiks proqramına kompilasiya edir, sonra onu iterativ şəkildə icra edir və hər düyün üçün ayrı-ayrı qutulanmış future yaratmır. `Not` sənəd sətrlərini axın şəklində tamamlayıcı çoxluq skanlaması ilə işləyir və artıq bütün sənədləri əvvəlcədən materializasiya etmir; `And`-in mənfi bəndləri birbaşa əvvəlki nəticələrdən çıxılır. İfadələrin və çəkili bəndlərin əksini almaq yenə də mövqe və ya çəki üzrə dəqiq yoxlama tələb etdiyinə görə bütün namizədlər saxlanılır və nəticə cədvələ qayıdış zamanı yoxlanılaraq daraldılır. Cədvələ qayıdış yoxlaması `SCAN_PAGE` üzrə səhifələmə ilə vektorları və tutacaqları oxuyur; geniş sorğular bütün vektorları eyni anda yaddaşda saxlamır.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

İstehsal mühitində `TiKvGinStore` vasitəsilə `GinStore` cari `SqlTxn`-ə bağlanır; hər bir oxu-yazma metodu əvvəlcə çağırışçının `TimeoutBudget`-ını yoxlayır və tətbiq edir; büdcə bitdikdə toplu sorğular göndərilməzdən əvvəl `Error::Timeout` qaytarılır. `GinStore`-un qalan tətbiqlərindən inteqrasiya və sınaq məqsədləri üçün istifadə oluna bilər.

## Sətr səviyyəli təhlükəsizlik

`RlsPolicy` bir `pg_policy` sətrinə uyğun gəlir. `RlsPlanner::compile` bir `RlsRequest`-i `using`, `check`, təhlükəsizlik maneəsi və plan keşişi açarına kompilasiya edir.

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

Qaydaların birləşdirilməsi PostgreSQL ilə eynidir: `PERMISSIVE` siyasətlər əvvəlcə `OR`, `RESTRICTIVE` siyasətlər isə `AND` əməliyyatı ilə birləşdirilir; bu iki qrup öz aralarında `AND` ilə birləşir. Tətbiq oluna bilən heç bir yumşaq siyasət olmadıqda giriş əvvəlcədən rədd edilir. Siyasətin `role_li` sahəsi boşdursa, bu, `PUBLIC` deməkdir.

`WITH CHECK` `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` və `COPY FROM` əməliyyatlarını əhatə edir. Yeniləmə ifadəsində `WITH CHECK` göstərilmədikdə `USING`-ə qayıdılır. Yoxlama uğursuz olduqda `Error::RlsViolation` qaytarılır və SQLSTATE `42501` olur; xəta hesabatında yalnız `USING`-də iştirak edən və ya yalnız `SELECT` üçün istifadə olunan siyasət deyil, `WITH CHECK` ifadəsinə həqiqətən töhfə verən ilk siyasət göstərilir.

`LEAKPROOF` maneəsi siyasət predikatını iki hissəyə bölür:

- `barrier.pushdown` yalnız leakproof ifadələri ehtiva edir və saxlamaya və ya indeksə təhlükəsiz şəkildə aşağıya doğru itələnməsinə imkan verir;
- `barrier.local` isə qalan ifadələri ehtiva edir və maneənin yuxarısında qiymətləndirilməlidir.

İstifadəçi tərəfindən təqdim olunan leakproof olmayan şərtlər heç vaxt siyasət predikatından əvvəl icra edilmir; `1 / (secret - 10)` siyasət tərəfindən gizlədilən sətrləri görə bilmir. `AND` bəndlər üzrə bölünür; `OR` daxilində yalnız bir belə leakproof olmayan budaq olsa, bütün `OR` lokal olaraq saxlanılır.


Plan keşişi açarı `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` görünüşün təhlükəsizlik kontekstinin təhlilindən əldə edilmiş etibarlı rolu, həmçinin predikata sabitlənmiş A nümunəsinin əhatə dairəsini ehtiva edir. `SECURITY DEFINER` görünüşləri siyasətləri sahib roluna uyğun seçir və `SecurityMode::definer` vasitəsilə sahibin `bypass_rls`/`is_owner` bayraqlarını açıq şəkildə daşıyır; buna görə `BYPASSRLS` və ya cədvəlin sahibi statusuna malik çağırışçılar belə həmin funksiyanın icazələrini yüksəldə bilmirlər. `SECURITY INVOKER` isə çağırışçının öz bayraqlarından istifadə edir.

`INSERT ... ON CONFLICT DO UPDATE` və `MERGE` ifadələri bir əməliyyat daxilində bir neçə budaqdan keçə bilər. `RlsPlan::branch_check_li` və `branch_using_li` hər bir əməliyyat üçün ayrıca predikat saxlayır; `enforce_branch` və `visible_branch` yalnız həqiqətən icra olunan budaqları yoxlayır, `enforce` isə bütün budaqların ehtiyatlı `AND` birləşməsini saxlayır.

`FilterPlan::barrier` siyasət predikatı ilə istifadəçi şərtləri birləşdirildikdən sonra maneənin hələ də tələb olunub-olunmadığını göstərir; siyasətin bütün predikatları leakproof olsa belə, istifadəçi şərti leakproof deyilsə, bu bayraq həqiqət olaraq qalır.

## Klaster bildirişləri

`NotifyBuffer` əməliyyat daxilində `NOTIFY` mesajlarını müvəqqəti saxlayır:

- Yükün maksimum həcmi 8000 bayt, kanal adının maksimum uzunluğu isə 63 baytdır;
- Eyni əməliyyat daxilində `(kanal, yük)` cütləri təkrardan təmizlənir;
- `SAVEPOINT` dərinliyi qeydə alınır; `RELEASE` daxili qatın bildirişlərini üst qata birləşdirir, `ROLLBACK TO` isə yalnız daxili qatın bildirişlərini atır;
- `commit_buffer` yalnız çağırıcı `COMMIT` etdikdə həyat bildirişini eyni əməliyyatın `MutationOverlay` strukturuna yazır.

`SYS_NOTIFY_LOG` açarları:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Bütün skanlamalar və GC `(org_id, database_id)` prefiksi ilə başlayır və təşkilatlar arası görünməzdir. Zaman qabları TSO fiziki millisaniyələri əsasında hər 60 saniyədə bir bölünür; GC yalnız tam qabları silir, cari qaba toxunmur.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` qurularkən işə başlanğıc `now_tso` zaman damğasını qəbul edir və məhz bu damğadan etibarən abunə olur, daha əvvəlki tarixi yenidən yayımlamır. `poll` hər dəfə bu su səviyyəsindən yenidən skanlayır və davamlı açarlar əsasında təkrarları aradan qaldırır: açarlar `start_ts` üzrə sıralanır, lakin əməliyyatlar təqdim olunma ardıcıllığı ilə görünür; su səviyyəsi üçün açar sıralamasından istifadə edilsə, gec təqdim olunan uzunmüddətli əməliyyatlar daim atlanar. Təkrarlardan imtina çoxluğu məhz bu düzgünlüyün bədəlidir; `advance_since_ts` su səviyyəsini GC üçün təhlükəsiz təqdimat həddinə irəlilədir və həddin altındakı bütün açarları təmizləyərək uzunmüddətli abunələrdə çoxluğun ölçüsünü məhdud saxlayır.

`poll` `'A'` çərçivəsini hədəf sessiya növbəsinə yerləşdirir, sonra `WakeMatrix`-in `CoreWakeGate` vasitəsilə müvafiq Worker Core nüvəsini oyadır; işləyən nüvə sistem çağırışı etmir, yalnız yuxu sərhədində həqiqətən oyadılır. `drain_core_frame_li` bir nüvənin göndərilməyi gözləyən bütün çərçivələrini Infra Core-a təhvil verir və o, onları mesh vasitəsilə göndərir. Nihayət `SessionNotifyQueue` Worker Core-un özündə qalır və `ready_for_query` çağırılaraq sərbəst buraxılır.

Hər sessiyanın çərçivələri yalnız `ReadyForQuery('I')` sərhədində göndərilir. `T` və ya `E` sərhədlərində isə çərçivələr buferdə saxlanılır; buna görə bildirişlər çoxsətirli `DataRow` arasına yerləşmir.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## İstifadə məhdudiyyətləri

- Bir indeks və bir kanal abonəlik çoxluğu bir nüvəyə məxsusdur; yazanlar yaddaşı paylaşmır, nüvələr arası ötürmə `hio_mesh` vasitəsilə həyata keçirilir.
- Sənəd mövqeləri üçün `u16` istifadə olunur; bir sənəd 16383 token mövqeyini ifadə edə bilər.
- Tokenizasiya yalnız ASCII böyük/kiçik hərfləri eyniləşdirir; tokenizator kök formalaşdırma aparmır, `english` konfiqurasiyası yalnız dayanma sözlərini süzür.
- Mövqe frazalarının əməliyyat operandları mütləq token və ya fraza zənciri olmalıdır; bulean altifadə `<->` əməliyyatında iştirak edərkən mövqe intervalı verə bilmir.
- `NotifyHub` Hub səviyyəli su səviyyəsinə görə abunə olur və təkrarlardan imtina açarları əsasında gec təqdim olunan əməliyyatların itirilməməsini təmin edir; davamlı jurnal özü təqdimat ardıcıllığı növbəsi deyil.
- `drain_core_frame_li` nüvələr arası təhvil nöqtəsidir: çərçivələr Hub maplamasından çıxır və mesh vasitəsilə həmin sessiyaya sahib Worker-a çatır.
- GC tam zaman qabları üzrə işləyir və cari qab əvvəlcədən təmizlənmir.

## Testlər

`engine/fts/tests/` aşağıdakıları əhatə edir:

- Fraqmentlər arası yüksək tezlikli sözlərin kəsişməsi və sıxılmış birləşdirmə. Test sənəd nömrələrini fraqment sərhədindən əvvəl təyin etməklə başlayır, avtomatik birləşdirməni, əl ilə təmizləmənin artımlarını, eləcə də birləşdirmədən əvvəl və sonra uyğunluq çoxluqlarının eyni olmasını yoxlayır;
- `<->` frazaları və `<N>` məsafəsi, məzar nişanları və yenidən quruluş;
- RLS-nin yumşaq/sərt kombinasiyaları, standart rəddetmə, `WITH CHECK` üçün `42501`, ON CONFLICT/`MERGE` budaqlarının yoxlanılması, `LEAKPROOF` maneəsi, A modelinin əhatə dairəsi və plan buferləmə açarları;
- Bildirişlərin təkrarlanmaması, `SAVEPOINT` geri alması, təqdimat/geri alma yazı jurnalları, təşkilat və verilənlər bazası təcridi, işə başlanğıc tarixinin yenidən yayımlanmaması, gec təqdim olunan əməliyyatlar, nüvələrarası çərçivə təhvil-təslimi, yuxuda olan nüvənin oyadılması, `ReadyForQuery('I')` çərçivə sərhədi.
