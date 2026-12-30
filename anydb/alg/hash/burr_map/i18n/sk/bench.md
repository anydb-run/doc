## Vykonové testy

Testovacie prostredie: Apple M2 Max. Reálne merania s konfiguračným profilom `bench` (optimalizácia pri zapnutom plnom prepojení) – pri ukážke 100 000 kľúčov sú vektorové aj skalárne výsledky úplne zhodné.

- 8-bitové hodnoty（`bits=8`）：8.2557 bits/key，dodatočný overhead 0.03196，vybudovanie 15.92 ms
- 8-bitové hodnoty – jednotlivý dotaz：vektorový 162.65 M op/s，skalárny 21.64 M op/s（zrýchlenie 7.52-krát）
- 8-bitové hodnoty – hromadný dotaz：vektorový 184.05 M op/s，skalárny 21.96 M op/s（zrýchlenie 8.38-krát）
- 32-bitové hodnoty（`bits=32`）：32.6283 bits/key，dodatočný overhead 0.01964，vybudovanie 10.83 ms
- 32-bitové hodnoty – jednotlivý dotaz：vektorový 67.66 M op/s，skalárny 20.95 M op/s（zrýchlenie 3.23-krát）
- 32-bitové hodnoty – hromadný dotaz：vektorový 85.45 M op/s，skalárny 20.69 M op/s（zrýchlenie 4.13-krát）
