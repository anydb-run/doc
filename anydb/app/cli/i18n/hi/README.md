# anydb_cli

`anydb` anydb का एकified कमांड-लाइन एंट्री पॉइंट है: यह PostgreSQL v3 के लिए शुद्ध Rust आधारित इंटरएक्टिव क्लाइंट भी है, और संगठन, डेटाबेस, रोल, प्रतिलिपिकरण और बिलिंग के लिए एक समग्र ऑपरेशनस तूल भी है। इस बاینरी का नाम `anydb` रखा गया है, crate का नाम `anydb_cli` है, और इसमें जानबूझकर `app/embed` पर निर्भरता से बचने की कोशिश की गई है ताकि इसका निर्माण एम्बेडेड इंजन के समानांतर संभव हो।

प्रोटोकॉल परत ने सीधे तौर पर [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) में फ्रेम प्रारूप और TLS संचार, तथा [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) में स्टार्टअप पैकेट, SCRAM-SHA-256, `RowDescription` और `DataRow` की कोडिंग/डीकोडिंग का पुनः उपयोग किया है। की-स्पेस और हेल्थ-चेक कमांड PD HTTP API v2 के माध्यम से एक्सेस किए जाते हैं, बिना TiKV क्लाइंट रनटाइम शुरू किए।

## विशेषताएँ

- एकल-कोर `hio` रनटाइम के तहत, कनेक्शन, TLS और PD HTTP अनुरोध सभी वर्तमान कोर पर संभाले जाते हैं; विभिन्न थ्रेड के बीच कोई स्टेटेयर साझा नहीं होता।
- `clap_args` कमांड-लाइन पार्सिंग का कार्य करता है, और स्वचालित रूप से `--version` / `--help` उपलब्ध कराता है; प्रत्येक सबकमांड की स्वयं की हेल्प पेज होती है।
- `serde_nt` NestedText कॉन्फ़िगरेशन पढ़ने के लिए उपयोग होता है; प्राथमिकता निश्चित है: कमांड-लाइन > पर्यावरण चर > `.nt` फ़ाइल > डिफ़ॉल्ट मान।
- प्रमाणीकरण प्लेनटेक्स्ट, MD5 और SCRAM-SHA-256 (RFC 5802 / 7677) का समर्थन करता है।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` और `--no-tls` संचार सुरक्षा को नियंत्रित करने के लिए उपयोग होते हैं; जिनमें `--no-tls` की प्राथमिकता सबसे ऊँची है।
- परिणाम एकसमान रूप से एलाइन्ड टेबल, CSV या JSON प्रारूप में आउटपुट होते हैं; JSON में, पूर्णांक, उतारांक और बुलियन मान अपनी मूल प्रकार बनाए रखते हैं, शेष सभी मानों को स्ट्रिंग रूप में आउटपुट किया जाता है।
- जब सर्वर `42501` लौटाता है, प्रक्रिया शून्य-अन्य एग्ज़िट कोड के साथ समाप्त होती है और एक क्रियात्मक HINT संकेत प्रिंट किया जाता है।

## बिल्ड और चलाएँ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

आप सीधे चला भी सकते हैं:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## वैश्विक विकल्प

| विकल्प | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd पता, डिफ़ॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफ़ॉल्ट `5432` |
| `--user <USER>` | लॉगिन रोल, जो `role@org` रूप में लिखा जा सकता है |
| `--password <PASSWORD>` | पासवर्ड; यदि दिया नहीं गया है, तो `PGPASSWORD` पढ़ा जाता है |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--org <ORG>` | सेशन संगठन; इसकी प्राथमिकता `role@org` में संगठन से ऊँची है |
| `--keyspace-prefix <PREFIX>` | API v2 की-स्पेस प्रीफ़िक्स, डिफ़ॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पता, डिफ़ॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | प्लेनटेक्स्ट संचार को प्रबलित करें, `sslmode` को अनदेखा करें |
| `--format <FORMAT>` | `table`, `json`, `csv`; डिफ़ॉल्ट `table` |
| `--config <PATH>` | एक `.nt` कॉन्फ़िगरेशन फ़ाइल पढ़ता है |

स्पष्ट रूप से प्रदान किया गया `--keyspace-prefix` एक `keyspace` स्टार्टअप पैरामीटर के रूप में anydbd को अग्रेषित किया जाता है, और साथ ही `keyspace` / `doctor` उपकमांड PD API v2 एक्सेस के लिए इसका उपयोग करते हैं।

लॉगिन राउटिंग `pg/server` के साथ सुसंगत है:

