# burr_map

Curadh Bumped Ribbon Retrieval (BuRR) atá dírithe ar mhapáil staidiúil léite-amháin eochair–luach, ag tacú le stóráil luachanna ar leithead bit ar bith (1 go 64 bit), le costais spáis atá gar don teorainn íochtarach theoiric fhaisnéise, le radhairc gan chóipeáil gan riachtanas comhthreomhachta, agus le cuardachachtaí táirge scálaithe GF(2) bandéidte bunaithe ar `fearless_simd`.

${ ./bench.md }

## Gnéithe

- Curadh glan `no_std` + `alloc`, gan aon chód `unsafe`
- Úsáideann sé córas líneach ilbhannta le tairseach sáraithe buicéada (bump threshold); téann an t-eilimint dheireanach isteach i gceantar chúltharraingthe ordaithe beachta, rud a chinntíonn go dtugtar bailiúchán eochair uathúil go rathúil
- Gearrtar luachanna á scríobh go huathoibríoch de réir mhaisc an leithead bit; nuair a
- Formáid shérialaithe le huimhir leaganais docht; ag an díchódú, fíorú iomlán ar an mbunamharc, ar an leagan, ar an leithead bit, ar an leagan amach, ar na bits líonta agus ar an mhianas deiridh; tacaíocht do iasacht gan chóipeáil rannán bait ar aon chomhthreomhacht
- Do na leitheadanna bit comhthreomhachta bait ghinearálta (8, 16, 32, 64 bits), soláthraítear iolrú pointe SIMD gan ghéag agus fiosrúcháin bhaisc trasnxáin cheithre-shnáithe; i dtimpeallacht `no_std`, téitear siar go leibhéal na veicteoire bunais ar an am compaillt

## Léirithe úsáide

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Mapáil stataigh amhail léite a thógáil le leithead luacha 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Fiosrúchán a dhéanamh trí dhearcadh gan chóipeáil a iasacht go díreach tar éis sérialaithe
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Míniú ar an gcomhéadan

### BurrMap

- `from_pairs`: mapáil a thógáil ó phéirí `(hash, val)` atá réamh-haiseáilte; diúltaítear do haiseanna dúpltacha agus doleitheadanna bit thar theorainn
- `from_key_vals`: mapáil a thógáil trí eochracha bait a haiseáil le `ihash::hash64`
- `get_hash` / `get_key`: fiosrúchán eochair amháin
- `get_batch`: fiosrúchán haise báisce, ag scríobh ar an gcinn roimhe choiteann na rannán ionchuir agus aschuir
- `len` / `is_empty` / `bits`: a thabhairt ar ais líon na n-eochracha, an bhfuil sé folamh, agus leithead bit na luachanna
- `bytes` / `overhead_ratio`: a thabhairt ar ais líon iomlán na mbait sérialaithe agus cóimheas an spáis bhreise i gcomparáid leis an íos-theorainn idéalach
- `to_bytes` / `from_bytes`: formáid dhathach le fíorú docht ag an gcodáil agus ag an díchódú
- `as_ref`: iasacht mar dhearcadh gan chóipeáil `BurrMapRef`

### BurrMapRef

- `from_bytes`: fíorú gan aon leithdháileadh ón stóca agus iasacht rannán bait, gan riachtanas comhthreomhachta
- `get_hash` / `get_key` / `get_batch`: comhéadain fhiosrúcháin atá comhsheasmhach le `BurrMap`
- `len` / `is_empty` / `bits`: a thabhairt ar ais líon na n-eochracha, an bhfuil sé folamh, agus leithead bit na luachanna

### Error

- `DuplicateKey`: tá haiseanna eochair dúpltacha san ionchur
- `InvalidBits`: níl leithead bit na luacha laistigh den raon `1..=64`
- `InvalidFormat`: tá an bunamharc, an leagan, na comharthaí coinnithe, na bits líonta nó na bait deiridh mícheart
- `Truncated`: críochnaíonn an bhualán ionchuir ró-tho
- `InvalidLayout`: tá srianta an chinn, na bparaiméadar sraithe nó an limistéir chúlaithe briste

## Spleáchais ghaolmhara

- [ihash](https://crates.io/crates/ihash): haise 64 bhith cinnte, ardeasta, neamh-chripticiúil
- [fearless_simd](https://crates.io/crates/fearless_simd): abstracht SIMD ilardán gan aon `unsafe`
