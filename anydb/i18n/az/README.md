<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/mobile.24.svg" width="100%" alt="AnyDB çoxprotokollu paylanmış verilənlər bazasını sınaqdan keçirmək üçün klikləyin" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB tamamilə Rust dilində yazılmış çoxprotokollu verilənlər bazasıdır; bəirləşdirilmiş açar-deyər saxlama interfeysi, tək nüvəli paylaşılmış bloksuz işləmə mühiti və yerli yüksək sıxlıqlı saxlama mühərriyi əsasında qurulub.

Çoxsaylı protokolları bəirləşdirilmiş saxlama mühərriyi, çox icarəçili və istifadə qeydiyyatı əsası üzərində inteqrasiya edir; fərqli mühərriklər üçün ayrı nümunələrin idarə edilməsi tələb olunmur. Tədricən miqyaslaşdırmanı və milyonlarla boş bağlantının qurudulub asılıya salınmasını dəstəkləyir.

Müstəqil əsas məlumat bazası kimi işləməkdən əlavə, AnyDB mövcud PostgreSQL (PG) və ya Valkey (Redis) əsas məlumat bazalarının kopyası kimi birbaşa quraşdırıla bilər; bu, uzaqdan ehtiyat nüsxələri, yalnız-oxu analitik yüklərin yönləndirilməsi və artımiqrasiya üçün istifadə olunur. MariaDB və Oracle üçün eyni qabiliyyətlər hələ yol xəritəsində qalır.

## Protokol dəstəyi

PostgreSQL və Valkey server tərəfində açıq halda aktivdir və Cargo xüsusiyyət bayraqları ilə ehtiyaca görə kəsilə bilər. MariaDB və Oracle standart xüsusiyyət qrupuna aid deyil, onları açıq şəkildə aktivləşdirmək lazımdır. Hər bir protokol müstəqil portda dinləyir və açar məkan prefiksi vasitəsilə özünə məxsus məlumat intervalını izolasiya edir, beləliklə eyni nümunə bir neçə iş sahəsini qarşılıqlı təzə etmədən idarə edə bilər.

- PostgreSQL (`pg`, açıq halda aktiv, standart port `5432`): PostgreSQL 19 protokolu və `pgoutput` əsasında qurulmuş ikiyönlu məntiqli replikasiya.
- Valkey (`valkey`, açıq halda aktiv, standart port `6379`): Valkey 9.2 protokolu (standart RESP2, `HELLO 3` vasitəsilə RESP3-ə yüksəldilir), Lua 5.1/funksiyalar (standart RESP2, `setresp(3)` ilə RESP3 aktivləşdirilir) və `PSYNC2`/AOF replikasiyası.
- MariaDB (`mariadb`, açıq halda qapalı, yol xəritəsində, standart port `3306`): MariaDB 13.2 protokolu və ikiyönlu Binlog replikasiyası.
- Oracle (`oracle`, açıq halda qapalı, yol xəritəsində, standart port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) əsasında qurulmuş semantika, TNS protokolu və məntiqli dəyişiklik axını.

