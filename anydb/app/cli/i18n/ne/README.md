# anydb_cli

`anydb` भनेको anydb को लागि एकीकृत कमाण्ड-लाइन प्रवेश-बिन्दु हो: यो PostgreSQL v3 को लागि शुद्ध-Rust अन्तरक्रियात्मक क्लाइन्ट मात्र होइन, संस्था, डेटाबेस, भूमिका, प्रतिलिपिकरण र बिलिङ को लागि एकै-स्थानी सञ्चालन उपकरण पनि हो। बाइनरीको नाम `anydb`, क्रेटको नाम `anydb_cli` हो, र यसले एम्बेडेड इन्जिनसँग समानान्तर रूपमा बिल्ड हुन सक्छ भनेर जानाजानी `app/embed` मा निर्भरता राख्दैन।

प्रोटोकल तहले [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) बाटको फ्रेमिङ र TLS ट्रान्सपोर्ट सिधै पुनःप्रयोग गर्छ, र [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) बाटका स्टार्टअप प्याकेट, SCRAM-SHA-256, `RowDescription` र `DataRow` को एन्कोडिङ/डिकोडिङ पनि पुनःप्रयोग गर्छ। कीस्पेस र हेल्थ-चेक कमाण्डहरू PD HTTP API v2 मार्फत पहुँच गरिन्छन् र तिनका लागि TiKV क्लाइन्ट रनटाइम सुरु गर्नु पर्दैन।

## विशेषताहरू

- एक-कोर `hio` रनटाइममा कनेक्सन, TLS र PD HTTP अनुरोधहरू सबै वर्तमान कोरमै सम्हालिन्छन्, र थ्रेडहरूबीच कुनै साझा अवस्था हुँदैन।
- `clap_args` ले कमाण्ड-लाइन पार्सिङ सम्हाल्छ र स्वचालित `--version` / `--help` समर्थन गर्छ; प्रत्येक सबकमाण्डको आफ्नै समर्पित सहायता-पृष्ठ हुन्छ।
- `serde_nt` ले NestedText कन्फिगरेसन पढ्छ; प्राथमिकताको क्रम कमाण्ड लाइन > वातावरण चरहरू > `.nt` > डिफल्ट निश्चित छ।
- प्रमाणीकरणले क्लियरटेक्स्ट, MD5 र SCRAM-SHA-256 (RFC 5802 / 7677) समर्थन गर्छ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` र `--no-tls` ले ट्रान्सपोर्ट सुरक्षा नियन्त्रण गर्छन्; `--no-tls` को प्राथमिकता सबैभन्दा उच्च हुन्छ।
- परिणामहरू एकरूपमा संरेखित तालिका, CSV वा JSON को रूपमा आउटपुट हुन्छन्; JSON मा पूर्णाङ्क, दशमलव सङ्ख्या र बुलियनहरू आफ्नो मूल प्रकार कायम राख्छन्, जबकि अन्य सबै मानहरू स्ट्रिङ को रूपमा निर्गमन हुन्छन्।
- सर्भरले `42501` फिर्ता गर्दा प्रक्रिया गैर-शून्य कोडसँग समाप्त हुन्छ र कार्ययोग्य HINT प्रिन्ट गर्छ।

## बिल्ड र चलाउने

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

तपाईं यसलाई सिधै पनि चलाउन सक्नुहुन्छ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## विश्वव्यापी विकल्पहरू

| विकल्प | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ठेगाना, डिफल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफल्ट `5432` |
| `--user <USER>` | लगइन भूमिका, जसलाई `role@org` को रूपमा लेख्न सकिन्छ |
| `--password <PASSWORD>` | पासवर्ड; प्रदान नगरिएको अवस्थामा `PGPASSWORD` बाट पढिन्छ |
| `--database <DATABASE>` | लक्षित डेटाबेस |
| `--org <ORG>` | सत्रको संस्था; `role@org` मा रहेको संस्थाभन्दा प्राथमिकता पाउँछ |
| `--keyspace-prefix <PREFIX>` | API v2 कीस्पेस प्रिफिक्स, डिफल्ट `anydb` |
| `--pd <PD>` | PD HTTP ठेगाना, डिफल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | क्लियरटेक्स बलपूर्वक प्रयोग गर, `sslmode` लाई बेवास्ता गर |
| `--format <FORMAT>` | `table`, `json`, `csv`; डिफल्ट `table` |
| `--config <PATH>` | `.nt` कन्फिगरेसन फाइल पढ्छ |

स्पष्ट रूपमा प्रदान गरिएको `--keyspace-prefix` लाई anydbd मा `keyspace` स्टार्टअप प्यारामिटरका रूपमा पठाइन्छ र साथै `keyspace` / `doctor` सबकमान्डहरूले PD API v2 मा पहुँचका लागि यसको प्रयोग गर्छन्।

लगइन राउटिङ `pg/server` सँग मेल खान्छ:

1. `--org` लाई `org` स्टार्टअप प्यारामिटर र `options=-c org=...` मार्फत पठाइन्छ।
2. `--user role@org` ले संयुक्त रोल नाम सिधै सर्भरमा समाधानका लागि पठाउँछ।
3. TLS SNI ले `--host` प्रयोग गर्छ; प्रमाणपत्रले `<org>.domain` परिपाटीलाई ओभरराइड गर्दा सर्भरले सबैभन्दा बायाँपट्टिको लेबलबाट org समाधान गर्छ।

## कन्फिगरेसन फाइलहरू

NestedText कन्फिगरेसन उदाहरण:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` ले `org create` / `org set-timeout` मा कुनै टाइमआउट प्यारामिटर स्पष्ट रूपमा नदिइएको अवस्थामा मात्र `statement_timeout` का लागि फलब्याक

