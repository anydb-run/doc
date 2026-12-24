# anydb_cli

`anydb` ही anydb ची एककृत कमांड-लाइन प्रवेश आहे: ती PostgreSQL v3 साठी शुद्ध Rust इंटरअॅक्टिव्ह क्लायंट असून, तसेच संस्था, डेटाबेस, भूमिका, प्रतिलिपि आणि बिलिंग यांसाठी एक सखोल ऑपरेशन्स टूल आहे. या बिनरीचे नाव `anydb` आहे, crate चे नाव `anydb_cli` आहे, आणि `app/embed` वर अवलंबित्व उद्दिष्टाने टाळले आहे, त्यामुळे इम्बेडेड इंजिनसोबत समांतर बिल्ड करता येते.

प्रोटोकॉल स्तराने [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) मधील फ्रेम ऍक्झरे आणि TLS प्रसारण, तसेच [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) मधील स्टार्टअप पॅकेट, SCRAM-SHA-256, `RowDescription` आणि `DataRow` इन्कोडिंग/डेकोडिंग थेट पुनर्वापरली आहेत. कि-स्पेस आणि हेल्थचेक कमांड्स PD HTTP API v2 द्वारे ऐकू येतात, TiKV क्लायंट रनटाइम सुरू करण्याची आवश्यकता नाही.

## वैशिष्ट्ये

- एका-कॉअर `hio` रनटाइम खाली, कनेक्शन, TLS आणि PD HTTP विनंती सध्याच्या कॉअरवर प्रक्रिया केली जातात; विविध थ्रेडमध्ये स्थिती साधारण नाही.
- `clap_args` कमांड लाइन पार्सिंग करतो, आणि `--version` / `--help` साठी स्वयंचलित मदत पाने देतो; प्रत्येक सबकमांडकडे स्वतंत्र मदत पान आहे.
- `serde_nt` NestedText कॉन्फिगरेशन वाचण्यासाठी वापरले जाते; प्राधान्यक्रम निश्चित आहे: कमांड लाइन > पर्यावरण चल > `.nt` फाइल > डीफॉल्ट मूल्य.
- प्रमाणीकरणासाठी प्लेनटेक्स्ट, MD5 व SCRAM-SHA-256 (RFC 5802 / 7677) समर्थित आहेत.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` व `--no-tls` ट्रान्समिशन सुरक्षा नियंत्रित करण्यासाठी वापरले जातात; यामध्ये `--no-tls` चे प्राधान्य सर्वाधिक आहे.
- निकाल एकत्रितपणे एलाइन टेबल, CSV किंवा JSON फॉरमॅटमध्ये दिली जातात; JSON मध्ये, पूर्णांक, दशांश व बूलीअन मूल्यांचे मूळ प्रकार जतन केले जातात, इतर सर्व मूल्ये स्ट्रिंग स्वरूपात दिली जातात.
- सर्व्हरने `42501` परतवले असता, प्रक्रिया गैर-शून्य exit code ने संपते आणि एक क्रियाशील HINT सूचना छापली जाते.

## बिल्ड आणि रन

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

तुम्ही थेट चालू शकता:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## जागतिक पर्याय

| पर्याय | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd पत्ता, डिफॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट, डिफॉल्ट `5432` |
| `--user <USER>` | लॉगिन रोल, `role@org` स्वरूपात लिहिता येते |
| `--password <PASSWORD>` | पासवर्ड; दिला नसल्यास `PGPASSWORD` वाचले जाते |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--org <ORG>` | सेशन ऑरगनायझेशन; `role@org` मधील ऑर्गनायझेशन पेक्षा याचे प्राधान्य अधिक आहे |
| `--keyspace-prefix <PREFIX>` | API v2 कीस्पेस उमेद; डीफॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पत्ता, डिफॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | प्लेनटेक्स्ट ट्रान्समिशन لازिम करतो, `sslmode` दुर्लक्षित करते |
| `--format <FORMAT>` | `table`, `json`, `csv`; डीफॉल्ट `table` |
| `--config <PATH>` | एक `.nt` कॉन्फिगरेशन फाइल वाचते |

स्पष्टपणे दिलेले `--keyspace-prefix` हे `keyspace` स्टार्टअप पॅरामीटर म्हणून anydbd कडे दिले जाते, तसेच `keyspace` / `doctor` सबकमांड PD API v2 वापरण्यासाठीही वापरले जाते.

लॉगिन रूटिंग `pg/server` शी समान आहे:

