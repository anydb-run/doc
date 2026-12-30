# icode

Knižnica pre stĺpcovú binárnu serializáciu v Ruste a JavaScripte.

Na strane Rustu nie je potrebná závislosť od `serde`; implementácia kódovania a dekódovania sa odvádza cez odvodzenie `icode::Encode` a `icode::Decode`. Na strane JavaScriptu zabezpečuje [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) kódovanie, dekódovanie aj generovanie statického kódu; lineárny formát je so stranou Rustu interoperabilný.

Výstup používa deterministický formát s malým-endianovým usporiadaním; na rôznych architektúrach a strojoch s odlišným poradiem bajtov vzniká rovnaký tok bajtov.

V rámci toho istého formátu rámu môžu po pripojení poľ s predvolenými hodnotami na konci štruktúry čítať navzájom nová aj stará štruktúra. Rust podporuje požičiavanie reťazcov zo vstupu cez `&str`.

Pri migrácii zo starého formátu rámu najprv dekodujte existujúce dáta starým dekódorom a potom ich znova zakódujte novým enkódorom. Synchronne aktualizujte obe strany – Rust aj JavaScript. Ak starý a nový formát koexistujú, vyberajte dekódor podľa externého identifikačného znaku verzie; formát nemožno určiť len podľa posledného bajtu.

## Hodnotenie výkonu

${ ./bench.md }

## Použitie

### Rust

