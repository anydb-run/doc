# anydb_pg_server

anydb-in PostgreSQL 19 sessiya vəziyyət maşını: autentifikasiya giriş, SQL və replikasiya protokollarının yönləndirilməsi, beş növ vaxt aşımı, boş bağlantıların saxlanması.

## Hansı problemi həll edir

`pg/net` yalnız bayt göndərmə və qəbul, eləcə də TLS əl sıxışması ilə məşğul olur; mühərrik yalnız SQL və replikasiya interfeyslərini təqdim edir, bunların arasında isə protokola aid bir vəziyyət maşını çatışmır. Bu crate həmin qatı tamamlayır: `StartupMessage`-i giriş sorğusuna çevirir, tenant yönləndirməsindən sonra SCRAM-SHA-256 autentifikasiyasını tamamlayır və sonrakı paketləri sintaksisə uyğun olaraq `SqlSessionSpi` və ya `ReplHandlerSpi`-ə yönləndirir.

Sessiya həmişə bağlantını qəbul edən `hio` nüvəsində qalır. Çalışma zamanı nüvələr arası kilidlər, atomik dəyişənlər və ya ortaq sessiya vəziyyəti mövcud deyil; boş bağlantılar heç bir tapşırıq və ya zamanlayıcı saxlamır.

## Arxitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenant, verilənlər bazası və rol metaməlumatları
      |
      +-- SqlSessionSpi      sadə sorğular, genişləndirilmiş sorğular, icra və geri götürmə
      +-- ReplHandlerSpi     replication=database əmrləri və CopyBoth axınları
```

`Server<S, R, A>` üç SPI generik tipindən istifadə edir: `S` SQL-i icra edir, `R` replikasiyanı idarə edir, `A` isə giriş metaməlumatlarını ayırır və bağlantı kvotasını yoxlayır. Bundan əlavə, `SessionOpenSpi` uğurlu autentifikasiyadan sonra `S` və `R` nümunələrini yaradır.

`Server::stat()` həmin nüvəyə aid `ServerStat` qaytarır; burada `active()` qeydiyyatdan keçmiş sessiyaların, `idle()` isə saxlanmış bağlantıların sayını göstərir. Hər ikisi `Cell` sayğacıdır və eyni reaktor üzərindəki idarəetmə tərəfi onları birbaşa oxuya bilər.

## Nəzakətli dayandırma

`stop` işarəsi alındıqdan sonra qəbul tapşırığı bağlanır və `Server::run` ardıcıllıqla bunları edir:

1. boş bağlantılar cədvəlindən hər bir bağlantını çıxarır, `FATAL 57P01` (`terminating connection due to administrator command`) göndərdikdən sonra bağlantını bağlayır və yuvanı azad edir;
2. `ServerCfg::shutdown_grace` (default 30 saniyə) müddəti ərzində aktiv sessiyaların işini başa çatdırmasını gözləyir;
3. vaxt aşdıqdan sonra hələ də qeydiyyatda olan sessiyalar üçün `CancelRegistry::abort_all` çağırır ki, icraçılar əməliyyatı geri götürsün;
4. sessiyalar iki kadr arasında gözləyərkən də dayandırma nişanını izləyir, buna görə dayandırma və ya ləğv oxuma əməliyyatını oyada və əvvəlcə geri götürməni təmin edə bilər; hələ də bloklanmış sessiyalar isə tapşırıq tutucusu vasitəsilə ləğv edilir ki, dayandırma sonsuz gözləməyə səbəb olmasın.

## İstifadə

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Hər nüvə üçün bir dəfə yaradılır; CancelCfg ixtiyariyə aidir və nüvələr arası CancelRequest üçün istifadə olunur.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener-i çağırıcı tərəf net vasitəsilə konfiqurasiya edib bağlayır; nümunələr və inteqrasiya testlərinə baxın.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` `Disabled` halını "sertifikatsız, `SSLRequest`-ə `N` cavabı" vəziyyətinə çevirir; `Require` halında isə rədd etməni başlanğıc paket mərhələsinə qədər təxirə salır ki, müştəriyə birbaşa bağlantını kəsmək əvəzinə `28000` qaytarılsın.

## Başlanğıc və giriş

`StartupMessage` `user`, `database`, `options`, `tenant` və `replication=database` parametrlərini dəstəkləyir.

Əsas versiya mütləq 3 olmalıdır; ikinci versiya 3.2-dən yüksəkdirsə, 3.2-yə enilir və əvvəlcə `NegotiateProtocolVersion` göndərilir. `_pq_.` ilə başlayan naməlum başlanğıc parametrləri də bu mesaj vasitəsilə bildirilir; müştəri buna əsasən hansı protokol genişləndirmələrinin qəbul edilmədiyini müəyyənləşdirə bilər.

Tenant mənbəyi prioritet sırasına görə ayırd edilir:

