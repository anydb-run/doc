# fsst_str

Leabharlann chomhbrú sreang gearr bunaithe ar algartam FSST tábla comhartha statach, a thacaíonn le díchomhbhrú neamhspleách aonair agus le comhtháthas gan leabharlann chaighdeánach.

Oiriúnach do théacsanna gearra ard-athfhoireachtaí mar URL, cosáin chomhaid, eochracha cónaitheoir agus réimse log.

Úsáideann sé [fearless_simd](https://crates.io/crates/fearless_simd) chun beirte éasc a scáinneadh, agus rithníonn sé slí chomhair comhartha gan eanga ar bhlocanna sonraí gan éasc.

${ ./bench.md }

## Gnéithe

- Díchomhbhrú randamach sreang ghearr aonair, gan gá le hiomlán an bhloic a dhíchomhbhrú
- Treonadh iolarchicéil ar an tábla comhartha statach, ag scagadh sreang ghearr ard-mhinicíocht de réir leasa
- Sraitheáil dlúith shuntasach ar an tábla comhartha agus seiceáil docht fhoirmneacha; a fhilleann earráid ar ionchur truaillithe gan titim a tharringt
- Úsáideann an scáinneadh éasc SIMD sábháilte aistrilteach; cuirtear taiscéalaíocht tacar ordaithe rith-inniu ar siúl go réamhshocraithe, agus is féidir é a úsáid i gcomhtháthas gan leabharlann chaighdeánach nuair a chlainnir na gnéithe réamhshocraithe
- Gan aon chód neamhsábháilte, gan aon spleáchas breise rith-inniu

## Taispeáint Úsáide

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

  // Treon an tábla comhartha statach ó shamplaí
  let compressor = Compressor::train(&sample_li);
  // Sraitheáil an tábla comhartha agus seiceáil dhocht an athshraitheála
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Athúsáid an bhuafheach aschuir chun comhbhrú agus díchomhbhrú a dhéanamh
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

## Míniú ar an Airid

### Compressor

- `train`: Faigheann slis samplaí, rithníonn an treonadh iolarchicéil agus tógann an comhbrúthóir
- `compress`: Glanann an buafheach aschuir ansin scríobhann sé an tsruth beirt chomhbrúite, chun athúsáid sa chéim a éascú
- `compress_vec`: Comhbrúnn agus fillteann sraith beirt nua-scaoilte
- `decompressor`: Cruthaíonn díchomhbrúthóir neamhspleách atá ag roinnt an tábla chomhartha chéanna
- `symbol_count`: Fillteann líon na gcomharthaí atá san áireamh sa tábla reatha

### Decompressor

- `to_bytes`: Easpórtálann an tábla comhartha mar sheicheamh beirt shuntasach
- `from_bytes`: Luchtaíonn an tábla comhartha tar éis an uimhir mhágach, an leagan, an fhad agus teorainneacha na huilíochta a dheimhniú
- `decompress`: Glanann an buafheach aschuir ansin rithníonn sé díchomhbhrú neamhspleách aonair
- `decompress_vec`: Díchomhbrúnn agus fillteann sraith beirt nua-scaoilte
- `symbol_count`: Fillteann líon na gcomharthaí atá san áireamh sa tábla reatha

### Error

- `InvalidFormat`: Uimhir mhágach, leagan nó socrú beirt an chúla neamhchailíochtach
- `Truncated`: Gearradh ar mheiteashonraí an tábla, ar uilíocht an tábla nó ar an tsruth beirt éasc
- `InvalidSymbolCode`: Tagraíonn an tsruth chomhbrúite do chodáil lasmuigh de raon an tábla reatha
- `InvalidTable`: Dhearbhaíonn an tábla sraitheailte fad neamhchailíochtach comhartha
