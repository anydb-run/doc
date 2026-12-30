# mcut_bench

Eit frittståande benchmarkverktøy som, under same korpus og kompileringsoptimaliseringar, samanliknar gjennomstrøyming, minnebruk ved kaldstart og RSS-ressursbruk for [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) og dei vanlege Rust-baserte orddelingsbiblioteka ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Verktøyet er berre til for lokal vurdering og datainnsamling, og vert ikkje publisert eksternt.

## Kjøringsmåte

```bash
# Kjør minne- og gjennomstrøymingssvurdering i eigne underprosesser for alle motorar
cargo run --profile bench -p mcut_bench

# Skriv ut JSON-innsamlingsresultat for SVG-diagram og dokumentgeneratorar
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generer samanliknande SVG-diagram og skriv dei inn i det kinesisk-engelske vurderingsdokumentet
./bench/bench.js --local

# Skriv ut Precise / Search-orddelingsresultat for vanlege enkle, tradisjonelle kinesiske og blanda testsetningar
cargo run --profile bench -p mcut_bench -- --sample
```

## Vurderingsdesign

- Prosessisolasjon: Standard kontrollmodus er å avleie eigne `--worker <engine>`-underprosessar for kvar motor, for å unngå at statiske buffar inne i dei ulike biblioteka eller allereie lasta ordbøkar forureinar kvarandres haugsminne og `Max RSS`.
- Minnestatistikk: Ved hjelp av ei tilpassa `#[global_allocator]`-markering tel ein atomisk og i sanntid opp levande byte på haugen, toppverdien for haugen og talet på allokeringar. Samstundes nyttar ein `libc::getrusage` til å samle inn den faktiske maksimale residentsettestorleiken i systemet (`Max RSS`).
- Sjardekkning: Samanliknar samstundes `mcut-stream` (standard stor ordbok), `mcut-sm` (liten ordbok), `mcut-zh` og hovudstrøymande referansar, og dekkjar enkle kinesiske kortsatser (`zh_short`), enkle kinesiske langtekstar (`zh_doc`), tradisjonelle kinesiske langtekstar (`zht_doc`), kinesisk søkjemodus (`zh_search`), japanske langtekstar (`ja_doc`), thailandske langtekstar (`th_doc`) og blanda langtekst på sju språk (`mixed_doc`).
- Sjamaringsomfang: `charabia` har aktivert `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` innanfor det som er tilgjengeleg offline (ikkje inkludert `japanese` og `korean`-eigenskapane som krev nettverkstilkobing for å laste ned store ordbøkar ved bygging).
