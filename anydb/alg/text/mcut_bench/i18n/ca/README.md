# mcut_bench

Eina de benchmarking independent per comparar, amb el mateix corpus i criteris d’optimització de compilació, el rendiment, la memòria pila en l’inici en fred i l’ocupació RSS del procés de [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) amb les principals biblioteques de segmentació de text en Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia) i [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Aquesta eina és exclusiva per a avaluacions locals i recollida de dades; no es publica externament.

## Com executar-lo

```bash
# Executa l'avaluació de memòria i rendiment en subprocessos independents per a tots els motors
cargo run --profile bench -p mcut_bench

# Sorteix els resultats recollits en JSON per a la generació de gràfics SVG i documentació
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Genera gràfics SVG de comparació i els escriu al document d'avaluació en xinès i anglès
./bench/bench.js --local

# Imprimeix els resultats de tokenització Precise / Search per a frases de prova comunes en xinès simplificat, xinès tradicional i barreges
cargo run --profile bench -p mcut_bench -- --sample
```

## Disseny de l'avaluació

- Aïllament de processos: el mode de control predeterminat deriva un subprocess `--worker <engine>` independent per a cada motor, per evitar que les caches estàtiques internes o els lèxics carregats de les biblioteques contaminin mútuament la memòria heap i el `Max RSS`.
- Estadístiques de memòria: mitjançant un comptador atòmic personalitzat amb `#[global_allocator]`, s'registren en temps real els bytes vius de la heap, el pic de heap i el nombre d'allocacions, i amb `libc::getrusage` es recull el conjunt residu de nivell més alt real del sistema (`Max RSS`).
- Cobertura d'escenaris: es compara simultàniament `mcut-stream` (lèxic gran per defecte), `mcut-sm` (lèxic petit), `mcut-zh` i les línies de base predominants, cobrint frases curtes en xinès simplificat (`zh_short`), textos llargs en xinès simplificat (`zh_doc`), textos llargs en xinès tradicional (`zht_doc`), mode de cerca en xinès (`zh_search`), textos llargs en japonès (`ja_doc`), textos llargs en tailandès (`th_doc`) i textos llargs barregats de set idiomes (`mixed_doc`).
- Àmbit de referència: `charabia` activa `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` dins l'abast disponible en línia (no inclou les característiques `japanese` i `korean`, que requereixen connexió a Internet durant la compilació per descarregar lèxics de gran mida).
