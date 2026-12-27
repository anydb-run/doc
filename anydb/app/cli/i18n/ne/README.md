# anydb_cli

`anydb` ले anydb को एकीकृत कमान्ड-लाइन प्रवेशबिन्दु हो: यो PostgreSQL v3 का लागि शुद्ध Rust मा लेखिएको अन्तरक्रियात्मक क्लाइन्ट भएर संस्था, डेटाबेस, भूमिका, प्रतिलिपिकरण र बिलिङका लागि सञ्चालन-राखरखाउ उपकरण पनि हो। यो बाइनरीको नाम `anydb` र crate को नाम `anydb_cli` राखिएको छ, र एम्बेडेड इन्जिनसँग समानान्तर बिल्ड गर्न सकियोस् भनेर जानाजानी `app/embed` मा निर्भरता राखिएको छैन।

प्रोटोकल तहले [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) मा रहेका फ्रेम प्रारूप र TLS ट्रान्समिसन, तथा [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) मा रहेका स्टार्टअप प्याकेट, SCRAM-SHA-256, `RowDescription` र `DataRow` को एन्कोडिङ/डिकोडिङ सिधै पुनःप्रयोग गर्छ।

## सुविधाहरू

- एकल-कोर `hio` रनटाइममा कनेक्सन र TLS ह्यान्डसेक दुवैलाई सोही कोरमा प्रशोधन गरिन्छ र विभिन्न थ्रेडहरूबीच अवस्था साझा गरिँदैन।
- `clap_args` ले कमाण्ड-लाइन पार्सिङ सम्हाल्छ र स्वचालित रूपमा `--version` / `--help` उपलब्ध गराउँछ; प्रत्येक सब-कमाण्डको छुट्टाछुट्टै सहायता पृष्ठ हुन्छ।
- `serde_nt` ले NestedText कन्फिग्रेसन पढ्छ; प्राथमिकताको क्रम निश्चित रूपमा यस्तो हुन्छ: कामाण्ड-लाइन > वातावरण चर > `.nt` फाइल > डिफल्ट मान।
- प्रमाणीकरणले प्लेनटेक्स्ट, MD5 र SCRAM-SHA-256 (RFC 5802 / 7677) समर्थन गर्छ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` र `--no-tls` ले ट्रान्समिसन सुरक्षा नियन्त्रण गर्छन्; यीमध्ये `--no-tls` को प्राथमिकता सबैभन्दा उच्च हुन्छ।
- परिणामहरू एकरूपताका साथ अलाइन गरिएको तालिका, CSV वा JSON प्रारूपमा आउटपुट गरिन्छन्; JSON मा पूर्णाङ्क, फ्लोटिङ-पोइन्ट सङ्ख्या र बुलियन मानहरू आफ्नै मूल प्रकारमा राखिन्छन्, जबकि बाँकी सबै मान स्ट्रिङका रूपमा आउटपुट गरिन्छन्।
- सर्भरले `42501` फिर्ता गर्दा प्रक्रिया गैर-शून्य एक्जिट कोडसँग समाप्त हुन्छ र कार्रवाई गर्न सकिने HINT सन्देश प्रिन्ट गर्छ।

## बिल्ड र चलाउने

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

यसलाई सिधै पनि चलाउन सकिन्छ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## विश्वव्यापी विकल्पहरू

- `--host <HOST>`: PostgreSQL / anydbd को ठेगाना, डिफल्ट `127.0.0.1`
- `--port <PORT>`: पोर्ट, डिफल्ट `5432`
- `--user <USER>`: लगइन भूमिका, यसलाई `role@org` को रूपमा लेख्न सकिन्छ
- `--password <PASSWORD>`: पासवर्ड; यदि प्रदान गरिएको छैन भने `PGPASSWORD` बाट पढिन्छ
- `--database <DATABASE>`: लक्ष्य डेटाबेस
- `--org <ORG>`: सत्रको संस्था; यसको प्राथमिकता `role@org` मा उल्लेख गरिएको संस्थाभन्दा उच्च हुन्छ
- `--keyspace-prefix <PREFIX>`: सबै इन्जिनले साझा गरिने कीस्पेस उपसर्ग, डिफल्ट `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: प्लेनटेक्स्ट ट्रान्समिसन अनिवार्य गरी `sslmode` लाई बेवास्ता गर्ने
- `--format <FORMAT>`: `table`, `json`, `csv`; डिफल्ट `table`
- `--config <PATH>`: `.nt` कन्फिगरेसन फाइल पढ्ने