## उपकमांडहरू

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` पुनरावृत्तियोग्य हुन्छ। अन्तरक्रियात्मक मोडमा, विधानहरू `;` मा समापन हुन्छन्, र `\q`, `quit`, वा `exit` ले सत्र अन्त्य गर्छन्। `RowDescription` र `DataRow` प्रोटोकोल तहद्वारा प्रत्यक्ष रूपमा विश्लेषण गरिन्छ; तालिका मोडले स्तम्भ चौडाइ गणना गर्न पंक्तिहरू सङ्कलन गर्छ; CSV / JSON समेत समर्थित छन्।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ले मूल रूपमा केवल लोड क्रिया प्रदर्शन गर्छ; यदि keyspace उपलब्ध छैन भने, `POST /pd/api/v2/keyspaces` अनुरोध गर्न `--auto-create` थप्नुहोस्। अवस्था `ENABLED` नभएको बेला `state` ले शून्यभन्दा फरक एग्जिट कोड फर्काउँछ।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ले सञ्चालित सत्रमा `SET anydb.org` चलाउँछ र प्रक्रिया अन्त्य भएपछि टिकाउँदैन; पछिका कमांडहरूले स्पष्ट रूपमा `--org acme` पास गर्नुपर्छ।

टाइमआउट प्यारामिटरहरूले `ms`, `s`, `m`, `h`, र `d` सफिक्सहरू समर्थन गर्छन्, जसले `CREATE ORG ... WITH (...)` वा `ALTER ORG ... SET (...)` उत्पन्न गर्छ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

जब `SET` ले वर्तमान org क्षमताभन्दा बढी सेट गर्छ वा intra-org क्षमतालाई `0` मा सेट गर्छ, सर्भरले `42501` फिर्ता गर्छ; CLI ले यसलाई जस्ताको तस्तै प्रदर्शन गर्छ र मान घटाउन वा `OrgAdmin` सम्पर्क गर्न सुझाव दिन्छ। `RESET` ले child layer लाई org क्षमता पुनः-इन्हेरिट गराउँछ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोलहरू `SYS_META_ROLE` (भौतिक तालिका 14) मा भण्डारण गरिन्छन् र org अनुसार पृथक गरिन्छन्; समान नाम भएको रोल अन्य org हरूमा देखिँदैन। `--conn-limit` र टाइमआउट क्षमताहरू पनि org को सीमाद्वारा समान रूपमा सीमित हुन्छन्।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ले `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) मार्फत keyset pagination गर्छ, र O(1) मेमोरीसहित पङ्क्ति-दर-पङ्क्ति गरी 256-बिट नियतात्मक XOF ह्यास (`ihash`) स्ट्रिमिङ रूपमा गणना गर्छ। प्रत्येक ब्लकले पङ्क्ति सङ्ख्या र ह्यासको तुलना गर्छ; पहिलो विसङ्गति भेटिएमा पुष्टि गरिएका पङ्क्तिहरूको सङ्ख्या प्रदर्शन गरी गैर-शून्य exit code फिर्ता गर्छ। `--sslmode` / `--no-tls` दुवै छेउमा एकैसाथ लागू हुन्छन्।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, र `pg_billing_usage_daily` माथि केवल-पढ्ने query हरू। `export` ले वैश्विक format `table` हुँदा स्वतः CSV मा फर्किन्छ; JSON मा export गर्न `--format json` प्रयोग गर्नुहोस्।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमशः PD संस्करण, API v2 कीस्पेसको स्थिति, क्षेत्रको सङ्ख्या, स्टोर सूची (PD ले उपलब्ध गराएको अवस्थामा `slow_score` समेत), र प्लेनटेक्स्ट कनेक्टिभिटीसँगै PostgreSQL पोर्टमा `SSLRequest` को प्रतिक्रिया जाँच गर्छ। PD, TiKV (क्षेत्रको सङ्ख्या वा स्टोरको स्थिति), वा PostgreSQL प्रोब असफल हुँदा, वा कुनै कीस्पेस नभएको वा निष्क्रिय भएको, स्टोर अफलाइन वा टम्बस्टोन भएको, वा `slow_score` १ भन्दा बढी भएको अवस्थामा गैर-शून्य एक्जिट कोड फिर्ता गरिन्छ; पूर्ण डायग्नोस्टिक आउटपुट भने उत्पन्न गरिन्छ।

