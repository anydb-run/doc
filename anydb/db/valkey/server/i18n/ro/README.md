# anydb_valkey_server

AnyDB Valkey(Redis) este un server multi-core fără stare, care gestionează planificarea cererilor, tranzacții distribuite `WATCH`/`MULTI`/`EXEC`, baze de date logice rare și nelimitate (`u64`), ACL-uri multi-tenant și magistrala de evenimente pentru clusterul Pub/Sub.

## Politici de protocol la nivel de conexiune și de script

- Portul clientului oferă servicii extern implicit prin RESP2, suportă comutarea dinamică între `HELLO 2` / `HELLO 3` și adaptează sincron lista albă de comenzi pentru modul de abonare, răspunsurile blocate și formatul cadrelor de push.
- Căile de planificare Lua și Function de pe server (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) pornește implicit de fiecare dată un punte gazdă RESP2; la apelarea în script a `redis.setresp(3)` / `server.setresp(3)` se comută versiunea de protocol a gazdei, iar în final se emite răspunsul de protocol de linie conform versiunii negociate de conexiunea respectivă, cu suport complet pentru executarea funcțiilor RESP3 pe conexiuni RESP2 și a funcțiilor RESP2 pe conexiuni RESP3.