1. TLS SNI-dəki `<tenant>.domain`;
2. `options -c tenant=...` və ya `-c anydb.tenant=...`;
3. birləşdirilmiş rol adı `<role>@<tenant>`;
4. tək tenantlı və ya yerləşdirilmiş quruluş üçün konfiqurasiyada təyin olunmuş default tenant.

`EngineAuthSpi` `(tenant_id, name)` əsasında tenantdan təcrid olunmuş rol, verilənlər bazası və vaxt aşımı limitlərini qaytarır; daha sonra `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` yoxlanılır və kvota aşdıqda `53300` qaytarılır.

Autentifikasiyada mütləq SCRAM-SHA-256 istifadə olunur; yoxlama alt məlumatı rolun `TenantRole.credential` sahəsindən alınır. Rolun `rolvaliduntil` (`TenantRole.valid_until_us`) tarixi keçibsə, eynilə `28P01` ilə rədd edilir; müştəri buna əsasən şifrə səhvini etimadnamənin müddətinin bitməsindən ayıra bilmir. Uğurlu autentifikasiyadan sonra PG 19 ardıcıllığı ilə `server_version=19.0`, `server_version_num=190000`, kodlaşdırma, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` və `is_superuser` göndərilir; ardından `BackendKeyData` və ilk `ReadyForQuery` ötürülür.

`SessionIdentity` autentifikasiya zamanı bir dəfə yazılır və `Rc<SessionIdentity>` şəklində aktiv sessiyalarla saxlanmış bağlantılar arasında paylaşılır; buradakı verilənlər bazasının adı sadə addır və kataloqdakı `pg_database.datname` ilə eynidir.

## Sorğu protokolu

Sadə sorğular ən yuxarı səviyyədəki nöqtəli vergülə görə bölünür; bölünmə üçün `anydb_parser`-ın leksik analizatorundan istifadə edildiyindən sitatlar, dollar referansları, şərhlər və qaçış simvolları olan stringlər daxilindəki nöqtəli vergüllər səhvən bölünmür. Bir ifadədə səhv baş verərsə, sonrakı ifadələrin icrası dayandırılır.

Genişləndirilmiş sorğular `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` və `Sync` əmrlərini dəstəkləyir. Səhv baş verdikdən sonra `Sync`-ə qədər gələn paketlər nəzərə alınmır; `Execute` zamanı `max_row` həddinə çatdıqda `PortalSuspended` qaytarılır.

`SET TRANSACTION SNAPSHOT '<id>'` əmrı transaksiya bloku xaricində `25001` qaytarır, transaksiya daxilində isə bütün klasterin snapsotunu əlaqələndirmək üçün icraçiya ötürülür.

## Replikasiya yönləndirməsi

`replication=database` bağlantısı bütövlüklü replikasiya qatına ötürülmür. Hər bir sadə sorğu parçası əvvəlcə replikasiya əmri olub-olmadığı yoxlanılır: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` və s. `ReplHandlerSpi`-yə ötürülür, qalanları isə SQL olaraq qalır. Eyni bağlantı ardıcıl `BEGIN`, `COPY ... TO STDOUT` və `START_REPLICATION` icra edə bilər; PG 19-un `CreateSubscription` və tablesync ilə uyğunlaşdırılıb.

`START_REPLICATION` tərəfindən qaytarılan axın `CopyBothResponse`, `CopyData`, `CopyDone` və `CommandComplete` kodlamaları ilə təqdim olunur, eyni zamanda abunə tərəfindən göndərilən `StandbyStatusUpdate` də oxunur.

## Vaxt aşımı

Beş GUC-un hamısı `EffectiveTimeout::resolve(session, tenant, database, role)` vasitəsilə hesablanır, hər qat ən kiçik sıfırdan fərqli dəyəri götürür. `0` yalnız həmin qatın təyin edilmədiyini bildirir və yuxarı qatın limitini ləğv edə bilməz; qlobal icra müddəti üçün sərt yuxarı limit mövcud deyil.

| GUC | SQLSTATE | Səviyyə |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, yalnız real kilid gözləntisi zamanı sayılır, statement ilə eyni vaxtda başa çatdıqda üstünlük verilir |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Vaxt aşımı, ləğv və bağlantının kəsilməsi hallarında əvvəlcə `AbortToken` tetiklənir, sonra isə pessimistik kilidləri və təsdiqlənməmiş əməliyyatları azad etmək üçün `abort_and_rollback()` çağırılır.

Tenant, verilənlər bazası və rol üzrə limitlər giriş zamanı dəyişdirilməz `SessionIdentity`-yə yazılır; hər `SET`-dən sonra bu limitlər əsasında yenidən hesablama aparılır. Təsdiqlənmiş bağlantı sonradan aşağı salınan metadata limitlərini qavramaq üçün yenidən daxil olmalıdır.

Session həmçinin `anydb.on_conflict_defer_autoid` (default `on`) parametrisini açıqlayır; bu, `SET`, `SHOW` və `RESET` vasitəsilə birbaşa cavablandırılır.

## Aktiv olmayan bağlantılar