Úplný spustiteľný kód nájdete v súbore [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Pre typy, ktoré neimplementujú Default, sa pri chýbajúcich údajoch pri dekódovaní použije inicializácia cez `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Pôvodné poradie a typy polí sa nezmenia; nové polia sa dopĺňajú iba na koniec štruktúry.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// Na úrovni kontajnera `#[icode(default)]` používa pre polia bez samostatného nastavenia predvolene Default::default().
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Základné kódovanie a dekódovanie štruktúr a výčtov odvodzením `icode::Encode` a `icode::Decode`
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Opätovné použitie Buffera na zníženie alókania v kóde medzi volaniami
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekódovanie polí `&'a str` bez kopírovania požičaním
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Obojsmerná kompatibilita pri vývoji polí na konci štruktúry (vrátane vnorených štruktúr)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Popis rozhraní a odvodzených vlastností:

- `encode` / `decode`: vstupný bod pre jednorazovú serializáciu a deserializáciu.
- `Buffer`: umožňuje opätovné použitie vnútorných stĺpcových vyrovnávacích pamätí a stavu kodéra medzi operáciami, čím sa predchádza opakovaným alokáciám pamäte.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traity pre kódovanie a dekódovanie generované odvodzovacími makrami; pri vypnutí predvolenej vlastnosti `derive` sa kompilujú iba základné rozhrania a ručné implementácie.
- `#[derive(icode::Encode, icode::Decode)]`: podporuje menované štruktúry, tupľové štruktúry, jednotkové štruktúry a výčty, vrátane parametrov požičiavacieho životného cyklu.

### JavaScript

Na strane JavaScriptu zabezpečuje kódovanie a dekódovanie [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); úplný príklad nájdete v [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Priame použitie kombinatorov na stĺpcové kódovanie a dekódovanie
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Obojsmerná kompatibilita pri vývoji polí na konci štruktúry
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Výčty s riedkými poliami (prázdne miesta predstavujú varianty bez nákladu)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generovanie modulov JS pre kódovanie a dekódovanie podľa potreby na základe numerických popisov
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

Popis modulov JavaScriptu:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kódovanie a dekódovanie sú oddelené ako nezávislé kombinatory; náklady štruktúr, tupľov a výčtov sa mapujú na polia pozícií a s balíčkom sa podľa potreby optimalizuje odstraňovaním nepotrebného kódu.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generujú statické moduly JS pre kódovanie a dekódovanie na základe popisov numerických typov; hromadnú výpis spracúva príkazový nástroj `icode2js`.
- Úplný zoznam typov, kódy chýb a pokyny na generovanie kódu nájdete v [dokumentácii icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Vývoj a kompatibilita štruktúr

Štruktúry zodpovedajú poľám podľa pozície. Ak zostanú nezmenené poradie, typ a spôsob kódovania už zakódovaných poľ a na konci sa pripojia poľa s predvolenými hodnotami, dáta budú čitateľné naprieč verzijami. Pravidlo platí aj pre vkrčené štruktúry a štruktúry v kolekcích.

- Keď nová štruktúra číta staré dáta, predvolené hodnoty sa doplnia iba pre chýbajúce záverečné stĺpce. Ak je stĺpec, ktorý má existovať, odstrihnutý, vráti sa chyba.
- Stará štruktúra pri čítaní nových dát preeská neznáme záverečné stĺpce a pri prekódovaní ich zahodí. Ak je treba rozšírené polia zachovať, opäť ich napíše program, ktorý pozná celú štruktúru.
- Vymenenie poradia poľ rovnakého typu môže ticho zmeniť význam. Bežné tupely a záťaže enumov nemajú nezávislé hranice štruktúry; pri potrebe rozšírenia ich môžete obaliť do štruktúry. Ak sa na konci viacvariantového enumu pripojí varianta obsahujúca štruktúru a počet nových variant je nula, stará aj nová verzia sa môžu čítať navzájom; rozšírenie jednovariantového enumu na viacvariantový zmení rozloženie stĺpca štítkov, preto sa do tohto pravidla nezaraduje.
- Zachovávajte jedinečnosť kľúčov kolekcií. Ak sa po čítaní rozdielne kľúče zlúčia do jednej hodnoty, `BTreeMap` a `BTreeSet` vrátia `Error::DuplicateKey`.

Popis konfiguračných atribútov:

- `#[icode(default)]` (pole): označuje nové pole doplnené na koniec štruktúry; pri chýbaní sa zavolá `Default::default()`. Aj všetky nasledujúce polia, ktoré nie sú preskočené, musia byť označené ako `default` alebo `skip`.
- `#[icode(default)]` (štruktúra): pre všetky polia danej štruktúry, ktoré nemajú samostatnú konfiguráciu a nie sú preskočené, zapne `Default::default()`; typy polí musia implementovať `Default`.
- `#[icode(default = výraz)]`: určuje inicializačný výraz pre chýbajúce polia; uplatňuje sa na typy, ktoré neimplementujú `Default`, alebo na situácie, kde je potrebná nenulová predvolená hodnota. `Self` vo výraze odkazuje na pôvodnú štruktúru alebo enum, `return` vráti iba počiatočnú hodnotu daného poľa.
- `#[icode(skip)]`: ignoruje kódovanie a dekódovanie daného poľa; pri dekódovaní sa doplní cez `Default::default()` alebo v kombinácii s `#[icode(skip, default = výraz)]` podľa určeného počiatočného výrazu.
- `#[icode(crate = cesta)]`: určuje cestu pre rozbalenie makra pri reexportovaní `icode` prostredníctvom obalového crate.

Ak celé vkrčené pole chýba, objekt sa zoskladá podľa inicializačných pravidiel vonkajšieho poľa. V príklade `EndpointV2` pri čítaní existujúceho starého konca chýba `port` a dostane sa `8080`. Ak celý koniec chýba a vonkajšie pole používa `#[icode(default)]`, odvodený `EndpointV2::default()` nastaví port na `0`.

## Formát rámu

Každá koreňová hodnota sa zakóduje do jedného rámu, ktorý po sebe obsahuje dáta stĺpcov, metadáta štruktúr v prednom poradí a celkovú dĺžku metadát zapísanú v bajtovom prevratenom poradí. Celé čísla metadát aj počet výnimiek balených stĺpcov sa kódujú najkratším bezpredznakovým LEB128.

Ak sa nevyužije žiadny uzol štruktúry, na konci rámu sa napíše `0`. Napríklad `()` sa zakóduje ako `[0]`, `7u8` ako `[7, 0]`. Aj keď sa novo pridaná varianta enumu prvýkrát zavedie štruktúra, ak táto varianta v danom ráme nepoužíva, rozloženie rámu pre existujúce varianty ostane nezmenené.

Skupina stĺpcov štruktúry emituje uzol iba ak počet prvkov je väčší ako nula; prázdne kolekcie, `Option::None` a varianty enumov s nulovým počtom nevytvoria záťaž ani nezapíšu uzol. Uzol najprv zapíše kompaktnú hlavičku `(počet poľ << 2) | (má záťaž << 1) | má potomkov`, potom len ak príslušná flag je 1, zapíše nenulový počet bajtov záťaže a nenulový počet bajtov metadát potomkov. Počet poľ nezahŕňa `skip`, zahŕňa nulobajtové polia; dĺžka potomkov nezahŕňa aktuálny uzol.

Nech je `w` počet zapisovaných poľ, `r` počet čítaných poľ a `p` dĺžka povinného predponového rozsahu.

- Ak `w < p`, dekodovanie sa odmietne.
- Inak sa čítajú prvé `min(w, r)` stĺpce. Každý vkrčený uzol sa tejto pravidlu nezávisle aplikuje.
- Ak `w <= r`, záťaž a metadáta potomkov v tomto uzle sa musia presne vyčerpať; zostávajúce `r - w` poľ sa doplnia predvolenými hodnotami.
- Ak `w > r`, podľa hraníc uzlov sa preskočí neznáme záverečné stĺpce bez dekodovania vnútorného obsahu neznámych stĺpcov.

Toto pravidlo je možné overiť podľa výšky stromu. Listový uzol určuje spoločnú predponu podľa počtu poľ; aj keď stĺpec obsadzuje nula bajtov, dá sa určiť, či existuje. Rodičovský uzol po prečítaní hlavičky detského uzla najprv podľa dvoch dĺžok odseže podstrom a v neho dekoduje rekurezívne. Preto bez ohľadu na to, koľko záverečných stĺpcov dieťa doplní alebo preskočí, rodičovský uzol vždy číta ďalší súrodencový stĺpec od konca podstromu. Každý navštívený uzol sa prečíta len raz; čas preskoku neznámeho podstromu nezávisí od veľkosti podstromu.

Táto záruka vyžaduje, že vstupný rám je platný a že obe strany sa dohodli na spoločnej predpore. Rám neobsahuje názvy polí a typy, preto nemožno automaticky rozpoznať výmenu poradia stĺpcov rovnakej šírky ani overiť internú sémantiku neznámych záverečných stĺpcov.

## Kontrola stĺpcov

- Každý prírastok bitovo baleného stĺpca musí spĺňať `base + delta <= 255`; neníži využití horní bity konečného bajtu musia byť nula. Dekodér môže najprv dokázať šírku bitov, že celý stĺpec nepresiahne limit, inak skúma každý prvok zvlášť.
- `PFOR` používa kruhové okno. Nech `d = (value - base) mod 256`. Ak `d < 15`, polbajt sa zapíše ako `d` priamo. Zostávajúce hodnoty sa označia znakom `15`, pôvodné bajty sa zapíšu do únikovej tabuľky v poradí označení. Znaky a položky tabuľky sa musia navzájom zodpovedať.
- Stĺpec dĺžky používa `255` ako označenie dĺžok uložených vo pomocných stĺpcoch. Najprv overte, že každá pomocná hodnota je aspoň `255`, potom overte celkovú hornú hranicu dĺžky.
- Slovník reťazcov najprv skontroluje UTF-8 kódovanie každej položky, potom odstráni duplikáty. Kandidátové položky s rovnakým hashom sa porovnávajú bajt za bajtom. Nové čísla sa začínajú od `0` a rastú v poradí prvého výskytu; už videné čísla sa môžu zopakovať. Pri dekodovaní sa pre každý riadok najprv skontroluje číslo, potom sa súčíta počet bajtov riadku a skontroluje horná hranica, nakoniec sa overí, že sa všetky položky použili.
- Enkódér si môže vybrať spôsob kompresie podľa vzorky. Dekodér posúdi platnosť len na základe kompletných dát alebo dokázateľných hránic.

## Dekodovacie horné hranice

`decode` a `Buffer::decode` obmedzujú rozbaľovanie dĺžok podľa stĺpca; predvolená hodnota je `DEFAULT_LIMIT` (`2^24`). Pre kolekcie sa počíta celkový počet prvkov vo všetkých riadkoch rovnakého stĺpca, pre fixné polia podľa rozbaleného počtu prvkov, pre reťazce podľa celkového rozbaleného počtu UTF-8 bajtov. Mierka kompresie neovplyvňuje limit.

`decode_with_limit(raw, max_len)` a `Buffer::decode_with_limit(raw, max_len)` upravujú len aktuálne volanie. Na 64-bitových platformách je možné zadať `0..=2^30-1`, na 32-bitových platformách je maximum `2^27-1`; hodnoty mimo rozsahu vrátia `Error::Len`. Pri kódovaní sa predvolaný dekodovací limit nepoužíva. Pri spracovaní veľkých objemov dát je na čítacej strane potrebné nastaviť dostatočný limit alebo kódovať v dávkach. Limit obmedzuje iba stĺpce reálne dekódované v ráme. Predvolené hodnoty chýbajúcich polí sa konštruujú lokálnym kódom; volajúci musí ich prevádzku a celkovú pamäťovú zamestnanosť výsledku ovládať samostatne.

## Základný návrh

- Deterministické malé-endianové usporiadanie: všetky celé čísla aj čísla s pohyblivou desatinnou čiarkou sa kódujú podľa pevného malého-endianového usporiadania a šírky bitov; výsledný tok bajtov nezávisí od platformového poradia bajtov ani šírky ukazovateľov.
- Stĺpcové uloženie a rozdelenie na bajtové roviny: polia s rovnakým menom sa ukladajú súvisle; celé čísla (po odčítaní referenčnej hodnoty rámca) a čísla s pohyblivou desatinnou čiarkou sa rozdeľujú podľa platných bajtových rovín, čím sa zlepšuje lokálna korelácia pre `zlib` a `zstd`.
- Adaptívne kódovanie stĺpcov: pre bajtové roviny sa podľa rozloženia hodnôt vyberá konštanta, balenie s pevnou šírkou, opravné záplaty PFOR alebo pôvodný kanál; stĺpce reťazcov podľa základu prepínajú medzi konštantami, slovníkmi rozdelenými do kategórií a pôvodnými reznými kanálmi.
- Izolácia vektorových primitív: implementácie závislé od architektúry sa sústreďujú do jednotného vnútorného jadrového traitu; architektúry s malým-endianovým usporiadaním smerujú na SIMD cesty, ostatné architektúry a zvyšné dĺžky chvostov prechádzajú na skalárnu implementáciu.
- Úplná dekodovacia kontrola: podľa deterministických pravidiel sa overia koniec rámu, normatívne LEB128, obojstranná zhoda nenulových flagov uzlov, hranice stĺpcov, neníži využití doplnkové bity na konci kompresovaných stĺpcov, diskriminátorové hodnoty enumov a platnosť UTF-8.

## Podrobnosti hodnotenia výkonu

${ ./bench/detail.md }
