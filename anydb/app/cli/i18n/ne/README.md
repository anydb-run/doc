# anydb_cli

`anydb` हो anydb को एकीकृत कमान्ड-लाइन प्रवेशबिन्दु: यसले शुद्ध Rust मा कार्यान्वयन गरिएको PostgreSQL v3 अन्तरक्रियात्मक क्लाइन्ट हुनेसँगै टेनेन्ट, डेटाबेस, भूमिका, प्रतिलिपिकरण र बिलिङका लागि एकैस्थानीय सञ्चालन-मर्मत उपकरणको रूप पनि निर्वाह गर्छ। बाइनरीको नाम `anydb` हो, crate को नाम `anydb_cli` हो, र जानाजानी `app/embed` मा निर्भरता राखिएकाले यसलाई एम्बेडेड इन्जिनसँग समानान्तर रूपमा निर्माण गर्न सकिन्छ।

प्रोटोकल तहले सीधै [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) को फ्रेमिङ र TLS ट्रान्समिसन, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) को स्टार्टअप प्याकेट, SCRAM-SHA-256, `RowDescription` र `DataRow` को एन्कोडिङ–डिकोडिङ पुनःप्रयोग गर्छ। keyspace र निरीक्षण कमान्डहरू PD HTTP API v2 मार्फत पहुँच गरिन्छन्; TiKV क्लाइन्ट रनटाइम सुरु गर्नुपर्दैन।

## विशेषताहरू

- एकल-कोर `hio` रनटाइममा कनेक्सन, TLS र PD HTTP अनुरोधहरू सबै सम्बन्धित कोरमै सम्पन्न हुन्छन्; थ्रेडहरूबीच साझा अवस्था हुँदैन।
- `clap_args` ले कामन्ड-लाइन विश्लेषण सम्हाल्छ र स्वचालित `--version` / `--help` समर्थन गर्छ; प्रत्येक उप-कामन्डको छुट्टै सहायता पृष्ठ हुन्छ।
- `serde_nt` ले NestedText कन्फिगरेसन पढ्छ; प्राथमिकताको क्रम निश्चित रूपमा कमान्ड-लाइन > वातावरण चर > `.nt` > डिफल्ट मान हुन्छ।
- प्रमाणीकरणले cleartext, MD5 र SCRAM-SHA-256 (RFC 5802 / 7677) समर्थन गर्छ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` र `--no-tls` ले ट्रान्समिसन सुरक्षा नियन्त्रण गर्छन्; `--no-tls` को प्राथमिकता सबैभन्दा उच्च हुन्छ।
- परिणामहरू एकीकृत रूपमा संरेखित तालिका, CSV वा JSON मा आउटपुट हुन्छन्; JSON मा पूर्णाङ्क, फ्लोटिङ-पोइन्ट र बुलियन मानहरू मूल प्रकारका रूपमा कायम रहन्छन्, बाँकी सबैलाई स्ट्रिङका रूपमा आउटपुट गरिन्छ।
- सर्भरले `42501` फिर्ता गर्दा प्रक्रिया गैर-शून्य एक्जिट कोडसँग सकिन्छ र कार्य गर्न सकिने HINT प्रिन्ट गर्छ।

## निर्माण र सञ्चालन

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

सिधै पनि चलाउन सकिन्छ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## वैश्विक विकल्पहरू

| विकल्प | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd को ठेगाना, डिफल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफल्ट `5432` |
| `--user <USER>` | लगइन भूमिका; `role@tenant` का रूपमा लेख्न सकिन्छ |
| `--password <PASSWORD>` | पासवर्ड; दिइएको छैन भने `PGPASSWORD` बाट पढिन्छ |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--tenant <TENANT>` | सत्रको टेनेन्ट; `role@tenant` मा उल्लेख गरिएको टेनेन्टभन्दा प्राथमिकता पाउँछ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace को उपसर्ग, डिफल्ट `anydb` |
| `--pd <PD>` | PD HTTP ठेगाना, डिफल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | बलजफ्ती cleartext प्रयोग गर्ने र `sslmode` बेवास्ता गर्ने |
| `--format <FORMAT>` | `table`, `json`, `csv`, डिफल्ट `table` |
| `--config <PATH>` | `.nt` कन्फिगरेसन फाइल पढ्ने |

स्पष्ट रूपमा दिइएको `--keyspace-prefix` लाई स्टार्टअप प्यारामिटर `keyspace` का रूपमा anydbd लाई पठाइन्छ र साथै `keyspace` / `doctor` उप-कमान्डहरूले PD API v2 पहुँच गर्न पनि प्रयोग गरिन्छ।

लगइन रूटिङ `pg/server` सँग संरेखित छ:

