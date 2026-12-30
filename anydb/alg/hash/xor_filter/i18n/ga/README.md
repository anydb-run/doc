# xor_filter

Scagthóir Binary Fuse statach, do chiseal scagtha roinneacha SST i LSM.

Ag scríobh, hasáiltear na heochracha go `u64` le táscaire a thógáil; ag léamh, ní fhreagraíonn sé ach "níl sé ann go cinnte" nó "b'fhéidir go bhfuil sé ann", gan bréagaí diúltacha. Le comhartha 8 bit agus 1 milliún eochrach, ~9 bits/echra, ráta bréagán ~0.4%, agus 3 rochtain ar chumarsán in each cúiseach.

Ní bhaineann sé le `std`, níl ach `alloc` a theastaíonn. Ní dhéanann an scagthóir cur síne féin air féin: is é an curtar, líon na n-eochrach, agus an tairis comharthaí gach rud; tá uimhir dhraíochta, ceann, ordú bpe agus an sumairchreacht ar an suíomh leathnaithe SST i gcoinne. Is féidir leis an taobh léite na comharthaí a eimhleacht ón gcluaisín sciaráin gan an scagthóir ar fad a dhíchódú.

## Treoluas

1 milliún eochrach, 100 míle cúiseach, Apple M2 Max, cothromú seoladh. Sa chéid treolais, úsáidtear treoluas, aonad: M oibríochta/s, níos airde is fearr; sa chéid chumarsáin, níos lú is fearr. Glacann an bóthar réamhhasáilte `u64` a ríomhaíodh cheana ag an leibhéal ard, agus tosaíonn an bóthar eochrach ihash hasáil ón n-eochra bhunaidh.

<!-- BENCH:BEGIN -->

