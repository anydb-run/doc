## Rendimentaj testoj

La testmedio estas Apple M2 Max, kun la `bench`-agordfajlo (optimumigita kiam plena ligado estas ŝaltita). Laŭ la reala testo: ŝarĝfaktoro 0.9042, ĉiuj enigoj kaj forigoj senperdaj, kaj la vektoraj kaj skalaraj rezultoj kongruas.

- Spaca okupo de `Vf8`: 1.106 B/ŝlosilo (proks. 8.85 bitoj/ŝlosilo)
- Eniga trapoŝto de `Vf8`: 57.27 M oper./s, foriga trapoŝto: 99.28 M oper./s
- Unupunktaj serĉoj per `Vf8`: vektoro 533.10 M oper./s, skalaro 186.83 M oper./s (akcelo 2.85-oble)
- Grupaj serĉoj per `Vf8`: vektoro 593.25 M oper./s, skalaro 209.03 M oper./s (akcelo 2.84-oble)
- Spaca okupo de `Vf16`: 2.212 B/ŝlosilo
- Eniga trapoŝto de `Vf16`: 55.94 M oper./s, foriga trapoŝto: 99.08 M oper./s
- Unupunktaj serĉoj per `Vf16`: vektoro 488.95 M oper./s, skalaro 144.43 M oper./s (akcelo 3.39-oble)
- Grupaj serĉoj per `Vf16`: vektoro 530.92 M oper./s, skalaro 171.24 M oper./s (akcelo 3.10-oble)
