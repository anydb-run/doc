# icode

Eine spaltenorientierte Binärserialisierungs-Bibliothek für Rust und JavaScript.

Auf der Rust-Seite ist keine Abhängigkeit von `serde` erforderlich; die Kodierung und Dekodierung werden durch Ableiten von `icode::Encode` und `icode::Decode` implementiert. Auf der JavaScript-Seite werden Kodierung, Dekodierung und statische Codegenerierung von [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) bereitgestellt, wobei das Zeilenformat mit der Rust-Seite interoperabel ist.

Das Ergebnis verwendet ein deterministisches Little-Endian-Kodierungsformat, sodass auf Maschinen unterschiedlicher Architekturen und Byte-Endianness identische Byte-Streams erzeugt werden.

Innerhalb desselben Frame-Formats können alte und neue Structs nach dem Anhängen von Feldern mit Standardwerten am Ende des Structs gegenseitig gelesen werden. Rust unterstützt das Borrowing von Strings aus der Eingabe über `&str`.

Beim Upgrade vom alten Frame-Format werden zunächst die vorhandenen Daten mit dem alten Decoder gelesen und anschließend mit dem neuen Encoder neu kodiert. Beide Seiten – Rust und JavaScript – sind synchron zu aktualisieren. Wenn alte und neue Formate koexistieren, wird der Decoder anhand eines externen Versionsidentifikators ausgewählt; das Format darf nicht allein anhand des letzten Bytes bestimmt werden.

## Leistungsbewertung

${ ./bench.md }

## Verwendung

### Rust

