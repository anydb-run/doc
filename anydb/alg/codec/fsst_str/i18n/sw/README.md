# fsst_str

Kitabu cha ukombozi wa mifuatano midogo kinachotumia algoriti ya FSST ya jedwali la alama zisizobadilika, kinachounga mkono ukombozaji wa mfuatano mmoja kwa kujitegemea na mazingira yasiyo na maktaba sanifu.

Kinakufaa maandishi mafupi yenye maudhui yanayoarifiwa mara kwa mara, kama vile URL, njia za faili, viufungo vya watumiaji na viambajengo vya kumbukumbu.

Kwa kutumia [fearless_simd](https://crates.io/crates/fearless_simd) kuchunguza baiti zilizoeishwa, kufuata njia ya kunakili alama isiyo na matawi katika sehemu za data zisizo na baiti zilizoeishwa.

${ ./bench.md }

## Sifa

- Ukombozaji nasibu wa mfuatano mmoja mfupi, bila haja ya kukomba sehemu yote ya data
- Ufunzaji wa jedwali la alama zisizobadilika kwa mizunguko mingi, huku kuchagulia mifuatano midogo yenye marudio mengi kulingana na manufaa
- Uandikishaji wa jedwali la alama zisizobadilika lilojilimbikiza na la uhakika pamoja na uthibitisho mkali wa muundo; inputi iliyo haribikika hurejesha hitilafu badala ya kusababisha kushindwa
- Uchunguzi wa baiti zilizoeishwa hutumia SIMD salama inayoweza kubebekwa, huku uchunguzi wa seti ya maagizo wakati wa uendeshaji ukiwasha kiotomatiki; sifa zilizowekwa kiotomatiki zinapozimwa, kinaweza kutumika katika mazingira yasiyo na maktaba sanifu
- Hakuna msimbo usio salama wala kiambatisho cha ziada wakati wa uendeshaji

## Onyesho la matumizi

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

  // Kufundisha jedwali la alama zisizobadilika kutoka kwenye sampuli
  let compressor = Compressor::train(&sample_li);
  // Sasisha jedwali la alama na kuthibitisha kwa makini utasishaji
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Tumia tena kumbukumbu ya utoaji kufanya mgandama na kuondoa mgandama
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

## Maelezo ya muingizano

### Compressor

- `train`：Pokea vipande vya sampuli, fanya mafunzo ya mizunguko kadhaa na kujenga mgandamaji
- `compress`：Kisha kufuta kumbukumbu ya utoaji, andika mtiririko wa baiti zilizogandamwa ili kurahisisha kutumia tena kwa mizunguko
- `compress_vec`：Gandama na kurudi safu mpya ya baiti
- `decompressor`：Tengeneza muondozaji wa mgandama huria unayoshiriki jedwali la alama moja
- `symbol_count`：Rudi idadi ya alama zilizopo katika jedwali la alama sasa

### Decompressor

- `to_bytes`: Hutoa jedwali la alama kama mfululizo wa baiti wa kudhamiri
- `from_bytes`: Huhakiki namba ya aja, toleo, urefu na mipaka ya mizigo kisha hupakia jedwali la alama
- `decompress`: Husafisha bufaa ya tokeo kisha hufumbua mara moja pekee
- `decompress_vec`: Hufumbua na kurudisha mrundindo mpya wa baiti uliogawanywa
- `symbol_count`: Hurudisha idadi ya alama zilizoko katika jedwali la alama sasa

### Error

- `InvalidFormat`: Mpangilio wa namba ya aja, toleo au baiti za mwisho si halali
- `Truncated`: Metadata ya jedwali, mizigo ya jedwali au mtiririko wa baiti za kutuliza imekatiwa
- `InvalidSymbolCode`: Mtiririko ulio kamua unahusisha kihamisho nje ya kikomo cha jedwali la alama sasa
- `InvalidTable`: Jedwali la alama liliokusasishwa limejumuisha urefu wa alama usio halali