Açıq mənbəli tətbiqlərin və idarəetmə alətlərinin əsas iş axınları ilə uyğunluğu əhatə edən sona qədər regresiya testləri; daha ətraflı məlumat üçün [compat](https://atomgit.com/anydb/compat) baxın.

## Kopyalar və uzaqdan ehtiyat nüsxələri

Hər protokolun yerli kopyalama axınlarını qəbul etməklə, AnyDB mövcud əsas məlumat bazasını və ya tətbiq kodunu dəyişdirmək tələb edilmədən kopya rejimində data sinxronizasiyası təmin edir:

- Ərazilərarası fəlakət bərpası nüsxəsi: məlumat mərkəzləri arası yuxarı axın əsas verilənlər bazasındakı dəyişikliklərə abunə olunur və onlar bəirləşdirilmiş açar-deyər saxlamaya davamlı şəkildə yazılır.
- Yalnız-oxu və hesabat yüklərinin yönləndirilməsi: Yalnız-oxu biznes sorğuları, statistik eksport və ehtiyat nüsxəsinin əldə edilməsi işlənir, bu da mənbə əsas bazanın yükünü azaldır.
- İki istiqamətli halqaların qarşısının alınması və mərhələli keçid: Əməliyyat mənbəyi identifikasiatorları vasitəsilə kopyalama halqalarının qarşısı alınır, miqrasiya dövründə dual yazma müqayisəsi və keçid tədrisatları dəstəklənir.

## Çox icarəçi və idarəetmə

- Təşkilat və verilənlər bazası izolasiyası: `u64` təşkilat identifikatoru və `u64` verilənlər bazası identifikatoru dəstəklənir. Boş təşkilat təxminən 1 KB meta məlumat sərf edir, müstəqil iş parçacığı və ya boş sahə ayırmır.
- Əlaqə planlaşdırması və vəziyyət suyunun cəlb edilməsi: [hio](https://crates.io/crates/hio) vasitəsilə hər nüvəyə bağlama və qürşadsız şəbəkə hadisə dövrü təmin olunur. Boş əlaqənin vəziyyəti sudan cəlb edilə və dayandırıla bilər, bu da yaddaş bəndini mütləvi səviyyədə saxlamağa kömək edir.
- Dörd səviyyəli timeout idarəetməsi: Təşkilat, məlumat bazası, istifadəçi və sessiya səviyyələrindən kiçik sıfır olmayan qiymət timeout yuxarı həddi kimi götürülür, bu da ləng sorğulara və uzun əməliyyatlara bərabər məhdudiyyət tətbiq edir.
- İstifadə ölçməsi və kəlifət paylanması: Təşkilat, məlumat bazası və istifadəçi üzrə oxuma-yazma, hesablama və saxlama istifadəsi real rejimdə statistikalanır, bu da çox təşkilatlı hesablama sistemi qurmağı asanlaşdırır.

## Super miqyaslı konteynerlər və Çin dilində söz bölünməsi

- Yüz milyonlarla konteyner saxlaması: Valkey (Redis) daxilindəki Hash, Set, ZSet, List, Stream və Bitmap konteynerləri versiya qeydli alt açarlara bölünərək açar-deyər saxlamasına yerləşdirilir. Böyük konteynerlər versiya dəyişdirmə ilə asinxron fon təmizləməsi vasitəsilə silinir, bloklayan növbələrin oyanması isə dəyişiklik axını və nüvələrarası bildirişmə ilə təhdiz olunur.
- Çin dilində söz bölünməsi və tam mətn axtarışı: SQL tam mətn axtarışı və Valkey Search ikisi də Çin dilində söz bölünməsi üçün [mcut](https://crates.io/crates/mcut)-dan, söz formasının normallaşdırılması və tərs indeks qurulması üçün isə [lexf](https://crates.io/crates/lexf)-dan istifadə edir.

## Yol xəritəsi: MariaDB və Oracle

Bu mərhələdə istifadəçiyə təqdim olunan əhatə PostgreSQL, Valkey və ümumi əsas komponentləri əhatə edir. MariaDB və Oracle protokolları, dialektləri, sistem görünüşləri, kopyalama və uyğunluq paketləri hələ də kod bazasında və regresiya test dərzələrində qorunur, lakin default sürümdə daxil edilmir:

- `app/srv` və `app/embed` üçün default Cargo xüsusiyyətləri yalnız `pg`, `valkey`, `builtin_all` və `pg_abi` əhatə edir; MariaDB və ya Oracle üçün inşaa `mariadb` və ya `oracle` xüsusiyyətini açıq şəkildə aktivləşdirməyi tələb edir.
- Konteyner və yerli inkişaf konfiqurasiyaları default olaraq `mariadb.enabled` və `oracle.enabled`-i `false` qoyur; ixtisaslaşdırılmış inteqrasiya konfiqurasiyaları onları yenidən aktivləşdirə bilər.
- Əlaqəli tapşırıq kartları `issue/next/` qovagında yerləşir və uyğunluq paketi, idarəetmə, kopyalama, ekosistem tətbiqləri və performans kimi kateqoriyalara görə qruplaşdırılır. Hazırda əsas xətt onlar üçün paralel inkişaf kanalını təyin etməyib.
- `./test.sh` və `./sh/clippy.sh` hələ də `--all-features` istifadə edir, buna görə iki mühərrik üçün mövcud testlər regresiya test dərzəsi kimi, indiki qəbul hədəfi kimi deyil, qalır.

Onları yenidən aktivləşdirmək istəyərsəniz, əvvəlcə PostgreSQL, Valkey və ümumi əsas komponentlərin P0/P1 yığılmış tapşırıqlarını tamamlayın, ən azı bir təkrarlana bilən real tətbiq qəbul yolunu təqdim edin və onların ümumi icraçı və protokol yollarını yenidən istismar etməyəcəyini təsdiqləyin.

## Modul strukturu

- `core/`: protokoldan asılı olmayan fundamental tiplər, arifmetik kodlaşdırma, tord seriyalaşdırması, tam mətn fundamental quruluşları və vektoralı ifadə hesablanması.
- `net/`: protokollar arası ortaq şəbəkə primitivləri və dinləyici quruluşu.
- `kv/`: bəirləşdirilmiş saxlama interfeysi (`spi`), kompakt formatlar, yerli LSM mühərriyi, MVCC tranzaksiyaları, ştaq marşrutlaşdırması, RPC və asinxron sıxışdırma.
- `engine/`: kataloq meta məlumatları, AutoID, indekslər, tranzaksiya saxlaması, onlayn DDL, bölmələmə, tam mətn axtarışı, təşkilat kataloqu, istifadə qeydiyyatı və dəyişiklik qeydi.
- `sql/`: SQL dialektləri, orta təmsil, plan optimallaşdırması, icraçı, virtual maşın və tetikləyicilər.
- `db/pg/`: PostgreSQL protokolu, təhlil, əlaqələndirmə, şəbəkə giriş nöqtəsi, mühərrik, sistem baxışları və məntiqli replikasiya.
- `db/valkey/`: Valkey protokolu, saxlama, server, replikasiya, növbələr, Lua, JSON və axtarış.
- `db/mariadb/`, `db/oracle/`: yol xəritəsindəki MariaDB və Oracle protokolları və həyata keçirilməsi.
- `plugin/`: daxili genişlənmə emulləri və PG C ABI uyğunlaşdırıcı.
- `app/`: daxili işləmə mühiti, xidmət daemon prosesi, idarəetmə interfeysi və komand sətiri alətləri.
- `dev/`: test surətləri və inkişaf köməkçisi işləmə mühiti.
- `tests/`: əsas uyğunluq qiymətləndirməsi və son-sona yoxlama test halları.

## Konteynerlərlə sürətli başlanğıc

Müstəqil [AnyDB konteyner quraşdırma ambarını](https://github.com/anydb-run/docker) klonlamaqla yerli tək qovşaq və ya daxili konsol içərin dərişmə mühitini bir kliklə başlata bilərsiniz:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal tək qovşaq xidməti (davamlı məlumatlar ./data/anydb-ə bağlanır)
./up.js

# Və ya şifrəsiz pgAdmin 4, phpMyAdmin və DbGate konsolları olan yerli dərişmə mühitini bir kliklə başlatmaq
./dev.js
```

Çin materikindəki şəbəkələr üçün AtomGit ünvanı `https://atomgit.com/anydb/docker.git` istifadə edilə bilər; konfiqurasiya seçimləri və parametrlər haqqında əlavə məlumat üçün [docker](https://atomgit.com/anydb/docker) sənədinə baxın.

## Qurulma və icra

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testləri işlətmək

Repozitoriyun kök qovluğunda `./test.sh` komandasını işlədərək bütün funksiyaları aktivləşdirin, adi testləri yerinə yetirin və uğursuz olanları ümumiləşdirin. İnkişaf zamanı `-p` ilə paketləri, `--test` ilə isə test qruplarını seçərək əlaqəsiz testlərin kompilyasiyasından qaçının. Sonda müəyyən test hallarının ad fragmentini ə

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey icazə, əmr, şəbəkə, boru xətti və yaddaş istifadə halları müvafiq olaraq `access`, `command`, `network`, `pipeline` və `storage` qovluqlarında yerləşir. Yeni istifadə hallarını uyğun qovluğa əlavə edin və `main.rs`-də modulu qeydiyyata alın. Müstəqil qlobal ayırıcı tələb edən testlər ayrıca kompilyasiya olunmalıdır.

İdarəetmə interfeysi müstəqil iş sahəsinə malikdir. Yerli icazələri və istifadənin oxunub-yazılmasını yoxlamaq üçün `./app/admin/test.sh` komandasını işlədin. `--all` parametrisi əlavə edildikdə real verilənlər bazasının açılması, hesablama qrupu və ölçmə prosesləri eyni anda yoxlana bilər; bunun üçün əvvəlcə `anydbd` qurulmalıdır.

### Konfiqurasiya

Konfiqurasiya faylı [NestedText](https://nestedtext.org/) formatından istifadə edir və [serde_nt](https://crates.io/crates/serde_nt) tərəfindən emal olunur:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: bütün mühərriklər tərəfindən ortaq istifadə olunan açar məkan prefiksi.
- `node_id`: qlobal bənzərsiz qovşaq nömrəsi.
- `auto_create_keyspace`: açar məkan mövcud deyilsə, avtomat olaraq yaradılıb-yaratılmaması.
- `worker_core_cnt`: İş nüvələrinin sayı. Sistem CDC və GC üçün avtomatik olaraq əlavə bir infrastruktur nüvəsi ayırır.
- `admin_listen`: İdarəetmə interfeysi və monitorinq göstəriciləri üçün dinləmə ünvanı.
- `default_org_timeout`: Yeni yaradılan təşkilatlar üçün defolt gözləmə müddəti şablonu, vahidi millisekunddur (`0` məhdudiyyətsiz deməkdir).
- `tls_mode`: Ötürmə təhlükəsizliyi rejimi; `disabled`, `allow` və `require` dəyərlərini dəstəkləyir. Son ikisi üçün `tls_cert` və `tls_key` parametrlərinin hər ikisi eyni zamanda konfiqurasiya edilməlidir.
- `pg`, `mariadb`, `oracle`, `valkey`: Hər mühərrik üçün müstəqil konfiqurasiya bölmələri; `enabled` dinləmənin açılıb-başlanmasını, `plain_listen` isə şifrələnməmiş dinləmə ünvanını konfiqurasiya edir.
- `valkey.inline_value_max_byte`: Dəyərin satır daxilində saxlanılması üçün maksimum ölçü; bu hədd aşarıqda dəyər parçalara bölünərək yadda saxlanılır.

## Əvvəlcədən kompilyasiya edilmiş buraxılışlar və platformalararası quruluş

`pg-v*` etiketinin hər göndərilməsində iş axını Linux konteynerində Linux, macOS və Windows (MSVC) üçün altı hədəf üzrə buraxılış paketlərini (`anydb.pg-<os>-<arch>.tar.zst` və `SHA256SUMS.txt`) eyni anda qurur və GitHub Releases-ə yerləşdirir.

Yerli sınaq quruluşu, yoxlama və bir kliklə buraxılış prosesi:

```bash
# Yerli Docker vasitəsilə bütün hədəflər üçün çarpaz kompilyasiya və yoxlama (varsayılan olaraq ci/env/local.env görüntü mənbəyindən istifadə olunur)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Bir kliklə buraxılışa baxış və ya onu icra etmə (VERSION-ı yeniləyin, commit edin, etiket qoyun və SSH vasitəsilə GitHub-a göndərin)
./dist.js --dry-run
./dist.js
```

Qatlı mühit dəyişənləri (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), müəyyən edilmiş vaxtda görüntülərin yenilənməsi və iş axını skriptlərinin izahı üçün [Platformalararası buraxılış və davamlı inteqrasiya](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) sənədinə baxın.

Performans stres testləri və müqayisə nəticələri haqqında [bench](https://atomgit.com/anydb/bench) bölməsinə baxın.
