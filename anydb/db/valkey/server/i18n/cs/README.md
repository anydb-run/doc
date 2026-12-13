# anydb_valkey_server

AnyDB Valkey(Redis) – bezstavový vícejádrový server, který zajišťuje plánování požadavků, distribuované transakce `WATCH`/`MULTI`/`EXEC`, řídké nekonečné logické databáze (`u64`), multi-tenant ACL a sběrnici událostí clusteru Pub/Sub.

## Protoklové strategie na úrovni spojení a skriptů

- Klientské porty standardně poskytují službu přes RESP2 a podporují dynamické přepínání pomocí `HELLO 2` / `HELLO 3` se synchronní adaptací bílé listiny příkazů v režimu odběru, blokovaných odpovědí a formátu odesílaných rámů.
- Plánovací cesty serverových Lua skriptů a funkcí (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) standardně při každém spuštění iniciují hostitelskou bránu přes RESP2. Při volání `redis.setresp(3)` / `server.setresp(3)` ve skriptu se přepne verze hostitelského protokolu a nakonec se odešle protokolová odpověď podle verze sjednané pro dané spojení. Tím je plně podporováno provádění funkcí RESP3 ze spojení RESP2 i provádění funkcí RESP2 ze spojení RESP3.
