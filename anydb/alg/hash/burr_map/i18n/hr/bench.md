## Procjena performansi

Okruženje za procjenu bilo je Apple M2 Max, a mjereno je uz konfiguracijsku datoteku `bench` (optimizirano pri uključivanju potpunog povezivanja). Kod uzorka od sto tisuću ključeva svi rezultati vektorskog i skalarnog izračuna bili su potpuno jednaki.

- Vrijednosti od 8 bita (`bits=8`): 8.2557 bits/key, dodatni trošak 0.03196, izrada 15.92 ms
- Jednotočanski upit za vrijednosti od 8 bita: vektorski 162.65 M op/s, skalarni 21.64 M op/s (ubrzanje 7.52×)
- Masovni upiti za vrijednosti od 8 bita: vektorski 184.05 M op/s, skalarni 21.96 M op/s (ubrzanje 8.38×)
- Vrijednosti od 32 bita (`bits=32`): 32.6283 bits/key, dodatni trošak 0.01964, izrada 10.83 ms
- Jednotočanski upit za vrijednosti od 32 bita: vektorski 67.66 M op/s, skalarni 20.95 M op/s (ubrzanje 3.23×)
- Masovni upiti za vrijednosti od 32 bita: vektorski 85.45 M op/s, skalarni 20.69 M op/s (ubrzanje 4.13×)