स्पष्ट रूपमा प्रदान गरिएको `--keyspace-prefix` लाई `keyspace` स्टार्टअप प्यारामिटरका रूपमा anydbd मा पठाइन्छ।

लगइन रूटिङ `pg/server` सँग मेल खान्छ:

1. `--org` लाई `org` स्टार्टअप प्यारामिटर र `options=-c org=...` मार्फत पठाइन्छ।
2. `--user role@org` ले संयुक्त भूमिका-नामलाई पार्स गर्न सिधै सर्भरमा पठाउँछ।
3. TLS SNI का लागि `--host` प्रयोग गरिन्छ; प्रमाणपत्रले `<org>.domain` परम्परालाई समेटेको अवस्थामा सर्भरले सबैभन्दा बायाँपट्टिको ट्यागबाट org निकाल्छ।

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` लाई `org create` / `org set-timeout` मा टाइमआउट प्यारामिटर स्पष्ट रूपमा निर्दिष्ट नगरिएको अवस्थामा मात्र `statement_timeout` को ब्याकअप मानका रूपमा प्रयोग गरिन्छ। CLI ले कुनै वैश्विक कडा सीमा तोकेको छैन; वास्तवमा लागू हुने सीमा सङ्गठन, डेटाबेस, भूमिका र सत्रका तहहरूमध्ये सबैभन्दा सानो गैर-शून्य मान हो।

## उपकमांडहरू

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` लाई बारम्बार प्रयोग गर्न सकिन्छ। अन्तरक्रियात्मक मोडमा कथनहरू `;` ले समाप्त हुन्छन् र `\q`, `quit` वा `exit` ले सत्र अन्त्य गर्न सक्छ। `RowDescription` र `DataRow` लाई प्रोटोकल तहले सिधै पार्स गर्छ; तालिका मोडले कलमको चौडाइ गणना गर्न पङ्क्तिहरू सङ्कलन गर्छ; CSV / JSON प्रारूप पनि समर्थित छन्।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ले वर्तमान सत्रमा `SET anydb.org` कार्यान्वयन गर्छ, तर यो सेटिङ प्रक्रिया समाप्त भएपछि कायम रहँदैन; त्यसैले पछिका कमाण्डहरूले स्पष्ट रूपमा `--org acme` प्रदान गर्नुपर्छ।

टाइमआउट प्यारामिटरले `ms`, `s`, `m`, `h` र `d` प्रत्ययहरू समर्थन गर्छ र `CREATE ORG ... WITH (...)` वा `ALTER ORG ... SET (...)` उत्पन्न गर्छ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ले वर्तमान सङ्गठनको सीमा नाघेमा वा सङ्गठनभित्रको सीमा `0` मा सेट गरेमा सर्भरले `42501` फिर्ता गर्छ; CLI ले त्रुटिलाई जस्ताको तस्तै देखाउँछ र मान घटाउन वा `OrgAdmin` सम्पर्क गर्न सुझाव दिन्छ। `RESET` गर्दा उप-तहहरूले सङ्गठनको सीमा पुनः उत्तराधिकारस्वरूप प्राप्त गर्छन्।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

