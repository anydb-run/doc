# anydb_valkey_proto

Az AnyDB Valkey (Redis) vonalprotokolljának kódolási és dekódolási magcsomagja; folyamatos, nullamásolásos RESP2/RESP3-keret-elemzést, 451 parancs metaadatszerkezetét, valamint többverziós válaszírókat kínál.

## Protokolltárgyalás és alapértelmezett RESP2-kompatibilitás

- Az új klienscsatlakozások és a belső szkripthívások egységesen RESP2-t használják alapértelmezett kezdőprotokollként, a csatlakozás verziója pedig a `HELLO 2` / `HELLO 3` és a `RESET` parancsokkal kapcsolható.
- A `ScriptReply` és a válasz-kódoló beépített, teljes RESP2-visszaállítási szabályokat tartalmaz: a RESP3 üres értékei, logikai értékei, kettős pontosságú lebegőpontos számai, mappái, halmazai, push-üzenetei és verbatim-karakterláncok RESP2-munkamenetben automatikusan a Valkey 9.2 szabályai szerint `$ -1`, `:1 / :0`, tömbösített karakterláncok és lapos tömbök formájában kerülnek kiírásra.
- A parancsok és a paraméterterhek mindvégig binárisan biztonságosak maradnak (eredeti `&[u8]` szeletekként), UTF-8-ra történő erőltetett átalakítás vagy karakterek levágása nélkül.
