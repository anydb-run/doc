# icode

Ett kolumnbaserat binärt serialiseringsbibliotek för Rust och JavaScript.

Rust-sidan kräver inget beroende av `serde` och implementerar kodning och avkodning genom att härleda `icode::Encode` och `icode::Decode`; JavaScript-sidan tillhandahåller kodning, avkodning och statisk kodgenerering via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) och är interoperabel med Rust-sidans linjeformat.

Resultatet använder ett deterministiskt little-endian-kodningsformat, vilket ger identiska byteströmmar på maskiner med olika arkitekturer och byteordning.

Inom samma ramformat kan nya och gamla strukturer läsa varandras data när fält med standardvärden lägs till i slutet av strukturen. Rust stöder att låna strängar från indata med `&str`.

Vid uppgradering från ett äldre ramformat läs först den befintliga datan med den gamla avkodaren och koda sedan om den med den nya kodaren. Uppdatera Rust- och JavaScript-sidorna samtidigt. När nya och gamla format samexisterar väljs avkodaren med hjälp av en extern versionsidentifierare; formatet får inte avgöras enbart utifrån den sista byten.

## Prestandatestning

${ ./bench.md }

## Användning

### Rust

Komplett körbar kod finns i [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// För typer som inte implementerar Default används `#[icode(default = ...)]` för att initialisera vid avkodning när data saknas.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Behåll den ursprungliga ordningen och typen för befintliga fält, och lägg endast till nya fält i slutet av structen.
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

// `#[icode(default)]` på containernivå gör att fält som inte specificeras separat som standard använder Default::default().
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
  // 1. Grundläggande kodning och avkodning för structs och enums, med härledda `icode::Encode` och `icode::Decode`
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

  // 2. Återanvänd Buffer för att minska heap-allokeringar mellan anrop
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nollkopierad avkodning genom att låna `&'a str`-fält
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tvåvägs kompatibel utveckling av fält i slutet av structs (inklusive nästlade structs)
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

Beskrivning av gränssnitt och härledda egenskaper:

- `encode` / `decode`: Inträdespunkter för enstaka serialisering respektive deserialisering.
- `Buffer`: Återanvänds mellan anrop för interna kolumnbuffertar och kodningsstatus, vilket undviker upprepade minnesallokeringar.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Stöder de kodnings- och avkodningstrait som genereras av härledningsmakron. Om standardfunktionen `derive` inaktiveras kompileras endast kärngränssnitt och manuella implementationer.
- `#[derive(icode::Encode, icode::Decode)]`: Stöder namngivna structs, tupelstructs, enhetsstructs och enums, samt livscykelparametrar för lånade referenser.

### JavaScript

JavaScript-sidan tillhandahåller kodning och avkodning via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode). Ett komplett exempel finns i [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Använd kompositörer direkt för kolumnbaserad kodning och avkodning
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

// 2. Tvåvägs kompatibel utveckling av fält i slutet av structs
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Gles array-enum (tomma platser representerar varianter utan nyttolast)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generera JS-kodnings- och avkodningsmoduler som importeras vid behov baserat på numeriska beskrivningar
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

Beskrivning av JavaScript-moduler:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodning och avkodning separeras i fristående kompositörer. Structs, tupler och enum-nyttolaster mappas alla till positionsbaserade arrayer och optimeras vid behov med en packager.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Genererar statiska JS-kodnings- och avkodningsmoduler baserat på numeriska typbeskrivningar, med batchutmatning via kommandoradsverktyget `icode2js`.
- En komplett lista över typer, felkoder och instruktioner för kodgenerering finns i [icode.js-dokumentationen](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Strukturutveckling och kompatibilitet

Strukturer matchar fält efter position. Genom att behålla ordning, typ och kodningssätt för redan kodade fält och lägga till fält med standardvärden i slutet kan man läsa data över versionsgränser. Denna regel gäller även för nästlade strukturer och strukturer i samlingar.

- När en ny struktur läser gammal data fylls endast saknade fält i slutet med standardvärden. Om ett fält som deklarerats som existerande trunkeras, returneras ett fel.
- En gammal struktur som läser ny data hoppar över okända fält i slutet, och vid omkodning kasseras dessa fält. Om utökningsfält behöver bevaras ska de skrivas tillbaka av ett program som känner till hela strukturen.
- Att byta ordning på fält av samma typ kan tyst ändra innebörden. Vanliga tupler och enum-laster har inga egna strukturgränser; vid utökning kan de omslutas av en struktur. För en enum med flera varianter, om en variant som innehåller en struktur läggs till i slutet och antalet nya varianter är noll, kan nya och gamla versioner läsa åt båda hållen. Att utöka en enum med en enda variant till en med flera varianter ändrar dock etikettkolonnens layout och omfattas inte av denna regel.
- Bevara nycklarnas unikheter i samlingar. Om olika nycklar slås samman till samma värde efter läsning returnerar `BTreeMap` och `BTreeSet` `Error::DuplicateKey`.

Beskrivning av konfigurationsegenskaper:

- `#[icode(default)]` (fält): Markera ett nyligen tillagt fält i slutet av en struct. Om data saknas anropas `Default::default()`. Fält som kommer efter denna egenskap och inte ska hoppas över måste också markeras med `default` eller `skip`.
- `#[icode(default)]` (struct): Aktiverar `Default::default()` för alla fält i den aktuella structen som inte har konfigurerats separat och inte är markerade för att hoppas över. Fältens typer måste implementera `Default`.
- `#[icode(default = uttryck)]`: specificerar ett initialiseringsuttryck för saknade fält. Används för typer som inte implementerar `Default` eller när ett icke-noll standardvärde krävs. `Self` i uttrycket pekar på den ursprungliga strukturen eller enumen, och `return` returnerar endast initialvärdet för det aktuella fältet.
- `#[icode(skip)]`: Ignorerar kodning och avkodning av fältet. Vid avkodning fylls fältet med `Default::default()` eller, i kombination med `#[icode(skip, default = uttryck)]`, med ett specificerat initialvärde.
- `#[icode(crate = sökväg)]`: Specificerar sökvägen för makroexpansion när `icode` omsluts och exporteras via ett annat crate.

Om ett helt nästlat fält saknas skapas objektet enligt det yttre fältets initialiseringsregler. I exemplet med `EndpointV2` får man `8080` när en befintlig gammal endpoint läses och `port` saknas. Om hela endpointen saknas och det yttre fältet använder `#[icode(default)]`, sätter den härledda `EndpointV2::default()` porten till `0`.

## Ramformat

Varje rotvärde kodas som en ram som i tur och ordning innehåller kolumndata, metadata om strukturer i förordningsföljd, samt metadataens totala längd skriven byte-omvänd. Metadataheltal och undantagsantal i packade kolumner använder kortaste osignerade LEB128.

Även när det inte finns några strukturknutar skrivs en `0` i ramen. Till exempel kodas `()` som `[0]` och `7u8` som `[7, 0]`. Även om en ny enumvariant för första gången introducerar en struktur, förblir ramlayouten för de befintliga varianterna oförändrad så länge den nya varianten inte används i den aktuella ramen.

En strukturfältgrupp genererar en nod endast om elementantalet är större än noll; tomma samlingar, `Option::None` och enumvarianter med noll element genererar varken last eller nod. Noden skriver först en kompakt rubrik `(antal_fält << 2) | (har_last << 1) | har_underordnade`, därefter skrivs endast icke-noll värden för lastens byteantal och underordnadas metadatabyteantal om motsvarande flagga är satt. Antal fält exkluderar `skip` men inkluderar nollbytefält; underordnadas längd inkluderar inte den aktuella noden.

Låt antalet skrivna fält vara `w`, antalet lästa fält `r` och det obligatoriska prefixets längd `p`.

- Om `w < p` avvisas avkodningen.
- Annars läses de första `min(w, r)` kolumnerna. Denna regel tillämpas oberoende på varje nästlad nod.
- Om `w <= r` måste lasten och underordnadas metadata inom den aktuella noden förbruka exakt allt utrymme; de återstående `r - w` fälten fylls med standardvärden.
- Om `w > r` hoppar man över okänt innehåll i slutet enligt nodgränserna och tolkar inte okända kolumners inre innehåll.

Denna regel kan verifieras utifrån trädets höjd. Lövnoder bestämmer det gemensamma prefixet utifrån antalet fält; även om en kolumn upptar noll byten kan man fastställa om den existerar. Efter att ha läst en föräldranods rubrik delar den först ut underträdet enligt de två längderna och avkodar sedan rekursivt inom utdelningen. Oavsett hur många fält i slutet en underordnad nod fyller ut eller hoppar över, läser föräldranoden alltid nästa syskonekolumn från underträdets slut. Varje besökt nod läses endast en gång, och tidsåtgången för att hoppa över okända underträd är oberoende av deras storlek.

Denna garanti förutsätter att indata-ramen är giltig och att båda parter har kommit överens om ett gemensamt prefix. Ramen bär inte med sig fältnamn eller typer, så den kan inte automatiskt identifiera omordning av fält med samma bredd, och den kan inte heller verifiera okända fält i slutets inre semantik.

## Kolumnvalidering

- Varje inkrement i en bitpackad kolumn måste uppfylla `base + delta <= 255`, och de oanvända övre bitarna i den sista byten måste vara noll. Avkodaren kan först bevisa med hjälp av bitbredden att hela kolumnen inte kommer att överflöda; annars kontrolleras varje element separat.
- `PFOR` använder ett cirkulärt fönster. Låt `d = (value - base) mod 256`. Om `d < 15` måste halvbyten skrivas direkt som `d`. För övriga värden skrivs markören `15`, och den ursprungliga byten lagras i en escape-tabell i markörens ordning. Markörer och tabellposter måste korrespondera ett-till-ett.
- Längdkolumner lagrar längder markerade med `255` i en hjälpkolumn. Kontrollera först att varje hjälpvärde är minst `255` och därefter att den totala längden inte överskrider sin övre gräns.
- För en strängordbok valideras först UTF-8-kodningen för varje post, därefter kontrolleras dubbletter. Kandidatposter med samma hash jämförs byte för byte. Nya nummer tilldelas från `0` i den ordning posterna först förekommer; befintliga nummer kan återanvändas. Vid avkodning kontrolleras först numret för varje rad, därefter ackumuleras radens byteantal och dess övre gräns kontrolleras, och slutligen säkerställs att alla poster har använts.
- Kodaren kan välja komprimeringsmetod baserat på sampling. Avkodaren bedömer giltigheten enbart utifrån den fullständiga datan eller bevisbara gränser.

## Avkodningsgränser

`decode` och `Buffer::decode` begränsar som standard utvidgningslängden per kolumn till `DEFAULT_LIMIT` (`2^24`). För samlingar beräknas gränsen utifrån det totala antalet element i alla rader för samma kolumn; för fixt långa arrayer utifrån antalet element efter utvidgning, och för strängar utifrån det totala antalet UTF-8-byten efter utvidgning. Komprimeringsgraden påverkar inte gränsen.

`decode_with_limit(raw, max_len)` och `Buffer::decode_with_limit(raw, max_len)` justerar endast den aktuella anropningen. På 64-bitarsplattformar kan värden i intervallet `0..=2^30-1` anges, medan den maximala gränsen på 32-bitarsplattformar är `2^27-1`; värden utanför intervallet returnerar `Error::Len`. Gränsen tillämpas inte vid kodning. Vid hantering av stora datamängder måste en tillräcklig gräns ställas in på läsarsidan eller så bör data kodas i omgångar. Gränsen begränsar endast de kolumner som faktiskt avkodas i ramen. Standardvärden för saknade fält skapas av lokal kod, och anroparen måste separat kontrollera deras kostnad samt det totala minnesanvändningen för resultatet.

## Kärndesign

- Deterministisk little-endian: Alla heltal och flyttal kodas med en fast little-endian-ordning och bitbredd, vilket ger en byteström som är oberoende av plattformens byteordning och pekarebredd.
- Kolumnbaserad lagring och uppdelning av byteplan: Fält med samma namn lagras sammanhängande. Heltal (efter subtraktion med ramens basvärde) och flyttal delas upp i effektiva byteplan för att förbättra den lokala korrelationen för komprimering med `zlib` och `zstd`.
- Adaptiv kolumnkodning: Byteplan väljer automatiskt mellan konstanter, packning med variabel bitbredd, `PFOR`-undantagskorrigeringar eller råa kanaler baserat på datans fördelning. Strängkolumner växlar mellan konstanter, uppdelade ordböcker och råa snitt baserat på kardinalitet.
- Isolering av vektorprimitiver: Arkitekturspecifika vektorimplementationer är samlade i en enhetlig intern kärntrait. Little-endian-arkitekturer dirigeras till SIMD-sökvägar, medan övriga arkitekturer och resterande längder faller tillbaka på skalära implementationer.
- Validering av fullständig avkodning: validera ramens slut enligt deterministiska regler, standardisera LEB128, säkerställ en bijektion mellan noll- och icke-noll-flaggor för noder, kontrollera kolumngränser, säkerställ att oanvända fyllnadsbitar i slutet av komprimerade kolumner är noll, samt verifiera enum-diskriminator

## Detaljer om prestandatestning

${ ./bench/detail.md }
