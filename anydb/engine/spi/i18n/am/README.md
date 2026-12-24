# anydb_engine_spi

ለባዶ ፕሮቶኮል ኢንጂኖች የሆነ ስጠቲክ ዲስፓች SPI ውሎታቶች ንብር (በሙሉ `!Send` እና RPITIT፣ ዜሮ `dyn` ቫርተክ ሰዌሌት እና ክሮስ-ስሬድ ሎክ)።

## ውሎታቶች ክፍፍል

- ምስግና ማረጋገጫ እና የኮኒክሽን ግብኝታ (`auth`)፡ `EngineLoginReq` የTLS SNI፣ `org` የመግቢያ ማሻገሪያ እና `user@org` በአንድነት ይሰብስባል፤ `EngineAuthSpi` እና ሊኒያር `ConnLease` የድርጅት/ላይብረሪ/ሮል ሶስት ደረጃ የኮኒክሽን ክፍፍልን ይቆጣጠራሉ።
- የሲኦን ህይወት ዑደት እና የኮኒክሽን መፍጠር (`session`)፡ `IdleSessionSpi` እና `EngineSessionSpi` የኮኒክሽን መፍጠር መቆም፣ መመልመል፣ አራት ደረጃ የጊዜ-ያለፈ ማቆም እና ብቻ-ኮር `UsageSlice` ናሙና መውሰድን ይገልጻሉ።
- የተጋራ ለውጥ ፍሰት እና ከተደጋፋ ለውጥ ግንዛቤ (`cdc`)፡ `CdcOrigin`፣ `LogicalMutation`፣ `LogicalBatch` እና `ReplSourceSpi` / `ReplSinkSpi` አራቱን ኢንጂን የሎጂካል መቀለፊያ ግባ እና ጎል አዶ ወሰን በአንድነት ይለያሉ።
- SaaS የማጠቃለያ ምጥጥ (`metering`)፡ `UsageSinkSpi` በእያንዳንዱ የሥራ ኮር የሚፈነጥፉን በኢንጂን፣ በድርጅት፣ በላይብረሪ፣ በሮል የተከፋፈሉ ተጨማሪ የባክላ ጥቅል ይተቀበላል።
- ኢንጂን ማዋቀር (`module`)፡ `EngineModuleSpi` በኮምፓይል ጊዜ የተያያዙ ምልክቶችን በመጠቀም የተለያዩ የፕሮቶኮል ፖርቶችን እና Keyspace ምላሶችን በስጠቲክ ሁኔታ ወደ የሥራ ትፖፎጂ ያገናዛል።
