# anydb_pg_err

PostgreSQL 19 डायग्नोस्टिक जानकारी, SQLSTATE निर्देशिका, और `db/pg/*` के तहत साझा टाइप तथा इनबिल्ट फ़ंक्शन मेटाडेटा।

## मॉड्यूल संरचना

- `pg_err`: `PgDiag` PostgreSQL कनेक्शन का डायग्नोस्टिक पेआउड है, साझा `anydb_base::SqlDiag` का उपनाम।
- `pg_err_gen`: उत्पन्न SQLSTATE नियतांक, स्थिति नाम और संदेश टेम्पलेट; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, और `lookup_errmsg_sqlstate` प्रदान करता है।
- `oid`: `OidMap` `pg_type` से प्राप्त OID और एरे OID को बनाए रखता है, पूरे वर्कस्पेस में PostgreSQL टाइप नंबरिंग का एकमात्र स्रोत के रूप में।
- `pg_type`: `PgTypeMeta` प्रत्येक टाइप के लिए `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, और `typelem` को एकसंगत रूप से प्रदान करता है, साथ ही विस्तारित टाइप नाम मैपिंग और टाइप नाम रिज़ॉलूशन भी उपलब्ध कराता है।
- `builtin`: इनबिल्ट फ़ंक्शन नामों का पूर्ण रजिस्ट्री, बाइंडर, डिपार्सर, और `pg_proc` निर्देशिका के साझा उपयोग के लिए।

## फ़ीचर

डिफ़ॉल्ट रूप से कोई फ़ीचर सक्षम नहीं होता। `errmsg-lookup` केवल तब सक्षम होता है जब टूल या परीक्षण को SQLSTATE से उल्टा PostgreSQL संदेश टेम्पलेट खोजना हो; प्रोडक्शन इमेज में डिफ़ॉल्ट रूप से यह तालिका शामिल नहीं होती:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## प्रकार मेटाडेटा

`OidMap` और `PgTypeMeta`, `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, और `db/pg/sysview` में साझा होते हैं। `pg_type` निर्देशिका पंक्तियों और पंक्ति विवरणों में `typlen` मान, तथा लॉजिकल रिप्लिकेशन की विस्तारित टाइप घोषणाएँ, सभी इसी स्रोत से आती हैं, ताकि हर लेयर स्वतंत्र रूप से मान-तालिकाएँ न बनाए।

विस्तारित टाइप में शामिल हैं `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, और `clob`। स्केलर और एक-आयामिक एरे के OID दोनों `OidMap::EXT_BASE` के पश्चात के संरक्षित सीमा में स्थित हैं।
