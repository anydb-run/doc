# anydb_engine_spi

Tabaka la mikataba ya SPI la kutawaza tuli kwa injini za protokoli nyingi (kwa `!Send` na RPITIT kwa wakati wote, bila vitaelezi vya `dyn` na bila vifungo vya kati ya thredi).

## Mgawanyo wa mikataba

- Uthibitisho wa utambulisho na kuruhusiwa kwa uunganisho (`auth`): `EngineLoginReq` inakamua kwa namna moja TLS SNI, vigezo vya kuzindua `org` na `user@org`; `EngineAuthSpi` na `ConnLease` ya mstari zinasimamia makiasi ya uunganisho katika tabaka tatu: shirika/benki/dhima.
- Maisha ya utaratibu wa kipindi na dehydration ya uunganisho (`session`): `IdleSessionSpi` na `EngineSessionSpi` huweka kanuni za kushusha uunganisho na kuumpumzisha, kurejesha, kukata kwa muda uliopita katika tabaka nne, na kusampuli `UsageSlice` kwa kiini kimoja.
- Mtiririko wa mabadiliko ya pamoja na kuzuia mizunguko ya kurudi (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` na `ReplSourceSpi` / `ReplSinkSpi` hujumuisha mipaka ya kuingia na ya kutoka kwenye urejelezaji wa mantiki wa injini nne.
- Kushikamana kwa upimaji wa SaaS (`metering`): `UsageSinkSpi` hupokea vipande vya bili za ongezeko vinavyotolewa na kila kiini cha kazi, vikigawanywa kwa injini, shirika, benki, dhima.
- Kujenga injini (`module`): `EngineModuleSpi` inatumia aina za uhusiano za kiipindi cha kukusanywa ili kuundakisha kwa utulivu vinara tofauti za protokoli na mandhari za Keyspace kwenye topolojia ya utendaji.
