# AnyDB organizasyon dizini

Organizasyonlar motorlar arası paylaşılır. Sistem dizini, güvenilir kaynakları ve kaynak içindeki bağlama numaralarını organizasyon numaralarına eşler. Farklı kaynaklar aynı bağlama numarasını kullanabilir. İş sistemleri kendi üye, proje ve ödeme ilişkilerini saklar.

## Organizasyon durumu

`TiKvOrgStore::set_org_suspended` yalnızca organizasyonun ana kaydını günceller. Oturum açma, bağlantı kabulü, kullanıcı bağlama ve veritabanı açma işlemleri `OrgMeta::check_engine` fonksiyonunu yeniden kullanır; önce organizasyonun kullanılabilirliği, ardından motor yetkileri kontrol edilir. Organizasyon geri yüklendiğinde, ayrı olarak devre dışı bırakılan motorlar ve oturumlar korunur. Organizasyon oluşturma işlemi yeniden denendiğinde durum sıfırlanmaz.

Bir organizasyonun devre dışı bırakılması yalnızca tek bir kayıt yazar; tekrarlı ayarlamalar yazılmaz. Çalışma çekirdeği devre dışı bırakma olayını aldıktan sonra organizasyon numarasına ve ilk kabul zaman damgasına göre eski bağlantıları keser. Uykudaki bağlantılar uyandırıldığında bu zaman damgası kullanılır. Devre dışı bırakma ve geri yükleme işlemleri aynı bildirim grubunda olsa bile ayrı ayrı işlenir; geciken devre dışı bırakma bildirimleri, geri yüklendikten sonra yeniden kimlik doğrulaması yapmış bağlantıları kesmemelidir. Normal sorguların bu amaçla organizasyon dizinini yeniden sorgulaması gerekmez.

Yönetim komutları yanıt verdiğinde organizasyon durumu zaten kaydedilmiş olur. Düğümler arası bağlantı kesintileri yine bildirimlerin iletilemesine bağlıdır. Bağımsız dağıtım politikaları ve kullanım okuma hesapları ayrıca iptal edilmelidir.

## Veritabanı oluşturma

`TiKvOrgStore::create_db` işlemi kaynak, organizasyon, ad alanı ve bilet numarasına göre çakışmaları önler. Görüntüleme adı organizasyon, alan ve motora göre benzersizdir. Motor, `DbEngine` aracılığıyla idempotent kaynak kurulumu yapar; sistem dizini en son özel kullanıcıyı ve oturumu yayınlır. Bağlantı kesildikten sonra aynı parametreler ve doğrulama dizgisi yeniden kullanılır. Tekrar oynatma işlemi şifreyi sıfırlamaz veya iptal edilmiş yetkileri geri yüklemez.

Fiziksel veritabanı adı ve varsayılan oturum adı `db_<veritabanı_numarası>` biçimindedir. Valkey'in mantıksal veritabanı numarası yalnızca ilgili veritabanındaki anahtar aralığını etkiler; mantıksal veritabanı değiştirildiğinde organizasyon, veritabanı numarası veya faturalandırma kullanıcısı değişmez. Normal iş sorguları kaynakları görüntüleme adına göre çözümlemez.

## İki oturumu aynı kullanıcıya bağlama

Yönetim programı önce kimlik doğrulaması yapar ve iki oturumun da mevcut organizasyona ait olduğunu teyit eder. Aşağıdaki örnekte, bağlantı açılmadan önce Valkey oturumu mevcut bir PostgreSQL oturumuna bağlanır. Tam örnek için `examples/bind_user.rs` dosyasına bakın.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- `None` iletildiğinde, bağlanmamış oturum yeni bir kullanıcı numarası alır. Bir kaynak oturumu iletildiğinde, kaynağın önceden bağlanmış olması gerekir. Her iki oturumun da oturum açmasına izin verilmelidir. Tekrarlı bağlama işlemi mevcut numarayı döndürür; başka bir kullanıcıya bağlama denemesi başarısız olur.
- Yönetim veritabanına organizasyon numarası ve `owner.get()` iletin. Rol numarası yalnızca motor içinde geçerlidir; aynı ada veya numaraya sahip olmak aynı kullanıcıya ait olduklarını kanıtlamaz. Eski oturum bağlanmamışsa yalnızca varsayılan grup kullanılır.
- `TiKvOrgStore::bind_user` fonksiyonu kullanıcı numarasını ve isteğe bağlı bir commit zaman damgasını döndürür. Yazma işlemi olduğunda oturum önbelleğinin geçersiz kılınması gerekir. PostgreSQL ana makinesinin `EngineCtx::bind_user` işlemi aracılığıyla yapılan işlemler, kayıtlı oturum önbelleklerine bildirim gönderir. Zaten oturum açmış oturumların yeni kimliği almak için yeniden kimlik doğrulaması yapması gerekir.
- Kullanıcı numarası, oturum kaydıyla birlikte TiKV'de saklanır. Mevcut aşamada bağlama işlemi için Rust arayüzü çağrılmalıdır. Politikalar ve kullanım verilerine `hivk` veya `valkey-cli` aracılığıyla erişilebilir.
