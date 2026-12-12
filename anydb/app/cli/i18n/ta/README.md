# anydb_cli

`anydb` என்பது anydb-இன் ஒரே கட்டளையாடக நுழைவாய்த் தருமம்: முழுமையாக Rust-இல் எழுதப்பட்ட PostgreSQL v3 ஊடாடும் தளவாடமும், tenants, databases, roles, replication மற்றும் கட்டணக் கணக்கீட்டுக்கான ஒருமுகப்படுத்திய இயக்கக் கருவியும்கூட. பைனரின் பெயர் `anydb`, crate பெயர் `anydb_cli`, திட்டமாக `app/embed`-இல் சாராது, எனவே ஊடுகட்டப்பட்ட இயந்திரத்துடன் இணைந்து உருவாக்கம் செய்யலாம்.

தரப்போக்கு அடுக்கு [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) இன் கட்டமைப்புப் பிரிவும் TLS பரிமாறலும், [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) இன் தொடக்கப் பாக்கெட்கள், SCRAM-SHA-256, `RowDescription` மற்றும் `DataRow` en/decoding ஆகியவற்றை நேரடியாக மறுபயன்படுத்துகிறது. keyspace மற்றும் ஆய்வுக் கட்டளைகள் PD HTTP API v2-ஐப் பயன்படுத்தி அணுகப்படுகின்றன; TiKV client runtime-ஐ நிறுவிடுதல் தேவையில்லை.

## அம்சங்கள்

- ஒற்றை-நியூக்ளஸ் `hio` runtime; இணைப்புகள், TLS மற்றும் PD HTTP கோரிக்கைகள் எல்லாம் தற்போதைய நியூக்ளஸில் நிறைவேறும், குழுவிற்கு இடையேயான பொதுவான நிலை இல்லை.
- `clap_args` கட்டளையாடகப் பகுப்பாய்வை நடத்துகிறது, தானியங்கி `--version` / `--help` ஆதரவு; ஒவ்வொரு துணைக் கட்டளையும் தனியான உதவிப் பக்கத்தைக் கொண்டுள்ளது.
- `serde_nt` NestedText உள்ளமைவைப் படிக்கிறது; விரும்பத்தகுத்தம் நிலையாக கட்டளையாடகம் > சூழல் மாறினங்கள் > `.nt` > உராய்வு மதிப்புகள்.
- அங்கீகரிப்பு cleartext, MD5 மற்றும் SCRAM-SHA-256 (RFC 5802 / 7677) ஆகியவற்றை ஆதரிக்கிறது.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` மற்றும் `--no-tls` பரிமாற்ற பாதுகாப்பைக் கட்டுப்படுத்தும்; `--no-tls` சிறந்த விரும்பத்தகுத்தம் கொண்டது.
- முடிவுகள் ஒரே மாதிரியாக சரிசெய்யப்பட்ட அட்டவணை, CSV அல்லது JSON ஆக வெளியிடப்படுகின்றன; JSON-இல் முழு எண்கள், பின்-புள்ளி எண்கள் மற்றும் நடுநடும மதிப்புகள் நேரடி வகைகளை வைத்திருக்கும், மற்றவை சரங்களாக வெளியிடப்படும்.
- `42501` சேவையாளரால் திருப்பித் தரப்படும்போது, செயல்முறை பூஜ்ஜியமல்லாத குறியீட்டுடன் வெளியேறி செயல்படுத்தக்கூடிய HINT-ஐ அச்சிடுகிறது.

## உருவாக்கம் மற்றும் இயக்கம்

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

நேரடியாக இயக்கலாம்:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## தரவிரிவு விருப்பங்கள்

| விருப்பம் | விளக்கம் |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd முகவரி, உராய்வு `127.0.0.1` |
| `--port <PORT>` | துறைமுகம், உராய்வு `5432` |
| `--user <USER>` | அணுகல் role, `role@tenant` என எழுதலாம் |
| `--password <PASSWORD>` | கடவுச்சொல்; கொடுக்கப்படவில்லை என்றால் `PGPASSWORD`-இலிருந்து படிக்கப்படும் |
| `--database <DATABASE>` | குறிக்கப்பட்ட database |
| `--tenant <TENANT>` | அமர்வு tenant; `role@tenant`-இல் உள்ள tenancy-ஐ விட முன்னுரிமை |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace முன்னொட்டு, உராய்வு `anydb` |
| `--pd <PD>` | PD HTTP முகவரி, உராய்வு `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | கட்டாயமாக வெளிப்படையான பரிமாற்றம், `sslmode`-ஐ முழங்காது |
| `--format <FORMAT>` | `table`, `json`, `csv`, உராய்வு `table` |
| `--config <PATH>` | `.nt` உள்ளமைவு கோப்பைப் படிக்கிறது |