1. `--org` हे `org` स्टार्टअप पॅरामीटर व `options=-c org=...` मधून दिला जातो.
2. `--user role@org` या संयुक्त रोल नावाचे सरळ सर्व्हरकडे विश्लेषणासाठी दिले जाते.
3. TLS SNI साठी `--host` वापरले जाते; प्रमाणपत्रात `<org>.domain` अनुवर्तन आढळल्यास, सर्व्हर सर्वात डावी लेबलमधून org ओळखतो.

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

`default_org_timeout` हे फक्त `org create` / `org set-timeout` मध्ये स्पष्टपणे टाइमआउट पॅरामीटर दिले नसल्यास, `statement_timeout` साठी रिझर्व्ह मूल्य म्हणून वापरले जाते. CLI मध्ये जागतिक कठोर मर्यादा नसते; प्रत्यक्ष लागू मर्यादा ही org, डेटाबेस, रोल व सेशन या पातळींमध्ये सर्वात कमी गैर-शून्य मूल्य आहे.

## सबकमांड्स

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` पुन्हा वापरले जाऊ शकते. इंटरॅक्टिव्ह मोडमध्ये, विधाने `;` ने संपतात, `\q`, `quit` किंवा `exit` ने सेशन संपवता येते. `RowDescription` व `DataRow` प्रोटोकॉल पातळीवर सरळ विश्लेषित केले जातात; टेबल मोड ओळी गोळा करून कॉलन रुंदी काढतो; CSV / JSON फॉरमॅटसही समर्थित आहेत.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डीफॉल्ट रितीने फक्त लोडिंग कृती चालवते; कीस्पेस नसल्यास `--auto-create` जोडून `POST /pd/api/v2/keyspaces` विनंती पाठवता येते. स्थिती `ENABLED` नसल्यास, `state` गैर-शून्य exit code परतवतो.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` हे सध्याच्या सेशनमध्ये `SET anydb.org` चालवते, पण ती सेटिंग प्रक्रिया संपल्यानंतर जतन होत नाही; पुढील कमांडमध्ये स्पष्टपणे `--org acme` द्यावे.

टाइमआउट पॅरामीटरांना `ms`, `s`, `m`, `h` व `d` सUFFIX समर्थित आहेत, जे `CREATE ORG ... WITH (...)` किंवा `ALTER ORG ... SET (...)` तयार करतात.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

जेव्हा `SET` ने सध्याच्या ऑरगनायझेशनच्या मर्यादेवरील मूल्य ठेवते, किंवा अंतर्गत मर्यादा `0` ठेवते, तेव्हा सर्व्हर `42501` परतवतो; CLI हा त्रुटी तशाच दाखवतो व मूल्य कमी करण्याचा किंवा `OrgAdmin` ला संपर्क साधण्याचा सल्ला देतो. `RESET` मुळे उप-पातळी पुन्हा ऑरगनायझेशन मर्यादा वारसा करत आहे.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल `SYS_META_ROLE` (भौतिक टेबल 14) मध्ये साठवले जातात व ऑरगनायझेशन प्रमाणे वेगळे ठेवले जातात; नाव समान असलेले रोल इतर ऑरगनायझेशनमध्ये दिसत नाहीत. `--conn-limit` व टाइमआउट मर्यादाही ऑरगनायझेशन मर्यादेखाली प्रतिबंधित आहेत.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` हे `ORDER BY <pk>` (म्हणजे `WHERE (pk...) > (last_pk...)`) द्वारे की-सेट पेजिनेशन करतो, O(1) मेमरीमध्ये ओळ-दर-ओळ २५६-बिट निश्चित XOF हॅश (`ihash`) स्ट्रीमिंगमध्ये काढतो. प्रत्येक ब्लॉकमध्ये ओळींची संख्या व हॅश मूल्य तुलना केली जाते; पहिल्यांदा फरक सापडल्यास, तपासलेल्या ओळींची संख्या छापली जाते व गैर-शून्य exit code परतवला जातो. `--sslmode` / `--no-tls` दोन्ही पक्षांना लागू होते.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` आणि `pg_billing_usage_daily` यांवरील केवळ-वाचन क्वेरी. ग्लोबल फॉरमॅट `table` असताना, `export` आपोआप CSV मध्ये परतो; `--format json` वापरून JSON मध्ये निर्यात करता येते.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD आवृत्ती, API v2 की-स्पेस स्थिती, Region संख्या, Store सूची (PD ने `slow_score` दिल्यास तीसुद्धा तपासा) आणि PostgreSQL पोर्टवरील प्लेन-टेक्स्ट कनेक्शन व `SSLRequest` प्रतिसाद क्रमाने तपासा. PD, TiKV (Region संख्या किंवा Store स्थिती) किंवा PostgreSQL प्रोबमध्ये अपयश आल्यास, की-स्पेस अनुपस्थित/निष्क्रिय असल्यास, Store ऑफलाइन/ट्रेबलझाईन्ड असल्यास किंवा `slow_score` 1 पेक्षा जास्त असल्यास, प्रोग्राम शून्येतर एग्झिट कोड परत करेल; परंतु संपूर्ण निदान आउटपुट तरीही तयार केले जाईल.

