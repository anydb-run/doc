## Prófun af aflkönum

Prófunarskilyrði: Apple M2 Max, með `bench`-stillingu (bætur þegar full tenging er virk). Við sýni af 100.000 lyklum voru niðurstöður vektora og skalaranna allar í samræmi.

- 8-bita gildi (`bits=8`): 8.2557 bits/key, aukakostnaður 0.03196, uppbygging 15.92 ms
- Einstök fyrirspurn, 8-bita gildi: vektor 162.65 M op/s, skalar 21.64 M op/s (7.52-föld hraðun)
- Hópfyrirspurn, 8-bita gildi: vektor 184.05 M op/s, skalar 21.96 M op/s (8.38-föld hraðun)
- 32-bita gildi (`bits=32`): 32.6283 bits/key, aukakostnaður 0.01964, uppbygging 10.83 ms
- Einstök fyrirspurn, 32-bita gildi: vektor 67.66 M op/s, skalar 20.95 M op/s (3.23-föld hraðun)
- Hópfyrirspurn, 32-bita gildi: vektor 85.45 M op/s, skalar 20.69 M op/s (4.13-föld hraðun)
