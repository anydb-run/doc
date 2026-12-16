# anydb_cli

`anydb` anydb के लिए एकीकृत कमांड-लाइन प्रवेश बिंदु है: यह PostgreSQL v3 के लिए एक शुद्ध-Rust इंटरैक्टिव क्लाइंट और संगठनों, डेटाबेस, भूमिकाओं, प्रतिकृति, और बिलिंग के लिए एक-स्टॉप संचालन उपकरण दोनों है। बाइनरी का नाम `anydb` है, क्रेट का नाम `anydb_cli` है, और यह जानबूझकर `app/embed` पर निर्भर नहीं करता है ताकि इसे एम्बेडेड इंजन के समानांतर में बनाया जा सके।

प्रोटोकॉल परत सीधे [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) से फ्रेमिंग और TLS ट्रांसपोर्ट का पुन: उपयोग करती है, तथा [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) से स्टार्टअप पैकेट, SCRAM-SHA-256, `RowDescription`, और `DataRow` एन्कोडिंग/डिकोडिंग का उपयोग करती है। कीस्पेस और हेल्थ-चेक कमांड PD HTTP API v2 के माध्यम से पहुँचे जाते हैं और इसके लिए TiKV क्लाइंट रनटाइम शुरू करने की आवश्यकता नहीं होती है।

## विशेषताएँ

