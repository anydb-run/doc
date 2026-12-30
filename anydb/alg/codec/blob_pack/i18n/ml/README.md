# blob_pack

വൻതോതിലുള്ള ചെറിയ ഫയൽ ഓബ്ജക്റ്റ് സ്റ്റോറേജിനും കീ-വാല്യൂ ലോഗിനും ഉപയോഗിക്കുന്ന മാറ്റം വരുത്താനാവാത്ത പാക്കേജ്ഡ് വോള്യം ലൈബ്രറി; പൂർണ്ണമായും സുരക്ഷിതമായ Rust നടപ്പിലാക്കലും `no_std` പിന്തുണയും ഉൾപ്പെടുന്നു. [ptr_mph](https://crates.io/crates/ptr_mph) ഉം [eliasfano](https://crates.io/crates/eliasfano) ഉം സംയോജിപ്പിച്ച് സങ്കുചിത ട്രെയിൽ ഇൻഡെക്സ് നിർമ്മിച്ച്, ഇരട്ട CRC32C വഴി ഒറ്റ റേഞ്ച് വായനയുടെ സമഗ്രതയും ശൂന്യ തെറ്റിദ്ധാരണയും ഉറപ്പാക്കുന്നു.

ആയിരക്കണക്കിന് ചെറിയ ഫയലുകളെ അലൈൻമെന്റ് അതിർത്തികൾ പ്രകാരം വായനയ്ക്ക് മാത്രമുള്ള പാക്കേജ്ഡ് വോള്യംഗളായി സംയോജിപ്പിച്ച്, അടിസ്ഥാന ഫയൽ സിസ്റ്റത്തിലെ അസംഖ്യം inode ചെലവുകൾ ഒഴിവാക്കുകയും, പൂർണ്ണമായും സ്റ്റേറ്റ്‌ലെസ് സ്പേസ്-എക്‌സ്പാൻഷൻ റീസൈക്ലിംഗ് വോള്യം പ്ലാനറും നൽകുകയും ചെയ്യുന്നു.

## സവിശേഷതകൾ

- അലൈൻ ചെയ്ത് അപ്പൻഡ് ചെയ്ത് എഴുതൽ: `PackBuilder` 64 ബൈറ്റ് മുതൽ 64 KiB വരെയുള്ള പവർ-ഓഫ്-2 അലൈൻമെന്റ് പിന്തുണയ്ക്കുന്നു; ഓരോ റെക്കോർഡിനും നമ്പർ, ദൈർഘ്യം, CRC32C ചെക്ക്സം ഹെഡർ എന്നിവ ഉൾക്കൊള്ളിച്ച് പാക്ക് ചെയ്യുന്നു
- സങ്കുചിത ട്രെയിൽ ഇൻഡെക്സ്: [ptr_mph](https://crates.io/crates/ptr_mph) ഡി മിനിമം പെർഫെക്റ്റ് ഹാഷിങ്ങും [eliasfano](https://crates.io/crates/eliasfano) ഡി മോണോട്ടോണിക് ഓഫ്സെറ്റ് എൻകോഡിങ്ങും പുനഃപ്രയോജനപ്പെടുത്തി, 48 ബൈറ്റ് `PackTrailer`-ന്റെ ഇരട്ട slicing-by-8 CRC32C ചെക്ക്സം ഉപയോഗിക്കുന്നു
- ഒറ്റ റേഞ്ച് വായനയിൽ ശൂന്യ തെറ്റിദ്ധാരണ: `PackIndexRef::locate`-ഉം വെക്റ്ററൈസ്ഡ് ബാച്ച് ഇന്റർഫേസായ `locate_batch`-ഉം സ്ഥിരസമയത്തിൽ അനുയോജ്യമായ റേഞ്ച് വായന ഇടവേളകൾ നൽകുന്നു; `decode_needle_record` നമ്പർ, ദൈർഘ്യം, CRC32C എന്നിവ കർശനമായി പരിശോധിക്കുന്നതിനാൽ നിലവിലില്ലാത്ത കീകൾക്ക് വ്യാജ പോസിറ്റീവ് ഫലങ്ങൾ ലഭിക്കില്ല
- സീറോ-കോപ്പി മുഴുവൻ വോള്യം വ്യൂ: `PackView` നമ്പർ അനുസരിച്ച് വായിക്കാനും ക്രമാനുഗത പരിശോധനാ ഇറ്ററേറ്ററുകൾക്കും സൗകര്യം ഒരുക്കുന്നു
- നിർണായക റീസൈക്ലിംഗ് പ്ലാനിംഗ്: `CompactionPicker` ജീവിത നിരക്ക് ക്രമേണ ഉയർത്തി, റീസൈക്കിൾ ചെയ്യാവുന്ന ബൈറ്റുകൾ ക്രമേണ കുറച്ച്, വോള്യം നമ്പർ ക്രമേണ ഉയർത്തി IO ബജറ്റിനുള്ളിൽ വോള്യങ്ങൾ തിരഞ്ഞെടുക്കുന്നു
- `unsafe` ഉപയോഗമില്ലാത്ത നടപ്പിലാക്കൽ; `no_std` കൂടാതെ `alloc` പിന്തുണയ്ക്കുന്നു

## ഉപയോഗ ഉദാഹരണം

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ബൈറ്റ് അലൈൻമെന്റിൽ ചെറിയ ഓബ്ജക്റ്റുകൾ പാക്ക് ചെയ്യുക.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // മെമ്മറിയിൽ സീറോ-കോപ്പി മുഴുവൻ വോള്യം വ്യൂ ഉപയോഗിച്ച് ക്വറി ചെയ്യുക.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ട്രെയിൽ ബ്ലോക്കും ഇൻഡെക്സും അടിസ്ഥാനമാക്കി ദൂരസ്ഥ ഒറ്റ റേഞ്ച് വായന സിമുലേറ്റ് ചെയ്യുക.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // റീസൈക്ലിംഗിനും കമ്പാക്ഷനുമായി പാക്ക് ചെയ്ത വോള്യങ്ങൾ നിർണായകമായി തിരഞ്ഞെടുക്കുക.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## ഇന്റർഫേസ് വിശദീകരണം

- `PackBuilder`: ചെറിയ ഓബ്ജക്റ്റുകൾ അപ്പൻഡ് ചെയ്ത്, ശരീരം, ട്രെയിൽ ഇൻഡെക്സ്, ട്രെയിൽ ബ്ലോക്ക് എന്നിവ ഉൾക്കൊള്ളുന്ന മാറ്റം വരുത്താനാവാത്ത ബൈറ്റ് ശ്രേണി സൃഷ്ടിക്കുന്നു
- `PackTrailer`: 48 ബൈറ്റ് സ്ഥിര ട്രെയിൽ ബ്ലോക്കിന്റെ എൻകോഡിംഗും ഡീകോഡിംഗും; മാജിക് നമ്പർ, പതിപ്പ്, റിസർവ്ഡ് ബിറ്റുകൾ, അലൈൻമെന്റ്, CRC32C എന്നിവ പരിശോധിക്കുന്നു
- `PackIndexRef`: ട്രെയിൽ ബ്ലോക്കും ട്രെയിൽ ഇൻഡെക്സും മാത്രം ബോറോ ചെയ്യുന്ന സീറോ-കോപ്പി വ്യൂ; `locate`, `span_at_phys` എന്നിവ നൽകുന്നു
- `PackView`-ഉം `PackIter`-ഉം: പൂർണ്ണ പാക്ക് ചെയ്ത വോള്യത്തിന്റെ സീറോ-കോപ്പി വ്യൂവും ക്രമാനുഗത പരിശോധനാ ഇറ്ററേറ്ററും
- `decode_needle_record`: ദൂരസ്ഥ റേഞ്ച് വായനയിൽ നിന്ന് ലഭിക്കുന്ന ഒറ്റ റെക്കോർഡിന്റെ നമ്പർ, ദൈർഘ്യം, CRC32C എന്നിവ പരിശോധിക്കുന്നു
- `CompactionPicker`, `CompactionPolicy`, `PackStat`: സ്റ്റേറ്റ്‌ലെസ് റീസൈക്ലിംഗ് വോള്യം തിരഞ്ഞെടുപ്പ് പ്ലാനർ
- `Error`: നിർമ്മാണം, വിശകലനം, പരിശോധന എന്നിവയിലെ തെറ്റുകൾക്കുള്ള എൻയൂമറേഷൻ; `Display`-ഉം `core::error::Error`-ഉം നടപ്പിലാക്കുന്നു
