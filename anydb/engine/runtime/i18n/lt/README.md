# anydb_runtime

Protokolo nepriklausomas klasterio runtime, kurį bendrina kiekviena branduolė. PostgreSQL, MariaDB, Oracle ir Valkey priekiniai moduliai bendrina šį sluoksnį, kad nė vienas priekinis modulis neturėtų atvirkštinio priklausomumo nuo kito protokolo paketo.

## Kokią problemą tai sprendžia

Kiekviena kompiuterio mazgo branduolė turi parskaityti Keyspace, atidaryti katalogą, skaityti organizacijos ir naudojimo duomenis, prenumeruoti katalogo pokyčius bei stumti GC saugumo tašką. Šios galios nepriklauso nuo laidų protokolo; jas įtraukus į protokolo paketo vidų, veržtų varikliai priklausyti vienas nuo kito.

Šis crate laiko tik protokolo nepriklausmąsias dalis:

- Penkių vaizdų Keyspace parskaitymas (`<prefix>_sys` ir keturi `<prefix>_<engine>`)
- Katalogo, organizacinės plokštumos ir tarpvariklinio naudojimo suvestinė
- Tvarkinga katalogo pokyčių prenumerata ir tarpbranduolinis neaktyvavimas bei projektavimas
- PD saugumo taško registracija ir katalogo GC eilutės judėjimas

## Naudojimas

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Tikrąjame klasteryje naudoti `CoreClusterRuntime::connect_real`; kiti sąsajos interfejsai lieka nepakitę.

## Funkcijos

- Nėra įjungtų funkcijų: tik realus TiKV/PD kelias
- `mock`: įgalina to paties proceso TiKV/PD emuliatorių, skirtą testavimui ir vieno kompiuterio derinimui
- `sql`: prideda protokolo nepriklausmą SQL runtime aplinką `SqlRuntimeEnv`, skirtą SQL dialektų priekiniams moduliams

`mock` nepatenka į publikavimo statymą; `sql` įveda tik vykdyties kontekstą, dialektą, žodžių skaidymą, skilmenis ir tupliais raktuotes, bet neįveda jokių protokoło analizuotojų.
