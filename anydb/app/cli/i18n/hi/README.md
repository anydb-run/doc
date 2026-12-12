# anydb_cli

`anydb` anydb का एकीकृत कमांड-लाइन एंट्री पॉइंट है: यह शुद्ध Rust में लागू PostgreSQL v3 इंटरैक्टिव क्लाइंट भी है, और टेनेंट, डेटाबेस, रोल, रेप्लिकेशन एवं बिलिंग के लिए वन-स्टॉप संचालन-रखरखाव उपकरण भी। बाइनरी का नाम `anydb` है, crate का नाम `anydb_cli` है, और इसे जानबूझकर `app/embed` पर निर्भर नहीं रखा गया, इसलिए इसे एम्बेडेड इंजन के साथ समानांतर बिल्ड किया जा सकता है।

प्रोटोकॉल परत [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) का फ्रेमिंग और TLS ट्रांसफर, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) का स्टार्टअप पैकेट, SCRAM-SHA-256, `RowDescription` तथा `DataRow` का एन्कोडिंग-डिकोडिंग सीधे पुन: उपयोग करती है। keyspace एवं निरीक्षण कमांड PD HTTP API v2 के माध्यम से एक्सेस किए जाते हैं, TiKV क्लाइंट रनटाइम शुरू करने की आवश्यकता नहीं है।

## विशेषताएँ

- सिंगल-कोर `hio` रनटाइम; कनेक्शन, TLS तथा PD HTTP अनुरोध सभी वर्तमान कोर पर पूर्ण होते हैं, क्रांस-थ्रेड साझा स्टेट नहीं होता।
- `clap_args` कमांड-लाइन पार्सिंग का कार्य करता है, स्वचालित `--version` / `--help` का समर्थन करता है; प्रत्येक सबकमांड का स्वतंत्र हेल्प पेज होता है।
- `serde_nt` NestedText कॉन्फ़िगरेशन पढ़ता है; प्राथमिकता क्रम निश्चित है: कमांड लाइन > पर्यावरण चर > `.nt` > डिफ़ॉल्ट मान।
- प्रमाणीकरण cleartext, MD5 एवं SCRAM-SHA-256 (RFC 5802 / 7677) का समर्थन करता है।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` एवं `--no-tls` ट्रांसमिशन सुरक्षा को नियंत्रित करते हैं; `--no-tls` की प्राथमिकता सर्वोच्च है।
- परिणाम एकसंथ रूप से संरेखित तालिका, CSV या JSON में आउटपुट किए जाते हैं; JSON में पूर्णांक, फ़्लोटिंग-पॉइंट एवं बूलियन मान अपने मूल प्रकार में बने रहते हैं, शेष स्ट्रिंग के रूप में आउटपुट होते हैं।
- जब सर्वर `42501` लौटाता है, प्रक्रिया गैर-शून्य कोड के साथ समाप्त होती है और कार्रवाई-योग्य HINT प्रिंट करती है।

## निर्माण एवं चालू करना

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

सीधे चलाया भी जा सकता है:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## वैश्विक विकल्प

| विकल्प | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd पता, डिफ़ॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफ़ॉल्ट `5432` |
| `--user <USER>` | लॉगिन रोल, इसे `role@tenant` के रूप में लिखा जा सकता है |
| `--password <PASSWORD>` | पासवर्ड; यदि नहीं दिया गया तो `PGPASSWORD` से पढ़ा जाता है |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--tenant <TENANT>` | सत्र टेनेंट; `role@tenant` में मौजूद टेनेंट से अधिक प्राथमिकता रखता है |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace उपसर्ग, डिफ़ॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पता, डिफ़ॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | बलपूर्वक cleartext, `sslmode` की उपेक्षा करें |
| `--format <FORMAT>` | `table`, `json`, `csv`, डिफ़ॉल्ट `table` |
| `--config <PATH>` | `.nt` कॉन्फ़िगरेशन फ़ाइल पढ़ें |

स्पष्ट रूप से दिया गया `--keyspace-prefix` स्टार्टअप पैरामीटर `keyspace` के रूप में anydbd को भेजा जाता है, और एक साथ `keyspace` / `doctor` सबकमांड को PD API v2 तक पहुँच भी मिलती है।

लॉगिन रूटिंग `pg/server` के अनुरूप है:

1. `--tenant` स्टार्टअप पैरामीटर `tenant` एवं `options=-c tenant=...` के माध्यम से पास किया जाता है।
2. `--user role@tenant` संयुक्त रोल नाम को सीधे सर्वर को पार्स करने हेतु सौंपता है।
3. TLS SNI `--host` का उपयोग करता है; प्रमाणपत्र `<tenant>.domain` अनुकूलन के अनुसार ओवरराइट होने पर, सर्वर सबसे बाएँ लेबल से टेनेंट प्राप्त करेगा।

## कॉन्फ़िगरेशन फ़ाइलें

NestedText कॉन्फ़िगरेशन का उदाहरण:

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

`default_tenant_timeout` केवल तब `statement_timeout` के लिए बैकस्टॉप के रूप में काम करता है जब `tenant create` / `tenant set-timeout` में कोई टाइमआउट पैरामीटर स्पष्ट रूप से न दिया गया हो। CLI कोई वैश्विक कठोर सीमा लागू नहीं करता; अंतिम सीमा टेनेंट, डेटाबेस, रोल एवं सत्र — इन चार स्तरों में से गैर-शून्य न्यूनतम मान से निर्धारित होती है।

## सबकमांड

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` को दोहराया जा सकता है। इंटरैक्टिव मोड में `;` से कथन समाप्त होता है, `\q`, `quit`, `exit` से बाहर निकला जाता है। `RowDescription` एवं `DataRow` को प्रोटोकॉल परत सीधे पार्स करती है; तालिका मोड कॉलम चौड़ाई की गणना हेतु पंक्तियाँ एकत्र करता है; CSV / JSON का समर्थन भी है।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डिफ़ॉल्ट रूप से केवल लोड करता है; अनुपस्थिति पर `--auto-create` जोड़ने से `POST /pd/api/v2/keyspaces` का मार्ग अपनाया जाता है। `state` स्थिति `ENABLED` न होने पर गैर-शून्य निकास कोड लौटाता है।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` वर्तमान सत्र में `SET anydb.tenant` निष्पादित करता है; प्रक्रिया समाप्त होने के बाद यह बरकरार नहीं रहता; बाद के कमांड में स्पष्ट रूप से `--tenant acme` पास करें।

टाइमआउट पैरामीटर `ms`, `s`, `m`, `h`, `d` प्रत्ययों का समर्थन करते हैं, और `CREATE TENANT ... WITH (...)` या `ALTER TENANT ... SET (...)` उत्पन्न करते हैं।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` वर्तमान टेनेंट की सीमा से परे जा रहा हो या टेनेंट की सीमा को `0` पर सेट किया जा रहा हो, तो सर्वर `42501` लौटाता है; CLI इसे ज्यों का त्यों प्रदर्शित करता है और मान कम करने या `TenantAdmin` से संपर्क करने का सुझाव देता है। `RESET` से उप-स्तर टेनेंट की सीमा पुनः उत्तरादायी होता है।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल `SYS_META_ROLE` (भौतिक तालिका 14) में संग्रहीत होते हैं, टेनेंट के अनुसार पृथक किए जाते हैं; समान नाम वाले रोल अन्य टेनेंट में अदृश्य रहते हैं। `--conn-limit` एवं टाइमआउट सीमाएँ भी टेनेंट की ऊपरी सीमा से बंधी होती हैं।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` के आधार पर keyset पेजिंग करता है (`WHERE (pk...) > (last_pk...)`), पंक्ति-दर-पंक्ति स्ट्रीमिंग गणना 256-बिट निर्धारित XOF हैश (`ihash`), मेमोरी उपयोग O(1) है। प्रत्येक ब्लॉक में पंक्तियों की संख्या और हैश की तुलना की जाती है; पहला अंतर सत्यापित पंक्तियों की संख्या आउटपुट करता है और गैर-शून्य एग्ज़िट कोड लौटाना। `--sslmode` / `--no-tls` दोनों सिरों पर एक साथ लागू होता है।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