1. `--org` `org` स्टार्टअप पैरामीटर और `options=-c org=...` के माध्यम से अग्रेषित होता है।
2. `--user role@org` संयुक्त रोल नाम को सीधे सर्वर को पार्स करने के लिए अग्रेषित करता है।
3. TLS SNI `--host` का उपयोग करता है; जब प्रमाणपत्र `<org>.domain` परंपरा को कवर करता है, तो सर्वर सबसे बाएँ लेबल से org पार्स करता है।

## कॉन्फ़िगरेशन फ़ाइलें

NestedText कॉन्फ़िगरेशन उदाहरण:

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

`default_org_timeout` केवल तब `statement_timeout` का बैकफ़ॉल मान होता है जब `org create` / `org set-timeout` में टाइमाउट पैरामीटर स्पष्ट रूप से निर्दिष्ट नहीं किया गया हो। CLI में कोई वैश्विक कठोर सीमा सेट नहीं है; प्रभावी सीमा org, डेटाबेस, रोल और सेशन की प्रत्येक परत में सबसे छोटी गैर-शून्य मान होती है।

## सबकमांड

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` बार-बार उपयोग किया जा सकता है। इंटरएक्टिव मोड में, विधान `;` पर समाप्त होते हैं, `\q`, `quit` या `exit` सेशन समाप्त कर सकते हैं। `RowDescription` और `DataRow` प्रोटोकॉल परत द्वारा सीधे पार्स किए जाते हैं; टेबल मोड पंक्तियाँ एकत्र करता है ताकि कॉलम चौड़ाई की गणना की जा सके; CSV / JSON प्रारूप भी समर्थित हैं।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डिफ़ॉल्ट रूप से केवल लोडिंग संकार्य करता है; यदि keyspace मौजूद नहीं है, तो `--auto-create` जोड़कर `POST /pd/api/v2/keyspaces` अनुरोध भेजा जा सकता है। जब स्थिति `ENABLED` न हो, `state` शून्य-अन्य एग्ज़िट कोड लौटाता है।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` वर्तमान सेशन में `SET anydb.org` चलाता है, परंतु यह सेटिंग प्रक्रिया समाप्त होने के बाद सुरक्षित नहीं रहती; पश्चात् कमांडों में `--org acme` स्पष्ट रूप से अग्रेषित करना चाहिए।

टाइमाउट पैरामीटर `ms`, `s`, `m`, `h` और `d` सफ़िक्स का समर्थन करते हैं, और `CREATE ORG ... WITH (...)` या `ALTER ORG ... SET (...)` उत्पन्न करते हैं।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

