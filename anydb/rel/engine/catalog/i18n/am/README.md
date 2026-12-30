# anydb_catalog

anydb ላሉ ወሰን የሌላቸው `u64` ዳይሬክቶሪዎች፣ ነጠላ መንገድ `phys_table_id` ፊዚካዊ አወቃቀር እና በሚሊሰከንድ ደረጃ ላይ የሚከናወን ማስወገድ።

`OrgId -> DatabaseId -> SchemaId -> TableId` የአራት ደረጃ ስም-ስፍራ ወሰን የለውም፤ ሜታ-ዳታ በ `phys_table_id` እሴቱ `1..=1023` የሆኑ የተቆጫገቡ ስርዓት ሰንጠረዦች ውስጥ ይቀመጣል፤ በፍላጎት አንድን ነገር ብቻ በመጠየቅ ይፈለጋል፤ በሜሞሪ ውስጥ ለሚቆዩ ብዛትም ከሙቅ ሰንጠረዦች ብዛት ብቻ ጋር ይዛመዳል።


## አጠቃቀም

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

ዓለም-አቀፍ መለያዎች በሙሉ በ `anydb_autoid::SysIdAllocator` ይመደባሉ፤ የዳይሬክቶሪው ንብርብር ከእንግዲህ የአካባቢያዊ አሰራጭ አይይዝም።

## መገናኛዎች

### ስም-ስፍራ እና ስርዓት ሰንጠረዦች

- `SYS_META_DB`፣ `SYS_META_SCHEMA`፣ `SYS_META_OBJ`፦ በ `(org, database, schema, table)` መሠረት የተደራጁ የጥያቄ መስመሮችን ይዟል።
- `SYS_META_OID`፦ `(org, database, oid) -> obj_key` የተገላቢጦሽ ፍለጋ፤ `1..=16383` ለተቀርጾ የውስጥ መመሪያ ነገሮች ብቻ ይተዋል፤ የተጠቃሚ ነገሮች ከ `16384` ጀምረው ይመደባሉ።
- የCDC ሜታ-ዳታ ክልል `[SYS_META_DB, 64)` ነው፤ ዳታቤዝ፣ ስኬማ፣ ነገሮች፣ የተገላቢጦሽ OID፣ የሚደራጅ ሰንጠረዥ እና የድርጅት ስርዓት ሰንጠረዦችን ያካትታል፤ `meta_stream_range` ወሰኖችን ለመወሰን ዘጠኝ-ባይት የሰንጠረዥ ቅድመ-ቅጥያ ይጠቀማል፣ እንዲሁም የ `_r` መስመር ስፍራንና የ `_i` ኢንዴክስ ስፍራን በአንድ ጊዜ ይሸፍናል።
- የማስተባበሪያ ሰንጠረዦች `[64, 71]` ውስጥ ይገኛሉ፦ `SYS_SCHEMA_VER=64`፣ `SYS_SCHEMA_DIFF=65`፣ `SYS_NODE_LEASE=66`፣ `SYS_DDL_LEASE=67`፣ `SYS_ADVISORY_LOCK=68`፣ `SYS_SUB_LEASE=69`፣ `SYS_CANCEL_SIGNAL=70`፣ `SYS_CONN_LEASE=71`፤ በተደጋጋሚ የሚጠቀሙት `SYS_SSI_EPOCH=72` ነው። እነዚህ ሁሉ በCDC ሜታ-ዳታ ፍሰት ውስጥ አይገቡም።
- CDC ያልሆነ የስርዓት ክልል `[128, 1024)` ነው፦ `SYS_STATS=132`፣ `SYS_AUTOID=133`፣ `SYS_GC_TASK=134`፣ `SYS_HNSW_INTENT=135`፣ `SYS_USAGE_RAW_HOURLY=198`፣ `SYS_USAGE_DB_SUMMARY=201`፣ `SYS_USAGE_META_LEDGER=202`፣ `SYS_USAGE_USER_SUMMARY=203`፣ `SYS_USAGE_ORG_SUMMARY=204`፣ `SYS_USAGE_TABLE_END=205`፤ `is_system_key` መላውን ክልል ይሸፍናል። የቁልፍ ኢንኮዲንግና ዲኮዲንግም `org_id_be || db_id_be || ... || node_id` በመጨረሻ ይጠናቀቃል፤ ያለ ማጣጣሚያ በኖድ መሠረት ማዘመንን ይደግፋል።
- `SYS_AUTOID`፦ የራስ-ጨማሪ መስኮት የውሃ ደረጃ፤ ቁልፉ `(org, database, seq)` ነው፤ `autoid_org_prefix` / `autoid_org_end` በድርጅት መሠረት ለማጽዳት ትክክለኛውን ክልል ይሰጣሉ።
- `SYS_GC_LEASE`፦ ለእያንዳንዱ የKeyspace GC አስተባባሪ የሚሰጥ የኪራይ ጊዜ። ይዘኛው 128-ቢት ለግል ሂደት ለየት ያለ መለያ ነው፤ የሚያበቃበት ጊዜም የPD TSOን ፊዚካዊ ሚሊሰከንድ ይወስዳል፤ `Catalog::acquire_gc_lease` ተመሳሳይ `start_ts` በመጠቀም ማንበብ፣ የሚያበቃበት ጊዜ መወሰን እና CAS ጽሕፈትን በአንድ ጊዜ ያከናውናል፤ የሚጎድል መስመር `Assertion::NotExist` ይገባል።
- `SYS_NODE_LEASE`፦ የኖድ ምት፤ የኖድ ቁጥር፣ የኪራይ ይዘኛ፣ ያተገበረ የስኬማ ስሪት እና የቹሩ ሀሳቢ ትራንዚክሽን `start_ts` ይመዘግባል።

