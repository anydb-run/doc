# ihash

Leabharlann haise tras-ardáin neamhchripteagrafaíoch bunaithe ar fheidhm babhta AES, a thacaíonn le haschur sínte agus le sífr srutha in-seolta.

Ar 6 árna `x86_64` agus `aarch64` sna tástálta praiticiúla, bhí tairseach sliseán fad iomlán ar cheann na 16 alga a thriolaíodh, bhí `HashMap` ar cheann na n-alga a thréig seicne cáilíochta, agus 32 / 64 / 128 / 256 bit nialas teip tríd na 20 tástáil cáilíochta staitistiúla [smhasher3](https://crates.io/crates/smhasher3) (úsáid neamhchrípteach, gan ráthú frithchúplála crípteach).

Bíonn dhá chineál oiriúnaithe innealtóireachta i gceist de ghnáth le haiseanna neamh-chripteagrafach ginearálta:

- Cur chuige atá dírithe ar luas na dtáblaí haise amháin, gan aon chomhaontú torthaí idir ailtéarnachtaí.
- Cur chuige dírithe ar chatálogoireacht ábhartha amháin, nach féidir a gcomhpháirtú sa WebAssembly ná i gcomhshaa gan leathán AES.

Cuireann `ihash` achoimrí 32 / 64 / 128 / 256 giotán ar fáil atá comhsheasmhach ó thaobh réimírí de, sreabhadh eochair sruthaithe de fad ar bith, agus stádas tábla haise 8 mbheart.

Tá an t-aschur comhionann go bit le bit idir `x86_64`, `x86`, `aarch64`, an cúltaca T-table scálaithe ionsuite ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) agus veicteoirí bogearraí CPU glana ([fearless_simd](https://docs.rs/fearless_simd)); tacaíonn sé le `#![no_std]` agus le heaspórtáil ABI C.

${ ./bench/overview.md }

## Úsáid

Feictear an cód samplach iomlán in [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); is é seo an t-ordú chun é a rith:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // API réamhshocraithe gan síol (cinntitheach & beacht go díreach ar x86_64, aarch64, agus CPU íon).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Haiseáil aschur in-eathnú (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Sreafa-chripte in-seolta (eochair réamhshocraithe gan síol nó eocharshreabhadh sílite).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Cumraíocht chompaild

Moltar gnéithe AES crua-earraí agus bunghnéithe SIMD a chumasú i `.cargo/config.toml` ag fréamh an tionscadail nó an spáis oibre:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Cén fáth ar gá é a chumasú?

- Ní thiomsaíonn Rust de réir réamhshocraithe ach go dtí an bhunlíne is ísle de chomhthreoir choitianta; nuair nach bhfuil `+aes` cumasaithe, caithfidh AES crua-earraí a bheith curtha chun bealaigh trí thábla pointeoirí feidhme ag am rite, agus ní féidir leis an tiomsaitheoir é a ion-líneáil isteach i lúb iniúchta `HashMap` ná i láithreáin ghlao eochracha gearra `<= 128 B`.
- Nuair a chumasófar é, is féidir `0..=128 B` a ion-líneáil go díreach trasna crate mar threoracha AES dúchais; le `std`, déanann `x86_64` d'aon rud `> 128 B` uasghrádú go huathoibríoch fós trí bhrath ag am rite go `AVX + AES`, `AVX2 + VAES` nó `AVX-512F + VAES`.
- Forleathanas teicniúil: Tá AES teicniúil dúchasach ag `x86_64` ó Intel Westmere (2010), AMD Bulldozer (2011) agus ina dhiaidh sin, agus ag gnéisiúla próséiseirí `aarch64` do gutháin, táblaí agus bairric cluiche.
- Timpeallacht gan AES crua-earraí: fág ar lár `rustflags` chun dul go huathoibríoch chuig an gcúltaca ionsuite T-tábla scálach; ní gá cumraíocht bhreise do `RISC-V` ná `WebAssembly`; má theastaíonn luasghéarú veicteoir bogearraí LAP amháin, cumasaigh an ghné `cpu` agus glaoigh ar `ihash::cpu`.

## Comhéadain

### Comhéadan réamhshocraithe gan síol

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; nuair a chumasaítear `std`, cuireann sé `std::io::Read` i bhfeidhm
- `IHasher`: `new()`, `finish_u128()`, cuireann sé `core::hash::Hasher` i bhfeidhm
- `IBuildHasher`: `new()`, `default()` (faoi `std` síol randamach neamhspleách in aghaidh an snáithe, faoi `no_std` síol cúltaca `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (nuair a bhíonn `std` cumasaithe, soláthraítear iad bunaithe ar `hashbrown`, agus tacaítear le `new()` agus `with_capacity(cap)`).

### Modúl síl shoiléir

Nuair a thugtar síol seasta `u64`, glaoigh ar na feidhmeanna comhfhreagracha faoi `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (díorthaithe ó `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (teastaíonn `std` ón dá cheann deireanach)

### Cúlstop bogearraí amháin agus comhéadan C

- `ihash::cpu` (teastaíonn an ghné `cpu`): déanann sé scáthánú ar gach feidhm den mhodúl fréimhe, ar `Stream`, `IHasher`, `IBuildHasher`, ar `HashMap` / `HashSet` (teastaíonn `std`, roinneann sé `HashMapExt` / `HashSetExt` an mhodúil fhréimhe) agus ar an bhfo-mhodúl `cpu::seed`, agus soláthraíonn sé iontrálacha `*_with_level`, `with_level` agus `from_root_with_level` a shonraíonn `fearless_simd::Level` do fheidhmeanna saora, do `Stream`, do `IHasher`, do `IBuildHasher` agus do thógáil bailiúchán le síol.
- `ihash::c` (teastaíonn an ghné `c`): easpórtálann sé siombailí ABI C atá comhsheasmhach leis an gcomhad ceanntásca [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` agus na pointí iontrála `*_seed` comhfhreagracha); is féidir leabharlann statach a thógáil leis an ordú `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Lascthóga gné

- `std` (casta ar siúl de réir réamhshocraithe): cumasaíonn `HashMap` / `HashSet`, seoladh tacar treoracha ag am rite, `std::io::Read` agus síol randamach tábla haise in aghaidh an snáithe. Nuair a chuirtear as, bíonn sé i dtimpeallacht `#![no_std]`.
- `cpu`: cumasaíonn sé an chuíltarraingt AES + SIMD bogearraí glan `ihash::cpu`.
- `c`: easpórtálann sé siombailí ABI C cobhsaí `ihash::c`.

## Aschur sínte agus sruth inainmnithe

### Comhsheasmhacht réimíre agus suíomh randamach

Ní chuireann hais thraidisiúnta ar ais ach slánuimhir d'fhad seasta; nuair a theastaíonn níos mó beartán suaitheanta bréige is minic a chaithfear salannú agus ath-ríomh. Leathnaíonn `ihash` an t-aschur go sruth beartán d'fhad treallach:

- Comhionannas giotán ar ghiotán de réimír: tá `hash32`, `hash64`, `hash128`, `hash256` comhionann go giotán ar ghiotán le chéad 4, 8, 16, 32 beart d'aschur `hash_xof` agus `Stream` faoi seach; is féidir achomharc a dhéanamh ar achoimrí il-leithead an ionchuir chéanna in aon iarracht amháin gan ath-ríomh.
- Suíomh in am tairiseach: ríomhann `Stream::seek(pos)` go díreach an sruth eochrach nó díchriptiú XOR in áit ag aon fhritháireamh beart de réir uimhir an bhloc, gan gá le beartán roimhe a ghiniúint go seicheamhach.

### Cásanna úsáide

- Ó aon achoimre amháin a dhíorthaítear ilghrúpaí paraiméadar: ríomh `hash256` uair amháin nó léigh `hash_xof`, agus gearr amach ilinnéacsanna scagaire Bloom, tábla meáchain nó veicteoir tosaithe.
- Scamadh sruthach agus léamh comhthreomhar: coinníonn ilshnáitheanna an t-aon nód fréimhe 256-giotán céanna, déanann siad `seek` chuig a bhfrámaí féin agus cuireann siad `xor_keystream` i gcrích go comhthreomhar.
- Tástáil strus chinntitheach agus giniúint chorpais: trí `Stream` gintear ualach bréige-randamach in-athchóirithe de leibhéal GB go sruthach, rud a sheachnaíonn réamh-leithdháileadh cuimhne don bhloc iomlán.

Tá `Stream` dírithe ar chásanna ardluais de mhufaíocht srutha neamhchripteagrafaíoch; nuair a theastaíonn rúndacht chripteagrafaíoch agus frithbheartaíocht i gcoinne ionsaithe ba cheart sraith chripteagrafaíoch chaighdeánach a úsáid.

## Comparáid rogha

Chomh maith le throput, ní mór freisin leithead aschuir na mbiotán, comhsheasmhacht tras-chríochfoirt agus toirt na struchtúr a mheas.

### Leithead giotán an aschuir agus síneadh sruthaithe

| Algartam | Leithead sáith      | Sáith leathnaithe | Suíomhú comhshuiteach srutha sáith |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Tacaítear         | Tacaítear                          |
| gxhash   | 32 / 64 / 128       | Gan tacaíocht     | Gan tacaíocht                      |
| lanehash | 64 / 128            | Gan tacaíocht     | Gan tacaíocht                      |
| xxh3     | 64 / 128            | Gan tacaíocht     | Gan tacaíocht                      |
| foldhash | 64                  | Gan tacaíocht     | Gan tacaíocht                      |
| ahash    | 64                  | Gan tacaíocht     | Gan tacaíocht                      |
| fxhash   | 32 / 64             | Gan tacaíocht     | Gan tacaíocht                      |

Oiriúnach do 32 / 64 giotán i dtáblaí haise cuimhne agus i modulo scoilte; moltar 128 / 256 giotán le haghaidh seoladh ábhair mharthanaigh, dífholtú blúirí ábhair nó taisce réad ar scála billiúin.

Déanann `ihash` babhtaí an leath-ard a ghearradh amach trí ghinearach tairiseach ag am tiomsaithe; ní bhíonn aon bhreis-chostas babhta ag glaonna ar achoimre ghearr.

### Comhsheasmhacht thar ardáin agus timpeallacht rite

| Algartam | Comhsheasmhach idirphléata                         | Gan cúltaca AES crua-earraí | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Crua-earraí / bogearraí / scálach                  | Tacaítear                   | Tacaítear    |
| gxhash   | Comhsheasmhach idir chrua-earraí an phríomh-earraí | Teip ar chompáil            | Tacaítear    |
| lanehash | Comhsheasmhach idirphléata                         | Tacaítear                   | Tacaítear    |
| xxh3     | Comhsheasmhach idirphléata                         | Tacaítear                   | Tacaítear    |
| foldhash | Gan rátháladh                                      | Tacaítear                   | Tacaítear    |
| ahash    | Gan rátháladh                                      | Tacaítear                   | Tacaítear    |
| fxhash   | Gan rátháladh                                      | Tacaítear                   | Tacaítear    |

Tá `foldhash`, `ahash` agus `fxhash` dírithe ar tháblaí haise cuimhne aonphróisis, agus ní ráthaíonn siad comhionannas achoimre tras-ailtireachta; teastaíonn comhsheasmhacht ghiotán ar ghiotán tras-ardáin le haghaidh fíorú innéacs mharthanaigh agus scoilte taisce tras-chríoch.

### Méid an stáit agus forchostas an tábla haiseála

Seo a leanas méid na struchtúr de stadas hasaithe sráide agus síol tábla gach leabhar faoi chriúchán 64 bhit (aonad: bearta; le fálach bog `ahash` tá stadas sráide 32 bheart, agus 48 bheart le AES teicniúil `x86_64` cumasaithe; le síol/eochair saincheaptha `xxh3` méadaíonn an tógálaí agus stadas sráide go 216 agus 576 bheart faoi seach):

| Algartam | Staid sreabhach | Staid síol na tábla |
| -------- | -------: | ---------: |
| ihash    |               8 |                   8 |
| gxhash   |              16 |                  16 |
| lanehash |              48 |                  24 |
| xxh3     |             384 |                   0 |
| foldhash |              48 |                   8 |
| ahash    |              32 |                  32 |
| fxhash   |               8 |                   0 |
| std      |              72 |                  16 |

Tá `IBuildHasher` agus `IHasher` araon ach

${ ./bench/quality.md }

## Prionsabail Dearaidh

Cuimsíonn `ihash` fíorscaoipeadh feidhme bhábhta AES aon-ordaithe ó [gxhash](https://docs.rs/gxhash), stríoca comhthreomhair ilbhealach ó [lanehash](https://crates.io/crates/lanehash) agus folú staid aon-aonad ó [foldhash](https://docs.rs/foldhash), chun cinntiú go mbraistíonn gach 16 beart ionchuir ar a laghad babh AES staid amháin.

Ag am tiomsaithe, gineann síol phríomhúil seasta na tairisigh bhábtha uile agus 16 eochair tosaigh trí `SplitMix64` agus pacáiltear iad in ábhar tairiseach inléite amháin le 64 beart comhliomhaithe, `TBL`; don bhealach tapa gan síol, fhorbheartaíonn `TBL` `sv0 = F(fin_li[6])` agus eochraí XOR réamhshuite `lane_sv0_li[i] = lane_li[i] ^ sv0`, ag seachaint forbairt shíol ar ghlao.

Sa chuid seo a leanas, léiríonn `F(x) = MixColumns(ShiftRows(SubBytes(x)))` babh AES iomlán gan eochair, léiríonn `FL(x) = ShiftRows(SubBytes(x))` babh deireanach AES gan meascadh colúin, léiríonn `+` suim veicteoireach cinnithe dhá chanáil 64 giotán `u64x2::wrapping_add`, agus scríobhtar eochair fhada saibhrítithe ceithre cholúin mar `lk = [len32; 4]` (nuair `> 2048 B`, folúitear na 32 giotán uachtaraigh go `(len as u32) ^ ((len >> 32) as u32)`).

### Ionsú grádaithe

| Céim faideachta | Líon na mbealach páirteil | Struchtúr ionadais agus meascadh                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`      |                         1 | `16 B` lódáil bloic iomláine, `8..=15 B` dhá 8B ag tús agus ag deireadh, `4..=7 B` dhá 4B ag tús agus ag deireadh, `1..=3 B` sampláil `[0, len >> 1, len - 1]`, `0 B` veictear nialasach; i gcás síol, foinseanna ar dtús `sv = F([seed, seed] ^ c)`, ríomh `u = F(F(b ^ sv) ^ lk)`, ansin aschur reamhairt `lo = F(u) + u`                                                                       |
| `17..=32 B`     |                         2 | Dhá bhalach páirteil a ionadann na 16B chéad agus deirean, faigheann `a = F(b0 ^ k0)` agus `c = F(b1 ^ k1)`, meascann an 0ú bealach `lk` isteach ar dtús, tar éis cinninse `F` a chomhcheangal leis an 1ú bealach: `u = F(F(a ^ lk) ^ c)`, aschur reamhairt `lo = F(u) + u`                                                                                                                       |
| `33..=64 B`     |                         4 | Ceithre bhalach páirteil a ionadann 32B ag tús agus 32B ag deireadh (`[ptr, ptr+16, end-32, end-16]`), faigheann `l_i = F(b_i ^ key_i)`, tagann sé isteach i gcríochadóir 4 bhalaigh neamhshiméadrach                                                                                                                                                                                             |
| `65..=128 B`    |                         4 | Sa chinninse chéad, ionadaíonn ceithre bhalach na 64B chéad `head[0..4]`; sa dara cinninse, úsáideann an `iú` bealach an suíomh coibhéiseach `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) mar iontas chun cinninse `F` a ionadadh; gan aon chinninse AES breise, scriosann sé an difreáil athchrithe eochrach sparánach agus na bitheach athshamhaithe                                         |
| `129..=512 B`   |                         4 | Téann `129..=192 B` trí 3 bhealach tapa strib; na cinn eile, ionadaíonn stríopaí 64B i gclár agus in ordathrú leathleithid suíomh `i ^ 2`, próiseáil an tigh ag `end - 128` agus `end - 64` ansin chomhcheangal                                                                                                                                                                                   |
| `513..=2048 B`  |                         8 | Le céim 128B, ionadaíonn leathghrúpaí 64B ar dhá bhealach; an tigh ag `end - 128` a dhéanann 32B athshuigh `i ^ 2`, chomhcheangal go dtí 4 bhalach de réir `p_i = F(A_i) ^ A_{i+4}` (`A_i` mar staid ionadais gach bhealach)                                                                                                                                                                      |
| `> 2048 B`      |                        16 | Stríopaí 256B a athchaith gach grúpa (`lo`/`hi` a chur in ionad a chéile) i gclár le haithreáin ordaithe agus i gcónaí ag léamh i gclár seachadta aingeallach; ar `x86` / `x86_64` ag `> 32 KiB`, tosaigh-ghluaiseacht 768..1152 B ar cheannas L1; an tigh `end - 256` a athchaith gach grúpa agus ansin dhá-choimeád (`m_i = F(A_i) ^ A_{i+8}`, ansin `p_i = F(m_i) ^ m_{i+4}`) go dtí 4 bhalach |

### Críochnú neamhshiméadrach agus díorthú uacharaigh

Ithfidh staid 4 bhealach `[l0, l1, l2, l3]` isteach i gcríochnaitheoir neamhshiméadrach chun scrioith colaimne shaimhirigh na gcolún isomaíoca agus scaróir gearrtha a dhíchur:

1. Déanann an 0ú canáil babh deireanach gan meascadh colaimne agus XOR le canáil 2: `q0 = FL(l0 ^ lk) ^ l2` (aon `aese` ar `aarch64` ag seachaint `aesmc`, aon `aesenclast` ar `x86`).
2. Trasnaíonn an 1ú canáil babh `F` amháin ansin déanann sí suim veicteoireach 64 giotán le canáil 3 agus idirshreabhnaíonn sí na leathanna uachtaracha/ísealacha de réir mbeartán: `q1 = zip_u8(F(l1) + l3)`, ag briseadh comhlíneacht colúin agus scrioith XOR.
3. Meascann an dá mhulla agus aschuiríonn 128 giotán ísleach trí fháthacht arithméiteach Davies-Meyer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Tá leath uacharach 256 giotán `hi` faoi ghinearach tairiseach tiomsaithe `const HI: bool` ar mhaithe le (gearrtha gan costas ag am tiomsaithe do `hash32` / `hash64` / `hash128`), díorthaithe ó `lo`, ó staid mheasca `mix` (i gcríochnú 4 bhealach tóg `q1`, `0..=16 B` tóg `sv`, `17..=32 B` tóg aschur an 1ú bealach `c`), ó eochair fhad `lk` agus ó thairisigh chriothachta trí 3 bhabh AES seicheamhach: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Aschur sínte agus sífr srutha

Úsáideann `hash_xof` agus `Stream` 32 beart aschuir `hash256` mar nód fréimhe `root`:

- Fritháireamh `0..32` cópáiltear nó déantar XOR le slise `root` chomhréireach, rud a chinntíonn comhsheasmhacht réimíre ghiotán ar ghiotán le `hash32` / `hash64` / `hash128` / `hash256`.
- Ón 32ú báit amach, rithear 3 chúrsa AES-CTR shimplithe i mbloic 16 báit: cruthaíonn uimhir bhlóic `blk = (pos - 32) / 16` an t-áireamhóir `(blk, blk.wrapping_mul(M_CTR))`, aontóir 3 ghrúpa eochrachta chúrsa as `root` agus tairisigh an tsrutha: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, tar éis 2 chúrsa `F` agus 1 chúrsa `FL`, críochnaíonn Xor `rk0` mar aschur.
- Ríomhtar an t-bealach leictreach i gcomhghabháil trí 8 shruth 128 bith (NEON `aarch64` / AES-NI `x86_64`), 4 shruth 128 bith (`x86` 32 bith), nó veicteair leathan 4 shruth (`VAES256` 8 bhloic in aghaidh an chursa, `VAES512` 16 bloic in aghaidh an chursa), a thacaíonn go díreach le léim ar aon oifig.

### Oiriúnú crua-earraí agus cúltaca bogearraí

- Comhcheangal AES de dhá shemantach: ag am tiomsaithe, aonraíonn `AesMode` `PreXor` (`aarch64` dúchasach `aese + aesmc` macramhrú agus T-tábla scálach) ó `PostXor` (`x86` / `x86_64` dúchasach `aesenc` / `aesenclast`) i dtearradh comhcheangail XOR, gan aon ordú XOR breise a chur isteach sa lúb the.
- Ionlíniú statach agus seoladh ag am rite: faoi `std`, seoltaíonn go huathoibríoch de réir gá go `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` nó T-tábla scálach; nuair a chumasófar `+aes,+sse2` ag am tiomsaithe ar `x86` / `x86_64`, ionlíniú díreach `0..=128 B`, agus `> 128 B` fós uasghrádaithe go huathoibríoch chun cúlra níos leithne ag am rite.
- Veicteoirí bogearraí glana ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): úsáideann `<= 128 B` T-table scálaithe 4×1 KiB ailínithe go 64 beart ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); úsáideann `129..=2048 B` blocáil stríocach 4 / 8 slí; le haghaidh `> 2048 B`, déantar 4 shlis 64B de staid a rothlú in áit trí 32 ghrúpa de dhá stríoc a chur chun cinn in aghaidh an bhaisc chun 16 shlí staid a chur chun cinn sa tslí is go ndíoltar le cur thar maoil na rialtán; le haghaidh aschur sruthú `>= 64 B`, úsáidtear 4 bhloc chomhthreomhara SIMD CTR 3 bhabhta; bunaithe ar [fearless_simd](https://docs.rs/fearless_simd), déantar an roghnú gan aon choinníoll tiomsúcháin ardáin: úsáideann na cúil chuardaigh tábla leathanbheart (NEON `TBL4`, AVX-512, WASM) S-box den tábla iomlán, úsáideann AVX2 / SSE4.2 cuardach tábla túrtha réimse comhdhéanta `GF((2^4)^2)`, agus nuair nach bhfuil aon athshocrú beart crua-earraí ann, téann sé ar ais go huathoibríoch chuig T-table scálaithe; bíonn na torthaí comhionann go bit le bit.

### Staid tábla haise agus eantalasacht shíol

Comhraiceann `IHasher` an staid sruthach ina aon `u64` 8 bheart: slánuimhreacha fad seasta agus clárú slisne `0..=64 B` a chur ar bhealach tapa iolraithe folaithe 64×64->128 giotán, clárú slisne `> 64 B` ag titim ar bhealach AES príomhúil 64 giotán (aschur 128 giotán `finish_u128` a dhéanann iolrú folaithe eile ar an staid chun na 64 giotán uacharaigh a ghiniúint).

Nuair a chumasáitear `std`, déanann `IBuildHasher::default()` céim gan ghlas de réir an chómhroinnt óir ó shlat an tsíl atá tosaithe ag `RandomState` áitiúil don snáithe, agus filleann agus díorthaíonn sé síol neamhspleách do gach tábla, while ag coimeád mhéid staid 8 mbeart agus ag cur in aghaidh tuilte haise tras-eochair/tras-tábla (féach an tástáil chomparáide in [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
