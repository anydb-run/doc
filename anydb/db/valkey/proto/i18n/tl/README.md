# anydb_valkey_proto

Core package ng AnyDB Valkey(Redis) para sa pag-encode at pag-decode ng wire protocol, na nagbibigay ng streaming zero-copy na pag-parse ng RESP2/RESP3 frame, 451 na command metadata structure, at multi-version response writer.

## Negosyasyon ng protocol at default na compatibility sa RESP2

- Ang mga bagong koneksyon ng client at mga internal na script call ay parehong gumagamit ng RESP2 bilang default na panimulang protocol, at pinapalit ang bersyon ng koneksyon sa pamamagitan ng `HELLO 2` / `HELLO 3` at `RESET`.
- `ScriptReply` at response encoder ay may built-in na kumpletong RESP2 downgrade rules: ang null, boolean, double-precision float, map, set, push, at verbatim string ng RESP3 ay awtomatikong isinusulat sa RESP2 session ayon sa mga panuntunan ng Valkey 9.2 bilang `$ -1`, `:1 / :0`, bulk string, at flat array.
- Ang mga command at parameter payload ay palaging nananatiling binary-safe (orihinal na `&[u8]` slice), nang hindi dumadaan sa sapilitang conversion ng UTF-8 o pag-truncate ng character.
