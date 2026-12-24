# AnyDB Təşkilat Dizin

Təşkilatlar mühərriklər arasında ortaq şəkildə paylaşılır. Sistem dizini etibarlı mənbələri və mənbə daxilindəki bağlanma nömrələrini təşkilat nömrələrinə xəritələyir. Fərqli mənbələr eyni bağlanma nömrəsini istifadə edə bilər. Biznes sistem öz üzvlərini, layihələrini və ödəniş münasibətlərini saxlayır.

## Təşkilat Vəziyyəti

`TiKvOrgStore::set_org_suspended` yalnız təşkilatın əsas qeydini yeniləyir. Daxil olma, əlaqə icazəsi, istifadəçi bağlanışı və verilənlər bazasının açılması `OrgMeta::check_engine`-dən istifadə edir: əvvəl təşkilatın mövcudluğunu, sonra mühərrik icazəsini yoxlayır. Təşkilat bərpa olunduqda ayrıca qadağan edilmiş mühərriklər və daxil olma hüquqları qorunur. Təşkilatın yaradılmasının təkrarlanması vəziyyəti sıfırlamır.

Təşkilatın qeyri-aktiv edilməsi yalnız bir qeyd yazır; təkrar tənzimləmə yazılmır. İş düyünləri qeyri-aktivlik hadisəsini qəbul etdikdə təşkilat nömrəsi və ilk icazənin zaman damqası əsasına əsasən köhnə əlaqələri kəsir. Uyğun əlaqə oyananda həmin zaman damqası istifadə olunur. Qeyri-aktiv edilmə və bərpa belə ki, eyni partiya bildirişlərində belə ayrıca işlənir; gecikmiş qeyri-aktivlik bildirişi bərpadan sonra yenidən sənədləşdirilən əlaqəni kəsə bilməz. Adi sorğular bunu üçün təşkilat dizinini yenidən yoxlamaq məcburiyyəti yoxdur.

İdarəetmə əmri cavab verdikdə təşkilat vəziyyəti təsdiqlənmiş olur. Düyünlər arası əlaqənin kəsilməsi hələ də bildirişin çatdırılmasına asılıdır. Müstəqil quraşdırılmış strategiya və istifadə oxuma hesabları ayrıca ləğv edilməlidir.

## Verilənlər Bazasının Yaradılması

`TiKvOrgStore::create_db` mənbə, təşkilat, ad məkanı və bilet nömrəsi ilə dublikatı aradan qaldırır. Göstərilən ad təşkilata, məkana və mühərrikə görə unikaldir. Mühərrik resursları `DbEngine` vasitəsilə idempotent quraşdırır; sistem dizini sonda xüsusi istifadəçini və daxil olma hüququnu yayır. Əlaqə kəsildikdən sonra eyni parametrlər və təsdiq zənciri təkrar istifadə olunur. Təkrar oynatma şifrəni sıfırlamır və ya ləğv edilmiş icazələri bərpa etmir.

Fiziki baza adı və önüymə daxil olma adı `db_<baza_nömrəsi>` formasında istifadə olunur. Valkey-in loji baza nömrəsi yalnız bu bazanın açar diapazonuna təsir edir; loji bazanın dəyişdirilməsi təşkilatı, baza nömrəsini və təhlükə hesabını dəyişdirmir. Adi biznes sorğuları resursları göstərilən ad üzrə təhlil etmir.

## İki Daxil Olmaya Eyni İstifadəçini Bağlamaq

İdarəetmə proqramı əvvəl sənədləşdirməni həyata keçirir, hər iki daxil olmanın mövcud təşkilata aid olduğunu təsdiqləyir. Aşağıdakı nümunə əlaqənin açılmasından əvvəl Valkey daxil olmasını mövcud PostgreSQL daxil olmasına əlaqələndirir. Tam nümunə `examples/bind_user.rs`-də baxın.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- `None` ötürüldikdə, bağlanmamış daxil olma yeni istifadəçi nömrəsi alır. Mənbə daxil olması ötürüldikdə, mənbə artıq bağlanmış olmalıdır. Hər iki daxil olma üçün daxil olma icazəsi olmalıdır. Təkrar bağlanış ilkin nömrəni qaytarır; başqa istifadəçiyə yenidən bağlanma uğursuz olar.
- İdarəetmə bazasına təşkilat nömrəsini və `owner.get()`-ni ötürün. Rol nömrəsi yalnız mühərrik daxilində keçərdir; ad və ya nömrənin eyni olması eyni istifadəçiyə aid olduğunu sübut etmir. Köhnə daxil olma bağlanmamışdısa, yalnız önüymə qrupdan istifadə olunur.
- `TiKvOrgStore::bind_user` istifadəçi nömrəsini və istəyə bağlı təqdim zaman damqasını qaytarır. Yazma olduqda daxil olma keşinin təsirsiz edilməsi lazımdır. PostgreSQL hostu vasitəsilə `EngineCtx::bind_user` əməliyyatı zamanı qeydiyyatdan keçmiş daxil olma keşinə bildiriş göndərilir. Artıq daxil olmuş sessiya yeni kimliyi qəbul etmək üçün yenidən sənədləşdirmədən keçməlidir.
- İstifadəçi nömrəsi daxil olma qeydləri ilə birlikdə TiKV-da saxlanılır. İndiki mərhələdə bağlanış üçün Rust interfeysinə müraciət edilməlidir. Strategiya və istifadə `hivk` və ya `valkey-cli` vasitəsilə əlçatan olar.
