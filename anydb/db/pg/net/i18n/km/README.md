# anydb_pg_net

ស្រទាប់ចូលប្រើបណ្ដាញរបស់ anydb៖ ខឺធ្វើការ hio នីមួយៗតាមដាន TCP និង Unix domain socket ដោយឯករាជ្យ បញ្ចប់ការចរចាចាប់ផ្ដើម PostgreSQL និងការអាប់ក្រេដ TLS ហើយផ្ដល់នូវហ្វ្លូបំបែកជាហ្វ្រេមដែលអាចប្រើឡើងវិញ ការលុបចោលរ៉ូតចល័តឆ្លងខឺ និងការបិទប្រព័ន្ធដោយរលូន។

រ៉ូតអ៊ីនពេលមួយខឺដែលផ្អែកលើ [hio](https://atomgit.com/net3/hio) មិនចែករំលែកស្ថានភាពឆ្លងថ្នេរនៅក្នុងផ្លូវដំណើរការក្ដៅទេ។ ការបិទប្រព័ន្ធត្រូវបានជំរុញដោយ signal watch និងការផ្សព្វផ្សាយបិទដែលមិនប្រើប៊ូហ្វរ ដោយគ្មានការស្ទង់មតិតាមពេលវេលា។

## លក្ខណៈពិសេស

- ខឺនីមួយៗប្រើ `bind_reused` ដើម្បីតាមដានអាសយដ្ឋាន TCP ដូចគ្នា ហើយកែរណែលចែកចាយការភ្ជាប់ទៅកាន់ជួររបស់ខឺនីមួយៗ។ ចំណុចប្រទាក់ដូចគ្នានេះក៏គាំទ្រ Unix socket ក្នុងស្រុកក្នុងទម្រង់ `/tmp/.s.PGSQL.<port>` ផងដែរ។
- កញ្ចប់ចាប់ផ្ដើមអាចទទួលយកកំណែរង្វង់ណាមួយនៃកំណែចម្បង 3។ កំណែរង្វង់ដែលខ្ពស់ជាង 3.2 នឹងត្រូវបញ្ជូនទៅភាគីមេដើម្បីធ្វើការថយក្រោយ ហើយផ្ញើ `NegotiateProtocolVersion` ដោយស្រទាប់បញ្ជូនមិនបដិសេធខាងមុខទេ។
- `SSLRequest` ត្រូវបានអាប់ក្រេដនៅកន្លែងទៅជា [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ហើយការភ្ជាប់ចែករំលែកប៊ូហ្វរ `NetCore::shared_pool()` របស់ខឺនេះ។
- នៅពេលបៃតងទីមួយគឺ `0x16` វាត្រូវបានដំណើរការជា TLS ដោយផ្ទាល់ (`sslnegotiation=direct`)៖ ដំបូងធ្វើ peek ដើម្បីស្ទង់មតិ ហើយបៃតងនៅតែស្ថិតក្នុងជួរទទួលរបស់កែរណែល។ ស្រទាប់ TLS អាន ClientHello ដោយផ្ទាល់ ដោយមិនចាំបាច់បន្តទ្រនិច ឬរង់ចាំ `SSLRequest`។
- បន្ទាប់ពីបើកលក្ខណៈ `tls` របស់ `hio` វាប្រើ kTLS៖ ពេលការចាប់ដៃបញ្ចប់ គន្លឹះលំហូរត្រូវបានប្រគល់ទៅកែរណែល ហើយស្ថានភាព TLS ក្នុងស្ថានភាពអ្នកប្រើត្រូវបានកំណត់ឡើងវិញជាសូន្យ។ `-EIO` ដែលកែរណែលរាយការណ៍នៅតាមព្រំដែនកំណត់ (ពោលគឺ `close_notify` ពីភាគីបញ្ចប់) ត្រូវបានធ្វើឱ្យស្តង់ដារជា EOF ធម្មតា។
- `NetCfg::tls_mode` ផ្ដល់ជំរើស `Disabled`、`Allow`、`Require`៖ នៅពេលមិនបានកំណត់វិញ្ញាបនបត្រ `Allow` នឹងធ្លាក់ចុះទៅជា `Disabled` ដែលអាចចាប់ផ្ដើមដោយគ្មានវិញ្ញាបនបត្របាន។ `Require` នឹងត្រឡប់ SQLSTATE `28000` ចំពោះ `StartupMessage` ប្រភេទអត្ថបទធម្មតា។
- វិញ្ញាបនបត្រ TLS អាចត្រូវបានប្ដូរក្ដៅតាមខឺតាមរយៈ `TlsAcceptorSlot`។ SIGHUP ជំរុញឱ្យអានឯកសារឡើងវិញ ខណៈដែលការចាប់ដៃដែលកំពុងដំណើរការនៅតែបន្តប្រើវិញ្ញាបនបត្រចាស់។
- `PgStream` ជួលប្លុក 4 KiB ពីប៊ូហ្វរតែនៅពេលអានលើកដំបូងប៉ុណ្ណោះ ហើយហ្វ្រេមធម្មតាមិនត្រូវបានចម្លងទេ។ នៅពេលស្ងប់ស្ងាត់ វាមិនកាន់កាប់ប៊ូហ្វរអាន/សរសេរទេ ហើយការរង់ចាំស្ងប់ស្ងាត់គ្រប់តែ `AsyncReadable::readable()` ប៉ុណ្ណោះ។ ការផុតកំណត់ពេលមិនលុបចោល `io.read` ដែលកំពុងដំណើរការទេ។
- ការភ្ជាប់ប្រភេទអត្ថបទធម្មតា និង kTLS អាចត្រូវបានធ្វើឱ្យស្ងប់ស្ងាត់ទៅជា `IdleState` ដោយប្រើ `into_idle` ហើយ park ចូលក្នុង `hio::idle::IdleTcpSet`។ `from_idle` បន្តការអានបន្ទាប់ ហើយប្រសិនបើនៅមានបៃតងក្នុងប៊ូហ្វរ វានឹងត្រឡប់ `WouldBlock`។ ការអានលើកដំបូងសម្រាប់អត្ថបទធម្មតាប្រើ `recv_managed()`។
- `CancelHub` រ៉ូត `CancelReq` ទៅកាន់ខឺដែលស្ថិតក្នុងសេស្យុងតាម `pid % core_cnt`។ `CancelRegistry` រក្សាទុកតែ MAC មានគន្លឹះទំហំ 16 បៃតងប៉ុណ្ណោះ ហើយ `derive_cancel_secret` អាចបង្កើតគន្លឹះដោយគ្មានស្ថានភាពតាម `pid` ជំនាន់ការភ្ជាប់ និងកំណែពិធីការ។
- `Shutdown` ត្រូវបានដាស់ឱ្យដំណើរការដោយ `watch_shutdown_with` និងការផ្សព្វផ្សាយបិទរបស់ `hio::chan` ហើយ `wait()` មិនកំណត់ចន្លោះពេលស្ទង់មតិទេ។
- ភាគីក្រាហ្វិកប្រើ `connect_tcp` (Happy Eyeballs v2) និង `connect_uds` ដើម្បីដាស់ទូរសព្ទដោយឯកសណ្ឋាន។ `PgReplClient` ផ្ដល់ការភ្ជាប់ចម្លងចេញខាងក្រៅ។

## ការប្រើប្រាស់

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// បញ្ជូនវិញនូវហ្វ្រេមពិធីការនីមួយៗបន្ទាប់ពីកញ្ចប់ចាប់ផ្ដើម។
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // នៅពេលគ្មានសំណើរង់ចាំអាន ឱ្យសរសេរត្រឡប់ភ្លាមៗ ដើម្បីជៀសវាងការពន្យារ ACK។
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

នៅពេលដំណើរការពហុខឺ ប្រើ `#[hio::main(core_cnt = 2, mode = "each")]` ដើម្បីឱ្យខឺនីមួយៗដំណើរការកូដភ្ជាប់ដូចគ្នា ហើយអាចចែករំលែកអាសយដ្ឋានបាន។ ឧទាហរណ៍ពេញលេញមាននៅក្នុង `examples/echo.rs`។

## ចំណុចប្រទាក់

### ការតាមដាន

- `Listener::bind_tcp`៖ ភ្ជាប់ TCP ដោយប្រើ `bind_reused` ដែលអនុញ្ញាតឱ្យខឺជាច្រើនភ្ជាប់ទៅអាសយដ្ឋានដូចគ្នា។
- `Listener::bind_uds`៖ ភ្ជាប់ Unix domain socket។ `uds_path(port)` ផ្ដល់អាសយដ្ឋានស្តង់ដាររបស់ PostgreSQL។
- `Listener::accept`៖ ទទួលការភ្ជាប់ និងបញ្ចប់ការចរចា `SSLRequest`/TLS តាមតម្រូវការ ហើយត្រឡប់ `Incoming::Conn` ឬ `Incoming::Cancel`។
- `Listener::serve`៖ ដំណើរការសេស្យុងនីមួយៗនៅក្នុងខ្សែដំណើរការតែមួយ។ សេស្យុងដំណើរការព្រមគ្នាទាំងអស់ត្រូវបានប្រគល់ទៅ `anydb_net::CoreServer` ដើម្បីកំណត់កាលវិភាគ។
- `NetCfg`៖ កំណត់ឆានែលហ្វ្រេម TLS `TlsMode` ការរ៉ូតការលុបចោល រយៈពេលរង់ចាំចាប់ផ្ដើម និង `TCP_NODELAY` (បើកជាស្តង់ដារ)។ `tcp_defer_accept`、`keep_alive` និង `tcp_user_timeout` ត្រូវបានផ្គូផ្គងទៅ `TCP_DEFER_ACCEPT`、`TCP_KEEP*` និង `TCP_USER_TIMEOUT` រៀងៗខ្លួន ហើយត្រូវបានបិទជាស្តង់ដារ។ ប្រសិនបើផ្នែកខាងក្រោយមិនគាំទ្រជម្រើសទាំងនោះ វានឹងត្រឹមតែកត់ត្រាលក្ខណៈវិនិច្ឆ័យប៉ុណ្ណោះ ដោយមិនបញ្ឈប់ការទទួលទេ។ `effective_tls_mode` ផ្ដល់យុទ្ធសាស្ត្រដែលត្រូវបានអនុវត្តជាក់ស្ដែង។
- ការតាមដានមិនកំណត់ `SO_RCVBUF`/`SO_SNDBUF` ទេ ដោយប្រគល់ប៊ូហ្វរទទួល/ផ្ញើទៅឱ្យកែរណែលកែសម្រួលដោយស្វ័យប្រវត្តិ។

### សេស្យុង

- `Conn::read_startup`៖ អានកញ្ចប់ចាប់ផ្ដើម។
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`៖ អាន/សរសេរហ្វ្រេមតាមប្រភេទ។
- `PgStream::buffered_in`៖ ចំនួនបៃតងសំណើដែលត្រូវបានរក្សាទុកក្នុងប៊ូហ្វរតែមិនទាន់ត្រូវបានប្រើទេ។
- `PgStream::pending_out`៖ ចំនួនបៃតងឆ្លើយតបដែលកំពុងរង់ចាំ flush។
- `Conn::into_idle` / `Conn::from_idle`៖ ធ្វើឱ្យការភ្ជាប់ស្ងប់ស្ងាត់ និងស្ដារឡើងវិញ។ `PgStream::into_idle` នឹងត្រឡប់ `Error::IdleWouldBlock` ប្រសិនបើនៅមានប៊ូហ្វរទទួល/ផ្ញើ។

### TLS

- `TlsMode::{Disabled, Allow, Require}`៖ អត្ថបទធម្មតា ការបញ្ចូលគ្នា និង TLS បង្ខំ។ `Require` បដិសេធខាងចាប់ផ្ដើមប្រភេទអត្ថបទធម្មតា និងផ្គូផ្គងទៅ `28000`។
- `TlsSource::pem` / `der`：ប្រភពវិញ្ញាបនបត្រ គាំទ្រឯកសារ PEM ឬ DER ដែលបង្កើតនៅពេលដំណើរការ។
- `TlsAcceptorSlot::new` / `with_pool`：បង្កើត acceptor សម្រាប់ core នេះ ចែករំដោះ buffer pool។
- `TlsAcceptorSlot::reload` / `install`：អានឡើងវិញ ឬជំនួសវិញ្ញាបនបត្រ។
- `TlsAcceptorSlot::arm_reload`：SIGHUP ផ្លាស់ប្តូរ hot ដោយស្វ័យប្រវត្តិ។

### បោះបង់ និងបិទម៉ាស៊ីន

- `CancelReq`：POD កំណត់ប្រវែង បន្ថ្ជី pid ប្រវែងសោ និង buffer សោ 256 បាយត; `new` ពិនិត្យ 4 ដល់ 256 បាយត `secret_slice` យក prefix ដែលមានសុទ្ធ។
- `CancelHub::new`：បង្កើត mailbox មិនមាន lock សម្រាប់រាល់ core។
- `CancelHub::pid_for` / `owner_of` / `route`：ចែកចាយ កំណត់ទីតាំង និង route ពេញលេញ `CancelReq` តាម pid; `route_u32` ឆ្លើយតបការហៅមិនមានសោពីមុន។
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：ចុះបញ្ជីសម្រក់នៅ core នេះ និងពិនិត្យពេលវេលាថេរ កម្មវិធីរក្សាតែ MAC 16 បាយត; `register_u32` ឆ្លើយតបការហៅពីមុន។
- `CancelRegistry::register_derived` / `derive_cancel_secret`：derive មិនមាន state `CancelKey` តាម `pid` `conn_epoch` និង version protocol សម្រក់សុញ្យមិនចាំបាច់រក្សាសោ។
- `is_ktls_close_notify`：អត្តសញ្ញាណ `EIO` នៅព្រំដែន record kTLS។
- `serve_cancel`：ប្រើប្រាស់ការសុំបោះបង់នៅ core ដែលសម្រក់កំពុងដំណើរការ ពិនិត្យមិនជោគជ័យមិនបង្កើត `AbortToken`។
- `Shutdown`：clone ការចែករំដោះ latch SIGINT/SIGTERM និងការផ្សព្វផ្សាយបិទ `wait` រង់ចាំដោយ event-driven `trigger` បង្កើតដោយដៃ។

### ក្នុងផ្នែក client

- `connect_tcp`：Happy Eyeballs v2 ឈ្មោះដំបូង resolve dual-stack រួច interleaved ប្រកួត។
- `connect_uds`：dial socket ក្នុងមូលដ្ឋាន។
- `dial`：ជ្រើសរើសរួមតាម `Endpoint`។
- `ReplCfg`、`PgReplClient`：ដំណើរការជាមួយ `replication=database` ឆ្លើយតប SCRAM-SHA-256 TLS user-mode ជ្រើសរើសបាន (មិនបើក key extraction) `start_replication` បញ្ជូន `START_REPLICATION` និង consume ដល់ `CopyBothResponse` បន្ទាប់មក ផ្ញើ-ទទួល `XLogData` `PrimaryKeepalive` និង `StandbyStatusUpdate`; `stream_mut` ឱ្យការបញ្ជា replica ផ្សេង reuse កênh frame ដូចគ្នា។

## ចំណុចរចនាសម្ព័ន្ធ

កម្មវិធីអាន buffer ចាប់ពី `BufPool` ប្រមូល: block ដំបូងកំណត់ 4 KiB ជាង frame មកដល់ក្នុង 1-2 ការអាន ចាប់ផ្តើម direct មិនបង្កើត copy ក្នុងកម្រិត frame។ ជាង pool limit 64 KiB ជាង frame fallback ទៅ stack buffer capacity ពហុដោយ current size រាល់ការអានជា amortized O(n); ពេល consume ពេញលេញ ហើយ ជាង 4 កម្មវិធីអាន block ហើយ buffer នឹង release កម្មវិធីសរសេរ buffer នឹង return ភ្លាមៗនឹង flush ការរក្សា idle មិនប្រើ user-mode buffer។

ផ្នែកសរសេរ តាម frame ប្រមូលលើ batch។ បើ batch ជាង first segment capacity នឹង open second segment មិនទ្រង់ first segment ទាំងមូល copy ទៅ buffer ធំជាង; flush ដោយ `hio_buf::IoPair` ដាក់ segments ទាំងពីរទៅ `writev` មួយครั้ง pipeline response ជាទូទៅបង្កើត system call តែមួយ។

TLS ការកំណត់ ដោយ rustls តាម `Arc` រក្សា នេះជា shared boundary តែមួយសម្រាប់ crate នេះ; បន្ទាប់ពី connection តភ្ជាប់ រាល់ core រក្សាតែ `Rc<TlsAcceptor>` និង `Rc<BufPool>`។

ការសុំបោះបង់ អាចព្រិល ទៅ core ណាមួយ `CancelHub` តែជ្រើស mailbox តាម pid មិនដាក់ lock; គោលដៅ core ដោយ constant-time ប្រៀបធៀប ពិនិត្យ MAC 16 បាយត ឬ derive សោ ពេល pass រួច ដោយ core នេះ `AbortSource` ជូនដំណឹង ការរក្សា។

ដោយផ្ទាល់ TLS ប្រើ `MSG_PEEK` តែ probe មួយ បាយត មិនប្រើ ទទួល queue; ការ handshake ឆ្លើយតប និង replica frame ទាំងអស់ reuse ក្នុង set ដូចគ្នា `PgStream` និង per-core buffer pool។
