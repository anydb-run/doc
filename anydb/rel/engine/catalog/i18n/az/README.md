# anydb_catalog

anydb-də sonsuz `u64` kataloqu, tək relsli `phys_table_id` fiziki yerləşdirmə və millisəniyə səviyyəsində keçersizləşdirmə.

`OrgId -> DatabaseId -> SchemaId -> TableId` dərəcəli ad məkanının limiti yoxdur; meta məlumatlar `phys_table_id` qiyməti `1..=1023` olan ayrılıb saxlanmış sistem cədvəllərində saxlanılır, tək obyektlər tələb olunduqda noqtalı sorğu ilə oxunur, daimi yaddaşdakı həcm yalnız aktiv cədvəllərin sayından asılıdır.


## İstifadə

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Qlobal identifikatorlar bircə `anydb_autoid::SysIdAllocator` vasitəsilə bölmə olunur, kataloq qatı artıq lokal bölücü saxlamır.

## İnterfeys

### Ad məkanı və sistem cədvəlləri

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: `(org, database, schema, table)` əsasına görə noqtalı sorğu sətirləri təşkil olunur.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` tərs axtarış; `1..=16383` daxili başlanğıc obyektləri üçün sabit ayrılıb, istifadəçi obyektləri `16384`-dən başlayır.
- CDC meta məlumat aralığı `[SYS_META_DB, 64)`-dir və baza, sxem, obyektlər, tərs OID, rol cədvəli və təşkilat sistem cədvəllərini əhatə edir; `meta_stream_range` sərhəd kimi doqquz baytlı cədvəl önbacısını istifadə edir, həm `_r` sətir fəzasını, həm də `_i` indeks fəzasını əhatə edir.
- Sinqronizasiya cədvəlləri `[64, 71]` aralığında yerləşir: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; yüksək tezlikli `SYS_SSI_EPOCH=72`. Bunların heç biri CDC meta məlumat axınına daxil olunmur.
- CDC olmayan sistem zonası `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` bütün bu segmenti əhatə edir, açar kodlaşdırma-dekodlaşdırma `org_id_be || db_id_be || ... || node_id` ilə bitir, qıfalsız düyün üzrə yenilənməni dəstəkləyir.
- `SYS_AUTOID`: avtomatik artırma pəncərəsinin səviyyəsi, açar `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` təşkilat üzrə təmizləmə üçün dəqiq aralıq göstərir.
- `SYS_GC_LEASE`: hər Keyspace GC sinqronizasiyaçısının icarə müqaviləsi. Daşıyıcı 128 bitlik prosesin unikal identifikatorudur, sürət bitmə vaxtı PD TSO fiziki millisəniyə alınır; `Catalog::acquire_gc_lease` eyni `start_ts` ilə oxuma, sürət bitmə müəyyən edilməsi və CAS yazma əməliyyatlarını icra edir, çatışmayan sətir `Assertion::NotExist` üzrə işlənir.
- `SYS_NODE_LEASE`: düyün ürək döyüntüsü, düyün nömrəsini, icarə daşıyıcısını, tətbiq olunan sxem versiyasını və ən köhnə aktiv tranzaksiyanın `start_ts`-ini qeyd edir.

Bütün sistem cədvəlləri `b't' || encode_i64(id) || b"_r"` sxemini izləyir, birbaşa TiKV tranzaksiyaları, Row v2 və CDC-dən istifadə etmək mümkündür. Kataloq və avtomatik artırma qatı eyni mövqoe nüvəsini ortaq istifadə edir: tək zona və açar sayı limiti aşmıdıqda bir mərhələli mövqoe cəhdi edilir; `already_committed_ts`-a toxunanda birbaşa uğur qayıdır; birinci mərhələ qərarsız olanda yalnız oxuma rejimində əsas açarın vəziyyəti yoxlanılır; ikinci mərhələyə keçdikdən sonra qatqı açarlara geri çəkilmə göndərilmir.

### Tək relsli `phys_table_id` fiziki yerləşdirmə

- Fiziki cədvəllər, sxemlər, görünüşlər, ardıcıllıqlar, OID, sətir nömrələri, GIN sənəd nömrələri, GC tapşırıq nömrələri və DDL iş nömrələri bircə `anydb_autoid`-in hal-azad monoton pəncərəsi vasitəsilə bölmə olunur, bütün hesablama düyünləri eyni səviyyə sətirini ortaq istifadə edir.

### Keş və keçersizləşdirmə

- `BoundedLru`: `hio_slab::Slab` yuvaları və təcavüzkar ikiistiqamətli silsələvi siyahı; çatma, əlavə edilmə və əvəzləmə O(1); yuva cədvəli və indeks tələb olunduqda genişlənir, boş buraxıldıqda kəsilir və konteyner sərbəst buraxılır.
- `CatalogCache` `Rc<TableMeta>` və dialekt genişlənmələrini saxlayır, çatma zamanı sıfır kopyalama; `get_cached` birbaşa ortaq elementi qaytarır.
- `CatalogInvalidation`: yalnız beş `u64` ehtiva edən `Copy` mesajı, `hio` mesh vasitəsilə çoxnüvəli şüa oluna bilər; `table_id == 0` bütün keşi təmizləməni bildirir, qalan hallarda yalnız hədəf cədvəl əvəz edilir. `apply_invalidation` yalnız `&self` istifadə edir.
- `MetaStream::invalidation`: doqquz baytlı meta məlumat aralığındakı CDC hadisələrini keçersizləşdirmə mesajlarına proyeksiya edir, meta məlumat olmayan açarlar sıfır qaynaqla atlanır.

### Meta məlumat modeli

- `ColumnMeta`: `col_id >= 1`, `default_val` Row v2 sıfır yenidən yazma ilə sütun əlavəsini dəstəkləyir, `attgenerated` adi, saxlanılan generativ və virtual generativ sütunları fərqləndirir.
- `ConstraintMeta`: PostgreSQL 17+ üçün birinci dərəcəli `NOT NULL` məhdudiyyətlərini (`contype = 'n'`) eləcə də `conenforced` və `conperiod`-ı dəstəkləyir.
- `IndexMeta`: ardıcıl ifadə baytlarını, `nulls_not_distinct`-i, `INCLUDE` sütunlarını və onlayn vəziyyətini saxlayır.
- `OrgMeta`: `timeout_ceiling` təşkilatın yuxarı səviyyəli səlahiyyətidir, `max_conn` təşkilat əlaqə sayını məhdudlaşdırır (`0` məhdudiyyətsiz deməkdir), `require_tls` təşkilat səviyyəsində TLS-i məcburi edir.
- `DatabaseMeta`: verilənlər bazasının adı, sahibi və sıralanma məlumatlarından əlavə `timeout_ceiling` və `max_conn` əlavə olunur; yazılışda müvafiə təşkilatdan geniş ola bilməz.
- `RoleMeta`: `(org_id, role_id)` əsasında saxlanılır, `(org_id, name)` üzrə ad indeksi qurulur; `scope`, `allowed_db_id`, giriş və verilənlər bazası yaratma/rol yaratma/auditoriya/kopyalama bayraqlarını, `conn_limit`-i, `rolvaliduntil`-i, SCRAM təsdiqaltını və `timeout_ceiling`-i daxildir. Müxtəlif təşkilatlar öz-özlərinə `app`, `readonly` eyniadlı rollara malik ola bilər.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: yazılışda alt səviyyənin təşkilatdan geniş olmaması yoxlanılır; həddən kənara çıxmada SQLSTATE `42501` qaytarılır, eyni təşkilatda eyniadlı rol üçün `42710` qaytarılır; yaradılma və ad dəyişdirmə mövcud olmama iddiası ilə ad indeksinin bənzərsizliyini təmin edir, silmə və ad dəyişdirmə ad indeksini sinxron saxlayır.
- `TableMeta.tier_policy`: isti-soyuq qatlanma və yazma siyasəti, defolt `HOT_ONLY`.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` tamamlanır.
- Kodlamada yalnız bir kanonik kompakt format mövcuddur: sabit nüvə sahələri, ardınca seçilə bilən dialekt TLV quyruğu. Massiv sütunları həm konkret `*Array`, həm də `AnyArray + elem_type` ifadələrini eyni vaxtda saxlayır, `elem_type` itkisiz geri dönüş təmin edir.
- Bütün mürəkkəb yazma əməliyyatları oxuma yoxlamasını və əvvəlcədən yazmanı eyni `start_ts` daxilində tamamlanır; `register_table` yazmadan əvvəl müşahidə olunan invalidasiya su səviyyəsini qeyd edir, təsdiqdən sonra təzəlik dərəcəsinə əsasən keşi doldurur.
