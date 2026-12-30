## Afkastamatsmótun

Prófunarumhverfið er Apple M2 Max. Mælingarnar voru gerðar með `bench`-stillingarskránni (bætur virkjaðar við fulla tengingu). Álagið var 0.9042, engin gögn tapaðust við innskot eða eyðingar, og niðurstöður vigra og stakgilda voru samsvarandi.

- `Vf8` rúmmálsnotkun: 1.106 B/lykill (um 8.85 bitar/lykill)
- `Vf8` innskotshraði: 57.27 M aðgerðir/s, eyðingarhraði: 99.28 M aðgerðir/s
- `Vf8` einpunktaleit: vigur 533.10 M aðgerðir/s, stakgildi 186.83 M aðgerðir/s (hraðabætun 2.85-föld)
- `Vf8` hópleit: vigur 593.25 M aðgerðir/s, stakgildi 209.03 M aðgerðir/s (hraðabætun 2.84-föld)
- `Vf16` rúmmálsnotkun: 2.212 B/lykill
- `Vf16` innskotshraði: 55.94 M aðgerðir/s, eyðingarhraði: 99.08 M aðgerðir/s
- `Vf16` einpunktaleit: vigur 488.95 M aðgerðir/s, stakgildi 144.43 M aðgerðir/s (hraðabætun 3.39-föld)
- `Vf16` hópleit: vigur 530.92 M aðgerðir/s, stakgildi 171.24 M aðgerðir/s (hraðabætun 3.10-föld)
