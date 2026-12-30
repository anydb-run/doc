# fsst_str

Bibliotekë kompresimi për vargje të shkurtra, e bazuar në algoritmin e tabelës statike të simboleve FSST, që mbështet çkompresimin e një vargu të vetëm në mënyrë të pavarur dhe funksionon në mjedise pa bibliotekë standarde.

E përshtatshme për tekste të shkurtra me përsëritje të lartë, si URL-të, rrugët e skedarëve, çelësat e qirënjve dhe fushat e logjeve.

Përdor [fearless_simd](https://crates.io/crates/fearless_simd) për të skanuar bajtat e escapeluar dhe ndjek rrugën e kopjimit të simboleve pa degëzim në blloqet pa bajta të escapeluar.

${ ./bench.md }

## Karakteristikat

- Çkompresim i rastësishëm i një vargu të vetëm të shkurtër, pa nevojë të çkompresohet i gjithë blloku i të dhënave
- Trajnim iterativ me shumë raunde i tabelës statike të simboleve, me filtrim të vargjeve të shkurtra me frekuencë të lartë sipas përfitimit
- Serializim i determinueshëm dhe kompakt i tabelës së simboleve me verifikim të rreptë të formatit; të dhënat e dëmtuara kthejnë një gabim pa shkaktuar rrëzim
- Skanimi i escapelimit përdor SIMD të portueshme dhe të sigurt; zbulimi i grupit të instrukcioneve gjatë ekzekutimit është i aktivizuar si parazgjedhje, ndërsa pas çaktivizimit të veçorive parazgjedhuse mund të përdoret në mjedise pa bibliotekë standarde
- Zero kod i pasigurt, zero varësi shtesë gjatë ekzekutimit

## Shembull përdorimi

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Trajnon tabelën statike të simboleve nga mostrat
  let compressor = Compressor::train(&sample_li);
  // Serializon tabelën e simboleve dhe verifikon rreptësisht deserializimin
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Ripërdor tamisen e daljes për kompresim dhe çkompresim
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Përshkrimi i ndërfaqes

### Compressor

- `train`: Merr një segment mostrash, kryen trajnim iterativ me shumë raunde dhe ndërton kompresuesin
- `compress`: Pastron tamisen e daljes dhe shkruan rrjedhën e bajteve të kompresuara, duke mundësuar ripërdorimin e saj në cikël
- `compress_vec`: Kompreson dhe kthen një vektor bajtësh të alokuar rishtazi
- `decompressor`: Gjeneron një çkompresues të pavarur që ndan të njëjtën tabelë simbolesh
- `symbol_count`: Kthen numrin e simboleve të përfshira aktualisht në tabelë

### Decompressor

- `to_bytes`: Eksporton tabelën e simboleve si një sekuencë deterministike bajtësh
- `from_bytes`: Ngarkon tabelën e simboleve pasi verifikon magjikun, versionin, gjatësinë dhe kufijtë e ngarkesës
- `decompress`: Pastron tamisen e daljes dhe kryen çkompresimin e një vargu të vetëm në mënyrë të pavarur
- `decompress_vec`: Çkompreson dhe kthen një vektor bajtësh të alokuar rishtazi
- `symbol_count`: Kthen numrin e simboleve të përfshira aktualisht në tabelë

### Error

- `InvalidFormat`: Magjiku, versioni ose renditja e bajteve të fundit janë të pavlefshme
- `Truncated`: Metadatat e tabelës, ngarkesa e tabelës ose rrjedha e bajteve të escapeluar janë shkurtuar
- `InvalidSymbolCode`: Rrjedha e kompresuar i referohet një kodimi që del jashtë kufijve të tabelës aktuale të simboleve
- `InvalidTable`: Tabela e serializuar e simboleve deklaron një gjatësi të pavlefshme simboli
