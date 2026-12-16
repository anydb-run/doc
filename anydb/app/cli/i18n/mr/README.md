# anydb_cli

`anydb` हा anydb साठीचा एकीकृत कमांड-लाइन प्रवेशबिंदू आहे: हा PostgreSQL v3 साठीचा शुद्ध-Rust इंटरॅक्टिव्ह क्लायंट तसेच संस्था, डेटाबेस, भूमिका, प्रतिकृतीकरण आणि बिलिंगसाठीचे सर्वसमावेशक संचालन साधन आहे. बाइनरीचे नाव `anydb`, क्रेटचे नाव `anydb_cli` असून, एम्बेडेड इंजिनसोबत समांतरपणे बिल्ड करता यावे म्हणून तो जाणीवपूर्वक `app/embed` वर अवलंबून राहत नाही.

प्रोटोकॉल स्तर [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) मधील फ्रेमिंग आणि TLS ट्रान्सपोर्ट तसेच [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) मधील स्टार्टअप पॅकेट्स, SCRAM-SHA-256, `RowDescription` आणि `DataRow` यांचे एन्कोडिंग/डिकोडिंग थेट पुनःवापरतो. कीस्पेस आणि हेल्थ-चेक कमांड्स PD HTTP API v2 वाटून पोहोचतात; त्यासाठी TiKV क्लायंट रनटाइम सुरू करण्याची आवश्यकता नसते.

## वैशिष्ट्ये