விளம்பரமாகக் கொடுக்கப்பட்ட `--keyspace-prefix` தொடக்கக் காரணி `keyspace` என anydbd-க்கு அனுப்பப்படும், மேலும் `keyspace` / `doctor` துணைக் கட்டளைகள் PD API v2-ஐ அணுகுவதற்கு ஒரே நேரத்தில் பயன்படுத்தப்படும்.

அணுகல் வழிபயன்பாடு `pg/server`-உடன் ஒத்திருக்கும்:

1. `--tenant` தொடக்கக் காரணி `tenant` மற்றும் `options=-c tenant=...` மூலம் கடத்தப்படும்.
2. `--user role@tenant` சேர்க்கப்பட்ட roll பெயரை நேரடியாக சேவையாளருக்குத் தீர்வு காணத் தந்துவிடும்.
3. TLS SNI `--host`-ஐப் பயன்படுத்தும்; `<tenant>.domain` வழக்கப்படி சான்றுகள் மேலெழுதப்படும்போது, சேவையாளர் இடது-முதல் பட்டையிலிருந்து tenancy-ஐப் பெறும்.

## உள்ளமைவு கோப்பு

NestedText உள்ளமைவு முன்னுதாரணம்:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` `tenant create` / `tenant set-timeout` எந்த நேர-தடைக் காரணியும் விளம்பரமாகக் கொடுக்காதபோது மட்டுமே `statement_timeout` உராய்வாகப் பயன்படுத்தப்படும். CLI எந்தத் தரவிரிவு கடின மேல்விளிம்பையும் விதிக்காது; இறுதித் தகவல் tenant, database, role மற்றும் அமர்வு ஆகிய நான்கு அடுக்குகளிலிருந்து பூஜ்ஜியமல்லாத குறைந்த மதிப்பாகத் தீர்மானிக்கப்படும்.

## துணைக் கட்டளைகள்

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` மீண்டும் மீண்டும் பயன்படுத்தலாம். ஊடாடும் முறையில் `;` குறிச்சொல்லை முடிக்கிறது, `\q`, `quit`, `exit` ஆகியவற்றால் வெளியேறலாம். `RowDescription` மற்றும் `DataRow` நேரடியாக தரப்போக்கு அடுக்கால் பகுப்பாய்வு செய்யப்படுகின்றன; அட்டவணை முறை நிரல்களைச் சேகரித்து நெடுக்க அகலத்தைக் கணக்கிடும்; CSV / JSON ஆகியவற்றையும் ஆதரிக்கிறது.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` உராய்வாக load மட்டுமே செய்யும்; தாக்கப்பட்டிருந்தால் `--auto-create`-ஐச் சேர்த்து `POST /pd/api/v2/keyspaces` வழியாகச் செல்கிறது. `state` நிலை `ENABLED` அல்லாதபோது பூஜ்ஜியமல்லாத வெளியேறுதல் குறியீட்டைத் திருப்பித் தரும்.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` தற்போதைய அமர்வில் `SET anydb.tenant`-ஐச் செயல்படுத்துகிறது, செயல்முறை வெளியேறிய பிறகு வைத்திருக்காது; பின்புள்ள கட்டளைகளுக்கு `--tenant acme`-ஐ விளம்பரமாகக் கொடுக்கவும்.