1. `--tenant` लाई स्टार्टअप प्यारामिटर `tenant` र `options=-c tenant=...` मार्फत पठाइन्छ।
2. `--user role@tenant` ले संयुक्त भूमिका-नाम सीधै सर्भरलाई विश्लेषणका लागि दिन्छ।
3. TLS SNI ले `--host` प्रयोग गर्छ; प्रमाणपत्रहरू `<tenant>.domain` परम्पराअनुसार ओभरराइट गरिएका बेला सर्भरले सबैभन्दा बायाँ ट्यागबाट टेनेन्ट प्राप्त गर्छ।

## कन्फिगरेसन फाइल

NestedText कन्फिगरेसनको उदाहरण:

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

`default_tenant_timeout` केवल `tenant create` / `tenant set-timeout` मा कुनै पनि टाइमआउट प्यारामिटर स्पष्ट रूपमा नदिइएको अवस्थामा `statement_timeout` को वैकल्पिक मानका रूपमा प्रयोग हुन्छ। CLI ले कुनै पनि वैश्विक कठोर सीमा लागू गर्दैन; अन्तिम सीमा टेनेन्ट, डेटाबेस, भूमिका र सत्र—यी चारै तहका गैर-शून्य मानहरूमध्ये सबैभन्दा कम मान हुन्छ।

