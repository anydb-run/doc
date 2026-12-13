# AnyDB

AnyDB tamamilə Rust dilində yazılmış, [TiKV](https://github.com/tikv/tikv) açar-deyər saxlama sistemi və hər çekirək üçün qıfalsız təşkilatlandırma əsasında qurulmuş paylaşımlı çoxprotokollu data bazasıdır; PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) və Valkey(Redis) protokollarını təbii şəkildə dəstəkləyir.

Bir çox protokol eyni paylaşımlı saxlama, çox icarəçi və ölçmə platformasına birləşdirilərək fərqli mühitlər üçün ayrı-ayrı klasterlərin idarə edilməsindən qaçınılır; həmçinin on milyonluq miqadək hamar üfüqi genişlənmə və milyonlarla boş bağlantının idarə edilməsi dəstəklənir.

Müstəqil əsas data bazası kimi işləməklə yanaşı, AnyDB mövcud PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) əsas data bazalarının təkrar qəbulçusu (replica) kimi birbaşa qoşulmağı da dəstəkləyir; bu, uzaq yer ehtiyat nüsxəsi, yalnız oxuma analitik paylanması və tədrici miqrasiya üçün nəzərdə tutulub.

## Protokol dəstəyi

Server tərəfində bütün protokollar standart surətdə aktivdir, Cargo xüsusiyyət siçanəkləri vasitəsilə ehtiyaca görə kəsmək olar; hər protokol müstəqil porta dinləyir və konfiqurasiya olunan prefiks vasitəsilə hər birinin Keyspace ayırd olunur, beləliklə tək TiKV klasteri bir-birini pozmayan bir neçə AnyDB nümunəsini daşıya bilir.

| Protokol | Standart port | Xüsusiyyət siçanəkləri | Uyum və təkrar qəbul diapazonu |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokol və `pgoutput` iki istiqamətli məntiqi təkrar qəbul |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokol və Binlog iki istiqamətli təkrar qəbul |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantikasına əsasən, TNS protokol və məntiqi dəyişiklik axını |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokol (standart RESP2, `HELLO 3` ilə RESP3-ə yüksəldilmə dəstəyi), Lua 5.1/Function (standart RESP2, `setresp(3)` ilə RESP3 aktivləşdirilməsi) və `PSYNC2`/AOF təkrar qəbul |

