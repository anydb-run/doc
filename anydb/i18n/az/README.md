<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/az/mobile.24.svg" width="100%" alt="AnyDB çoxprotokollu paylanmış verilənlər bazasını sınaqdan keçirmək üçün klik edin" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB Rust dilində tamamilə yazılmış paylaşımlı çox protokollu məlumat bazasıdır. O, [TiKV](https://github.com/tikv/tikv) açarlarına əsaslanır

Bir neçə protokolun bərabər paylaşımlı saxlama, çox icarədar və istifadə qiymətləndirməsi infrastrukturuna inteqrasiyasını təmin edir, fərqli mühərriklər üçün ayrı klasterlərin saxlanmasını tələb etmir. Təmiz üfüqi miqyaslanmanı dəstəkləyir, on milyonlarla miqyasına qədər genişlənə bilər və milyonlarla boş əlaqəni ələ ala bilər.

Müstəqil əsas məlumat bazası kimi işləməkdən əlavə, AnyDB mövcud PostgreSQL (PG) və ya Valkey (Redis) əsas məlumat bazalarının kopyası kimi birbaşa quraşdırıla bilər; bu, uzaqdan ehtiyat nüsxələri, yalnız-oxu analitik yüklərin yönləndirilməsi və artımiqrasiya üçün istifadə olunur. MariaDB və Oracle üçün eyni qabiliyyətlər hələ yol xəritəsində qalır.

## Protokol dəstəyi

PostgreSQL və Valkey server tərəfində açıq olur, Cargo xüsusiyyət işarələri vasitəsilə ehtiyaca görə kəsilə bilər. MariaDB və Oracle default xüsusiyyət toplusuna aid deyil, açıq şəkildə aktivləşdirilməlidir. Hər protokol müstəqil port dinləyir və konfiqurasiya oluna bilən prefiks vasitəsilə özünə məxsus açar fəzasını təcrid edir, bu isə tək TiKV klasterinin bir neçə AnyDB instansını bir-birinə mane olmadan idarə etməsinə imkan verir.

