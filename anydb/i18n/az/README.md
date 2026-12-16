# AnyDB

AnyDB Rust dilində tamamilə yazılmış dağılmış, çoxprotokollu data bazasıdır. [TiKV](https://github.com/tikv/tikv) açar-dəyər saxlama sistemi və hər nüvə üçün qıfalsız planlaşdırma üzərində qurulmuşdur. Hazırda əsas xətt kimi PostgreSQL (PG) və Valkey (Redis) təqdim olunur, eyni zamanda ortaq təşkilat, kataloq, tranzaksiya, indeks və zibil toplayıcı əsasları daimi olaraq möhkəmləndirilir. MariaDB (MySQL) və Oracle (IvorySQL) üçün həyata keçirilmələr və testlər saxlanılır, lakin suslu rejimdə qadağan olunur və yol xəritəsinə köçürülür.

Çoxsayda protokolu tək dağılmış saxlama, çox icarədarlıq və ölçmə əsasında birləşdirərək fərqli mühərlər üçün ayrı klasterlərin idarə edilməsi zərurətini aradan qaldırır. Eyni zamanda on milyonlar miqyasına qədər hamar üfüqi miqyaslaşdırmağa dəstək göstərir və milyonlarla işləməyən bağlantıya ev sahibliyi edə bilir.

Ana data bazası kimi müstəqil işləməklə yanaşı, AnyDB mövcud PostgreSQL (PG) və ya Valkey (Redis) ana data bazasının replikasi kimi birbaşa qoşula bilər; bununla yanaşı sayt-xarici ehtiyat nüsxəsi, yalnız oxu analitikasının yüklənməsi və artırma miqrasiyası üçün də istifadə edilə bilər. MariaDB və Oracle üçün eyni qabiliyyətlər yol xəritəsində qalır.

## Protokol Dəstəyi

PostgreSQL və Valkey serverdə suslu rejimdə aktivdir və Cargo xüsusiyyət işarələri vasitəsilə seçməklə kəsə bilən xarakter daşıyır. MariaDB və Oracle suslu xüsusiyyət dəstinin hissəsi deyil və açıq şəkildə aktivləşdirmə tələb edir. Hər protokol ayrıca portda dinləyir və konfiqurasiya oluna bilən prefiks istifadə edərək öz Keyspace-ini izolyasiya edir, beləliklə tək TiKV klasteri müdaxiləsiz bir neçə AnyDB nümunəsinə ev sahibliyi edə bilər.

| Protokol | Suslu Port | Xüsusiyyət İşarəsi | Suslu Vəziyyət | Uyğunluq və Replikasiya Dairəsi |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktiv | `pgoutput` vasitəsilə PostgreSQL 19 protokolu və ikiistiqamətli məntiqi replikasiya |
| Valkey(Redis) | `6379` | `valkey` | Aktiv | Valkey 9.2 protokolu (suslu rejimdə RESP2, `HELLO 3` vasitəsilə RESP3-ə yüksəldmə), Lua 5.1/Funksiya (suslu rejimdə RESP2, `setresp(3)` vasitəsilə RESP3 aktivləşdirilmiş) və `PSYNC2`/AOF replikasiya |
| MariaDB(MySQL) | `3306` | `mariadb` | Qadağan, yol xəritəsi | MariaDB 11.8 protokolu və ikiistiqamətli Binlog replikasiya |
| Oracle(IvorySQL) | `1521` | `oracle` | Qadağan, yol xəritəsi | [IvorySQL](https://github.com/IvorySQL/IvorySQL) əsaslı semantik, TNS protokolu və məntiqi dəyişiklik axınları |

Açıq mənbə tətbiqləri və idarəetmə alətləri ilə əsas emal xətti uyğunluğunu əhatə edən başdan-başa regresiya testləri [compat](https://atomgit.com/anydb/compat)da mövcuddur.

## Replikalar və Sayt-Xarici Ehtiyat Nüsxəsi

Hər bir protokolun yerli replikasiya axınını daxil etməklə AnyDB mövcud əsas verilənlər bazalarını və ya tətbiq kodunu dəyişdirmədən replika kimi məlumatları sinxronlaşdıra bilər:

- Uzaq məkan fəlakət bərpası üçün ehtiyat nüsxələmə: məlumat mərkəzləri arasında yerləşən yuxarı axındakı əsas sistemdən dəyişikliklərə abunə olun və onları eyni TiKV klasterində mərkəzləşdirilmiş şəkildə saxlayın.
- Yalnız oxu və hesabat yükünün daşınması: yalnız oxu biznes sorğularını, statistik ixracları və ehtiyat nüsxələrin çəkilməsini idarə edərək mənbə əsas sistemin yükünü azaldın.
- İki istiqamətli dövrənin qarşısının alınması və mərhələli keçid: replikasiya dövrələrini qarşılamaq üçün əməliyyat mənşə identifikatorlarından istifadə edin; köçürmə zamanı ikili yazma müqayisələri və keçid sınaqlarını dəstəkləyin.

## Çoxtərəflilik və idarəetmə

- Təşkilat və verilənlər bazası təcridi: `u64` təşkilat identifikatorlarını və `u64` verilənlər bazası identifikatorlarını dəstəkləyir. Fəal olmayan təşkilat yalnız təxminən 1 KB metadata sərf edir və ona xüsusi treblər və ya boş Regionlar ayrılmır.
- Əlaqə planlaşdırması və susuzlaşdırma: [hio](https://crates.io/crates/hio) istifadə edərək nüvə başına sabitləmə və kilidsiz şəbəkə hadisə dövrələri həyata keçirir. Fəal olmayan əlaqə vəziyyəti susuzlaşdırılıb saxlanıla bilər ki, yaddaşın minimal səviyyəsi nəzarətdə saxlansın.
- Dörd səviyyəli vaxt aşımı idarəetməsi: təşkilat, verilənlər bazası, istifadəçi və sessiya səviyyələrindəki ən kiçik sıfırdan fərqli qiymət vaxt aşımı həddi kimi istifadə olunur; bu, yavaş sorğular və uzunmüddətli əməliyyatlar üçün vahid məhdudiyyətlər təmin edir.
- İstifadə ölçməsi və xərc bölgüsü: təşkilat, verilənlər bazası və istifadəçi üzrə oxu və yazma, hesablama və yaddaş istifadəsinə dair real vaxt statistikasını təqdim edir; bu, çoxtərəfli təşkilatlar üçün ödəniş sisteminin qurulmasını asanlaşdırır.

## Kütləvi miqyaslı konteynerlər və Çin sözlərinin ayrılması

- Yüzlərlə milyon konteyner üçün yaddaş: Valkey-dəki (Redis) Hash, Set, ZSet, List, Stream və Bitmap konteynerləri versiyalı alt açarlara bölünür və TiKV-də saxlanılır. Böyük konteynerlər versiya dəyişikliyi və asinxron fon təmizləməsi vasitəsilə silinir; bloklanma növbələri üçün oyanmalar isə dəyişiklik axınları və nüvələrarası bildirişlər vasitəsilə idarə olunur.
- Çin sözlərinin ayrılması və tam mətn axtarışı: SQL tam mətn axtarışı və Valkey Search hər ikisi Çin sözlərinin ayrılması üçün [mcut](https://crates.io/crates/mcut), söz formalarının normallaşdırılması üçün isə [lexf](https://crates.io/crates/lexf) istifadə edərək tərs indekslər yaradır.

## Yol xəritəsi: MariaDB və Oracle

İstifadəçi tərəfindən görünən təhvilat mühiti bu mərhələdə PostgreSQL, Valkey və ortaq təməldən ibarətdir. MariaDB və Oracle protokol, dialekt, sistem görünüşü, replikasiya və uyğunluq paketləri repozitoriyada və regressiya qapısında qalır, lakin standart yayımın bir hissəsi deyil:

- `app/srv` və `app/embed`-in standart Cargo xüsusiyyətləri yalnız `pg`, `valkey`, `builtin_all` və `pg_abi`-ni ehtiva edir; MariaDB və ya Oracle qurmaq üçün açıq şəkildə `mariadb` və ya `oracle` xüsusiyyəti tələb olunur.
- Konteyner və lokal inkişaf konfiqurasiyaları `mariadb.enabled` və `oracle.enabled` parametrlərini standart olaraq `false` qoyur; məqsədli inteqrasiya konfiqurasiyaları onları yenidən aktivləşdirə bilər.
- Onların tapşırıq kartları `issue/next/` altındadır və uyğunluq paketi, idarəetmə, replikasiya, ekosistem tətbiqləri və performans üzrə qruplaşdırılıb. Hazırkı əsas xətt onlar üçün paralel yollar təyin etmir.
- `./test.sh` və `./sh/clippy.sh` `--all-features` seçimindən istifadə etməyə davam edir, buna görə hər iki mühərrik üçün mövcud testlər hazırkı qəbul hədəfi deyil, regressiya qapısı olaraq qalır.

Onları yenidən aktivləşdirmək üçün PostgreSQL, Valkey və ortaq təməlin P0/P1 geri qalan işlərinin tamamlanması, ən azı bir təkrarlanabilən real tətbiq qəbul yolunun təmin edilməsi və onların ortaq icraçı və ya protokol yollarını yenidən əhatə etmədiyinin təsdiqlənməsi tələb olunur.

## Modul strukturu

| Direktori | Məsuliyyətlər |
| --- | --- |
| `core/` | Protokol-bağmsız tiplər, riyazi kodlaşdırma, tuple serializasiyası və vektorlaşdırılmış ifadə qiymətləndirməsi |
| `codec/` | Binary kodlaşdırma və kod generasiyası alətləri |
| `kv/` | TiKV gRPC nəqliyyat qatı, axın nəzarəti, Keyspace idarəetmə mexanizmləri və tranzaksiya koordinasiyası |
| `engine/` | Katalog metadatası, AutoID, indekslər, tranzaksiyalı saxlama, onlayn DDL, bölmələndirmə və tam mətn axtarışı |
| `pg/` | PostgreSQL simli protokolu, şəbəkə girişi, SPI, məntiqli replikasiya və server |
| `sql/` | SQL parslanması, optimallaşdırıcı, icra planı generasiyası, sistem görünüşləri, prosedural dillər və tetikləyicilər |
| `plugin/` | Daxili genişləndirmə plaginləri və PG C ABI uyğunluq adapterləri |
| `app/` | Daxili işləmə mühiti, xidmət demonu və komanda sətri alətləri |
| `tests/` | Əsas uyğunluq qiymətləndirmələri və son-dan-sona yoxlama test halları |

## Konteynerlərlə sürətli start

Müstəqil [AnyDB konteyner yerləşdirmə repozitoriyasını](https://github.com/anydb-run/docker) kopyalayaraq demo klasteri və ya daxili konsolu olan lokal inkişaf mühitini bir kliklə quraşdırın:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal əsas klaster (məlumatların saxlanması ./data/pd və ./data/tikv yollarında quraşdırılıb)
./up.js

# Və ya şifrəsiz pgAdmin 4 və phpMyAdmin konsolu ilə bir klikli lokal inkişaf mühitini işə salın
./dev.js
```

Çin materikindəki şəbəkələr üçün AtomGit URL-si `https://atomgit.com/anydb/docker.git` istifadə edə bilərsiniz; konfiqurasiya seçimləri və parametrlər haqqında daha çox məlumat üçün [docker](https://atomgit.com/anydb/docker) səhifəsinə baxın.

## Quraşdırma və işə salma

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiqurasiya faylları [NestedText](https://nestedtext.org/) formatından istifadə edir və [serde_nt](https://crates.io/crates/serde_nt) tərəfindən işlənir:

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace adı.
- `auto_create_keyspace`: Keyspace yoxdursa, PD vasitəsilə avtomatik yaradılıb-yaradılmayacağı.
- `worker_core_cnt`: işçi nüvələrinin sayı. CDC və GC üçün bir əlavə infrastruktur nüvəsi avtomatik olaraq ayrılır.
- `plain_listen`: açıq xidmətlər üçün dinləmə ünvanı.
- `admin_listen`: idarəetmə interfeysi və monitorinq metrikaları üçün dinləmə ünvanı.
- `default_org_timeout`: yeni yaradılan orqanizasiyalar üçün standart gecikmə şablonu, millisaniyələ (`0` məhdudiyyət yoxdur).
- `tls_mode`: nəqliyyat təhlükəsizliyi rejimi; `disabled`, `allow` və `require` dəstəklənir.
- `tikv.pd_endpoint_li`: PD düyün ünvanlarının vergüllə ayrılmış siyahısı.

Performans stres testləri və müqayisəli nəticələr üçün [bench](https://atomgit.com/anydb/bench) səhifəsinə baxın.