ሁሉም ስርዓት ሰንጠረዦች `b't' || encode_i64(id) || b"_r"`ን ይከተላሉ፤ TiKV ትራንዚክሽን፣ Row v2 እና CDCን በቀጥታ መጠቀም ይቻላል። ዳይሬክቶሪው እና የራስ-ጨማሪ ንብርብር አንድን የማስረከብ ኮር ይጋራሉ፦ በአንድ ክልል ውስጥ እና የቁልፍ ብዛቱ ከወሰን በታች ሲሆን የአንድ-ደረጃ ማስረከብን ይሞክራሉ፤ `already_committed_ts` ሲገኝ በቀጥታ ይሳካል፤ የአንድ-ደረጃው ማስረከብ ገና ያልተጠናቀቀ ሲሆን የንብርብሩ ዋና ቁልፍ ሁኔታን ለንብረት ብቻ ይመረምራል፤ ወደ ሁለተኛው ደረጃ ከገባ በኋላ ለጎን ቁልፎች የመመለሻ ትእዛዝ አይላክም።

### ነጠላ መንገድ `phys_table_id` ፊዚካዊ አወቃቀር

- ፊዚካዊ ሰንጠረዦች፣ ስኬማዎች፣ ቪዩዎች፣ ቅደም-ተከተሎች፣ OIDዎች፣ የመስመር ቁጥሮች፣ የGIN ሰነድ ቁጥሮች፣ የGC ተግባር ቁጥሮች እና የDDL ሥራ ቁጥሮች በሙሉ በ `anydb_autoid` ንብርብር የሌላቸው ቀጣይነት ያለ መስኮት ይመደባሉ፤ ሁሉም የስላ ማዕከላት አንድን የውሃ ደረጃ መስመር ይጋራሉ።

### ካሽ እና ማስወገድ

- `BoundedLru`፦ `hio_slab::Slab` ስሎቶችን ከንብርብር ውስጥ የሚገባ ሁለት-አቅጣጫ ሰንሰለት ጋር ያዋህዳል፤ ማግኘት፣ ማስገባት እና ማስወገድ ሁሉም O(1) ናቸው፤ የስሎት ሰንጠረዡና ኢንዴክሱ በፍላጎት ይራዘማሉ፤ ባዶ ሲመለሱም መያዣዎቹን ይቁርጣሉ እና ይለቃሉ።
- `CatalogCache` `Rc<TableMeta>`ን እና የዳያሌክት ማራዘሚያዎችን ያቀምጣል፤ ሲገኝ ዜሮ-ኮፒ ይሆናል፤ `get_cached` የተጋራውን ግብዓት በቀጥታ ይመልሳል።
- `CatalogInvalidation`፦ አምስት `u64` ብቻ ያሉትን `Copy` መልእክት ይዟል፤ በ `hio` mesh አማካኝነት በኮሮች መካከል ሊሰራጭ ይችላል፤ `table_id == 0` ሲሆን መላውን ካሽ እንዲሰረዝ ያመለክታል፤ ሌሎቹ ግን የዒላማውን ሰንጠረዥ ብቻ ያስወግዳሉ። `apply_invalidation` `&self`ን ብቻ ይዟል።
- `MetaStream::invalidation`፦ በዘጠኝ-ባይት የሜታ-ዳታ ክልል ውስጥ ያሉትን የCDC ክስተቶች ወደ ማስወገድ መልእክቶች ይቀይራል፤ ከሜታ-ዳታ ውጭ ያሉ ቁልፎችን ያለ ምንም ማስጠቀም ይተዋል።