- एका-कोर `hio` रनटाइमवर कनेक्शन्स, TLS आणि PD HTTP विनंत्या सर्व सध्याच्या कोरवरच हाताळल्या जातात; थ्रेड्समध्ये कोणताही सामायिक स्टेट नसतो.
- `clap_args` कमांड-लाइन पार्सिंग हाताळते आणि स्वयंचलित `--version` / `--help` ला समर्थन देते; प्रत्येक सबकमांडसाठी स्वतंत्र मदतपृष्ठ उपलब्ध आहे.
- `serde_nt` NestedText कॉन्फिगरेशन वाचते; प्राधान्यक्रम निश्चितपणे कमांड लाइन > पर्यावरण चल > `.nt` > डिफॉल्ट असा असतो.
- प्रमाणीकरणात क्लिअरटेक्स्ट, MD5 आणि SCRAM-SHA-256 (RFC 5802 / 7677) यांना समर्थन आहे.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` आणि `--no-tls` यांनी ट्रान्सपोर्ट सुरक्षितता नियंत्रित केली जाते; `--no-tls` ला सर्वाधिक प्राधान्य असते.
- परिणाम सुसंगतपणे संरेखित टेबल्स, CSV किंवा JSON स्वरूपात आउटपुट केले जातात; JSON मध्ये पूर्णांक, दशांश आणि बूलियन मूल्ये त्यांचे मूळ प्रकार जतन करतात, तर इतर सर्व मूल्ये स्ट्रिंग्स म्हणून प्रसारित केली जातात.
- सर्व्हरकडून `42501` परत मिळाल्यास प्रक्रिया शून्येतर कोडसह बंद होते आणि कार्यवाही करण्यायोग्य HINT प्रिंट करते.

## बिल्ड आणि रन

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

तुम्ही ते थेटही चालवू शकता:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## जागतिक पर्याय

| पर्याय | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd पत्ता, डिफॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफॉल्ट `5432` |
| `--user <USER>` | लॉगिन भूमिका, जी `role@org` अशी लिहिता येते |
| `--password <PASSWORD>` | पासवर्ड; दिले नसल्यास `PGPASSWORD` वाचते |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--org <ORG>` | सत्र संस्था; `role@org` मधील संस्थेपेक्षा याला अधिक प्राधान्य असते |
| `--keyspace-prefix <PREFIX>` | API v2 कीस्पेस प्रीफिक्स, डिफॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पत्ता, डिफॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` दुर्लक्षित करून क्लेअरटेक्स बळकट करा |
| `--format <FORMAT>` | `table`, `json`, `csv`; डीफॉल्ट `table` |
| `--config <PATH>` | एक `.nt` कॉन्फिगरेशन फाइल वाचते |

स्पष्टपणे दिलेला `--keyspace-prefix` anydbd ला `keyspace` स्टार्टअप पॅरामीटर म्हणून पाठवला जातो आणि एकाच वेळी `keyspace` / `doctor` सबकमांड्सद्वारे PD API v2 वर प्रवेश करण्यासाठी वापरला जातो.

लॉगिन रूटिंग `pg/server` शी जुळलेली आहे:

1. `--org` हा `org` स्टार्टअप पॅरामीटर आणि `options=-c org=...` द्वारे पाठवला जातो.
2. `--user role@org` हे संयुक्त रोल नाव थेट सर्व्हरकडे रिझॉल्यूशनसाठी पाठवते.
3. TLS SNI मध्ये `--host` वापरले जाते; प्रमाणपत्राच्या `<org>.domain` पद्धतीला ओलांडल्यास, सर्व्हर सर्वात डाव्या लेबलावरून org रिझॉल्व करतो.

## कॉन्फिगरेशन फाइल्स

NestedText कॉन्फिगरेशनचे उदाहरण:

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

`default_org_timeout` हा `statement_timeout` साठी फॉलबॅक म्हणून काम करतो, फक्त `org create` / `org set-timeout` मध्ये कोणतेही टाइमआउट पॅरामीटर स्पष्टपणे नमूद केलेले नसताना. CLI कोणतीही जागतिक कठोर मर्यादा लादत नाही; प्रभावी मर्यादा म्हणजे org, डेटाबेस, रोल आणि सेशन या स्तरांमधील सर्वात लहान शून्येतर मूल्य.

## सबकमांड्स

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` पुनरावृत्तीयोग्य आहे. इंटरॅक्टिव्ह मोडमध्ये, स्टेटमेंट्स `;` वर संपतात आणि `\q`, `quit` किंवा `exit` यांनी सेशन समाप्त होते. `RowDescription` आणि `DataRow` प्रोटोकॉल लेअरद्वारे थेट पार्स केले जातात; टेबल मोडमध्ये कॉलमची रुंदी मोजण्यासाठी रो कलेक्ट केले जातात; CSV / JSON सुद्धा समर्थित आहेत.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डीफॉल्टनुसार केवळ लोड करतो; keyspace उपलब्ध नसल्यास, `POST /pd/api/v2/keyspaces` विनंती करण्यासाठी `--auto-create` जोडा. स्थिती `ENABLED` नसल्यास `state` शून्येतर एग्झिट कोड परत करतो.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` सध्याच्या सेशनमध्ये `SET anydb.org` चालवतो आणि प्रक्रिया समाप्त झाल्यानंतर टिकत नाही; पुढील कमांड्सनी स्पष्टपणे `--org acme` पास करावे.

टाइमआउट पॅरामीटर्समध्ये `ms`, `s`, `m`, `h` आणि `d` सफिक्सेसचा आधार आहे, ज्यामुळे `CREATE ORG ... WITH (...)` किंवा `ALTER ORG ... SET (...)` तयार होते.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

जेव्हा `SET` सध्याच्या org क्षमतेपेक्षा जास्त होते किंवा intra-org क्षमता `0` वर सेट केली जाते, तेव्हा सर्व्हर `42501` परत करतो; CLI ते तसेच प्रदर्शित करते आणि मूल्य कमी करण्याचा किंवा `OrgAdmin` संपर्क साधण्याचा सल्ला देते. `RESET` केल्याने चिल्ड लेयर org क्षमता पुन्हा इन्हेरिट करते.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल्स `SYS_META_ROLE` (भौतिक टेबल 14) मध्ये संग्रहित केले जातात आणि org नुसार वेगळे ठेवले जातात; समान नाव असलेला रोल इतर org मध्ये दिसत नाही. `--conn-limit` आणि टाइमआउट क्षमताही org कमाल मर्यादेनुसार मर्यादित असतात.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` हे `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) द्वारे कीसेट पेजिनेशन करते, प्रत्येक ओळीने प्रवाहितपणे O(1) मेमरीसह 256-बिट नियतात्मक XOF हॅश (`ihash`) काढते. प्रत्येक ब्लॉकमध्ये ओळींची संख्या आणि हॅशची तुलना केली जाते; पहिल्या विसंगतीत सत्यापित ओळींची संख्या प्रदर्शित होते आणि शून्येतर एग्झिट कोड परत केला जातो. `--sslmode` / `--no-tls` दोन्ही टोकांवर एकाच वेळी लागू होतात.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` आणि `pg_billing_usage_daily` वर केवळ-वाचनाच्या क्वेरीज. जागतिक फॉरमॅट `table` असल्यास `export` आपोआप CSV वर जाते; JSON मध्ये एक्सपोर्ट करण्यासाठी `--format json` वापरा.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD आवृत्ती, API v2 कीस्पेस स्थिती, प्रदेशांची संख्या, स्टोअर यादी (PD द्वारे प्रदान केल्यास `slow_score` समाविष्ट) आणि PostgreSQL पोर्टवरील प्लेनटेक्स्ट कनेक्टिव्हिटी तसेच `SSLRequest` प्रतिसाद — यांची क्रमवार तपासणी केली जाते. PD, TiKV (प्रदेशांची संख्या किंवा स्टोअर स्थिती), किंवा PostgreSQL प्रोब्समध्ये अपयश आल्यास; कीस्पेस अनुपस्थित किंवा निष्क्रिय असल्यास; स्टोअर ऑफलाइन किंवा टॉम्बस्टोन्ड असल्यास; किंवा `slow_score` 1 पेक्षा जास्त झाल्यास — शून्येतर निर्गमन कोड परत केला जातो; तथापि, संपूर्ण निदान आउटपुट तरीही तयार केले जाते.

