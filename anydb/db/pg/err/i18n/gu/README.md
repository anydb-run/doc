# anydb_pg_err

PostgreSQL 19 ની નિદાનાત્મક માહિતી, SQLSTATE ડિરેક્ટરી, તથા `db/pg/*` હેઠળની શેર કરેલી ટાઇપ્સ અને બિલ્ટ-ઇન ફંક્શન મેટાડેટા.

## મોડ્યુલનું માળખું

- `pg_err`：`PgDiag` એ PostgreSQL કનેક્શનની નિદાનાત્મક લોડ છે, જેનું બીજું નામ શેર કરેલી `anydb_base::SqlDiag` છે.
- `pg_err_gen`：જનિત SQLSTATE કોન્સ્ટન્ટ્સ, કન્ડિશન નામો અને મેસેજ ટેમ્પ્લેટ્સ; આ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` અને `lookup_errmsg_sqlstate` પૂરાં પાડે છે.
- `oid`：`OidMap` એ `pg_type`માંથી મળેલા OID અને એરે OID જાળવે છે, જે આખા વર્કસ્પેસમાં PostgreSQL ટાઇપ નંબરોનો એકમાત્ર સ્રોત છે.
- `pg_type`：`PgTypeMeta` દરેક ટાઇપ માટે `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` અને `typelem` એકસરખી રીતે ઉપલબ્ધ કરાવે છે; સાથે જ વિસ્તૃત ટાઇપ નામ મેપિંગ અને ટાઇપ નામ રિઝોલ્યુશન પણ પૂરું પાડે છે.
- `builtin`：બિલ્ટ-ઇન ફંક્શન નામોની સંપૂર્ણ રજિસ્ટ્રી, જે બાઇન્ડર, અનપાર્સર અને `pg_proc` ડિક્શનરી વચ્ચે શેર કરાય છે.

## સુવિધાઓ

ડિફૉલ્ટ રીતે કોઈપણ સુવિધા સક્રિય નથી. `errmsg-lookup` માત્ર ત્યારે સક્રિય થાય છે જ્યારે ટૂલ અથવા ટેસ્ટને SQLSTATE દ્વારા PostgreSQL મેસેજ ટેમ્પ્લેટ ઊલટી દિશામાં શોધવાની જરૂર પડે; પ્રોડક્શન ઇમેજમાં ડિફૉલ્ટ રીતે આ ટેબલ સામેલ નથી:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## પ્રકારની મેટાડેટા

`OidMap` અને `PgTypeMeta`ને `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` અને `db/pg/sysview` વચ્ચે શેર કરાય છે. `pg_type` ડિરેક્ટરીની રો અને રો-ડિસ્ક્રિપ્શનમાંના `typlen` મૂલ્યો, તથા લોજિકલ રેપ્લિકેશનના વિસ્તૃત ટાઇપ ડિક્લેરેશનો, બધા અહીંથી મેળવાય છે, જેથી દરેક લેયર પોતાની અલગ સંખ્યાત્મક ટેબલ જાળવવી ન પડે.

વિસ્તૃત ટાઇપ્સમાં `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` અને `clob` સામેલ છે. સ્કેલર અને એક-પરિમાણીય એરેના OID બધા `OidMap::EXT_BASE` પછીના અનામત વિસ્તારમાં આવે છે.
