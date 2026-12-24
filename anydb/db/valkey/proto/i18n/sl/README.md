# anydb_valkey_proto

AnyDB Valkey(Redis) – osrednji paket za kodiranje in dekodiranje žičnega protokola; zagotavlja pretokno razčlenjevanje okvirjev RESP2/RESP3 brez kopiranja, podatkovne strukture s 451 metapodatki o ukazih ter pisalnik odzivov za več različic.

## Usklajevanje protokola in privzeta združljivost z RESP2

- Nove klientske povezave in notranji klici skriptov privzeto uporabljajo RESP2 kot začetni protokol; prek `HELLO 2` / `HELLO 3` in `RESET` je mogoče preklopiti različico povezave.
- `ScriptReply` in kodirnik odzivov imata vgrajena popolna pravila za vračanje na RESP2: prazne vrednosti, logične vrednosti, zvezna števila z dvojno natančnostjo, preslikave, množice, push sporočila in verbatim nizi se v seji RESP2 samodejno zapišejo v skladu s pravili Valkey 9.2 kot `$ -1`, `:1 / :0`, množični nizi in ravne matrike.
- Ukazi in podatkovna obremenitev parametrov se vedno ohranijo binarno varni (izvirni rez `&[u8]`), brez prisilne pretvorbe v UTF-8 ali obrezovanja znakov.
