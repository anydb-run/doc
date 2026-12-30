# mcut_bench

Iseseisev võrdleva jõudluse testimise tööriist, mis võrdleb ühe ja sama tekstikorpuse ning samade kompilaatori optimeerimisseadistuste tingimustes [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) ning populaarseimate Rusti sõnade jaotamise teekide ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) läbilaskevõimet, külmkäivituse hunniku mälu- ja protsessi RSS-mälukasutust.

Seda tööriista kasutatakse ainult kohaliku hindamise ja andmekogumise jaoks; sellest ei tehta avalikku versiooni.

## Käivitamine

```bash
# Käivita kõigi tokenizeerimismootorite sõltumatute alamprotsesside mälukasutuse ja läbilaskevõime hindamine
cargo run --profile bench -p mcut_bench

# Väljasta JSON formaadis kogutud tulemused SVG diagrammide ja dokumentide genereerimiseks
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Genereeri võrdlus-SVG-diagrammid ja kirjuta need hiina- ja ingliskeelsesse hindamisdokumessi
./bench/bench.js --local

# Näita levinud lihtsustatud ja traditsioonilise hiina keele ning segatud testlause Precise / Search tokenizeerimistulemusi
cargo run --profile bench -p mcut_bench -- --sample
```

## Hindamise disain

- Protsessi isoleerimine: vaikimisi juhtimisrežiimis tuletatakse iga tokenizeerimismootori jaoks sõltumatu `--worker <engine>` alamprotsess, et vältida erinevate kirjastike statsiliste vahemälude või laaditud sõnaraamatute vastastikust määrimist haldusmällu ja `Max RSS` väärtust.
- Mälustatistika: kohandatud `#[global_allocator]` aatomilise loendiga salvestatakse reaalajas haldusmälus elavad baitid, haldusmälus tipp ja jagamiste arv ning `libc::getrusage` abil kogutakse süsteemi tegelik kõrgeim väärtusega püsiv mäluhulk (`Max RSS`).
- Skenaaride hõlmatus: võrreldakse samal ajal `mcut-stream` (vaikimisi suur sõnaraamat), `mcut-sm` (väike sõnaraamat), `mcut-zh` ja peamisi baaslineid, hõlmates lihtsustatud hiina keele lühelauseid (`zh_short`), lihtsustatud hiina keele pikki tekste (`zh_doc`), traditsioonilise hiina keele pikki tekste (`zht_doc`), hiina keele otsingurežiimi (`zh_search`), jaapani keele pikki tekste (`ja_doc`), thai keele pikki tekste (`th_doc`) ja seitsme keele segatud pika teksti (`mixed_doc`).
- Baasline ulatus: `charabia`-l on veebeta saadaval režiimis sisse lülitatud `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (ei sisalda koostamise ajal veebi kaudu suurte sõnaraamatute allalaadimist nõudvaid `japanese` ja `korean` funktsionaalsusi).