Den vollständigen, lauffähigen Code finden Sie in [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Für Typen, die Default nicht implementieren, erfolgt die Initialisierung bei fehlenden Werten über `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Die ursprüngliche Feldreihenfolge und die Typen bleiben unverändert; neue Felder werden ausschließlich am Ende der Struktur hinzugefügt.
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

// `#[icode(default)]` auf Containerebene verwendet für nicht separat konfigurierte Felder standardmäßig `Default::default()`.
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
  // 1. Grundlegende Kodierung und Dekodierung von Strukturen und Enums durch Ableiten von `icode::Encode` und `icode::Decode`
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

  // 2. Wiederverwendung von Buffer zur Reduzierung von Heap-Allokationen bei Aufrufübergängen
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-Copy-A
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Bidirektionale Kompatibilität bei der Entwicklung von Feldern am Ende von Strukturen (einschließlich verschachtelter Strukturen)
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

Erklärung zu Schnittstellen und abgeleiteten Merkmalen:

- `encode` / `decode`: Einstiegspunkte für eine einzelne Serialisierung bzw. Deserialisierung.
- `Buffer`: Wiederverwendung interner Spaltenpuffer und Encoder-Zustände über mehrere Aufrufe hinweg, um wiederholte Speicherzuweisungen zu vermeiden.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Unterstützt die von abgeleiteten Makros generierten Encode- und Decode-Traits. Bei deaktivierter Standard-`derive`-Funktion werden nur die Kernschnittstellen und manuellen Implementierungen kompiliert.
- `#[derive(icode::Encode, icode::Decode)]`: Unterstützt benannte Strukturen, Tupelstrukturen, Unit-Strukturen und Enumerations sowie Levensdauerparameter mit Borrowing.

### JavaScript

Die JavaScript-Seite stellt Encode und Decode über [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) bereit. Ein vollständiges Beispiel finden Sie unter [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Direkte Verwendung von Kombinatoren für spaltenbasiertes Kodieren und Dekodieren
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

// 2. Bidirektionale Kompatibilität bei der Entwicklung von Feldern am Ende von Strukturen
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse-Array-Enumerations (leere Stellen repräsentieren Varianten ohne Nutzlast)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generierung bedarfsgerechter JS-Encode- und Decode-Module auf Basis numerischer Beschreibungen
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

Erklärung der JavaScript-Module:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Encode und Decode werden in unabhängige Kombinatoren aufgeteilt. Strukturen, Tupel und Enumerations-Nutzlasten werden jeweils als Positionsarrays abgebildet, um die Tree-Shaking-Optimierung des Bundeckers zu unterstützen.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Erzeugen statische JS-Encode- und Decode-Module auf Basis numerischer Typbeschreibungen und geben sie über das Befehlszeilenwerkzeug `icode2js` in Massen aus.
- Eine vollständige Typenliste, Fehlercodes und Erläuterungen zur Codegenerierung finden Sie in der [icode.js-Dokumentation](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Strukturelle Entwicklung und Kompatibilität

Structs ordnen Felder nach Position zu. Bleiben die Reihenfolge, Typen und Kodierung bereits kodierter Felder unverändert, ermöglicht das Anhängen von Feldern mit Standardwerten am Ende die Versionsübergreifende Lesebarkeit. Diese Regel gilt gleichermaßen für verschachtelte Structs und Structs innerhalb von Sammlungen.

- Wenn ein neuer Struct alte Daten liest, werden lediglich fehlende abschließende Spalten mit Standardwerten gefüllt. Wird eine deklarierte vorhandene Spalte abgeschnitten, wird ein Fehler zurückgegeben.
- Ein alter Struct überspringt unbekannte abschließende Spalten beim Lesen neuer Daten und verwirft diese beim Neukodieren. Müssen erweitere Felder erhalten werden, ist das Programm, das die vollständige Struktur kennt, dafür zuständig, sie zurückzuschreiben.
- Das Vertauschen von Feldern desselben Typs kann die Semantik still ändern. Einfache Tupel und Enum-Payloads haben keine eigenständige Struct-Grenze; bei Bedarf kann ein Struct-Wrapper verwendet werden. Bei einem Multi-Variante-Enum ermöglichen das Anhängen einer Variante, die ein Struct enthält, am Ende und eine Zählung der neuen Variante von null den bidirektionalen Austausch zwischen alten und neuen Versionen; die Erweiterung eines Single-Variante-Enums zu einem Multi-Variante-Enum ändert das Layout der Tag-Spalte und ist hier nicht abgedeckt.
- Die Eindeutigkeit der Sammlungs-Keys ist sicherzustellen. Werden nach dem Lesen verschiedene Keys zu ein und demselben Wert zusammengeführt, geben `BTreeMap` und `BTreeSet` `Error::DuplicateKey` zurück.

Erklärung der Konfigurationseigenschaften:

- `#[icode(default)]` (Feld): Kennzeichnet ein neu hinzugefügtes Feld am Ende einer Struktur. Fehlt das Feld, wird `Default::default()` aufgerufen. Alle nach dieser Eigenschaft folgenden, nicht übersprungenen Felder müssen ebenfalls mit `default` oder `skip` gekennzeichnet sein.
- `#[icode(default)]` (Struktur): Aktiviert für alle in der aktuellen Struktur nicht separat konfigurierten und nicht übersprungenen Felder einheitlich `Default::default()`. Die Feldtypen müssen `Default` implementieren.
- `#[icode(default = Ausdruck)]`: Gibt einen Initialisierungsausdruck für fehlende Felder an; geeignet für Typen, die `Default` nicht implementieren, oder für Szenarien, in denen ein nicht-nulles Standardwert erforderlich ist. `Self` im Ausdruck verweist auf den ursprünglichen Struct oder die ursprüngliche Enum, und `return` liefert lediglich den Initialwert des Feldes.
- `#[icode(skip)]`: Ignoriert das Kodieren und Dekodieren dieses Feldes. Beim Dekodieren wird es mit `Default::default()` aufgefüllt oder, in Kombination mit `#[icode(skip, default = Ausdruck)]`, mit einem angegebenen Anfangswert versehen.
- `#[icode(crate = Pfad)]`: Gibt den Makroerweiterungspfad an, wenn `icode` über ein umhüllendes Crate neu exportiert wird.

Wenn ein gesamtes verschachteltes Feld fehlt, wird das Objekt gemäß den Initialisierungsregeln des äußeren Feldes konstruiert. Am Beispiel `EndpointV2` aus der Demo: Bei einem vorhandenen alten Endpoint fehlt `port` und liefert `8080`. Fehlt der gesamte Endpoint und die äußere Ebene verwendet `#[icode(default)]`, setzt die abgeleitete Methode `EndpointV2::default()` den Port auf `0`.

## Frame-Format

Jeder Wurzelwert wird als Frame kodiert, der nacheinander die Spaltendaten, die in Vorordnung angeordneten Struct-Metadaten und die Gesamtlänge der Metadaten (byteumgekehrt geschrieben) enthält. Metadaten-Ganzzahlen und Ausnahmezählungen in gepackten Spalten verwenden jeweils minimales unsigned LEB128.

Fehlt es an Struct-Knoten, wird am Frame-Ende trotzdem eine `0` geschrieben. `()` wird beispielsweise zu `[0]` und `7u8` zu `[7, 0]` kodiert. Selbst wenn eine neue Enum-Variante erstmals ein Struct einführt, bleibt das Frame-Layout bestehender Varianten unverändert, solange dieses Frame es nicht verwendet.

Struct-Spalten-Gruppen emittieren Knoten nur, wenn die Elementanzahl größer null ist; leere Sammlungen, `Option::None` und Zero-Count-Enum-Varianten erzeugen weder Payload noch schreiben sie einen Knoten. Ein Knoten schreibt zunächst den kompakten Header `(Feldanzahl << 2) | (Hat_Payload << 1) | Hat_Nachkommen`, anschließend werden die nicht-null Payload-Byteanzahl und die nicht-null Nachkommen-Metadaten-Byteanzahl nur dann geschrieben, wenn das jeweilige Flag auf 1 steht. Die Feldanzahl schließt `skip` aus und enthält null-Byte-Felder; die Nachkommenlänge umfasst nicht den aktuellen Knoten.

Sei die Anzahl der geschriebenen Felder `w`, die Anzahl der gelesenen Felder `r` und die Länge des obligatorischen Präfixes `p`.

- Wenn `w < p`, wird die Dekodierung abgelehnt.
- Andersfalls werden die ersten `min(w, r)` Spalten gelesen. Jeder verschachtelte Knoten wendet diese Regel unabhängig an.
- Wenn `w <= r`, müssen die Payload und die Nachkommen-Metadaten innerhalb dieses Knotens genau aufgebraucht sein; die verbleibenden `r - w` Felder verwenden Standardwerte.
- Wenn `w > r`, wird der unbekannte Abschluss entlang der Knotengrenzen übersprungen, ohne den internen Inhalt unbekannter Spalten zu parsen.

Diese Regel lässt sich anhand der Baumhöhe verifizieren. Blätterknoten bestimmen über die Feldanzahl ein gemeinsames Präfix; auch wenn eine Spalte null Bytes belegt, ist ihre Existenz feststellbar. Nach dem Lesen des Headers eines Kindknotens schneidet der Elternknoten gemäß den beiden Längen zuerst den Teilbaum heraus und dekodiert dann rekursiv innerhalb des Slices. Unabhängig davon, wie viele Schlusspalten ein Kindknoten auffüllt oder überspringt, liest der Elternknoten die nächste Geschwisterspalte vom Ende des Teilbaums. Jeder besuchte Knoten wird nur einmal gelesen, und die Zeit zum Überspringen eines unbekannten Teilbaums ist unabhängig von dessen Größe.

Diese Garantie setzt voraus, dass das Eingabe-Frame gültig ist und beide Seiten das gemeinsame Präfix vereinbart haben. Das Frame enthält keine Feldnamen und Typen, daher kann eine Umtauschreihenfolge gleichbreiter Felder nicht automatisch erkannt und die interne Semantik unbekannter abschließender Spalten nicht validiert werden.

## Spaltenvalidierung

- Jedes Inkrement in einer bitgepackten Spalte muss `base + delta <= 255` erfüllen; ungenutzte High-Bits des letzten Bytes müssen null sein. Der Decoder kann zunächst über die Bitbreite nachweisen, dass die gesamte Spalte nicht überläuft, andernfalls erfolgt eine einzelnachweisende Überprüfung.
- `PFOR` verwendet ein ringförmiges Fenster. Sei `d = (value - base) mod 256`. Wenn `d < 15`, muss das Nibble `d` direkt enthalten. Alle anderen Werte schreiben das Marker `15`, und das ursprüngliche Byte wird in Marker-Reihenfolge in die Escape-Tabelle eingetragen. Marker und Tabelleneinträge müssen sich eins-zu-eins entsprechen.
- Längenspalten markieren Längen, die in Hilfs-Spalten gespeichert sind, mit `255`. Zuerst wird geprüft, ob jeder Hilfs-Wert mindestens `255` beträgt, anschließend wird die obere Grenze der Gesamtlänge geprüft.
- Das String-Dictionary validiert zuerst die UTF-8-Kodierung jedes Eintrags und prüft dann Duplikate. Kandidateneinträge mit gleichem Hash werden bytegenau verglichen. Neue Indizes beginnen bei `0` und werden in Reihenfolge ihres ersten Auftretens hochgezählt; bereits gesehene Indizes dürfen wiederholt werden. Beim Decodieren wird zeilenweise zuerst der Index geprüft, dann die Byte-Anzahl der Zeile kumuliert und die Obergrenze kontrolliert, schließlich wird bestätigt, dass alle Einträge verwendet wurden.
- Der Encoder kann das Kompressionsverfahren anhand von Stichproben wählen. Der Decoder prüft die Gültigkeit ausschließlich auf Basis vollständiger Daten oder nachweisbarer Grenzen.

## Dekodierungsgrenzen

`decode` und `Buffer::decode` begrenzen die aufgeblasene Länge standardmäßig pro Spalte, mit dem Default-Wert `DEFAULT_LIMIT` (`2^24`). Sammlungen werden über die Gesamtanzahl der Elemente aller Zeilen derselben Spalte berechnet, Fixlängen-Arrays über die aufgeblasene Elementanzahl, Strings über die gesamte aufgeblasene UTF-8-Byteanzahl. Die Kompressionsrate beeinflusst die Grenze nicht.

`decode_with_limit(raw, max_len)` und `Buffer::decode_with_limit(raw, max_len)` wirken sich nur auf den aktuellen Aufruf aus. Auf 64-Bit-Plattformen ist `0..=2^30-1` zulässig, auf 32-Bit-Plattformen maximal `2^27-1`; außerhalb dieses Bereichs wird `Error::Len` zurückgegeben. Bei der Kodierung wird die Standard-Dekodierungsgrenze nicht angewendet. Bei der Verarbeitung großer Datenmengen muss die Obergrenze auf der Leseseite ausreichend gesetzt oder stückweise kodiert werden. Die Grenze beschränkt nur die tatsächlich im Frame dekodierten Spalten. Standardwerte für fehlende Felder werden durch den lokalen Code konstruiert; der Aufrufende muss deren Overhead und den gesamten Speicherverbrauch des Ergebnisses separat steuern.

## Kerndesign

- Deterministische Little-Endian-Reihenfolge: Alle Ganzzahlen und Gleitkommazahlen werden in fester Little-Endian-Reihenfolge und Bitbreite kodiert. Der resultierende Byte-Stream ist unabhängig von der Byte-Reihenfolge und der Pointerbreite der Plattform.
- Spaltenbasierte Speicherung und Aufteilung in Byte-Ebenen: Felder mit demselben Namen werden zusammenhängend gespeichert. Ganzzahlen (nach Subtraktion des Frame-Basiswerts) und Gleitkommazahlen werden nach ihren effektiven Byte-Ebenen aufgeteilt, um die lokale Korrelation für `zlib` und `zstd` zu verbessern.
- Adaptive Spaltenkodierung: Die Byte-Ebenen wählen je nach Werteverteilung zwischen Konstanten, Bitbreitenpackung, `PFOR`-Ausreißer-Patch oder Rohkanal. Zeichenketten-Spalten wechseln je nach Kardinalität zwischen Konstanten, gestuften Wörterbüchern und Rohschnitt-Kanal.
- Isolierung von Vektor-Primitiven: Architekturabhängige Vektorimplementierungen werden in einem internen, einheitlichen Kern-Trait gebündelt. Little-Endian-Architekturen werden an den SIMD-Pfad weitergeleitet, während andere Architekturen und Nachlauf-Längen auf eine skalare Implementierung zurückgreifen.
- Vollständige Dekodierungsvalidierung: Prüfung des Frame-Endes, des kanonischen LEB128, der Bijektion der nicht-null Flags der Knoten, der Spaltengrenzen, der ungenutzten Auffüll-Bits am Ende gepackter Spalten, der Enum-Diskriminanten und der UTF-8-Gültigkeit, jeweils gemäß deterministischen Regeln.

## Detaillierte Leistungsbewertung

${ ./bench/detail.md }
