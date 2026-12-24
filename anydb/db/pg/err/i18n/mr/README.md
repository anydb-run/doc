# anydb_pg_err

PostgreSQL 19 ची डायॅग्नॉसटिक माहिती, SQLSTATE कॅटलॉग, तसेच `db/pg/*` मधील साझा टाइप आणि इनबिल्ट फंक्शन मेटाडेटा.

## मॉड्यूलची रचना

- `pg_err`: `PgDiag` ही PostgreSQL कनेक्शनची डायॅग्नॉसटिक पेलोड आहे, जी शेअर केलेल्या `anydb_base::SqlDiag` च्या अळीअस आहे.
- `pg_err_gen`: जनरेट केलेले SQLSTATE कन्स्टंट, कंडिशन नेम्स आणि मेसेज टेम्पलेट; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` आणि `lookup_errmsg_sqlstate` प्रदान करतो.
- `oid`: `OidMap` हे `pg_type` मधील OID आणि अरे OID धारण करते, संपूर्ण वर्कस्पेसमध्ये PostgreSQL टाइप नंबरिंगचा एकमेव स्रोत म्हणून.
- `pg_type`: `PgTypeMeta` प्रत्येक टाइपसाठी `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` आणि `typelem` एकत्रित प्रदान करते, तसेच एक्स्टेंशन टाइप नेम मॅपिंग आणि टाइप नेम रिझॉल्व्हिंग प्रदान करते.
- `builtin`: इनबिल्ट फंक्शन नेम्सची संपूर्ण रजिस्ट्री, बिनडर, डिपरसर आणि `pg_proc` डायक्शनरीसाठी सामायिक.

## फीचर्स

डीफॉल्टनुसार कोणतेही फीचर्स सक्षम नसतात. `errmsg-lookup` फक्त टूल किंवा टेस्टला SQLSTATE द्वारे PostgreSQL मेसेज टेम्पलेटची व्यस्त शोध घ्यावा लागेल तेव्हाच सक्षम केला जातो; प्रॉडक्शन इमेजमध्ये डीफॉल्टनुसार ही टेबल नसते:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## टाइप मेटाडेटा

`OidMap` आणि `PgTypeMeta` हे `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` आणि `db/pg/sysview` द्वारे सामायिक आहेत. `pg_type` कॅटलॉग रॉ आणि रॉ डिस्क्रिप्शनमधील `typlen` मूल्ये, तसेच लॉजिकल रिप्लिकेशनमधील एक्स्टेंशन टाइप घोषणा, सर्व इथूनच घेतल्या जातात, ज्यामुळे प्रत्येक स्तर स्वतःचे मूल्य तक्ते ठेवण्याची आवश्यकता भासत नाही.

एक्स्टेंशन टाइपमध्ये `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` आणि `clob` समाविष्ट आहेत. स्कॅलर आणि एक-आयामी अरे यांचे OID `OidMap::EXT_BASE` नंतरच्या रिझर्व्हड रेंजमध्ये असतात.
