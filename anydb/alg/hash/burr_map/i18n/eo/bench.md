## Rendimenttestoj

La testmedio estis Apple M2 Max; la testado estis farita per la agorddosiero `bench` (optimumigita ĉe plena ligado). Ĉe specimeno de cent mil ŝlosiloj, la vektoraj kaj skalaraj rezultoj estis tute identaj.

- 8-bita valoro (`bits=8`): 8.2557 bits/key, kroma elspezo 0.03196, konstruado 15.92 ms
- Unupunkta interrogo per 8-bita valoro: vektoro 162.65 M op/s, skalaro 21.64 M op/s (7.52-foja akcelo)
- Zeta interrogo per 8-bita valoro: vektoro 184.05 M op/s, skalaro 21.96 M op/s (8.38-foja akcelo)
- 32-bita valoro (`bits=32`): 32.6283 bits/key, kroma elspezo 0.01964, konstruado 10.83 ms
- Unupunkta interrogo per 32-bita valoro: vektoro 67.66 M op/s, skalaro 20.95 M op/s (3.23-foja akcelo)
- Zeta interrogo per 32-bita valoro: vektoro 85.45 M op/s, skalaro 20.69 M op/s (4.13-foja akcelo)
