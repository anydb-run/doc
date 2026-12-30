# icode

Sloupcová binární knihovna pro serializaci pro Rust a JavaScript.

Na Rustové straně není potřeba závislost na `serde`; implementace kódování/dekódování se provádí derivací `icode::Encode` a `icode::Decode`; na JavaScriptové straně kódování, dekódování a statickou generaci kódu zajišťuje [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), s interoperabilitou drátového formátu s Rustem.

Výstup používá deterministní kódovací formát little-endian; stroje s různou architekturou a pořadím bajtů produkují shodný byte stream.

V rámci stejného formátu rámců lze na konec struktury připojit pole s výchozími hodnotami a staré i nové struktury pak čtou jedna druhou. Rust podporuje zapůjčení řetězců z vstupu pomocí `&str`.

Při migraci ze starého formátu rámců nejprve přečtěte existující data starým dekodérem a poté je překódujte novým enkódem. Synchronizovaně aktualizujte obě strany – Rust i JavaScript. Když starý a nový formát koexistují, dekodér vybírejte pomocí externího identifikátoru verze; spolehnout se pouze na poslední bajt pro určení formátu nestačí.

## Výkonové benchmarky

${ ./bench.md }

## Použití

### Rust

Úplně funkční kód najdete v [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Pro typy, které neimplementují Default, inicializace při chybějícím dekódování přes `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Zachování původního pořadí a typů polí; nová pole se přidávají pouze na konec struktury.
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

// Úroveň kontejneru – `#[icode(default)]` pro pole, která nejsou zvlášť specifikována, výchozí použití `Default::default()`.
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
  // 1. Základní kódování/dekódování struktur a enumerací, derivace `icode::Encode` a `icode::Decode`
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

  // 2. Opětivé použití Buffer, snížení alokace na haldě mezi voláními
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekódování polí `&'a str` bez kopíování přes zapůjčení
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Obousměrná kompatibilita vývoje polí na konci struktury (včetně vložených struktur)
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

Dokumentace rozhraní a derivacích atributů:

- `encode` / `decode`: vstupy pro jednorázovou serializaci a deserializaci.
- `Buffer`: opětivé použití interních sloupcových buffers a stavu kódovače mezi voláními, předejdě opakované alokaci paměti.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traity pro kódování/dekódování generované derivací makr; při vypnutí výchozí funkce `derive` se kompiluje jen základní rozhraní a ruční implementace.
- `#[derive(icode::Encode, icode::Decode)]`: podpora pojmenovaných struktur, tuplek, unit struktur a enumerací, včetně parametrů životního cyklu zapůjčení.

### JavaScript

Na JavaScriptové straně kódování a dekódování zajišťuje [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); úplný příklad viz [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Přímé použití kombinatorů pro sloupcové kódování a dekódování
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

// 2. Obousměrná kompatibilita vývoje polí na konci struktury
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Ředká enumerace pole (prázdná místa označují varianty bez datového nákladu)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generování JS modulů pro kódování/dekódování na základě číselných popisů, s importem podle potřeby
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

Dokumentace JavaScript modulů:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kódování a dekódování rozděleny do nezávislých kombinatorů; náklady struktur, tuplek i enumerací jsou mapovány do pozičních polí, umožňující tree-shaking optimalizaci s balíčky.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generování statických JS modulů pro kódování/dekódování z číselných popisů typů, hromadný výstup přes `icode2js` v příkazovém řádku.
- Úplný seznam typů, kódy chyb a návod pro generování kódu viz [dokumentace icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Vývoj a kompatibilita struktur

Struktury odpovídají pole podle pozice. Pořadí, typ a způsob kódování již kódovaných polí ponechte beze změny; na konec stačí připojit pole s výchozími hodnotami a čtení napříč verzemi funguje. Toto pravidlo platí i pro vložené struktury a struktury v kolekcích.

- Když nová struktura čte stará data, doplní výchozí hodnoty pouze pro chybějící závěrečné sloupce. Pokud byl sloupec, který byl deklarován jako existující, zkrácen, vrací se chyba.
- Stará struktura čtoucí nová data přeskočí neznámé závěrečné sloupce; při překódování se tyto sloupce zahodí. Pokud je třeba zachovat rozšířená pole, měl je zpět zapisovat program, který zná kompletní strukturu.
- Záměna pořadí polí stejného typu může potichu změnit význam. Základní tuple a payloady enumů nemají nezávislou hranici struktury; při nutnosti rozšíření je lze zabalit do struktury. U vícevariantního enumu: pokud se na konec přidá varianta obsahující strukturu a počet nových variant je nula, stará i nová verze se dají čít obousměrně. Rozšíření jednovariantního enumu na vícevariantní mění rozvržení sloupce tagů a tímto pravidlem není kryto.
- Udržujte jedinečnost klíčů kolekcí. Pokud se po načtení různé klíče sloučí ke stejné hodnotě, `BTreeMap` i `BTreeSet` vrací `Error::DuplicateKey`.

Dokumentace konfiguračních atributů:

- `#[icode(default)]` (pole): označuje nová pole na konci struktury, při chybě volá `Default::default()`; neskočená pole za tímto atributem musí být rovněž označena `default` nebo `skip`.
- `#[icode(default)]` (struktura): pro pole v aktuální struktuře, která nejsou zvlášť nakonfigurovaná a nejsou přeskočená, aktivuje `Default::default()`; typy polí musí implementovat `Default`.
- `#[icode(default = výraz)]`: Určuje inicializační výraz pro chybějící pole; vhodné pro typy, které neimplementují `Default`, nebo pro scénáře vyžadující nenulovou výchozí hodnotu. Ve výrazu `Self` odkazuje na původní strukturu nebo enum, `return` vrací pouze počáteční hodnotu daného pole.
- `#[icode(skip)]`: ignoruje kódování i dekódování tohoto pole; při dekódování se doplní pomocí `Default::default()`, nebo v kombinaci s `#[icode(skip, default = výraz)]` se určí počáteční hodnota.
- `#[icode(crate = cesta)]`: určuje cestu expanze makra při reexportu `icode` přes obalový crate.

Když chybí celé vnořené pole, objekt se sestaví podle inicializačních pravidel vnějšího pole. Například u `EndpointV2` z ukázky: při čtení stávajícího starého endpoingu chybějící `port` vrátí `8080`. Pokud celý endpoing chybí a vnější úroveň používá `#[icode(default)]`, odvozené `EndpointV2::default()` nastaví port na `0`.

## Formát rámců

Každá kořenová hodnota se kóduje do jednoho rámcu, který po sobě obsahuje: data sloupců, metadata struktur v preorderu a celkovou délku metadat zapsanou v obráceném pořadí bajtů. Celá čísla metadat i počet výjimek sbalených sloupců používají nejkratší bezznamenný LEB128.

Při absenci uzlů struktur se na konec rámcu i tak zapisuje `0`. Například `()` se kóduje jako `[0]`, `7u8` jako `[7, 0]`. I když nově přidaná varianta enumu poprvé zavádí strukturu, dokud se v tomto rámci nepoužívá, rozvržení rámcu stávajících variant zůstává beze změny.

Soubory sloupců struktur emitují uzel pouze při počtu prvků větším než nula; prázdné kolekce, `Option::None` a vícevariantní enumy s nulovým počtem nevytvářejí payload ani nezapisují uzel. Uzel nejprve zapisuje kompaktní hlavičku `(počet_polí << 2) | (má_payload << 1) | má_potomky`, poté zapisuje nenulový počet bajtů payloadu a nenulový počet bajtů potomkovských metadat pouze tehdy, je-li odpovídající příznak 1. Počet polí nezahrnuje `skip`, ale zahrnuje polí s nulovým počtem bajtů; délka potomků nezahrnuje aktuální uzel.

Nechť počet zapisovaných polí je `w`, počet čtených polí je `r` a délka povinného prefixu je `p`.

- Při `w < p` se dekodování odmítá.
- Pak se přečtou první `min(w, r)` sloupce. Každý vnořený uzel toto pravidlo aplikuje nezávisle.
- Když `w <= r`, payload a metadata potomků v tomto uzlu musí být přesně spotřebovány, zbyvajících `r - w` polí se doplní výchozími hodnotami.
- Když `w > r`, neznámý konec se přeskočí podle hranic uzlů; vnitorní obsah neznámých sloupců se neparsoví.

Toto pravidlo lze ověřit podle výšky stromu. Listové uzly určují společný předfix podle počtu polí; i když sloupec zabírá nula bajtů, lze určit, zda existuje. Po načtení hlavičky dceřiného uzlu rodič nejprve podle dvou délek vyřeže podstrom a teprve poté v něm dekóduje rekuzivně. Bez ohledu na to, kolik koncových sloupců dceřiny doplní nebo přeskočí, rodič načte sloupec dalšího sourozence od konce podstromu. Každý navštívený uzel se přečte pouze jednou a čas potřebný k přeskočení neznámého podstromu nezávisí na jeho velikosti.

Tato záruka předpokládá, že vstupní rámy jsou platné a obě strany dohodly společný předfix. Rám nenesé jména polí ani typy, nelze proto automaticky rozpoznat změnu pořadí polí stejné šířky ani ověřit vnitorní sémantiku neznámých koncových sloupců.

## Validace sloupců

- U sloupce s bitovým balením musí každý delta splňovat `base + delta <= 255`, nepoužité horní bity posledního bajtu musí být nulové. Dekodér může nejdřív pomocí bitové šířky prokázat, že celý sloupec nepřekročí, jinak zkontroluje položku po položce.
- `PFOR` používá kruhové okno. Nechť `d = (value - base) mod 256`. Když `d < 15`, nibble se musí napsat přímo jako `d`. Zbývající hodnoty zapíší znak `15` a původní bajty se ukládají do escape tabulky v pořadí znaků. Znak a položka tabulky musí odpovídat jeden na jednoho.
- Sloupec délek používá `255` jako označení délky uložené v pomocném sloupci. Nejprve se zkontroluje, že každá pomocná hodnota je alespoň `255`, poté se zkontroluje horní limit celkové délky.
- Pro řetězce slovníku se nejdřív validuje UTF-8 kódování každé položky, poté se odstraní duplikáty. Kandidate se stejným hashem se porovnává bajt po bajtu. Nová čísla začínají na `0` a stoupají v pořadí prvního vyskytnutí; již známá čísla se mohou opakovat. Při dekódování se řádek po řádku nejdřív zkontroluje číslo, poté se sčítá počet bajtů daného řádce a zkontroluje se horní limit, nakonec se potvrdí, že všechny položky byly využity.
- Kódér může podle vzorkování zvolit způsob komprese. Dekodér určí platnost pouze na základě úplných dat nebo prokazatelných meze.

## Horní limit dekódování

`decode` a `Buffer::decode` omezují rozbalenou délku podle sloupce; výchozí hodnota je `DEFAULT_LIMIT` (`2^24`). Pro sady se počítá celkový počet prvků ve všech řádcích stejného sloupce, pro pole pevné délky se počítá počet rozbalených prvků, pro řetězce se počítá celkový počet rozbalených UTF-8 bajtů. Poměr komprese limit neovlivňuje.

`decode_with_limit(raw, max_len)` a `Buffer::decode_with_limit(raw, max_len)` upravují pouze toto konkrétní volání. Na 64bitové platformě lze zadat `0..=2^30-1`, na 32bitové platformě je maximum `2^27-1`; mimo rozsah se vrací `Error::Len`. Při kódování se výchozí horní limit dekódování nepoužívá. Při zpracování velkých objemů dat je nutné na čtecí straně nastavit dostatečný limit nebo kódovat v dávkách. Limit omezuje pouze skutečně dekódované sloupce v rámu. Výchozí hodnoty chybějících polí se konstruují lokálním kódem; volající strana musí samostatně řídit jejich náročnost i celkovou spotřebu paměti výsledku.

## Základní design

- Deterministické little-endian: všechna celá i plovoucí čísla se kódují do pevného little-endian řazení s danou šířkou bitů; výstupní byte stream nezávisí na byte řazení ani šířce ukazatele platformy.
- Sloupcové ukládání a rozdělení bajtových rovin: pole se stejným názvem se ukládají souvisle; celá čísla (po odečtení referenční hodnoty snímku) a plovoucí čísla se rozkládají do signifikantních bajtových rovin, čímž se zlepšuje lokální korelace pro `zlib` a `zstd`.
- Adaptivní sloupcové kódování: bajtové roviny vybírají na základě distribuce hodnot konstanty, balíkování podle šířky bitů, `PFOR` opravný patch pro odlehlé hodnoty nebo surový kanál; řetězcové sloupce přepínají podle kardinality mezi konstantami, roztříděným slovníkem a surovým kanálem seřezů.
- Izolace vektorových primitiv: architekturově závislé vektorové implementace jsou sjednoceny v interním unified core traitu; little-endian architektury se řadí do SIMD cesty, ostatní architektury a zbytkové délky se vrací ke skalární implementaci.
- Kompletní validace dekódování: podle deterministických pravidel se validuje konec rámu, kanonické LEB128, bijekce nelnulých příznaků uzlů, hranice sloupců, nepoužité nulové bity na konci kompresovaných sloupců, diskriminatorové hodnoty enumerací a platnost UTF-8.

## Detail výkonových benchmarků

${ ./bench/detail.md }