## टिपण

- `disable`: केवळ प्लेनटेक्स्ट `StartupMessage` पाठवते.
- `allow`: प्रथम प्लेनटेक्स्ट `StartupMessage` पाठवते; सर्व्हरने ते नाकारल्यास (उदा., `28000`), पुन्हा कनेक्ट होऊन `SSLRequest` द्वारे TLS मध्ये अपग्रेड करते. libpq शी सुसंगत.
- `prefer`: प्रथम `SSLRequest` पाठवते; सर्व्हरने स्वीकारल्यास TLS मध्ये अपग्रेड करते, नाकारल्यास किंवा हँडशेक अपयशी झाल्यास प्लेनटेक्स्टवर परतते.
- `require`: TLS अपग्रेड अनिवार्य आहे, परंतु प्रमाणपत्राची सत्यापिती केली जात नाही (libpq सिमॅन्टिक्सशी सुसंगत).
- `verify-ca`: प्रमाणपत्राची साखळी सत्यापित करते, परंतु होस्टनावाची नाही; `verify-full`: साखळी आणि होस्टनाव दोन्ही सत्यापित करते. मूळ प्रमाणपत्र प्रथम `SSL_CERT_FILE` मधून वाचले जाते; अन्यथा, सामान्य सिस्टम बंडल्स (Debian, RHEL, Alpine आणि इतर पथे) क्रमवार तपासले जातात, आणि शेवटी `SSL_CERT_DIR` डायरेक्टरीवर परती केली जाते.

## ज्ञात मर्यादा

- `repl slot-status` हे `pg_replication_slots` मधील कच्चा LSN आउटपुट करते; `pgoutput` आणि TiKV `ResolvedTs` साठी एंड-टू-एंड लेटन्सीमध्ये TiKV/CDC रनटाइमशी थेट कनेक्शन आवश्यक असते, जे या CLI द्वारे स्थापित केले जात नाही.
- `doctor` हे PD, कीस्पेस, एकूण प्रदेशांची संख्या, स्टोअरची आरोग्यस्थिती (PD द्वारे उपलब्ध करून दिलेला `slow_score` समाविष्ट) आणि PG पोर्टची पोहोचक्षमता यांचा अहवाल देते; प्रत्येक टेबलचे प्रदेश वितरण आणि हॉटस्पॉट शोधण्यासाठी अतिरिक्त PD सांख्यिकी इंटरफेस आवश्यक आहेत.

## चाचण्या

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

चाचणी व्याप्ती:

- `clap_args` पार्सिंग, `serde_nt` कॉन्फिगरेशन प्राधान्यक्रम, `--sslmode` / `--no-tls`, आणि `role@org` लक्ष्य स्वरूपण.
- SQL निर्मिती, कालावधी पार्सिंग, JSON/CSV स्वरूपण आणि हॅश चंकिंग लॉजिक.
- `pg/net` लिसनरवर आधारित एक हलका मॉक PG Wire रिस्पॉन्डर: क्लिअरटेक्स्ट आणि SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `org create` DDL पास-थ्रू सत्यापिती, आणि `42501` पास-थ्रू.
- `sslmode=allow` हे प्लेनटेक्स्ट `28000` सह नाकारल्यानंतर पुन्हा कनेक्ट होऊन TLS मध्ये अपग्रेड करते; `hash_page` त्रुटीनंतरही कनेक्शन पुनर्वापरणीय राहते.
- एकाच ओळीवरील प्रत्येक मालमत्ता; मूल्यांमधील कोलन्सला एस्केप करू नका; उद्धरणचिन्हे/संख्या/टिप्पण्या जोडू किंवा काढू नका; वाक्यांचा अंतिम विरामचिह्न मूळ मजकूरातीलच ठेवा