நேர-தடைக் காரணிகள் `ms`, `s`, `m`, `h`, `d` பின்வருவிகளை ஆதரிக்கின்றன, `CREATE TENANT ... WITH (...)` அல்லது `ALTER TENANT ... SET (...)` உருவாக்குகின்றன.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` தற்போதைய tenant-இன் மேல் வரம்பைத் தாண்டினாலோ அல்லது tenant-உள் மேல் வரம்பை `0` ஆக அமைத்தாலோ, சேவையாளர் `42501`-ஐத் திருப்பி அனுப்புகிறது; CLI அதை அப்படியே காட்டி, மதிப்பைக் குறைக்கவோ `TenantAdmin`-ஐத் தொடர்புகொள்ளவோ அறிவுறுத்துகிறது. `RESET` துணை அடுக்குகள் tenant-இன் மேல் வரம்பை மீண்டும் பின்பற்ற அனுமதிக்கிறது.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

roles `SYS_META_ROLE`-இல் (உண்மையான அட்டவணை 14) சேமிக்கப்படுகின்றன, tenancy வாரியாகப் பிரிக்கப்படுகின்றன; மற்ற tenancy-களில் ஒரே பெயரிலுள்ள role-கள் தெரியாது. `--conn-limit` மற்றும் நேர-தடை மேல்விளம்புகளும் tenancy மேல்விளிம்பு வரம்பிற்குள் கட்டுப்படுத்தப்படுகின்றன.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ஆனது `ORDER BY <pk>` அடிப்படையில் keyset பக்கப்பிரிவைச் செய்கிறது (`WHERE (pk...) > (last_pk...)`); வரிசையாக ஒவ்வொரு வரியையும் பாய்மமாக 256-பிட் நிர்ணய XOF ஹேஷ் (`ihash`) கணக்கிடுகிறது; நினைவகப் பயன்பாடு O(1). ஒவ்வொரு தொகுதியிலும் வரிகளின் எண்ணிக்கையையும் ஹேஷையும் ஒப்பிடுகிறது; முதல் வேறுபாடு கண்டறியப்பட்டால் சரிபார்க்கப்பட்ட வரிகளின் எண்ணிக்கையை வெளியிட்டு பூஜ்யமல்லாத வெளியேற்றக் குறியீட்டைத் திருப்பி வழங்குகிறது. `--sslmode` / `--no-tls` இரு தரப்புகளிலும் ஒரே நேரத்தில் செயல்படும்.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

படிப்பு-மட்டும் வினவல்கள்: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` மற்றும் `pg_billing_usage_daily`. `export` முழுப் பொது வடிவம் `table` ஆக இருக்கும்போது தானாக CSV-க்கு மாறும்; JSON ஏற்றுமதிக்கு `--format json` பயன்படுத்தலாம்.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

முறையே PD பதிப்பு, API v2 keyspace நிலை, Region எண்ணிக்கை, Store பட்டியல் (`slow_score` உட்பட; PD வழங்கினால்), மற்றும் PostgreSQL போர்ட்டின் வெளிப்படையான இணைப்புத்தன்மை மற்றும் `SSLRequest` பதில் ஆகியவற்றைச் சரிபார்க்கிறது. PD, TiKV (Region எண்ணிக்கை அல்லது Store நிலை) அல்லது PostgreSQL கண்டறிதல் தோல்வியடைந்தால்; keyspace இல்லை, செயலிழந்துள்ளது, Store ஆஃப்லைன், tombstone அல்லது `slow_score` 1-�

## TLS விளக்கம்

