# icode

Libreria di serializzazione binaria colonnare per Rust e JavaScript.

Il lato Rust non richiede dipendenze da `serde`: implementa codifica/decodifica tramite le derive di `icode::Encode` e `icode::Decode`; il lato JavaScript fornisce codifica/decodifica e generazione statica di codice tramite [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), con interoperabilità del formato a riga rispetto al lato Rust.

L'output utilizza un formato di codifica deterministico little-endian: macchine con architetture e byte order diversi producono lo stesso flusso di byte.

Nello stesso formato di frame, dopo aver aggiunto al termine di una struct un campo con valore predefinito, le struct nuove e vecchie possono essere lette reciprocamente. Rust consente di prendere in prestito le stringhe in input tramite `&str`.

Durante l'aggiornamento da un formato di frame precedente, leggere prima i dati esistenti con il vecchio decodificatore e poi ricodificarli con il nuovo codificatore. Aggiornare simultaneamente sia il lato Rust che quello JavaScript. Quando coesistono formati nuovi e vecchi, selezionare il decodificatore tramite un identificatore di versione esterno; non è possibile determinare il formato basandosi unicamente sull'ultimo byte.

## Valutazione delle prestazioni

${ ./bench.md }

## Utilizzo

### Rust

Per il codice completo ed eseguibile, si veda [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Per i tipi che non implementano Default, in caso di dati mancanti durante la decodifica si inizializza tramite `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Mantenere invariati l'ordine e i tipi dei campi esistenti, aggiungendo nuovi campi solo in coda alla struct.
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

// L'attributo a livello di contenitore `#[icode(default)]` applica di default `Default::default()` ai campi non specificati separatamente.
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
  // 1. Codifica/decodifica di base per struct ed enum, derivando `icode::Encode` e `icode::Decode`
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

  // 2. Riutilizzo di Buffer per ridurre le allocazioni heap tra chiamate
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Decodifica tramite prestito zero-copy per campi `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evoluzione bidirezionalmente compatibile dei campi in coda alla struct (incluse struct annidate)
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

Descrizione delle interfacce e delle derive:

- `encode` / `decode`: punti di ingresso per una singola operazione di serializzazione e deserializzazione.
- `Buffer`: riutilizza tra chiamate successive il buffer colonnare interno e lo stato del codificatore, evitando allocazioni di memoria ripetute.
- `Encode` / `Decode<'a>` / `DecodeOwned`: trait di codifica/decodifica generabili tramite macro derive; disabilitando la feature predefinita `derive`, vengono compilati solo l'interfaccia core e le implementazioni manuali.
- `#[derive(icode::Encode, icode::Decode)]`: supporta struct nominate, struct tuple, struct unit ed enum, inclusi i parametri di lifetime per il prestito.

### JavaScript

Il lato JavaScript fornisce codifica/decodifica tramite [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); un esempio completo è disponibile in [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Utilizzo diretto dei combinatori per la codifica e decodifica colonnare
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

// 2. Evoluzione bidirezionalmente compatibile dei campi in coda alla struct
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum con array sparsi (le "hole" rappresentano le varianti senza payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generazione di moduli JS per codifica/decodifica basati su descrizioni numeriche, con importazione on-demand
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

Descrizione dei moduli JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: codifica e decodifica separate in combinatori indipendenti; struct, tuple e payload degli enum sono mappati su array posizionali, ottimizzati on-demand tramite tree-shaking con un bundler.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generano moduli statici JS per codifica/decodifica a partire da descrizioni di tipi numerici, con output in batch tramite il tool CLI `icode2js`.
- Per l'elenco completo dei tipi, i codici di errore e le istruzioni sulla generazione del codice, consultare la [documentazione di icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evoluzione e compatibilità delle strutture

Le struct abbinano i campi in base alla posizione. Mantenendo invariati l'ordine, il tipo e la modalità di codifica dei campi già codificati, è sufficiente aggiungere al termine campi con valori predefiniti per consentire la lettura tra versioni diverse. Questa regola si applica anche alle struct annidate e alle struct contenute in collezioni.

- Quando una struct nuova legge dati vecchi, riempie con il valore predefinito solo le colonne mancanti in coda. Se una colonna dichiarata come esistente viene troncata, viene restituito un errore.
- Una struct vecchia che legge dati nuovi salta le colonne sconosciute in coda; durante la ricodifica, tali colonne vengono scartate. Se è necessario conservare i campi aggiuntivi, devono essere riscritti da un programma che conosce la struttura completa.
- Invertire l'ordine di campi dello stesso tipo può modificare silenziosamente il significato. Le tuple comuni e i payload degli enum non hanno confini di struct indipendenti; per estenderli, è possibile incapsularli in una struct. Per un enum a varianti multiple, se si aggiunge alla fine una variante contenente una struct e il conteggio delle nuove varianti è zero, le versioni nuova e vecchia possono essere lette in entrambe le direzioni; estendere un enum a variante singola in un enum a varianti multiple modifica la disposizione della colonna delle etichette e non rientra in questo caso.
- Mantenere l'unicità delle chiavi della collezione. Se, dopo la lettura, chiavi diverse vengono fuse nello stesso valore, `BTreeMap` e `BTreeSet` restituiscono `Error::DuplicateKey`.

Descrizione degli attributi di configurazione:

- `#[icode(default)]` (campo): contrassegna un campo aggiunto in coda alla struct; in caso di dati mancanti, chiama `Default::default()`. I campi non saltati successivi a questo attributo devono anch'essi essere marcati con `default` o `skip`.
- `#[icode(default)]` (struct): applica uniformemente `Default::default()` a tutti i campi della struct non configurati separatamente e non saltati; il tipo del campo deve implementare `Default`.
- `#[icode(default = espressione)]`: specifica un'espressione di inizializzazione per i campi mancanti, utile per tipi che non implementano `Default` o per casi in cui è necessario un valore predefinito diverso da zero. In tale espressione, `Self` si riferisce alla struct o all'enum originale; `return` restituisce solo il valore iniziale di quel campo.
- `#[icode(skip)]`: ignora la codifica e la decodifica del campo; durante la decodifica viene riempito con `Default::default()`, oppure si può combinare con `#[icode(skip, default = espressione)]` per specificare un valore iniziale.
- `#[icode(crate = percorso)]`: specifica il percorso di espansione della macro quando si riesporta `icode` tramite un crate wrapper.

Se l'intero campo annidato è assente, l'oggetto viene costruito secondo le regole di inizializzazione del campo di livello superiore. Nell'esempio di `EndpointV2`, leggendo un vecchio endpoint esistente ma privo di `port`, si otterrà `8080`. Se l'intero endpoint è assente e il livello superiore utilizza `#[icode(default)]`, `EndpointV2::default()` deriverà un valore in cui la porta è impostata a `0`.

## Formato di frame

Ogni valore radice viene codificato in un frame, che contiene in sequenza i dati delle colonne, i metadati delle struct disposti in ordine precedente e la lunghezza totale dei metadati scritta in ordine di byte inverso. Sia gli interi dei metadati che il conteggio delle anomalie nelle colonne impacchettate utilizzano il formato LEB128 senza segno più compatto.

Anche in assenza di nodi di struct, alla fine del frame viene comunque scritto un `0`. Ad esempio, `()` viene codificato come `[0]` e `7u8` come `[7, 0]`. Anche se una nuova variante di enum introduce per la prima volta una struct, finché quel frame non la utilizza, la disposizione del frame della variante precedente rimane invariata.

Un gruppo di colonne di una struct genera un nodo solo se il conteggio degli elementi è maggiore di zero; le collezioni vuote, `Option::None` e le varianti di enum con conteggio zero non generano payload né scrivono nodi. Il nodo inizia con un header compatto `(numero_di_campi << 2) | (presenza_di_payload << 1) | presenza_di_discendenti`, seguito, solo se i flag corrispondenti sono 1, dal numero non nullo di byte del payload e dal numero non nullo di byte dei metadati dei discendenti. Il numero di campi esclude `skip` ma include i campi a zero byte; la lunghezza dei discendenti non include il nodo corrente.

Siano `w` il numero di campi scritti, `r` il numero di campi letti e `p` la lunghezza del prefisso obbligatorio.

- Se `w < p`, la decodifica viene rifiutata.
- Altrimenti, si leggono le prime `min(w, r)` colonne. Questa regola si applica indipendentemente a ogni nodo annidato.
- Se `w <= r`, il payload e i metadati dei discendenti all'interno di questo nodo devono esaurirsi esattamente; i restanti `r - w` campi assumono i valori predefiniti.
- Se `w > r`, si saltano le parti finali sconosciute secondo i confini del nodo, senza analizzare il contenuto interno delle colonne sconosciute.

Questa regola può essere verificata in base all'altezza dell'albero. I nodi foglia determinano il prefisso comune tramite il numero di campi; anche se una colonna occupa zero byte, è possibile stabilirne l'esistenza. Dopo aver letto l'header del nodo figlio, il nodo padre estrae prima il sottoalbero secondo le due lunghezze, quindi decodifica ricorsivamente lo slice. Pertanto, indipendentemente da quante colonne finali il nodo figlio completa o salta, il nodo padre legge la colonna sorella successiva a partire dalla fine del sottoalbero. Ogni nodo visitato viene letto una sola volta; il tempo per saltare un sottoalbero sconosciuto è indipendente dalle sue dimensioni.

Questa garanzia richiede che il frame di input sia valido e che entrambe le parti concordino sul prefisso comune. Il frame non contiene nomi né tipi dei campi, quindi non è possibile riconoscere automaticamente lo scambio di campi della stessa larghezza, né verificare la semantica interna delle colonne sconosciute in coda.

## Verifica delle colonne

- Per ogni incremento in una colonna impacchettata a bit, deve valere `base + delta <= 255`; i bit non utilizzati del byte finale devono essere zero. Il decodificatore può prima dimostrare, tramite la larghezza dei bit, che l'intera colonna non andrà in overflow; in caso contrario, effettuare controlli elemento per elemento.
- `PFOR` utilizza una finestra circolare. Sia `d = (value - base) mod 256`. Se `d < 15`, il nibble deve essere scritto direttamente come `d`. I valori rimanenti vengono scritti con il marker `15`, mentre i byte originali vengono inseriti nella tabella di escape secondo l'ordine dei marker. Marker e voci della tabella devono corrispondere biunivocamente.
- Le colonne di lunghezza utilizzano `255` come marker per le lunghezze archiviate in colonne ausiliarie. Si controlla prima che ogni valore ausiliario sia almeno `255`, quindi si verifica il limite massimo della lunghezza totale.
- Per il dizionario di stringhe, si verifica prima la codifica UTF-8 di ogni voce e poi si controllano i duplicati. Le voci candidate con lo stesso hash vengono confrontate byte per byte. I nuovi numeri iniziano da `0` e aumentano in base all'ordine di prima apparizione; i numeri già visti possono essere riutilizzati. Durante la decodifica, si controlla per ogni riga prima il numero, poi si accumula il numero di byte della riga e se ne verifica il limite, infine si conferma che tutte le voci siano state utilizzate.
- Il codificatore può scegliere la modalità di compressione in base al campionamento. Il decodificatore valuta la validità basandosi unicamente sui dati completi o su limiti dimostrabili.

## Limite di decodifica

`decode` e `Buffer::decode` espandono per impostazione predefinita la lunghezza secondo i limiti per colonna; il valore predefinito è `DEFAULT_LIMIT` (`2^24`). Per le collezioni, il calcolo si basa sul numero totale di elementi in tutte le righe della stessa colonna; per gli array a lunghezza fissa, si basa sul numero di elementi dopo l'espansione; per le stringhe, si basa sul numero totale di byte UTF-8 dopo l'espansione. Il tasso di compressione non influisce sui limiti.

`decode_with_limit(raw, max_len)` e `Buffer::decode_with_limit(raw, max_len)` modificano solo la chiamata corrente. Sulle piattaforme a 64 bit è possibile specificare valori compresi tra `0..=2^30-1`; su quelle a 32 bit, il massimo è `2^27-1`. Valori al di fuori di questo intervallo restituiscono `Error::Len`. Durante la codifica non viene applicato il limite di decodifica predefinito. Per elaborare grandi quantità di dati, è necessario impostare un limite adeguato sul lato di lettura o codificare in lotti. Il limite riguarda solo le colonne effettivamente decodificate nel frame. I valori predefiniti per i campi mancanti sono costruiti dal codice locale; il chiamante deve controllare separatamente il relativo costo e l'utilizzo totale di memoria del risultato.

## Design core

- Little-endian deterministico: tutti gli interi e i numeri in virgola mobile sono codificati con ordine little-endian e layout a larghezza di bit fissi; il flusso di byte prodotto è indipendente dal byte order e dalla larghezza dei puntatori della piattaforma.
- Archiviazione colonnare e suddivisione in piani di byte: i campi con lo stesso nome sono raggruppati in modo contiguo; interi (dopo sottrazione del valore di riferimento del frame) e numeri in virgola mobile sono suddivisi per piano di byte significativo, migliorando la località per `zlib` e `zstd`.
- Codifica colonnare adattiva: i piani di byte scelgono in base alla distribuzione dei valori tra costante, packing a larghezza di bit, patch per eccezioni `PFOR` o canale grezzo; le colonne di stringhe passano tra costante, dizionario a fasce e taglio grezzo in base alla cardinalità.
- Isolamento delle primitive vettoriali: le implementazioni vettoriali legate all'architettura sono concentrate in un trait core interno unificato; le architetture little-endian vengono instradate verso percorsi SIMD, mentre le altre architetture e le lunghezze residue ricorrono a implementazioni scalari.
- Verifica di completezza della decodifica: si controllano, secondo regole deterministiche, la fine del frame, la correttezza di LEB128, la biiezione tra nodi e flag non nulli, i confini delle colonne, i bit di riempimento non utilizzati alla fine delle colonne compresse, i valori discriminanti degli enum e la validità UTF-8.

## Dettagli della valutazione delle prestazioni

${ ./bench/detail.md }
