# anydb_engine_spi

ပရိုတိုကောအမျိုးမျိုးအတွက် static-dispatch SPI စာချုပ်အလွှာ (တစ်လျှောက်လုံး `!Send` နှင့် RPITIT၊ zero `dyn` vtable နှင့် cross-thread lock များ မပါ)။

## စာချုပ်ခွဲခြားမှု

- အထောက်အထားစစ်ဆေးမှုနှင့် ချိတ်ဆက်ခွင့်ဝင်ခြင်း (`auth`)：`EngineLoginReq` က TLS SNI၊ `org` startup parameter နှင့် `user@org` ကို တစ်စုတည်း ဆွဲထုတ်သည်။ `EngineAuthSpi` နှင့် linear `ConnLease` တို့က org / DB / role အဆင့်၃ ချိတ်ဆက်မှု quota များကို ထိန်းချုပ်သည်။
- Session ဘဝအဆင့်နှင့် ချိတ်ဆက်မှု dehydration (`session`)：`IdleSessionSpi` နှင့် `EngineSessionSpi` တို့က ချိတ်ဆက်မှု dehydration parking၊ resumption၊ ၄-အဆင့် timeout abort နှင့် single-core `UsageSlice` sampling များကို စံသတ်မှတ်ပေးသည်။
- မျှဝေသော ပြောင်းလဲမှုစီးဆင်းမှုနှင့် loopback ကာကွယ်ခြင်း (`cdc`)：`CdcOrigin`၊ `LogicalMutation`၊ `LogicalBatch` နှင့် `ReplSourceSpi` / `ReplSinkSpi` တို့က engine ၄ မျိုး၏ logical replication inbound နှင့် outbound boundary များကို တစ်စုတည်း စီမံသည်။
- SaaS တိုင်းတာမှုစုစည်းမှု (`metering`)：`UsageSinkSpi` က worker core တစ်ခုစီမှ ထုတ်လွှတ်သော engine-အလိုက်၊ org-အလိုက်၊ DB-အလိုက်၊ role-အလိုက် incremental billing slice များကို လက်ခံသည်။
- အင်ဂျင်ပေါင်းစပ်မှု (`module`)：`EngineModuleSpi` က compile-time associated type များဖြင့် protocol port မျိုးစွာနှင့် Keyspace view များကို runtime topology ထဲ static ဖြင့် ပေါင်းစပ်သည်။
