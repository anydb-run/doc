# anydb_valkey_proto

Kifurushi cha msingi cha codec ya itifaki ya mtandaoni ya AnyDB Valkey(Redis), kinachotoa uchanganuzi wa fremu za RESP2/RESP3 za mtiririko bila kuiga data, muundo wa meto wa amri 451, na waandishi wa majibu ya vituo nyingi.

## Ushauriano wa itifaki na uendelezaji wa awali wa RESP2

- Uunganishaji mpya wa mteja na maitamio ya skripti ya ndani hutumia RESP2 kama itifaki ya awali kwa pamoja, kisha hubadilisha toleo la uunganishaji kwa kutumia `HELLO 2` / `HELLO 3` na `RESET`.
- `ScriptReply` na kiandishi cha majibu vina kanuni kamili za ndani za kushuka hadi RESP2: thamani tupu, thamani za boolean, namba za kiasi cha double, ramani, seti, matangazo na mifuanyiko ya maneno ya RESP3 huandikwa kiotomatiki katika mazungumzo ya RESP2 kulingana na kanuni za Valkey 9.2 kuwa `$ -1`, `:1 / :0`, mifuanyiko ya mifuanyiko na mifumo iliyolegeza.
- Amri na mizigo ya vigezo zote hubaki salama kwa mfumo wa binary (vipande vya awali vya `&[u8]`), bila kubadilishwa kwa nguvu kuwa UTF-8 wala kukatwa kwa herufi.