### የሜታ-ዳታ ሞዴል

- `ColumnMeta`፦ `col_id >= 1`፤ `default_val` የRow v2ን ዜሮ-መልሶ-መጻፍ በመጠቀም ኮሎን ለመሙላት ይደግፋል፤ `attgenerated` መካከል መደበኛ፣ በማከማቻ የተፈጠረ እና በምናብ የተፈጠረ ኮሎን ይለያያል።
- `ConstraintMeta`፡ PostgreSQL 17+ ውስጥ የመጀመሪያ ደረጃ `NOT NULL` ግጅቶችን (`contype = 'n'`) እንዲሁም `conenforced` እና `conperiod` ይደግፋል።
- `IndexMeta`፡ የቅደም ተከተል መግለጫ ባትፎችን፣ `nulls_not_distinct`፣ `INCLUDE` አስተዋጽዖ እና የኦንላይን ሁኔታ ይቀመጣል።
- `OrgMeta`፡ `timeout_ceiling` የማህበራዊ ክልል የላይኛው ክብረት ነው፣ `max_conn` የማህበራዊ ክልል ሙላጫዎችን ይገድባል (`0` ማለት ያልተገደበ ነው)፣ `require_tls` በማህበራዊ ክልል TLSን ይገድባል።
- `DatabaseMeta`፡ ከቤታማ ስም፣ ከባለቤት እና ከመደብር መረጃ በተጨመረ፣ `timeout_ceiling` እና `max_conn` ይጨምራሉ፤ ሲጻፍ ከገዢ ማህበራዊ ክልል ገደብ በላይ ሊሆን የለሽ።
- `RoleMeta`፡ በ`(org_id, role_id)` ይቀመጣል፣ በ`(org_id, name)` የግለጸት ኢንዴክስ ይፈጥራል፤ `scope`፣ `allowed_db_id`፣ የመገባት እና የቤት-መገንባት/የሪዎ-መገንባት/የማሳያ/የቅዳራ ምልክቶችን፣ `conn_limit`፣ `rolvaliduntil`፣ SCRAM የማረጋገጫ ክፍል እና `timeout_ceiling` ያካትታል። ልዩ ማህበራዊ ክልሎች እያንዳንዳቸው `app`፣ `readonly` ወዘተ የተመሳሳይ ስም ያላቸው ሪዎችን ሊኖራቸው ይችላሉ።
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`፡ ሲጻፍ ከላይኛው ሥርዓት የሚታወቀው ከማህበራዊ ክልል በላይ አይሆንም ማለት ይረጋገጣል፤ ከገደብ ውጪ ከሆነ SQLSTATE `42501` ይመልሳል፣ በአንድ ማህበራዊ ክልል ውስጥ የተመሳሳይ ስም ያላቸው ሪዎች ሲካሄዱ `42710` ይመልሳል፤ ምጭብናና ስም ለውጥ በ"አይኖርም" ግሌጸት የግለጸት ኢንዴክስን ቁልፍ ማድረግ ይጠብቃሉ፣ ማጥፋትና ስም ለውጥ ኢንዴክሱን በተመሳሳይ ጊዜ ይያያዛሉ።
- `TableMeta.tier_policy`፡ የሙቀት/ብርጭቅ ማድረግ እና የጽሕፈት ስፍት፣ የነጻ `HOT_ONLY`።
- `DatabaseMeta`፡ `db_id`፣ `owner_role_id`፣ `datlocale`፣ `datlocprovider`፣ `encoding`፣ `collate`፣ `ctype` ያጠናል።
- አጭርጋጅ አንድ የመደበኛ ጥብቅ ስርጭት አለው፡ የተገብረ መሠረታዊ መስኮች በኋላ ተመራጭ የቋንቋ TLV መጨረሻ። የአረፍተኛ አስተዋጽዖ በአንድ ጊዜ የተወሰነ `*Array` እና `AnyArray + elem_type` ሁለቱንም ግልጽነት ይጠብቃል፣ `elem_type` ያለጥረት ወረፋ ያደርጋል።
- ሁሉም ድርብ የጽሕፈት ተግባራት በአንድ `start_ts` ውስጥ የማንበብ ማረጋገጫ እና መጀመሪያዊ ጽሕፈትን ያጠናክራሉ፤ `register_table` ከመጻፍ በፊት የታየውን የማጣት ደረጃ ይቀይሳል፣ ከማቅረብ በኋላ በጤናማነት መሠረት ካሽን ይመልሳል።
