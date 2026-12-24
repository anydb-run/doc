# anydb_valkey_proto

Jádro balíčku pro kódování a dekódování lineárního protokolu AnyDB Valkey (Redis); poskytuje streamové zpracování rámců RESP2/RESP3 s nulovým kopírováním, metadatovou strukturu 451 příkazů a zapisovače odpovědí pro více verzí.

## Dohoda o protokolu a výchozí kompatibilita s RESP2

- Nová spojení s klientem i interní volání skriptů používají jako výchozí počáteční protokol RESP2 a verzi spojení přepínají pomocí `HELLO 2` / `HELLO 3` a `RESET`.
- `ScriptReply` i kodér odpovědí obsahují vestavěná pravidla pro úplný přechod zpět k RESP2: prázdná hodnota, logická hodnota, hodnota s dvojitou přesností, mapa, sada, push zpráva a verbatim řetězec z RESP3 se v relaci RESP2 automaticky zapisují podle pravidel Valkey 9.2 jako `$ -1`, `:1 / :0`, hromadný řetězec a ploché pole.
- Příkazy i užitečná data parametrů se vždy uchovávají jako binárně bezpečná (původní řezy `&[u8]`), bez vynuceného převodu na UTF-8 ani ořezávání znaků.