- `disable`: வெறும் தெளிவுரை `StartupMessage` மட்டுமே அனுப்பும்.
- `allow`: முதலில் தெளிவுரை `StartupMessage` அனுப்பும்; சேவையகம் மறுத்தால் (எ.கா. `28000`), மீண்டும் இணைந்து `SSLRequest` மூலம் TLS-க்கு மேம்படுத்தும். libpq உடன் ஒத்துப்போகும்.
- `prefer`: முதலில் `SSLRequest` அனுப்பும்; சேவையகம் ஏற்றுக்கொண்டால் TLS-க்கு மேம்படுத்தும், மறுத்தால் அல்லது கைகுலுக்கல் தோல்வியடைந்தால் தெளிவுரைக்குத் திரும்பும்.
- `require`: TLS-க்கு மேம்படுத்துவது கட்டாயம்; ஆனால் சான்றிதழைச் சரிபார்க்காது (libpq உள்மூலப்பொருளுடன் ஒத்துப்போகும்).
- `verify-ca`: சான்றிதழ் சங்கிலியைச் சரிபார்க்கும், ஆனால் தொகுதிப்பெயரைச் சரிபார்க்காது; `verify-full`: சான்றிதழ் சங்கிலியையும் தொகுதிப்பெயரையும் சரிபார்க்கும். மூலச் சான்றிதழ் முதலில் `SSL_CERT_FILE`-இலிருந்து படிக்கப்படும்; இல்லையெனில் பொதுவான அமைப்பு bundle-களை (Debian, RHEL, Alpine போன்ற பாதைகள்) வரிசைப்படியாகக் கண்டறியப்படும்; இறுதியாக `SSL_CERT_DIR` கோப்புறைக்குத் திரும்பும்.

## அறியப்பட்ட எல்லைகள்

- `repl slot-status` ஆனது `pg_replication_slots`-இன் அசல் LSN-ஐ வெளியிடும்; `pgoutput` முழு-முனை-இறுதித் தாமதம் மற்றும் TiKV `ResolvedTs` ஆகியவற்றுக்கு TiKV/CDC இயங்குகாலத்திற்கு நேரடி இணைப்பு தேவை; இந்த CLI அந்த இணைப்பை உருவாக்காது.
- `doctor` ஆனது PD, keyspace, Region மொத்த எண்ணிக்கை, Store ஆரோக்கியம் (PD வெளிப்படுத்தும் `slow_score` உட்பட) மற்றும் PG துறைமுக அணுகும் தன்மை ஆகியவற்றை வழங்கும்; அட்டவணைவாரியான Region பரவல் மற்றும் சூடான புள்ளிகளுக்கு கூடுதல் PD புள்ளிவிவர இடைமுகம் தேவை.

## சோதனை

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

சோதனை உள்ளடக்கம்:

- `clap_args` பகுப்பாய்வு, `serde_nt` அமைப்பு முன்னுரிமை, `--sslmode` / `--no-tls` மற்றும் `role@tenant` இலக்கு வடிவமைப்பு.
- SQL உருவாக்கம், நேர அளவு பகுப்பாய்வு, JSON/CSV வடிவமைப்பு மற்றும் ஹேஷ் துண்டுப்பிரிப்பு தர்க்கம்.
- `pg/net` கேட்பானைப் பயன்படுத்தி உருவாக்கப்பட்ட லேசான mock PG Wire பதிலளிப்பான்: cleartext மற்றும் SCRAM-SHA-256 அங்கீகாரம், `shell -c`, `billing current`, `tenant create` DDL-ஐ அசல் வடிவிலேயே சரிபார்த்தல், மற்றும் `42501` ஐப் பதிப்புமாற்றமின்றித் தாங்குதல்.
- `sslmode=allow` ஆனது தெளிவுரை `28000`-ஆல் மறுக்கப்பட்ட பின்னர் மீண்டும் இணைந்து TLS-க்கு மேம்படுத்தும்; `hash_page` பிழை ஏற்பட்ட பின்னரும் இணைப்பை மீண்டும் பயன்படுத்தலாம்.
- PD மற்றும் PG முனைகளினை உருவகப்படுத்தி, இணைக்கப்படாத அல்லது அதிக சுமைச் Store, குறையும் Region எண்ணிக்கை, கட்டாய TLS மறுக்கப்படும் போது `doctor` பூஜ்யமல்லாத வெளியேற்றக் குறியீட்டைத் திருப்பி அளிக்கிறது என்பதைச் சரிபார்த்தல்.