Əsas axın uyğunluğu, açıq mənbəli tətbiqlər və idarəetmə alətləri üçün sona qədər regression testləri [compat](https://atomgit.com/anydb/compat) mövcuddur.

## Təkrar qəbulçu və uzaq yer ehtiyat nüsxəsi

Hər protokolun təbii təkrar qəbol axınından istifadə edərək, AnyDB mövcud iş əsas data bazası və tətbiq kodunu dəyişmədən təkrar qəbulçu kimi data sinxronizasiyası edə bilər:

- Uzaq yer fasiləsizlik ehtiyat nüsxəsi: Server otaqları arasında yuxarı mənbə əsas data bazasının dəyişikliklərinə abunə olunur və eyni TiKV klasterinə mərkəzləşdirilmiş şəkildə saxlanılır.
- Yalnız oxuma və hesabat paylanması: İş yalnız oxuma sorğuları, statistik ixrac və ehtiyat nüsxəsinin əldə edilməsini götürərək mənbə əsas data bazasına düşən yükü azaldır.
- İki istiqamətli dövrə qarşısı almaq və tədrici keçid: Əməliyyat mənbə müəyyən edicisi vasitəsilə dövrə təkrar qəbolundan qaçınılır, miqrasiya zamanı iki tərəf yazma müqayisəsi və keçid təlimatı dəstəklənir.

## Çox icarəçi və idarəetmə

- İcarəçi və data bazası ayırdı: `u64` səviyyəli icarəçi və `u64` səviyyəli data bazası identifikatorları dəstəklənir; boş icarəçi cəmi təxminən 1 KB metadata ehtiral edir, ayrıca iş parçacığı və ya boş Region bölüşdürülmür.
- Bağlantı təşkilatlandırması və dehidratasiya: [hio](https://crates.io/crates/hio) əsasında hər çekirəyə bağlı və qıfalsız şəbəkə hadisə dövrü həyata keçirilir, boş bağlantı vəziyyəti dehidratasiya olunaraq yaddaş alt səviyyəsini nəzarət altına almaq üçün saxlanıla bilər.
- Dəstə dərəcəli zamanaüdüy idarəetməsi: icarəçi, data bazası, istifadəçi, sessiya dərəcələrindən ən kiçik sıfırdan fərqli qiymət zamanaüdüy limiti kimi götürülərək yavaş sorğular və uzun əməliyyatlar bərkidlərinə bərkidlərinə nəzarət edilir.
- İstifadə mühasibatlığı: icarəçi, data bazası, istifadəçi əsasən real vaxt rejimində oxuma-yazma, hesablama və saxlama istifadəsi statistikası götürülür, çox icarəçi xüsusiyyətinə malik qeydiyyat sistemi qurmaq üçün istifadə olunur.

## Böyük miqdarda konteyner və Çin dilində söz bölünməsi

- Milyardlarla konteyner saxlanması: Valkey(Redis) altındakı Hash, Set, ZSet, List, Stream, Bitmap versiyalı alt-açarlar vasitəsilə TiKV-də saxlanılır; böyük konteynerlərin silinməsi versiya dəyişməsi ilə fonla asinxron təmizlənmə əməliyyatı ilə tamamlanır, bloklanmış növbələr dəyişiklik axını və çekirəklər arası bildiriş vasitəsilə oyandırılır.
- Çin dilində söz bölünməsi və tam mətn axtarışı: SQL tam mətn axtarışı və Valkey axtarışı [mcut](https://crates.io/crates/mcut) Çin dilində söz bölünməsi və [lexf](https://crates.io/crates/lexf) söz formasının birləşdirilməsi əsasında invers indeks qurur.

## Modul strukturu

| Qovluq | Məsuliyyət |
| --- | --- |
| `core/` | Protokollardan müstəqil tiplər, arifmetik kodlaşdırma, tərp serializasiyası və vektorlaşdırılmış ifadə qiymətləndirməsi |
| `codec/` | Binari kodlaşdırma və kod generasiyası alətləri |
| `kv/` | TiKV gRPC ötürmə qatı, axın nəzarəti, Keyspace əməliyyatçıları və əməliyyat koordinasiyası |
| `engine/` | Katalog metadatası, AutoID, indekslər, əməliyyat saxlama, onlayn DDL, bölüşdürmə və tam mətn axtarışı |
| `pg/` | PostgreSQL xətt protokol, şəbəkə qoşulması, SPI, məntiqi təkrar qəbol və server tərəfi |
| `sql/` | SQL təhlili, optimallaşdırıcı, icra planı generasiyası, sistem görünüşləri, prosedurlu dillər və tetikləyicilər |
| `plugin/` | Daxili genişlənmə qoşmalar və PG C ABI uyğunlaşdırması |
| `app/` | Qoşulmuş (embedded) çalışma zamanı mühiti, xidmət daemonları və komut sətiri alətləri |
| `tests/` | Əsas uyğunluq qiymətləndirməsi və sona qədər yoxlama halları |

## Konteynerin sürətli işə salınması

Müstəqil [AnyDB konteyner yerləşdirmə anbarını](https://github.com/anydb-run/docker) klonlayaraq nümayiş klasterini və ya daxili konsolu olan yerli inkişaf mühitini bir kliklə sınaya bilərsiniz:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal nümayiş klasteri (məlumatlar ./data/pd və ./data/tikv yollarına kalıcı şəkildə bağlanır)
mkdir -p data/pd data/tikv && docker compose up -d

# Və ya parolsuz pgAdmin konsolu ilə yerli bir kliklik inkişaf mühitini işə salın
cd dev && ./up.js
```

Ölkə daxili şəbəkədə AtomGit ünvanından `https://atomgit.com/anydb/docker.git` istifadə edilə bilər; daha çox konfiqurasiya və parametr izahatı üçün [docker](https://atomgit.com/anydb/docker) sənədinə baxın.

## Qurulma və icra

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiqurasiya faylları [NestedText](https://nestedtext.org/) formatından istifadə olunur ([serde_nt](https://crates.io/crates/serde_nt) tərəfindən təhlil olunur):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace adı.
- `auto_create_keyspace`: Keyspace mövcud olmadıqda PD vasitəsilə avtomatik yaradılacaq.
- `worker_core_cnt`: İşçi çekirəklərin sayı; əlavə olaraq CDC və GC üçün 1 infrastruktur çekirəyi avtomatik bölüşdürülür.
- `plain_listen`: Açıq məlumat xidməti dinləmə ünvanı.
- `admin_listen`: İdarəetmə tərəfi və monitorinq göstəriciləri dinləmə ünvanı.
- `default_tenant_timeout`: Yeni icarəçilər üçün standart zamanaüdüy şablonu (milisaniyə, `0` məhdudiyyətsizliyi ifadə edir).
- `tls_mode`: Ötürmə təhlükəsizlik rejimi; `disabled`, `allow`, `require` dəstəklənir.
- `tikv.pd_endpoint_li`: Vergülə ayrılmış PD düyü ünvanları siyahısı.

Performans yükləmə testi və müqayisə nəticələri [bench](https://atomgit.com/anydb/bench) mövcuddur.