## TLS संबंधी सूचना

- `disable`: केवळ प्लेन-टेक्स्ट `StartupMessage` पाठवा.
- `allow`: प्रथम प्लेन-टेक्स्ट `StartupMessage` पाठवा; सर्व्हरने नाकारल्यास (उदा. `28000` परत केल्यास), पुन्हा कनेक्ट करून `SSLRequest` मधून TLS वर अपग्रेड करा. libpq च्या वर्तनाशी सुसंगत.
- `prefer`: प्रथम `SSLRequest` पाठवा; सर्व्हरने स्वीकारल्यास TLS वर अपग्रेड करा, नाकारल्यास किंवा हँडशेक अपयशी झाल्यास प्लेन-टेक्स्ट कनेक्शनवर परत या.
- `require`: TLS वर अपग्रेड करणे अनिवार्य, परंतु प्रमाणपत्रांची पडताळणी करू नका (libpq च्या अर्थविषयाशी सुसंगत).
- `verify-ca`: प्रमाणपत्र-शृंखला पडताळा, परंतु होस्टनेमची पडताळणी करू नका; `verify-full`: प्रमाणपत्र-शृंखला आणि होस्टनेम दोन्हींची पडताळणी करा. प्रथम `SSL_CERT_FILE` मधून रूट प्रमाणपत्र वाचा; सापडले नसल्यास क्रमाने सामान्य सिस्टम प्रमाणपत्र-पॅकेजेस (Debian, RHEL, Alpine आणि इतर पथ) वापरून पाहा, शेवटी `SSL_CERT_DIR` डायरेक्टरीवर परत या.

## ज्ञात मर्यादा

- `repl slot-status` हे `pg_replication_slots` मधील मूळ LSN देते; `pgoutput` आणि TiKV `ResolvedTs` यांचा एंड-टू-एंड विलंब थेट TiKV/CDC रनटाइमशी कनेक्ट करून मोजण्याची गरज असते, पण हे CLI असे कनेक्शन स्थापित करत नाही.
- `doctor` हे PD, की-स्पेस, एकूण Region संख्या, Store आरोग्यस्थिती (PD ने दिलेले `slow_score` समावेशक) आणि PG पोर्ट पोहोचक्षमता अहवाल देते; तालिका-स्तरीय Region वितरण व हॉटस्पॉट शोधण्यासाठी अतिरिक्त PD सांख्यिकी इंटरफेस आवश्यक.

## चाचण्या

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

चाचणी व्याप्ती:

- `clap_args` पार्सिंग, `serde_nt` कॉन्फिग प्राधान्यक्रम, `--sslmode` / `--no-tls` आणि `role@org` लक्ष्य फॉरमॅट.
- SQL निर्मिती, अवधी पार्सिंग, JSON/CSV फॉरमॅटिंग आणि हॅश-चंकिंग लॉजिक.
- `pg/net` लिसनरवर आधारित हलका PG Wire अनुकरण प्रतिसाददाता: प्लेन-टेक्स्ट व SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `org create` DDL पारदर्शक सत्यापन आणि `42501` पारदर्शकता समर्थित.
- `sslmode=allow` प्लेन-टेक्स्ट कनेक्शन `28000` त्रुटीमुळे नाकारल्यानंतर पुन्हा कनेक्ट करून TLS वर अपग्रेड करते; `hash_page` त्रुटी घडली तरीही कनेक्शन पुनर्वापरता येते.
- PD आणि PG एंडपॉइंट्सचे अनुकरण करून, Store ऑफलाइन किंवा ओव्हरलोड असताना, Region गणना अनुपस्थित असताना किंवा आवश्यक TLS नाकारले गेल्यास `doctor` शून्येतर एग्झिट कोड परत करते की नाही याची पडताळणी करा.
