# anydb_fts_core

Një bërthamë shumëgjuhëshe për tokenizimin e tekstit të plotë dhe kërkimin, e shkëputur nga dialektet specifike SQL dhe motorët e ruajtjes. Në thelb, ajo përdor [mcut](https://crates.io/crates/mcut) për tokenizimin e tekstit kinez dhe të gjuhëve të përziera, së bashku me [lexf](https://crates.io/crates/lexf) për normalizimin morfologjik, dhe përdoret nga `core/expr`, `engine/fts` si dhe nga moduli i kërkimit të plotë i Valkey.

## Aftësitë kryesore

- `TsConfig` i unifikuar (mbështet zbulimin automatik të gjuhës, kinezishten e thjeshtuar/tradicionale dhe gjuhë si anglishtja, frëngjishtja, gjermanishtja, spanjishtja, rusishtja, arabishtja, hebraishtja, japonezja dhe koreanishtja)
- Ndërtimi dhe serializimi i `TsVector` (ruan pozicionet e termave duke filluar nga 1 për të mbështetur kërkimin e afërsisë së frazave me `<->` dhe `<N>`)
- Analizimi dhe vlerësimi i `TsQuery` (përputhja e prefikseve, filtrimi bazuar në peshë, operatorët Booleanë dhe të frazave, si dhe vlerësimi i rëndësisë me `ts_rank`)