जब `SET` वर्तमान संगठन सीमा से ऊपर जाता है, या संगठन के आंतरिक सीमा को `0` सेट कर दिया जाता है, तो सर्वर `42501` लौटाता है; CLI वह त्रुटि जैसे-तुसी प्रदर्शित करता है और मान घटाने या `OrgAdmin` से संपर्क करने की सलाह देता है। `RESET` उप-परतों को संगठन सीमा पुनः अपनाने का कार्य करता है।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल `SYS_META_ROLE` (भौतिक टेबल 14) में संग्रहीत होते हैं और संगठन के अनुसार अलग किए जाते हैं; समान नाम के रोल अन्य संगठनों में अदृश्य होते हैं। `--conn-limit` और टाइमाउट सीमाएँ भी संगठन सीमा से बंधी होती हैं।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (अर्थात `WHERE (pk...) > (last_pk...)`) के माध्यम से की-सेट पेजिनेशन चलाता है, O(1) मेमोरी में पंक्ति-दर-पंक्ति स्ट्रीमिंग रूप से 256-बिट निर्धारित XOF हैश (`ihash`) की गणना करता है। प्रत्येक ब्लॉक पंक्ति संख्या और हैश मान की तुलना करता है; पहले अंतर की पहचान होने पर, सत्यापित पंक्तियों की संख्या आउटपुट की जाती है और शून्य-अन्य एग्ज़िट कोड लौटाया जाता है। `--sslmode` / `--no-tls` दोनों छोरों पर एक साथ लागू होते हैं।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` और `pg_billing_usage_daily` के लिए केवल-पढ़ने योग्य क्वेरी। जब ग्लोबल फ़ॉर्मैट `table` हो, तो `export` स्वचालित रूप से CSV पर वापस आ जाएगा; JSON में एक्सपोर्ट करने के लिए `--format json` का उपयोग करें।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमशः PD संस्करण, API v2 की-स्पेस स्थिति, Region संख्या, Store सूची (यदि PD ने `slow_score` प्रदान किया हो, तो उसे भी जाँचें), और PostgreSQL पोर्ट पर प्लेन-टेक्स्ट कनेक्शन तथा `SSLRequest` प्रतिक्रिया की जाँच करें। जब PD, TiKV (Region संख्या या Store स्थिति) या PostgreSQL प्रोब विफल हो, या की-स्पेस अनुपस्थित/अक्षम हो, Store ऑफलाइन/टम्बस्टोन हो, या `slow_score` 1 से अधिक हो, तो प्रोग्राम गैर-शून्य एग्ज़िट कोड लौटाएगा; फिर भी पूर्ण निदान आउटपुट उत्पन्न किया जाएगा।

## TLS से संबंधित सूचनाएँ

- `disable`: केवल प्लेन-टेक्स्ट `StartupMessage` भेजें।
- `allow`: पहले प्लेन-टेक्स्ट `StartupMessage` भेजें; यदि सर्वर अस्वीकार करता है (उदाहरण के लिए `28000` लौटाता है), तो पुनः कनेक्ट करें और `SSLRequest` के माध्यम से TLS पर अपग्रेड करें। libpq के व्यवहार के अनुरूप है।
- `prefer`: पहले `SSLRequest` भेजें; यदि सर्वर स्वीकार करता है तो TLS पर अपग्रेड करें, यदि अस्वीकार करे या हैंडशेक विफल हो जाए तो प्लेन-टेक्स्ट कनेक्शन पर वापस आ जाएँ।
- `require`: TLS पर अपग्रेड करना अनिवार्य है, परंतु सर्टिफ़िकेट की सत्यापित नहीं की जाती (libpq के अर्थ के अनुरूप)।
- `verify-ca`: सर्टिफ़िकेट चेन का सत्यापन करें, परंतु होस्टनाम का नहीं; `verify-full`: सर्टिफ़िकेट चेन और होस्टनाम दोनों का सत्यापन करें। पहले `SSL_CERT_FILE` से रूट सर्टिफ़िकेट पढ़ें; यदि न मिलें, तो क्रमशः सामान्य सिस्टम सर्टिफ़िकेट बैंडल (Debian, RHEL, Alpine और अन्य पथ) आज़माएँ, अंत में `SSL_CERT_DIR` डायरेक्टरी पर वापस आ जाएँ।

## ज्ञात सीमाएँ

- `repl slot-status` का आउटपुट `pg_replication_slots` में मूल LSN होता है; `pgoutput` और TiKV `ResolvedTs` की एंड-टू-एंड विलंबता के लिए TiKV/CDC रनटाइम से प्रत्यक्ष कनेक्शन आवश्यक है, जो कि इस CLI ने स्थापित नहीं किया है।
- `doctor` PD, की-स्पेस, कुल Region संख्या, Store स्वास्थ्य (PD द्वारा प्रदान किए गए `slow_score` सहित) तथा PG पोर्ट की पहुँच की रिपोर्ट करेगा; तालिका-स्तरीय Region वितरण और हॉटस्पॉट डिटेक्शन के लिए अतिरिक्त PD सांख्यिकी इंटरफ़ेस आवश्यक हैं।

## परीक्षण

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षण व्याप्ति:

- `clap_args` पार्सिंग, `serde_nt` कॉन्फ़िग प्राथमिकता, `--sslmode` / `--no-tls` तथा `role@org` लक्ष्य फ़ॉर्मैट।
- SQL जनरेशन, अवधि पार्सिंग, JSON/CSV फ़ॉर्मैटिंग और हैश चंक लॉजिक।
- `pg/net` लिस्टनर पर आधारित हल्का PG Wire मोक रेस्पॉन्डर: प्लेन-टेक्स्ट और SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `org create` DDL पास-थ्रू सत्यापन तथा `42501` पास-थ्रू का समर्थन करता है।
- `sslmode=allow` में प्लेन-टेक्स्ट कनेक्शन का `28000` त्रुटि के कारण अस्वीकार होने पर पुनः कनेक्ट कर TLS पर अपग्रेड किया जाता है; `hash_page` त्रुटि के संघर्ष पर भी कनेक्शन का पुनः उपयोग संभव है।
- PD और PG एंडपॉइंट का अनुकरण करें, ताकि सत्यापित किया जा सके कि जब Store ऑफलाइन या ओवरलोडेड हो, Region गिनती अनुपस्थित हो, या आवश्यक TLS अस्वीकृत कर दी जाए, तो `doctor` गैर-शून्य एग्ज़िट कोड लौटाता है या नहीं।
