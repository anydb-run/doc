# ultra_loglog

Leabharlann meastacháin chardinalachta UltraLogLog a thacaíonn le `no_std` agus `alloc`, a chuireann i bhfeidhm códú clár 8 bhits agus meastóir FGRA i bhfoirm dhúnta a mhol Otmar Ertl ag VLDB 2024.

Úsáideann sé [fearless_simd](https://crates.io/crates/fearless_simd) chun comhcheangal clár a luathú trí veictearú, [libm](https://crates.io/crates/libm) chun ríomh matamaiticiúil gan leabharlann chaighdeánach a sholáthar, agus [ihash](https://crates.io/crates/ihash) chun hashráil baithe réamhshocraithe a chur ar fáil.

## Meastachán ar fheidhmíocht

Seo a leanas na torthaí thomhaiste ó bhéimthástálacha a rith le tógáil fhoilsithe do Apple Silicon.

Ráta srutha comhcheangail (comparáid idir veictearaithe agus sorcóir tagartha):

- `p=10` (clár 1024 baite): veictearaithe `91.5 ns` (`11.19 GB/s`), sorcóir `941.9 ns`, luasghéarú `10.30x`
- `p=12` (clár 4096 baite): veictearaithe `370.9 ns` (`11.04 GB/s`), sorcóir `4150.9 ns`, luasghéarú `11.19x`
- `p=14` (clár 16384 baite): veictearaithe `1488.4 ns` (`11.01 GB/s`), sorcóir `26190.1 ns`, luasghéarú `17.60x`

Ráta srutha iontrála aonair agus bailte leathnaithe ceithre-shnáithe (1 mhilliún hashrán randamach 64 bhits):

- `p=10`: aonair `1.75 ns/op` (`570.5 M/s`), bailte `1.59 ns/op` (`630.5 M/s`)
- `p=12`: aonair `2.32 ns/op` (`431.2 M/s`), bailte `2.16 ns/op` (`463.4 M/s`)
- `p=14`: aonair `3.79 ns/op` (`263.6 M/s`), bailte `3.44 ns/op` (`290.7 M/s`)

Meastachán ar chruinneas (cardinalacht `100000`, 256 ghrúpa tástála neamhspleácha):

- `p=10` (cuimhne 1024 baite): meáneasaint `-0.034%`, earráid chaighdeánach choibhneasta thomhaiste `2.304%`, luach teoiriciúil `2.444%`, luach teoiriciúil HyperLogLog leis an gcuimhne chéanna `3.250%`
- `p=12` (cuimhne 4096 baite): meáneasaint `-0.162%`, earráid chaighdeánach choibhneasta thomhaiste `1.200%`, luach teoiriciúil `1.222%`, luach teoiriciúil HyperLogLog leis an gcuimhne chéanna `1.625%`

## Gnéithe

- Tá raon na bparaiméadar cruinnis teoranta do `4..=20`; má tá sé lasmuigh den raon nó mura n-oireann an chruinneas, aisghairtear earráid go follasach.
- Códúitear clár aon-bhaite mar `(k << 2) | h`; seasann `0` do shliotán folamh, taifeadann na 6 bhits uachtair an príomhord agus taifeadann na 2 bhits íochtair na bits stairiúla fo-shraithe.
- Comhroinneann iontráil agus comhcheangal an tsraith chéanna rialacha aistrithe clár, agus comhlíonann siad dlí an mhalartaithe, dlí an aicmithe agus dlí na hidiempóiteachta.
- Cuireadh croí an chomhcheangail i bhfeidhm le treoracha veictear gan ghéag, agus tá sé coibhéiseach le feidhmiúchán tagartha sorcóir ag gach bit.
- Tá formáid sheicheamhaithe ionsuite ann le huimhir mhaighnéadach, leagan, réimsí coinnithe agus fíorú bailíocht clár; tacaíonn sí le meastachán díreach trí radharc iasachta gan chóipeáil.
- Feidhmiú Rust sábháilte amháin, gan aon `unsafe`.

## Léirithe úsáide

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Scríobh corrlach eochair a bhfuil trasnú aige isteach i dhá scéala neamhspleách.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Úsáid comhcheangal veictearaithe clár.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Seicheamhú agus fíorú agus léamh trí radharc iasachta gan chóipeáil.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Sonraíocht comhéadain

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: tairisigh do theorainneacha cruinnis agus do fhad cheann an tseicheamhaithe.
- `UltraLogLog`: scéala meastacháin cardinalachta in-athraithe a chuireann ar fáil `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`.
- `UltraLogLogRef`: radharc léite-amháin gan chóipeáil bunaithe ar bhaitheanna seicheamhaithe, a chuireann ar fáil `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`.
- `merge_bytes`: feidhm in-situ chun baitheanna clár a chomhcheangal bunaithe ar threoracha veictear.
- `merge_bytes_scalar`, `merge_reg_scalar`: feidhmeanna tagartha sorcóir chun comhcheangal a dhéanamh, úsáidte chun coibhéiseacht a fhíorú agus chun comparáidí a dhéanamh.
- `Error`: eilímint earráide a aisghairtear nuair a theipeann ar fhíorú paraiméadar, ar chomhcheangal nó ar dhísheicheamhú; léiríonn sí `Display` agus `core::error::Error`.