## उप-कमान्डहरू

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` लाई बारम्बार प्रयोग गर्न सकिन्छ। अन्तरक्रियात्मक मोडमा `;` ले कथन समाप्त गर्छ र `\q`, `quit` वा `exit` ले बाहिरिन्छ। `RowDescription` र `DataRow` प्रोटोकल तहले सीधै विश्लेषण गर्छ; तालिका मोडले कलमको चौडाइ गणना गर्न पङ्क्तिहरू सङ्कलन गर्छ। CSV / JSON पनि समान रूपमा समर्थित छन्।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ले डिफल्ट रूपमा केवल लोड गर्छ; उपलब्ध नभए `--auto-create` थपेर `POST /pd/api/v2/keyspaces` चलाइन्छ। अवस्था `ENABLED` नभए `state` ले गैर-शून्य एक्जिट कोड फिर्ता गर्छ।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ले वर्तमान सत्रमा `SET anydb.tenant` कार्यान्वयन गर्छ; प्रक्रिया सकिएपछि यो कायम रहँदैन। पछिका कमान्डहरूमा कृपया स्पष्ट रूपमा `--tenant acme` प्रयोग गर्नुहोस्।

टाइमआउट प्यारामिटरहरूले `ms`, `s`, `m`, `h`, `d` प्रत्ययहरू समर्थन गर्छन् र `CREATE TENANT ... WITH (...)` वा `ALTER TENANT ... SET (...)` उत्पन्न गर्छन्।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ले वर्तमान टेनेन्टको सीमा नाघे वा टेनेन्टभित्रको सीमा `0` मा सेट गरे सर्भरले `42501` फिर्ता गर्छ; CLI ले यसलाई जस्तोको तस्तो देखाउँछ र मान घटाउन वा `TenantAdmin` सम्पर्क गर्न सुझाव दिन्छ। `RESET` ले तल्लो तहलाई टेनेन्टको सीमा पुनःअनुसरण गराउँछ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

भूमिकाहरू `SYS_META_ROLE` (भौतिक तालिका 14) मा टेनेन्टअनुसार पृथक् गरी भण्डारण गरिन्छन्; एउटै नामका भूमिकाहरू अन्य टेनेन्टहरूमा देखिँदैनन्। `--conn-limit` र टाइमआउटका सीमाहरू पनि टेनेन्टको अधिकतम सीमाअन्तर्गत रहन्छन्।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ले `ORDER BY <pk>` अनुसार keyset पेजिङ गर्छ (`WHERE (pk...) > (last_pk...)`), पङ्क्ति-दर-पङ्क्ति प्रवाहित गरी 256-बिट निश्चित XOF ह्यास (`ihash`) गणना गर्छ, मेमोरी उपयोग O(1) हुन्छ। प्रत्येक ब्लकमा पङ्क्ति सङ्ख्या र ह्यास तुलना गरिन्छ, पहिलो भिन्नता भेटिएमा सत्यापित पङ्क्ति सङ्ख्या आउटपुट गरी गैर-शून्य एक्जिट कोड फर्काइन्छ। `--sslmode` / `--no-tls` दुवै छेउमा एकैसाथ लागू हुन्छन्।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

केवल-पढ्ने क्वेरीहरू `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` र `pg_billing_usage_daily` हुन्। `export` ले वैश्विक फर्म्याट `table` हुँदा स्वतः CSV मा स्विच गर्छ, JSON एक्सपोर्ट गर्न `--format json` प्रयोग गर्न सकिन्छ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमशः PD संस्करण, API v2 keyspace को अवस्था, Region सङ्ख्या, Store सूची (`slow_score` सहित, यदि PD ले उपलब्ध गराएको छ भने), र PostgreSQL पोर्टको प्लेनटेक्स्ट कनेक्टिभिटी तथा `SSLRequest` प्रतिक्रिया जाँच गरिन्छ। PD, TiKV (Region सङ्ख्या वा Store अवस्था) वा PostgreSQL प्रोब असफल भएमा, वा keyspace अनुपस्थित, सक्रिय नभएको, Store अफलाइन, टुम्बस्टोन वा `slow_score` 1 भन्दा बढी भएमा गैर-शून्य एक्जिट कोड फर्काइन्छ; तथापि निदान परिणाम पूर्ण रूपमा आउटपुट गरिन्छ।

## TLS सम्बन्धी विवरण

- `disable`: केवल प्लेनटेक्स्ट `StartupMessage` पठाइन्छ।
- `allow`: पहिले प्लेनटेक्स्ट `StartupMessage` पठाइन्छ; सर्भरले अस्वीकार गरेमा (जस्तै `28000`) पुनः कनेक्ट गरी `SSLRequest` मार्फत TLS मा अपग्रेड गरिन्छ। libpq सँग सङ्गत छ।
- `prefer`: पहिले `SSLRequest` पठाइन्छ; सर्भरले स्वीकार गरेमा TLS मा अपग्रेड गरिन्छ, अस्वीकार वा ह्यान्डसेक असफल भएमा प्लेनटेक्स्टमा फर्काइन्छ।
- `require`: TLS मा अपग्रेड अनिवार्य छ, तर प्रमाणपत्र सत्यापन गरिँदैन (libpq को अर्थसँग सङ्गत)।
- `verify-ca`: प्रमाणपत्र शृङ्खला सत्यापन गरिन्छ, तर होस्टनाम सत्यापन गरिँदैन; `verify-full`: प्रमाणपत्र शृङ्खला र होस्टनाम दुवै सत्यापन गरिन्छन्। रूट प्रमाणपत्रका लागि पहिले `SSL_CERT_FILE` पढिन्छ; त्यो नभएमा सामान्य सिस्टम बन्डलहरू (Debian, RHEL, Alpine आदिका पाथहरू) क्रमशः जाँचिन्छन्, अन्ततः `SSL_CERT_DIR` डाइरेक्टरीमा फर्काइन्छ।

## ज्ञात सीमाहरू

- `repl slot-status` ले `pg_replication_slots` को मूल LSN आउटपुट गर्छ; `pgoutput` को एन्ड-टु-एन्ड लेटेन्सी र TiKV `ResolvedTs` का लागि TiKV/CDC रनटाइमसँग प्रत्यक्ष कनेक्सन आवश्यक हुन्छ, तर यो CLI ले त्यस्तो कनेक्सन स्थापना गर्दैन।
- `doctor` ले PD, keyspace, कुल Region सङ्ख्या, Store को स्वास्थ्य (PD ले उपलब्ध गराएको `slow_score` सहित) र PG पोर्टको पहुँचयोग्यता दिन्छ; प्रत्येक तालिकाको Region वितरण र हटस्पटका लागि अतिरिक्त PD तथ्याङ्क इन्टरफेस आवश्यक पर्छ।

## परीक्षण

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षणको दायरा:

- `clap_args` पार्सिङ, `serde_nt` कन्फिगरेसन प्राथमिकता, `--sslmode` / `--no-tls` र `role@tenant` लक्ष्यको फर्म्याटिङ।
- SQL जनरेसन, अवधि पार्सिङ, JSON/CSV फर्म्याटिङ र ह्यास ब्लकिङ लजिक।
- `pg/net` लिसनर प्रयोग गरी निर्मित हल्का mock PG Wire रिस्पोन्डर: cleartext र SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `tenant create` DDL को यथास्वरूप सत्यापन, साथै `42501` पास-थ्रु।
- `sslmode=allow` ले प्लेनटेक्स्ट `28000` द्वारा अस्वीकार भएपछि पुनः कनेक्ट गरी TLS मा अपग्रेड गर्छ; `hash_page` मा त्रुटि भएपछि पनि कनेक्सन पुनःप्रयोग गर्न सकिन्छ।
- PD र PG एन्डपोइन्टहरू अनुकरण गरी अफलाइन वा उच्च भार भएका Store, अनुपस्थित Region सङ्ख्या, र अनिवार्य TLS अस्वीकार भएका अवस्थामा `doctor` ले गैर-शून्य एक्जिट कोड फर्काउँछ भन्ने पुष्टि गरिन्छ।