![Comparáid treoluais](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Socruithe | Tógáil M keys/s | Bua M query/s | Ciorrú M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（réamh-hais） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（amharc taisce） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Socruithe | bits/key | Ráta bréagán | Cuimhne |
| --- | ---: | ---: | ---: |
| xor_filter（réamh-hais） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparáid ar luasghéarú veicteora ilardánach

Rinneadh tástáil i bhfeidhm le `cargo +nightly bench -p xor_filter --bench simd` ar Apple M2 Max (262144 eochair, 100,000 fiosrú; bhí torthaí na mbealaí veicteora agus scálach go léir go hiomlán comhsheasmhach):

- `FastLocalBloom` buaileadh: 197.35 M fiosrú/s scálach, 368.69 M fiosrú/s veicteor, 405.07 M fiosrú/s sraith
- `FastLocalBloom` níor buaileadh: 72.76 M fiosrú/s scálach, 379.43 M fiosrú/s veicteor, 429.46 M fiosrú/s sraith
- `Ribbon` 7 bith buaileadh: 22.09 M fiosrú/s scálach, 93.79 M fiosrú/s veicteor, 110.89 M fiosrú/s sraith
- `Ribbon` 7 bith níor buaileadh: 22.57 M fiosrú/s scálach, 93.92 M fiosrú/s veicteor, 112.53 M fiosrú/s sraith
- `Ribbon` 8 bith buaileadh: 26.56 M fiosrú/s scálach, 175.78 M fiosrú/s veicteor, 247.82 M fiosrú/s sraith
- `Ribbon` 8 bith níor buaileadh: 26.70 M fiosrú/s scálach, 175.50 M fiosrú/s veicteor, 253.93 M fiosrú/s sraith
- `Bf8` brath sraithe: 1046.87 M fiosrú/s agus buaileadh, 982.24 M fiosrú/s agus níor buaileadh

Ciallaíonn "réamhhasáilte" go bhfuil an t-ionad mar `u64` ó `ihash::hash64` cheana; níl ach rothlú bit aonair de réir seed á dhéanamh ag an scagthóir, ní ríomhtar an hasáil iomlán arís. Nuair a bhraiteann tú le `xorf` agus `xorfilter-rs`, féach ar an sraith seo; ní thomhaistear ach an scagthóir féin i ngach ceann acu. Áirítear costas hasáil gach eochrach i "eochrach ihash", a léiríonn an t-ama ón mbiaite eochrach bhunaidh isteach sa scagthóir go deireach.

Ag an mbóthar cúisigh, 3 léamh comhartha, 3 XOR, comparáid amháin in aghaidh an eochrach, gan críochú. Scaipimid 12 léamh go meascach i gcúiseach baitsil 4-bhealaigh; nuair atá roinn bheag i L1, bíonn sé ~10% níos tapúla ná cúiseach amháin in aghaidh an eochrach.

Ag tógáil, toghaítear an tairis comharthaí le nialas; fanann suíomhanna neamhchomhdháilithe ag 0, ag sábháil líonadh iomlán an tairis. Ar theip tógála, iarrtar arís suas le 1000 uair; gach uair, athshocraíonn sé an tairis comhair, na gcomharthaí suíomhaigh, agus an tairis comharthaí amháin, gan athrannadh.

Ag tógáil roinne, ~11 bits/echra le 4K eochrach, ~9.75 bits/echra le 32K, ~9.5 bits/echra le 64K, ~9.0 bits/echra le 1M; tá treoluas cúisigh ó 4K go 64K beagnach gan athrú. Is féidir 64K eochrach a ghlacadh le soláthar leanúnach; ag glacadh 32K eochrach le suíomhanna 4 KiB, ní mór do fhuinneog tástála 3 KiB 2 shuíomh a shnúadh ar a mhéad, agus 64K ag snúadh 2 shuíomh i gcónaí.

Is iad [xorf 0.13](https://crates.io/crates/xorf) agus [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) na comparáidí. Úsáideann `Xorfilter` 0.2.2 agus `xorfilter-rs` an t-ainm leabhair céanna; ní bhíonn `fusefilter` 0.1.0 á chomhpháirítear ar an oidhreacha nótaí anois, agus ní raibh siad san áireamh san bhunchomhar uathoibríoch.

Rithfidh `./bench.sh` Criterion, léigh `target/criterion`, déanfaidh SVG a ghiniúint agus na táblaí agus an pictiúr thuas a chur in áirithe. I gcás teip uaslódála, coimeádtar an comhaid áitiúil `i18n/zh/bench.svg`.

## Úsáid

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Caithfidh an chéad eochra chéanna an chéad fheidhm hasáil chéanna a úsáid ag scríobh agus ag cúiseach. Úsáideann an ghearád eochrach `ihash::hash64` i gcónaí. Má ríomhaíodh an hasáil seo cheana ag an leibhéal ard, úsáidtear an ghearád réamhhasáilte a athúsáid, chun an hasáil an dara uair a sheachaint.

## Gearáid

### Tógáil

- `Bf8::from_keys(&keys)`: Glacann le heochracha bunaidh, hasáiltear le `ihash::hash64` istigh, eagraítear, agus díbhunlaítear.
- `Bf8::try_from_hashes(&hash_li)`: Glacann le hasaí i n-ord ar bith, eagraítear agus díbhunlaítear istigh, oiriúnach do chéimeanna ina bhfuil an hasáil ríofa cheana ag an leibhéal ard.
- `Bf8::from_sorted_hashes(&hashes)`: Tá éiríocht ardaitheach de réir a chéanna teastaíonn, sábháiltear eagrú agus cóipeáil, oiriúnach do hasaí atá eagraithe cheana i gcéim tógála SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: Athfhorbairtear an scagthóir féinchoinníollaithe ón gcurtar agus na comharthaí a bhfuil an glaochaitheoir i seilbhe acu. Caithfidh an glaochaitheoir crc32 seachtrach agus an fhad a bheith seicinithe roimhe.
- `Scratch::with_capacity(key_n)`: Cheadaíonn sé seomra atáirgthe a ghoin. Athúsáideann `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` an seomra céanna, ag seachaint an tairis peeling a rannadh arís ar aghaidh do gach roinn. Ní dhéantar an seomra a shlabhraíochtú; tairis tógála amháin ~26 B/echra, agus buafar hasáil ~34 B/echra.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (nó `with_key_count_and_bits`): tógálaí bláthfhiltre Bloom blocach, comhthreomhar le 64 bhiart, atá deartha le haghaidh tógála sruthaithe aon-turas; cuireann `push_hash` na bití le díreach gan an t-iarraimh iomlán a thaisceadh, agus nuair nach bhfuil aon ionchur ann, thugann `finish()` `None` ar ais; is féidir `byte_len_for_keys` a úsáid chun líon na mbiart a chaithfear a mheas roimh ré.

### Cúiseach

- `contains(hash)`: Cúiseach ar `u64` atá hasáilte cheana, ní hasáiltear arís.
- `contains_key(key)`: Cúiseach ar an eochra bhunaidh, hasáiltear le `ihash::hash64` istigh.
- `contains_keys(keys, out)`: Cúiseach baitsil ar eochracha bunaidh, gach eochra hasáilte amháin, meascadh 4-bhealaigh.
- `contains_batch(hashes, out)`: Cúiseach baitsil ar luachanna réamhhasáilte, scriobhann na torthaí chuig `out`.
- `contains_batch_vec(hashes)`: Cúiseach baitsil ar luachanna réamhhasáilte, filleadh `Vec<bool>` nua-rannaithe.

Ní mhocheann an ghearáid baitsil ach an réamhfhacal coitianta idir `keys` agus `out`; fanann iontráilteacha os cionn ag a luachanna bunaidh.

### Eimhleacht agus athfhorbairt

- `as_ref()`: Eimhleacht scagthóir gan chóipeáil.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: Athfhorbairtear amharc ón gcurtar agus ón gcluaisín comharthaí sa chluaisín sciaráin, ní seiceáiltear ach an leagan agus an fhad.
- Glacann `Filter::from_parts` le `Vec`, glacann `Ref::from_parts` le sliot; tá an chéad cheann i seilbhe, an dara ceann ar eimhleacht.
- Filleadh `desc()` `Desc`, filleadh `fingerprint_li()` an tairis comharthaí bunaidh.

Is ainmhíonna iad `Bf8`, `Bf16`, `Bf32`, `Bf64` do cheithre leithead comhartha. `Bf8` mar réamhshocraíocht; má theastaíonn ráta bréagán níos ísle, úsáid `Bf16`, ~18 bits/echra, ráta bréagán ~0.0015%.

### Tástáil suíomhaigh

Is féidir an tairis comharthaí SST a stórál i suíomhanna 4 KiB gan nascleanas. I gcás é seo, ní dhéantar `Ref` a chur i gcrích, tastaítear le `Desc` go díreach:

- Filleadh `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }`, tagann na trí theagair i dtrí ghearrán leanúnach, fuinneog de `3 * seg_len`.
- Úsáideann an ciseal stórála `index * size_of::<T>()` chun aghaidh bpe a ríomh, roinn ar `slot_bytes` chun uimhir an suíomhaigh agus aghaidh istigh ann a fháil, lódáiltear suíomhanna a ghaorrafann an fhuinneog (32K: 1 go 2 de ghnáth, 64K: suas le 3), seiceáiltear crc an suíomhaigh ansin agus léitear trí chomhartha agus XOR.
- Filleadh `Desc::fingerprint_len()` líon iomlán na gcomhartha, le húsáid do scagadh raon gaoirf an suíomhaigh.

De réir Bf8, is é 1024 `seg_len` do roinn 32K eochrach, fuinneog 3 KiB, suas le 2 shuíomh 4 KiB; do roinn 64K, fuinneog 6 KiB, i gcónaí 2 shuíomh (fuinneog Bf16 12 KiB, 3 suíomh).

### Meiteashonraí

- `len()`: Líon na n-hash a chuirtear isteach.
- `is_empty()`: An bhfuil an scagthóir folamh.
- `bits_per_key()`: Líon na mbits comhartha in aghaidh an eochrach.
- `bytes()`: Líon bpe sa tairis comharthaí, gan ceann seachtrach ná sumairchreacht.

## Slonn oscailte

Ní sgríobhann an scagthóir ceann, ná uimhir dhraíochta. Tá an suíomh leathnaithe SST i gcoinne kind, uimhir an roinne, an fhad agus crc32, mar sin is féidir an comhartha céanna a chur i leathanach SST, sciarán nó mmap, gan dhíchódiú arís.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Líon na n-hash a chuirtear isteach
- Tairis comharthaí: `seg_count_len + 2 * seg_len` eilimintí, leithead 8, 16, 32 nó 64 bit
- Ordú bpe agus sláintíocht: cinneann an leibhéal seachtrach, caithfidh scríobh agus léamh a bheith comhsheasmhach

Cinneann an curtar fad an tairis comharthaí go huathúil. Is cumhacht de 2 í `seg_len`, ≥ 4, uas 1048576; is iolraí slánuimhreach de `seg_len` é `seg_count_len`.

Scagthóir folamh: `n` = 0, tairis comharthaí folamh, is féidir fós cúiseach a dhéanamh.

## Teip tógála agus milleáil

D'fhéadfadh tógáil Binary Fuse theip le h-foinsí éagsúla, filleadh `Error::BuildFailed`, gan panic. Nuair a theipeann ar thógáil roinne, roinnthear an roinn in aice láir agus déantar athbhunú; má theipeann fós, ní dhéantar scagthóir don roinn sin, agus cuimsíonn an bóthar léite na leathanaigh sonraí go díreach. Ní fhilleann ar Bloom.

Ní féidir milleáil ábhar comhartha a aithint le seiceáil leabhair. Caithfidh an taobh léite an crc32 seachtrach a sheiceáil ar dtús, ansin `Ref::from_parts` a ghlaoigh; má léitear seiceáil, d'fhéadfadh eochra atá ann a bheith mí-bhreathnaithe mar nach bhfuil ann. Filleadh `Error::InvalidLayout` nó `Error::LengthMismatch` ar neamhréiteacht leabhair。

Braitheann an cur chun feidhme ar [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) agus [ihash](https://crates.io/crates/ihash), agus is féidir iad go léir a úsáid in `no_std`. Nuair a chuirtear an saintréith `std` ar siúl, cuirtear luasghéarú veicteora ilardánach ar siúl go huathoibríoch ag `FastLocalBloom`, `FastBloom` agus `Ribbon` trí `fearless_simd`; mura gcuirtear ar siúl é, téitear ar ais chuig an gcur chun feidhme scálach.
