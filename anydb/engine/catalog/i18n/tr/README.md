# anydb_catalog

anydb'nin sınırsız `u64` kataloğu, tek hatlı fiziksel yerleşimi `phys_table_id` ve milisaniye düzeyinde geçersiz kılma.

`OrgId -> DatabaseId -> SchemaId -> TableId` dört kademeli ad alanı üst sınır taşımaz; meta veriler, `phys_table_id` değeri `1..=1023` olan ayrılmış sistem tablolarında tutulur ve tekil nesneler ihtiyaç halinde nokta sorgusuyla getirilir; sürekli bellek yalnızca sıcak tablo sayısı ile orantılıdır.


## Kullanım

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Küresel tanımlayıcılar birleşik olarak `anydb_autoid::SysIdAllocator` tarafından atanır; katalog katmanı yerel bir dağıtıcı tutmaz.

## Arayüz

### Ad Alanları ve Sistem Tabloları

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: `(org, database, schema, table)` anahtarıyla nokta sorgusu satırlarını organize eder.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` ters bakış; `1..=16383` yerleşik başlangıç nesneleri için sabit ayrılmıştır, kullanıcı nesneleri `16384`'ten başlar.
- CDC meta veri aralığı `[SYS_META_DB, 64)`'tür; veritabanı, şema, nesne, ters OID, rol tabloları ve organizasyon sistem tablolarını kapsar. `meta_stream_range`, dokuz baytlık tablo öneğini sınır olarak kullanır ve hem `_r` satır uzayını hem de `_i` dizin uzayını kapsar.
- Koordinasyon tabloları `[64, 71]` aralığındadır: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; yüksek frekanslı `SYS_SSI_EPOCH=72`. Bunların hiçbiri CDC meta veri akışına girmez.
- CDC olmayan sistem bölgesi `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` tüm aralığı kapsar, anahtar kodlama/çözme `org_id_be || db_id_be || ... || node_id` ile biter ve kilit olmadan düğüm bazlı güncelleme destekler.
- `SYS_AUTOID`: otomatik artış penceresi su seviyesi, anahtar `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end`, organizasyon bazlı temizlik için hassas aralık verir.
- `SYS_GC_LEASE`: her Keyspace GC koordinatörünün kira sözleşmesi. Tutucu 128 bit'lik süreç benzersiz tanımlayıcısıdır; süresi, PD TSO fiziksel milisaniye değeri alınarak belirlenir. `Catalog::acquire_gc_lease`, aynı `start_ts` ile okuma, süre aşımı belirleme ve CAS yazımını tek adımda tamamlar; eksik satır `Assertion::NotExist` yoluyla işlenir.
- `SYS_NODE_LEASE`: düğüm atışı; düğüm numarasını, kira tutucusunu, uygulanmış şema sürümünü ve en eski aktif işlemin `start_ts` değerini kaydeder.

Tüm sistem tabloları `b't' || encode_i64(id) || b"_r"` biçimini izler ve doğrudan TiKV işlemleri, Row v2 ve CDC kullanılabilir. Katalog ve otomatik artış katmanı aynı commit çekirdeğini paylaşır: tek bölgede ve anahtar sayısı üst sınırı aşmıyorsa bir faz commit denemesi yapılır; `already_committed_ts` eşleşirse doğrudan başarı; bir faz belirsizse yalnızca birincil anahtar durumu okunarak sorgulanır; ikinci faza geçildikten sonra ikincil anahtarlara geri alma gönderilmez.

### Tek hatlı fiziksel yerleşimi `phys_table_id`

- Fiziksel tablolar, şemalar, görünümler, diziler, OID'ler, satır numaraları, GIN belgesi numaraları, GC görev numaraları ve DDL iş numaraları birleşik olarak `anydb_autoid` durum içermeyen monoton pencere dağıtıcısıyla atanır; tüm hesaplama düğümleri aynı su seviyesi satırını paylaşır.

### Önbellek ve Geçersiz Kılma

- `BoundedLru`: `hio_slab::Slab` yuvaları ve istilacı çift yönlü bağlantılı liste; erişim, ekleme ve atma işlemleri O(1) karmaşıklığındadır. Yuva tablosu ve dizin ihtiyaç halinde büyür; boşta geri alımda kırpılır ve konteyner serbest bırakılır.
- `CatalogCache`, `Rc<TableMeta>` ve diyalekt genişletmelerini saklar; önbellek isabetinde sıfır kopya; `get_cached`, paylaşılan girdiyi doğrudan döndürür.
- `CatalogInvalidation`: yalnızca beş `u64` içeren `Copy` mesajı, `hio` mesh üzerinden çekirdekler arası yayımlanabilir; `table_id == 0`, tüm önbelleğin temizlendiğini, diğer değerler yalnızca hedef tablonun atıldığını belirtir. `apply_invalidation` yalnızca `&self` borç alır.
- `MetaStream::invalidation`: dokuz baytlık meta veri aralığındaki CDC olaylarını geçersiz kılma mesajlarına yansır; meta veri olmayan anahtarlar sıfır tahsisle atlanır.

### Meta Veri Modeli

- `ColumnMeta`: `col_id >= 1`; `default_val`, Row v2 sıfır yeniden yazma sütun ekleme destekler; `attgenerated`, sıradan, saklanan türetilmiş ve sanal türetilmiş sütunları ayırt eder.
- `ConstraintMeta`: PostgreSQL 17+ sürümlerinde birinci sınıf `NOT NULL` kısıtlamalarını (`contype = 'n'`) destekler; ayrıca `conenforced` ve `conperiod` alanlarını içerir.
- `IndexMeta`: Sıralama ifadesi baytlarını, `nulls_not_distinct` durumunu, `INCLUDE` sütunlarını ve çevrimiçi durumunu saklar.
- `OrgMeta`: `timeout_ceiling` organizasyonun en üst düzey yetkisini belirler, `max_conn` organizasyon bağlantı sayısını sınırlar (`0` sınırsız), `require_tls` organizasyon düzeyinde TLS zorunluluğu getirir.
- `DatabaseMeta`: Veritabanı adı, sahibi ve sıralama bilgilerine ek olarak `timeout_ceiling` ve `max_conn` alanları eklenmiştir; yazma işlemlerinde bu değerler ait olduğu organizasyonun sınırlarını aşamaz.
- `RoleMeta`: `(org_id, role_id)` kombinasyonuna göre saklanır, `(org_id, name)` üzerinden ad dizini oluşturulur; `scope`, `allowed_db_id`, oturum açma ve veritabanı/rol oluşturma/denetim/replikasyon bayrakları, `conn_limit`, `rolvaliduntil`, SCRAM doğrulama verisi ve `timeout_ceiling` alanlarını içerir. Farklı organizasyonlar `app`, `readonly` gibi aynı ada sahip rolleri ayrı ayrı barındırabilir.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Yazma işlemlerinde alt katmanın organizasyon sınırlarını aşıp aşılmadığı doğrulanır; sınırı aşılması durumunda SQLSTATE `42501` döndürülür, aynı organizasyonda aynı ada sahip rol için `42710` döndürülür. Oluşturma ve ad değiştirme işlemleri, ad dizininin benzersizliğini rolün mevcut olmaması varsayımıyla güvence altına alır; silme ve ad değiştirme işlemleri ad dizinini eşzamanlı olarak günceller.
- `TableMeta.tier_policy`: Sıcak/soğuk veri katmanlaması ve yazma politikasını belirler; varsayılan değer `HOT_ONLY`'tur.
- `DatabaseMeta`: `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` ve `ctype` alanları tamamlanmıştır.
- Kodlama için yalnızca tek bir standart kompakt format mevcuttur: sabit çekirdek alanlarının ardından isteğe bağlı lehçe TLV ekleri gelir. Dizi sütunları hem somut `*Array` hem de `AnyArray + elem_type` olmak üzere iki gösterimi birlikte korur; `elem_type` kayıpsız dönüş sağlar.
- Tüm bileşik yazma işlemleri, aynı `start_ts` değeri içinde okuma doğrulaması ve ön yazmayı tamamlar; `register_table` işlemi, yazmadan önce gözlemlenen geçersizlik su seviyesini kaydeder ve onaylandıktan sonra tazelik durumuna göre önbelleği günceller.