## TLS टिप्पणीहरू

- `disable`: केवल प्लेनटेक्स्ट `StartupMessage` पठाउँछ।
- `allow`: पहिले प्लेनटेक्स्ट `StartupMessage` पठाउँछ; सर्भरले अस्वीकार गरेमा (जस्तै, `28000`), पुनःकनेक्ट गरेर `SSLRequest` मार्फत TLS मा अपग्रेड गर्छ। libpq सँग सुसङ्गत।
- `prefer`: पहिले `SSLRequest` पठाउँछ; सर्भरले स्वीकार गरेमा TLS मा अपग्रेड गर्छ, अस्वीकार गरेमा वा ह्यान्डसेक असफल भएमा प्लेनटेक्स्टमा फर्किन्छ।
- `require`: TLS अपग्रेड अनिवार्य हुन्छ, तर प्रमाणपत्रको सत्यापन गरिँदैन (libpq को सिमान्टिक्ससँग सुसङ्गत)।
- `verify-ca`: प्रमाणपत्र शृङ्खलाको सत्यापन गर्छ, तर होस्टनामको गर्दैन; `verify-full`: शृङ्खला र होस्टनाम दुवैको सत्यापन गर्छ। रुट प्रमाणपत्र पहिले `SSL_CERT_FILE` बाट पढिन्छ; अन्यथा, सामान्य सिस्टम बन्डलहरू (Debian, RHEL, Alpine, र अन्य पथहरू) क्रमशः जाँचिन्छन्, अन्तिम विकल्पका रूपमा `SSL_CERT_DIR` डाइरेक्टरीमा फर्किन्छ।

## ज्ञात सीमाहरू

- `repl slot-status` ले `pg_replication_slots` बाट कच्चा LSN आउटपुट गर्छ; `pgoutput` र TiKV `ResolvedTs` को लागि अन्त-देखि-अन्तसम्मको लेटेन्सी TiKV/CDC रनटाइमसँग प्रत्यक्ष कनेक्सन आवश्यक पर्छ, जुन यो CLI ले स्थापित गर्दैन।
- `doctor` ले PD, कीस्पेस, क्षेत्रको कुल सङ्ख्या, स्टोरको स्वास्थ्य (PD ले उपलब्ध गराएको `slow_score` समेत), र PG पोर्टको पहुँचयोग्यताको प्रतिवेदन गर्छ; तालिका अनुसारको क्षेत्र वितरण र हटस्पट पहिचानका लागि अतिरिक्त PD तथ्याङ्क इन्टरफेसहरू आवश्यक पर्छन्।

## परीक्षणहरू

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षण समेटाइ:

- `clap_args` पार्सिङ, `serde_nt` कन्फिगरेसन प्राथमिकता, `--sslmode` / `--no-tls`, र `role@org` लक्ष्य फर्म्याटिङ।
- SQL जनन, अवधि पार्सिङ, JSON/CSV फर्म्याटिङ, र ह्यास चङ्किङ लजिक।
- `pg/net` लिसनरमा आधारित हल्का मोक PG वायर रिस्पोन्डर: क्लियरटेक्स्ट र SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `org create` DDL पास-थ्रु सत्यापन, र `42501` पासथ्रु।
- `sslmode=allow` ले प्लेनटेक्स्ट `28000` सहित अस्वीकार भएपछि पुनःकनेक्ट गरेर TLS मा अपग्रेड गर्छ; `hash_page` त्रुटिपछि पनि कनेक्सन पुनःप्रयोगयोग्य रहन्छ।
- Simulates PD र PG एन्डपोइन्टहरू ताकि `doctor` ले Store अफलाइन वा ओभरलोडेड हुँदा, Region को सङ्ख्या उपलब्ध नहुँदा, वा आवश्यक TLS अस्वीकार गरिएको अवस्थामा गैर-शून्य एक्जिट कोड फिर्ता गर्छ कि गर्दैन भनी पुष्टि गर्न सकियोस्।