केवल-पठन क्वेरी `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` और `pg_billing_usage_daily`। जब ग्लोबल फ़ॉर्मेट `table` हो, `export` स्वतः CSV पर स्विच कर जाता है; JSON निर्यात करने के लिए `--format json` उपलब्ध है।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमशः PD संस्करण, API v2 keyspace की स्थिति, Region की संख्या, Store सूची (यदि PD द्वारा उपलब्ध कराया गया हो तो `slow_score` सहित), और PostgreSQL पोर्ट की प्लेन-टेक्स्ट कनेक्टिविटी तथा `SSLRequest` प्रतिक्रिया की जाँच करता है। यदि PD, TiKV (Region की संख्या या Store की स्थिति) या PostgreSQL की जाँच विफल होती है, या keyspace अनुपस्थित/अक्षम है, Store ऑफ़लाइन/ट्यूम्बल है, या `slow_score` 1 से अधिक है, तो गैर-शून्य एग्ज़िट कोड लौटाना; निदान परिणाम फिर भी पूर्ण रूप से आउटपुट किया जाता है।

## TLS विवरण

- `disable`: केवल प्लेन-टेक्स्ट `StartupMessage` भेजता है।
- `allow`: पहले प्लेन-टेक्स्ट `StartupMessage` भेजता है; सर्वर द्वारा अस्वीकृति (जैसे `28000`) पर पुनः कनेक्ट कर `SSLRequest` के माध्यम से TLS में अपग्रेड करता है। libpq के अनुरूप।
- `prefer`: पहले `SSLRequest` भेजता है; सर्वर स्वीकार करे तो TLS में अपग्रेड, अस्वीकृति या हैंडशेक विफलता पर प्लेन-टेक्स्ट पर वापसी।
- `require`: TLS में अपग्रेड अनिवार्य है, परंतु प्रमाणपत्र सत्यापन नहीं होता (libpq की सेमैंटिक्स के अनुरूप)।
- `verify-ca`: प्रमाणपत्र शृंखला का सत्यापन करता है पर होस्टनाम का नहीं; `verify-full`: प्रमाणपत्र शृंखला और होस्टनाम दोनों का सत्यापन करता है। रूट प्रमाणपत्र के लिए 우선 `SSL_CERT_FILE` पढ़ा जाता है; अन्यथा सामान्य सिस्टम बंडल (Debian, RHEL, Alpine आदि पाथ) क्रमशः जाँचे जाते हैं, अंत में `SSL_CERT_DIR` डायरेक्टरी पर वापसी।

## ज्ञात सीमाएँ

- `repl slot-status` `pg_replication_slots` का मूल LSN आउटपुट करता है; `pgoutput` एंड-टू-एंड देरी और TiKV `ResolvedTs` के लिए TiKV/CDC रनटाइम से प्रत्यक्ष कनेक्शन आवश्यक है, यह CLI उस कनेक्शन की स्थापना नहीं करता।
- `doctor` PD, keyspace, कुल Region संख्या, Store की स्वास्थ्य स्थिति (PD द्वारा प्रकट `slow_score` सहित) और PG पोर्ट की पहुँच-क्षमता दर्शाता है; तालिका-दर-तालिका Region वितरण और हॉटस्पॉट के लिए अतिरिक्त PD सांख्यिकी इंटरफ़ेस आवश्यक है।

## परीक्षण

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षण का दायरा:

- `clap_args` पार्सिंग, `serde_nt` कॉन्फ़िगरेशन प्राथमिकता, `--sslmode` / `--no-tls` तथा `role@tenant` टार्गेट फ़ॉर्मेटिंग।
- SQL जनरेशन, अवधि विश्लेषण, JSON/CSV फ़ॉर्मेटिंग और हैश ब्लॉकिंग लॉजिक।
- `pg/net` लिसनर का उपयोग करके बनाया गया हल्का mock PG Wire रिस्पॉन्डर: cleartext और SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `tenant create` DDL का यथार्थ सत्यापन, और `42501` पारदर्शी प्रसारण।
- `sslmode=allow` प्लेन-टेक्स्ट की `28000` द्वारा अस्वीकृति के बाद पुनः कनेक्ट कर TLS में अपग्रेड करता है; `hash_page` में त्रुटि के बाद भी कनेक्शन पुनः-उपयोग योग्य रहता है।
- PD और PG एंडपॉइंट का अनुकरण कर यह सत्यापित करता है कि ऑफ़लाइन या उच्च-भार Store, अनुपस्थित Region संख्या, या आवश्यक TLS की अस्वीकृति पर `doctor` गैर-शून्य एग्ज़िट कोड लौटाना।