Session `ReadyForQuery('I')` vəziyyətində və oxu-yazma buferləri boş olduqda susdurulur:

- socket və kompakt `PgIdleSession` birlikdə `anydb_net::IdleConnPool`-a yerləşdirilir; bu strukturun maksimum ölçüsü 112 baytdır, təsdiqləmə məlumatları `Rc<SessionIdentity>` vasitəsilə paylaşılır, identitet kopyalanmır;
- Yerləşdirilmiş bağlantı icraçı tapşırıqlarını, zamanlayıcılarını və ya aktiv ləğv qeydiyyatını saxlamır; yalnız `IdleCancel`-də ləğv mənbəyini və sabit uzunluqlu açarı saxlayır;
- `GucDelta` və `PrepTable` `Box` vasitəsilə ehtiyac olduqda saxlanılır; dərin yuxu zamanı `DehydratedOverlay`-ə serializasiya olunur, bərpa zamanı isə yenidən dekodlaşdırılır;
- Hər saniyə bir dəfə `idle_session_timeout` qabaqcıl skanı icra olunur; uyğun bağlantı tapıldıqda yenidən əldə edilir və `FATAL 57P05` göndərilir;
- Bağlantı yenidən oxuna bilən vəziyyətə gəldikdə aktiv olmayanlar kolleksiyasından geri götürülür, icraçı yenidən açılır, GUC-lar və adlandırılmış hazırlanmış ifadələr bərpa olunur, sonra isə mesajların emalı davam etdirilir. Geri götürmə və bağlama yolları dinləyicinin `StreamCfg`-indən istifadə edir və artıq default konfiqurasiyaya qayıtmır.

Yerli socket üçün yerləşdirmə yolu mövcud deyil, buna görə `ServerCfg.idle_park` onun üçün avtomatik olaraq bağlanır və session aktiv qalır.

## Ləğv

Aktiv bağlantılar `CancelRegistry`-də açarın sabit uzunluqlu MAC-ını saxlayır. Protokol 3.0 4 baytlıq açardan, protokol 3.2 isə törədilmiş 16 baytlıq açardan istifadə edir; yoxlamaların hamısı sabit vaxtda həyata keçirilir.

Aktiv olmayan bağlantılar `CancelRegistry` maddəsini saxlamır, yalnız ləğv mənbəyini və sabit uzunluqlu açarı ehtiva edən yerləşdirilmiş maddəni saxlayır: `CancelRequest` gəldikdə `pid`, `conn_epoch` və protokol versiyası əsasında açar yenidən törədilir və müqayisə edilir. Ləğv `CancelHub` vasitəsilə bağlantının aid olduğu nüvəyə çatdırılır və gözləyən ifadəni oyandırır; yerləşdirilmiş bağlantı növbəti skan zamanı `57014` alaraq bağlanır.

## Ötürmə təhlükəsizliyi

- `Disabled`: sertifikat yoxdur, `SSLRequest`-ə `N` cavabı qaytarılır və açıq mətn qəbul edilir.
- `Allow`: eyni dinləyici həm açıq mətni, həm də TLS-i qəbul edir; PG 17-nin birbaşa TLS-dəki `0x16` başlanğıcını və nüvə TLS unloadingini dəstəkləyir.
- `Require`: açıq mətnlə başlanğıc `28000` qaytarır; tenant üçün `require_tls` də `28000` qaytarır.

SNI ötürmə inteqrasiya tərəfindən `serve_conn` zamanı ötürülür. `pg/net`-in cari dinləyicisi SNI-ni açıqlamır; istehsal girişləri default tenant-dan və ya `options`/kompozit rol adından istifadə edərək marşrutlaşdırma aparır; test zamanı SNI birbaşa ötürülərək prioriteti əvəz edir.

## Testlər

İnteqrasiya testləri real loopback TCP və TLS bağlantılarından istifadə edir və üç SPI üçün simulyasiya icraçıları təmin edir:

- Başlanğıc, parametrlərin qəfil ötürülməsi, `user@tenant`, `options`, SNI, SCRAM və `28P01`;
- Çoxifadəli əməliyyatlarda səhv zamanı dayanma, tam `ErrorResponse` sahələri, genişləndirilmiş sorğunun `'E'` vəziyyəti və `Sync` ilə bərpa, `PortalSuspended`;
- `replication=database` ilə eyni bağlantıda SQL və replikasiya əmrlərinin qarışıq istifadəsi;
- Beş vaxt aşımı, tenant limitləri və sıfır dəyərindən yan keçmə, FATAL ilə bağlanma;
- `CancelRequest` üçün aktiv və yerləşdirilmiş iki yol, səhv açarlar, 3.0 və 3.2;
- `IdleTcpSet`-də yerləşdirmə/geri götürmə, GUC və hazırlanmış ifadələrin bərpası, dərin yuxu səhifəsinin serializasiyası;
- TLS yenilənməsi, birbaşa TLS və `Disabled` üçün `N` cavabı.

İcra:

```text
cargo nextest run -p anydb_pg_server
```