- एकल-कोर `hio` रनटाइम पर, कनेक्शन, TLS, और PD HTTP अनुरोध सभी वर्तमान कोर पर संभाले जाते हैं, थ्रेड्स के बीच कोई साझा स्थिति नहीं होती है।
- `clap_args` कमांड-लाइन पार्सिंग को संभालता है और स्वचालित `--version` / `--help` का समर्थन करता है; प्रत्येक सबकमांड का अपना समर्पित सहायता पृष्ठ होता है।
- `serde_nt` NestedText कॉन्फ़िगरेशन को पढ़ता है; प्राथमिकता निश्चित रूप से कमांड लाइन > पर्यावरण चर > `.nt` > डिफ़ॉल्ट होती है।
- प्रमाणीकरण क्लियरटेक्स्ट, MD5, और SCRAM-SHA-256 (RFC 5802 / 7677) का समर्थन करता है।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` और `--no-tls` ट्रांसपोर्ट सुरक्षा को नियंत्रित करते हैं; `--no-tls` की प्राथमिकता सबसे अधिक होती है।
- परिणाम समान रूप से संरेखित तालिकाओं, CSV, या JSON के रूप में आउटपुट किए जाते हैं; JSON में, पूर्णांक, फ्लोटिंग-पॉइंट संख्याएँ, और बूलियन अपने मूल प्रकार बनाए रखते हैं, जबकि अन्य सभी मान स्ट्रिंग के रूप में दिए जाते हैं।
- जब सर्वर द्वारा `42501` लौटाया जाता है, तो प्रक्रिया गैर-शून्य कोड के साथ समाप्त हो जाती है और एक कार्रवाई योग्य HINT प्रिंट करती है।

## बिल्ड और चलाएँ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

आप इसे सीधे भी चला सकते हैं:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## वैश्विक विकल्प

| विकल्प | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd पता, डिफ़ॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफ़ॉल्ट `5432` |
| `--user <USER>` | लॉगिन भूमिका, जिसे `role@org` के रूप में लिखा जा सकता है |
| `--password <PASSWORD>` | पासवर्ड; यदि प्रदान नहीं किया गया है, तो `PGPASSWORD` पढ़ा जाता है |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--org <ORG>` | सत्र संगठन; `role@org` में संगठन पर प्राथमिकता लेता है |
| `--keyspace-prefix <PREFIX>` | API v2 कीस्पेस उपसर्ग, डिफ़ॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पता, डिफ़ॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` को अनदेखा करते हुए क्लियरटेक्सट (बिना एनक्रिप्शन) को अनिवार्य करें |
| `--format <FORMAT>` | `table`, `json`, `csv`; डिफ़ॉल्ट `table` |
| `--config <PATH>` | एक `.nt` कॉन्फ़िगरेशन फ़ाइल पढ़ता है |

स्पष्ट रूप से प्रदान किया गया `--keyspace-prefix` anydbd को `keyspace` स्टार्टअप पैरामीटर के रूप में भेजा जाता है और साथ ही `keyspace` / `doctor` सबकमांड PD API v2 तक पहुँचने के लिए इसका उपयोग करते हैं।

लॉगिन रूटिंग `pg/server` के अनुरूप है:

1. `--org` को `org` स्टार्टअप पैरामीटर और `options=-c org=...` के माध्यम से पास किया जाता है।
2. `--user role@org` कंपोजिट रोल नाम को सीधे सर्वर को रिज़ॉल्यूशन के लिए पास करता है।
3. TLS SNI `--host` का उपयोग करता है; जब कोई सर्टिफ़िकेट `<org>.domain` परंपरा को ओवरराइड करता है, तो सर्वर सबसे बाएँ लेबल से org को रिज़ॉल्व करता है।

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

`default_org_timeout` केवल तभी `statement_timeout` के लिए फ़ॉलबैक के रूप में काम करता है जब `org create` / `org set-timeout` में कोई टाइमआउट पैरामीटर स्पष्ट रूप से निर्दिष्ट नहीं किया गया हो। CLI कोई वैश्विक कठोर सीमा लागू नहीं करता है; प्रभावी सीमा org, डेटाबेस, रोल और सेशन परतों में सबसे छोटा गैर-शून्य मान होती है।

## सबकमांड

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` को दोहराया जा सकता है। इंटरैक्टिव मोड में, स्टेटमेंट `;` पर समाप्त होते हैं, और `\q`, `quit`, या `exit` सेशन को समाप्त करते हैं। `RowDescription` और `DataRow` को प्रोटोकॉल लेयर द्वारा सीधे पार्स किया जाता है; टेबल मोड कॉलम की चौड़ाई की गणना करने के लिए रो इकट्ठा करता है; CSV / JSON भी समर्थित हैं।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डिफ़ॉल्ट रूप से केवल लोड करता है; यदि keyspace गायब है, तो `POST /pd/api/v2/keyspaces` अनुरोध जारी करने के लिए `--auto-create` जोड़ें। `state` तब गैर-शून्य एक्ज़िट कोड लौटाता है जब स्टेट `ENABLED` नहीं होता है।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` वर्तमान सेशन में `SET anydb.org` निष्पादित करता है और प्रक्रिया समाप्त होने के बाद यह स्थायी नहीं रहता है; बाद के कमांड को स्पष्ट रूप से `--org acme` पास करना चाहिए।

टाइमआउट पैरामीटर `ms`, `s`, `m`, `h`, और `d` सफिक्स का समर्थन करते हैं, जिससे `CREATE ORG ... WITH (...)` या `ALTER ORG ... SET (...)` उत्पन्न होता है।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

जब `SET` वर्तमान org क्षमता से अधिक हो जाता है या किसी intra-org क्षमता को `0` पर सेट करता है, तो सर्वर `42501` लौटाता है; CLI इसे जैसा है वैसा ही प्रदर्शित करता है और मान को कम करने या `OrgAdmin` से संपर्क करने का सुझाव देता है। `RESET` के कारण चाइल्ड लेयर org क्षमता को फिर से इनहेरिट कर लेता है।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल्स `SYS_META_ROLE` (भौतिक तालिका 14) में संग्रहीत होते हैं और org के अनुसार अलग-अलग होते हैं; समान नाम वाला रोल अन्य orgs में अदृश्य होता है। `--conn-limit` और टाइमआउट क्षमताएं भी org की ऊपरी सीमा द्वारा सीमित होती हैं।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) के माध्यम से कीसेट पेजिंग करता है, और O(1) मेमोरी के साथ पंक्ति-दर-पंक्ति स्ट्रीमिंग में 256-बिट नियतात्मक XOF हैश (`ihash`) की गणना करता है। प्रत्येक ब्लॉक पंक्ति संख्या और हैश की तुलना करता है; पहली विसंगति पर यह सत्यापित की गई पंक्तियों की संख्या आउटपुट करता है और गैर-शून्य एक्जिट कोड लौटाता है। `--sslmode` / `--no-tls` दोनों सिरों पर एक साथ लागू होते हैं।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, और `pg_billing_usage_daily` पर केवल-पढ़ने योग्य क्वेरीज़। जब ग्लोबल फॉर्मेट `table` होता है तो `export` स्वचालित रूप से CSV पर वापस चला जाता है; JSON के रूप में एक्सपोर्ट करने के लिए `--format json` का उपयोग करें।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमिक रूप से PD संस्करण, API v2 कीस्पेस स्थिति, क्षेत्र संख्या, स्टोर सूची (यदि PD द्वारा प्रदान किया गया हो तो `slow_score` सहित), और PostgreSQL पोर्ट पर प्लेनटेक्स्ट कनेक्टिविटी तथा `SSLRequest` प्रतिक्रिया की जाँच करता है। जब PD, TiKV (क्षेत्र संख्या या स्टोर स्थिति), या PostgreSQL जाँच विफल हो जाती है, या कोई कीस्पेस अनुपस्थित या अक्षम हो, कोई स्टोर ऑफलाइन या टॉम्बस्टोन्ड हो, या `slow_score` 1 से अधिक हो, तो गैर-शून्य एग्ज़िट कोड लौटाया जाता है; फिर भी पूर्ण निदान आउटपुट उत्पन्न किया जाता है।

## TLS नोट्स

- `disable`: केवल प्लेनटेक्स्ट `StartupMessage` भेजता है।
- `allow`: पहले प्लेनटेक्स्ट `StartupMessage` भेजता है; यदि सर्वर इसे अस्वीकार करे (जैसे, `28000`), तो पुनः कनेक्ट करता है और `SSLRequest` के माध्यम से TLS में अपग्रेड करता है। libpq के अनुरूप।
- `prefer`: पहले `SSLRequest` भेजता है; यदि सर्वर स्वीकार करता है तो TLS में अपग्रेड करता है, यदि अस्वीकार करता है या हैंडशेक विफल होता है तो प्लेनटेक्स्ट पर वापस आ जाता है।
- `require`: TLS अपग्रेड अनिवार्य है, परंतु प्रमाणपत्र सत्यापित नहीं किया जाता (libpq सिमैंटिक्स के अनुरूप)।
- `verify-ca`: प्रमाणपत्र श्रृंखला सत्यापित करता है परंतु होस्टनाम नहीं; `verify-full`: श्रृंखला और होस्टनाम दोनों सत्यापित करता है। रूट प्रमाणपत्र सर्वप्रथम `SSL_CERT_FILE` से पढ़ा जाता है; अन्यथा, सामान्य सिस्टम बंडल (Debian, RHEL, Alpine, तथा अन्य पथ) को क्रमशः जाँचा जाता है, अंतिम रूप से `SSL_CERT_DIR` निर्देशिका पर वापसी।

## ज्ञात सीमाएँ

- `repl slot-status` `pg_replication_slots` से कच्चा LSN आउटपुट करता है; `pgoutput` और TiKV `ResolvedTs` की एंड-टू-एंड लेटेंसी के लिए TiKV/CDC रनटाइम से सीधा कनेक्शन आवश्यक है, जिसे यह CLI स्थापित नहीं करता।
- `doctor` PD, कीस्पेस, कुल क्षेत्र संख्या, स्टोर स्वास्थ्य (PD द्वारा प्रदर्शित `slow_score` सहित), और PG पोर्ट पहुँच की रिपोर्ट करता है; प्रति-तालिका क्षेत्र वितरण और हॉटस्पॉट चिह्निकरण के लिए अतिरिक्त PD सांख्यिकी इंटरफ़ेस आवश्यक हैं।

## परीक्षण

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षण कवरेज:

- `clap_args` पार्सिंग, `serde_nt` कॉन्फ़िगरेशन प्राथमिकता, `--sslmode` / `--no-tls`, और `role@org` लक्ष्य प्रारूपण।
- SQL जनरेशन, अवधि पार्सिंग, JSON/CSV प्रारूपण, और हैश चंकिंग लॉजिक।
- `pg/net` लीसनेर पर आधारित एक हल्का मोक PG Wire रिस्पॉन्डर: क्लियरटेक्स्ट और SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `org create` DDL पास-थ्रू सत्यापन, और `42501` पास-थ्रू।
- `sslmode=allow` प्लेनटेक्स्ट को `28000` के साथ अस्वीकार किए जाने के बाद पुनः कनेक्ट कर TLS में अपग्रेड करता है; `hash_page` त्रुटि के बाद भी कनेक्शन पुनर्योग्य रहता है।
- यह PD और PG एंडपॉइंट्स का अनुकरण करता है ताकि यह सत्यापित किया जा सके कि जब कोई Store ऑफलाइन या ओवरलोडेड हो, क्षेत्रों की संख्या अनुपस्थित हो, या आवश्यक TLS अस्वीकार कर दिया जाए, तो `doctor` एक गैर-शून्य एक्जिट कोड लौटाता है।
