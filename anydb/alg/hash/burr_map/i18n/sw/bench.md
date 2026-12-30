## Tathmini ya Utendaji

Mazingira ya tathmini ni Apple M2 Max, yameandikwa kwa faili ya usanidi `bench` (optimization inayofanyika wakati uunganishaji kamili umewashwa). Kwa sampuli ya vitufe 100,000, matokeo yote ya vekta na skeli yalikuwa sawa kabisa.

- Thamani ya biti 8 (`bits=8`): 8.2557 bits/key, gharama ya ziada 0.03196, ujenzi 15.92 ms
- Utafti wa pointi moja kwa thamani ya biti 8: vekta 162.65 M op/s, skeli 21.64 M op/s (kasi ya mara 7.52)
- Utafti wa kundi kwa thamani ya biti 8: vekta 184.05 M op/s, skeli 21.96 M op/s (kasi ya mara 8.38)
- Thamani ya biti 32 (`bits=32`): 32.6283 bits/key, gharama ya ziada 0.01964, ujenzi 10.83 ms
- Utafti wa pointi moja kwa thamani ya biti 32: vekta 67.66 M op/s, skeli 20.95 M op/s (kasi ya mara 3.23)
- Utafti wa kundi kwa thamani ya biti 32: vekta 85.45 M op/s, skeli 20.69 M op/s (kasi ya mara 4.13)