\| Protokol \| Default port \| Xüsusiyyət işarəsi \| Default vəziyyət \| Uyğunluq və kopyalama əhatəsi \|
| --- | --- | --- | --- | --- |
\| PostgreSQL(PG) \| `5432` \| `pg` \| Aktivləşdirilib \| PostgreSQL 19 protokolü və `pgoutput` əsaslı iki istiqamətli məntiqli kopyalama \|
\| Valkey(Redis) \| `6379` \| `valkey` \| Aktivləşdirilib \| Valkey 9.2 protokolü (default RESP2, `HELLO 3` vasitəsilə RESP3-ə yüksəldilir), Lua 5.1/funksiyalar (default RESP2, `setresp(3)` vasitəsilə RESP3 aktivləşdirilir) və `PSYNC2`/AOF kopyalama \|
\| MariaDB(MySQL) \| `3306` \| `mariadb` \| Deaktiv, yol xəritəsi \| MariaDB 13.2 protokolü və iki istiqamətli Binlog kopyalama \|
\| Oracle(IvorySQL) \| `1521` \| `oracle` \| Deaktiv, yol xəritəsi \| [IvorySQL](https://github.com/IvorySQL/IvorySQL) əsaslı semantika, TNS protokolü və məntiqli dəyişiklik axını \|

Açıq mənbəli tətbiqlərin və idarəetmə alətlərinin əsas iş axınları ilə uyğunluğu əhatə edən sona qədər regresiya testləri; daha ətraflı məlumat üçün [compat](https://atomgit.com/anydb/compat) baxın.

## Kopyalar və uzaqdan ehtiyat nüsxələri

Hər protokolun yerli kopyalama axınlarını qəbul etməklə, AnyDB mövcud əsas məlumat bazasını və ya tətbiq kodunu dəyişdirmək tələb edilmədən kopya rejimində data sinxronizasiyası təmin edir:

- Uzaqdan fasiləsiz ehtiyat nüsxəsi: Data mərkəzləri üzərindən yuxarı axan əsas bazanın dəyişikliklərinə abunə olunur və onlar eyni TiKV klasterində mərkəzləşdirilmiş şəkildə saxlanılır.
- Yalnız-oxu və hesabat yüklərinin yönləndirilməsi: Yalnız-oxu biznes sorğuları, statistik eksport və ehtiyat nüsxəsinin əldə edilməsi işlənir, bu da mənbə əsas bazanın yükünü azaldır.
- İki istiqamətli halqaların qarşısının alınması və mərhələli keçid: Əməliyyat mənbəyi identifikasiatorları vasitəsilə kopyalama halqalarının qarşısı alınır, miqrasiya dövründə dual yazma müqayisəsi və keçid tədrisatları dəstəklənir.

## Çox icarəçi və idarəetmə

- Təşkilat və məlumat bazasının təcridi: `u64` təşkilat identifikasiatorları və `u64` məlumat bazası identifikasiatorları dəstəklənir. Boş təşkilat təxminən 1 KB metadata istismar edir, ixtisaslaşdırılmış thread və ya boş Region ayrılmır.
- Əlaqə planlaşdırması və vəziyyət suyunun cəlb edilməsi: [hio](https://crates.io/crates/hio) vasitəsilə hər nüvəyə bağlama və qürşadsız şəbəkə hadisə dövrü təmin olunur. Boş əlaqənin vəziyyəti sudan cəlb edilə və dayandırıla bilər, bu da yaddaş bəndini mütləvi səviyyədə saxlamağa kömək edir.
- Dörd səviyyəli timeout idarəetməsi: Təşkilat, məlumat bazası, istifadəçi və sessiya səviyyələrindən kiçik sıfır olmayan qiymət timeout yuxarı həddi kimi götürülür, bu da ləng sorğulara və uzun əməliyyatlara bərabər məhdudiyyət tətbiq edir.
- İstifadə ölçməsi və kəlifət paylanması: Təşkilat, məlumat bazası və istifadəçi üzrə oxuma-yazma, hesablama və saxlama istifadəsi real rejimdə statistikalanır, bu da çox təşkilatlı hesablama sistemi qurmağı asanlaşdırır.

## Super miqyaslı konteynerlər və Çin dilində söz bölünməsi

- Yüz milyonlarla konteyner saxlanması: Valkey (Redis) daxilində Hash, Set, ZSet, List, Stream və Bitmap konteynerləri versiyalı alt açarlara bölünərək TiKV-ya saxlanılır. Böyük konteynerlər versiya dəyişməsi ilə birgə asinxron fon təmizləməsi vasitəsilə silinir, bloklayan növbələr isə dəyişiklik axını və nüvələr arası bildirişlərlə oyandırılır.
- Çin dilində söz bölünməsi və tam mətn axtarışı: SQL tam mətn axtarışı və Valkey Search ikisi də Çin dilində söz bölünməsi üçün [mcut](https://crates.io/crates/mcut)-dan, söz formasının normallaşdırılması və tərs indeks qurulması üçün isə [lexf](https://crates.io/crates/lexf)-dan istifadə edir.

## Yol xəritəsi: MariaDB və Oracle

Bu mərhələdə istifadəçiyə təqdim olunan əhatə PostgreSQL, Valkey və ümumi əsas komponentləri əhatə edir. MariaDB və Oracle protokolları, dialektləri, sistem görünüşləri, kopyalama və uyğunluq paketləri hələ də kod bazasında və regresiya test dərzələrində qorunur, lakin default sürümdə daxil edilmir:

- `app/srv` və `app/embed` üçün default Cargo xüsusiyyətləri yalnız `pg`, `valkey`, `builtin_all` və `pg_abi` əhatə edir; MariaDB və ya Oracle üçün inşaa `mariadb` və ya `oracle` xüsusiyyətini açıq şəkildə aktivləşdirməyi tələb edir.
- Konteyner və yerli inkişaf konfiqurasiyaları default olaraq `mariadb.enabled` və `oracle.enabled`-i `false` qoyur; ixtisaslaşdırılmış inteqrasiya konfiqurasiyaları onları yenidən aktivləşdirə bilər.
- Əlaqəli tapşırıq kartları `issue/next/` qovagında yerləşir və uyğunluq paketi, idarəetmə, kopyalama, ekosistem tətbiqləri və performans kimi kateqoriyalara görə qruplaşdırılır. Hazırda əsas xətt onlar üçün paralel inkişaf kanalını təyin etməyib.
- `./test.sh` və `./sh/clippy.sh` hələ də `--all-features` istifadə edir, buna görə iki mühərrik üçün mövcud testlər regresiya test dərzəsi kimi, indiki qəbul hədəfi kimi deyil, qalır.

Onları yenidən aktivləşdirmək istəyərsəniz, əvvəlcə PostgreSQL, Valkey və ümumi əsas komponentlərin P0/P1 yığılmış tapşırıqlarını tamamlayın, ən azı bir təkrarlana bilən real tətbiq qəbul yolunu təqdim edin və onların ümumi icraçı və protokol yollarını yenidən istismar etməyəcəyini təsdiqləyin.

## Modul strukturu

| Qovluq | Məsuliyyət |
| --- | --- |
\| `core/` \| Protokolbağımsız tiplər, çərçivə kodlaşdırma-dekodlaşdırma, aritmetik kodlaşdırma, tuple seriyalaşdırma, tam mətn əsas strukturları və vektorlaşdırılmış ifadə qiymətləndirməsi \|
\| `net/` \| Çox protokollu ümumi şəbəkə primitivləri və dinləyici quruluşu \|
\| `kv/` \| TiKV gRPC ötürmə qatı, coprocessor, axın idarəetmə, Keyspace əməli və əməliyyat koordinasiya \|
\| `engine/` \| Katalog metadata, AutoID, indekslər, əməliyyat saxlama, onlayn DDL, bölmələr, tam mətn axtarışı, təşkilat kataloqu, istifadə ölçməsi və dəyişiklik tutma \|
| `sql/` | SQL dialektləri, aralıq təmsil, plan optimallaşdırması, icraçı, virtual maşın və tetikleyicilər |
| `db/pg/` | PostgreSQL protokolu, ayrışdırma, bağlama, şəbəkə girişi, mühərrik, sistem görünüşləri və məntiqi replikasiya |
| `db/valkey/` | Valkey protokolu, yaddaş, server, replikasiya, növbələr, Lua, JSON və axtarış |
| `db/mariadb/`, `db/oracle/` | Yol xəritəsindəki MariaDB və Oracle protokolları ilə tətbiqlər |
| `plugin/` | Daxili genişləndirmə plaginləri və PG C ABI ilə uyğun adapterlər |
| `app/` | Inteqrasiya olunmuş işlətmə mühiti, xidmət demonları, idarəetmə interfeysləri və komanda sətiri alətləri |
| `dev/` | Test stubları və inkişaf üçün köməkçi işlətmə mühiti |
| `tests/` | Əsas uyğunluq qiymətləndirməsi və ucdan-uca yoxlama test halları |

## Konteynerlərlə sürətli başlanğıc

[AnyDB konteyner yerləşdirmə repozitoriyasını](https://github.com/anydb-run/docker) klonlayaraq nümayiş klasterini və ya daxili idarəetmə konsolu olan lokal inkişaf mühitini bir kliklə işə sala bilərsiniz:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal əsas klaster (məlumatlar ./data/pd və ./data/tikv yollarına kalıcı şəkildə bağlanır)
./up.js

# Və ya bir kliklik lokal inkişaf mühitini işə salın; bu mühit şifrəsiz pgAdmin 4 və phpMyAdmin konsollarını əhatə edir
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Bütün mühərriklər üçün ortaq API v2 açar fəzası prefiksi.
- `node_id`: Qlobal olaraq unikal hesablama düyünü nömrəsi.
- `auto_create_keyspace`: Açar fəzası mövcud deyilsə, PD vasitəsilə avtomatik yaradılıb-yaradılmayacağı.
- `worker_core_cnt`: İş nüvələrinin sayı. Sistem CDC və GC üçün avtomatik olaraq əlavə bir infrastruktur nüvəsi ayırır.
- `admin_listen`: İdarəetmə interfeysi və monitorinq göstəriciləri üçün dinləmə ünvanı.
- `default_org_timeout`: Yeni yaradılan təşkilatlar üçün defolt gözləmə müddəti şablonu, vahidi millisekunddur (`0` məhdudiyyətsiz deməkdir).
- `tls_mode`: Ötürmə təhlükəsizliyi rejimi; `disabled`, `allow` və `require` dəyərlərini dəstəkləyir. Son ikisi üçün `tls_cert` və `tls_key` parametrlərinin hər ikisi eyni zamanda konfiqurasiya edilməlidir.
- `pg`, `mariadb`, `oracle`, `valkey`: Hər mühərrik üçün müstəqil konfiqurasiya bölmələri; `enabled` dinləmənin açılıb-başlanmasını, `plain_listen` isə şifrələnməmiş dinləmə ünvanını konfiqurasiya edir.
- `valkey.inline_value_max_byte`: Dəyərin satır daxilində saxlanılması üçün maksimum ölçü; bu hədd aşarıqda dəyər parçalara bölünərək yadda saxlanılır.
- `tikv.pd_endpoint_li`: PD düyün ünvanlarının vergüllə ayrılmış siyahısı.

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