भूमिकाहरू `SYS_META_ROLE` (भौतिक तालिका 14) मा भण्डारण गरिन्छन् र सङ्गठनअनुसार पृथक् गरिन्छन्; एउटै नाम भएका भूमिकाहरू अन्य सङ्गठनमा देखिँदैनन्। `--conn-limit` र टाइमआउट सीमाहरू पनि सङ्गठनका सीमाअन्तर्गत रहन्छन्।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ले `ORDER BY <pk>` (अर्थात् `WHERE (pk...) > (last_pk...)`) मार्फत कीसेट पेजिङ गर्छ र O(1) मेमोरीमा पङ्क्ति-पङ्क्ति प्रवाहित गर्दै 256-बिट निश्चित XOF ह्याश (`ihash`) गणना गर्छ। प्रत्येक ब्लकमा पङ्क्ति सङ्ख्या र ह्याशको तुलना गरिन्छ; पहिलो भिन्नता भेटिएपछि प्रमाणीकरण भएका पङ्क्तिहरूको सङ्ख्या आउटपुट गरेर गैर-शून्य एक्जिट कोड फिर्ता गरिन्छ। `--sslmode` / `--no-tls` दुवै छेउमा लागू हुन्छन्।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` र `pg_billing_usage_daily` को रिड-ओनली क्वेरी। जब वैश्विक फर्म्याट `table` हुन्छ, `export` ले स्वतः CSV मा फर्कन्छ; JSON मा निर्यात गर्न `--format json` प्रयोग गर्नुहोस्।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

कन्फिगर गरिएका कीस्पेस उपसर्ग र छानिएको इन्जिन (`--engine`) जनाउँछ, साथै `pg` सक्रिय गर्दा PostgreSQL पोर्टको प्लेनटेक्स्ट कनेक्टिभिटी र `SSLRequest` प्रतिक्रिया जाँच गर्छ। `--engine` को मान अवैध भएमा, PostgreSQL पत्ता लगाउने प्रक्रिया असफल वा टाइमआउट भएमा, अथवा आवश्यक TLS अस्वीकार गरिएमा शून्यबाहिरको एक्जिट कोड फर्काउँछ; तैपनि पूर्ण डायग्नोस्टिक आउटपुट उत्पन्न हुन्छ।

## TLS सँग सम्बन्धित सूचना

- `disable`: प्लेन-टेक्स्ट `StartupMessage` मात्र पठाउने।
- `allow`: पहिले प्लेन-टेक्स्ट `StartupMessage` पठाउने; यदि सर्वरले अस्वीकार गर्छ (उदाहरणका लागि `28000` फर्काउँछ), भने पुनः कनेक्ट गरी `SSLRequest` मार्फत TLS मा अपग्रेड गर्ने। libpq को व्यवहारसँग मिल्दोजुल्दो।
- `prefer`: पहिले `SSLRequest` पठाउने; सर्वरले स्वीकार गर्छ भने TLS मा अपग्रेड गर्ने, अस्वीकार वा ह्यान्डशेक विफल भए प्लेन-टेक्स्ट कनेक्सनमा फर्कने।
- `require`: TLS मा अपग्रेड गर्नैपर्छ, तर प्रमाणपत्रको प्रमाणीकरण गर्ने छैन (libpq को अर्थसँग मिल्दोजुल्दो)।
- `verify-ca`: प्रमाणपत्र शृङ्खलाको प्रमाणीकरण गर्ने, तर होस्टनामको नगर्ने; `verify-full`: प्रमाणपत्र शृङ्खला र होस्टनाम दुवैको प्रमाणीकरण गर्ने। पहिले `SSL_CERT_FILE` बाट रुट प्रमाणपत्र पढ्ने; भेटिएन भने क्रमशः सामान्य प्रणाली प्रमाणपत्र सामुद्रिक (Debian, RHEL, Alpine र अन्य पथ) प्रयास गर्ने, अन्तमा `SSL_CERT_DIR` फोल्डरमा फर्कने।

## ज्ञात सीमाहरू

- `repl slot-status` ले `pg_replication_slots` मा रहेको मूल LSN आउटपुट गर्छ; `pgoutput` र प्रतिलिपिकरण हाई-वाटर मार्कबीचको एन्ड-टु-एन्ड ढिलाइ जान्न सर्भरको प्रतिलिपिकरण रनटाइमलाई सिधै क्वेरी गर्नुपर्छ।
- `doctor` ले नोडको पहुँचयोग्यता, TLS वार्ता र इन्जिन स्विच कन्फिगरेसन जाँच गर्छ, तर तालिकास्तरीय शार्डिङ वितरणसम्बन्धी जानकारी उपलब्ध गराउँदैन।

## परीक्षणहरू

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

परीक्षणको दायरा:

- `clap_args` पार्सिङ, `serde_nt` सेटिङ प्राथमिकता, `--sslmode` / `--no-tls` र `role@org` लक्ष्य फर्म्याट।
- SQL जनन, अवधि पार्सिङ, JSON/CSV फर्म्याटिङ र ह्यास चंक लजिक।
- `pg/net` लिसनरमा आधारित हल्का PG Wire सिमुलेटेड रिस्पन्डर: प्लेन-टेक्स्ट र SCRAM-SHA-256 प्रमाणन, `shell -c`, `billing current`, `org create` DDL पारदर्शी प्रमाणीकरण र `42501` पारदर्शी पारगोचनको समर्थन गर्दछ।
- `sslmode=allow` ले प्लेन-टेक्स्ट कनेक्सन `28000` त्रुटिका लागि अस्वीकार भएपछि पुनः कनेक्ट गरी TLS मा अपग्रेड गर्छ; `hash_page` त्रुटि भए पनि कनेक्सन पुन: प्रयोग गर्न सकिन्छ।
- PostgreSQL TCP र `SSLRequest` एन्डपोइन्ट अनुकरण गरी पोर्ट पहुँचयोग्य नभएको वा आवश्यक TLS अस्वीकार गरिएको अवस्थामा `doctor` ले शून्यबाहिरको एक्जिट कोड फर्काउँछ कि उहँ जाँच गर्छ।
