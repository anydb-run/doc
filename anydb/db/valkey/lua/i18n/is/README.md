# anydb_valkey_lua

AnyDB Valkey(Redis) er samhæft við Lua 5.1-skript og Valkey 9 Function-virkjunarrúntíma, rekur geymsluskipanir með samvinnukenndri, staflalausri skráasýndarvél í ósamhliða ham, án þráðasafna og án hindrana yfir kjarnamörk.

## Sjálfgefið er RESP2 og `setresp(3)` virkjar RESP3

- Samhæft við upprunalegar Valkey-reglur; hver `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` og `FCALL_RO`-köll upphafsvirkjar skriptumhverfi sjálfstæðilega með RESP2, erfðar eða mengar ekki samskiptaprotókollútgáfu tengingar viðskiptavinarins.
- Bæði `redis` og `server` alhliða viðmótatöflur eru seldar inni í skriptum og Function; hægt er að virkja RESP3 með `redis.setresp(3)` eða `server.setresp(3)` (eða hringja í `setresp(2)` hvenær sem er til að skipta aftur), og eftirfylgjandi `call` / `pcall` ásamt svörum fara þá tvíhliða tegundumskipti samkvæmt nýjustu protókollútgáfunni.
- Í RESP3-ham er stuðlað við öll sérstök tegundamótunin: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` og `{ set = ... }`; þegar svör eru send til viðskiptavinarins eru þau kóðuð eða lækkuð sjálfkrafa samkvæmt útgáfunni sem samþykkt hefur verið fyrir tengingarsessinn.
