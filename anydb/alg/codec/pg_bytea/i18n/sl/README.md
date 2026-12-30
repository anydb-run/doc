# Besedilno kodiranje in odkodiranje binarnih polj

Prebere šestnajsterično besedilo in preklicano besedilo v staro obliki za binarna polja PostgreSQLa. Navadni vnos neposredno uporabi izvirni kos, vnos s preklici pa ponovno uporabi buffer klicatelja. Pri pošiljanju vrednosti binarnega protokola lahko neposredno predate izvirne bajte.

## Uporaba

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

``write`` dodaja v obstoječi buffer šestnajsterično besedilo v malem pisavu s predpono `\x`. ``encode`` vrne nov niz. Ko predpone ni potrebno, lahko uporabite ``write_hex`` ali ``encode_hex``. Za dodajanje šestnajsteričnih števk brez predpone v obstoječi niz uporabite ``append_hex``.

``decode`` sprejme predponi `\x` ali `\X`, zahteva, da vsakemu byte-u ustreza neprekinjen par šestnajsteričnih števk, brez preskoka presledkov. Brez predpone dvojna obratna loženka pomeni eno obratno loženko, trimesna osmorijska preklica pa mora biti med `\000` in `\377`. Ob napaki se vmesna vsebina izprazni, kapaciteta pa se ohrani.

Če morate samostojno hraniti rezultat, uporabite ``decode_owned``. Za samostojno obdelavo šestnajsteričnih števk brez predpone uporabite ``decode_hex``. Polja in uvožene datoteke lahko že obdelujejo zunanje preklice, zato klicatelj naj predhodno ugotovi, v kateri zakodni plasti se polje nahaja.

Ob izpisu šestnajsteričnega besedila brez predpone v datoteko ali terminal ``write_hex_to`` na razpolagi koda v skupinah, največ 512 bajtov na obdelavo, ob napaki pisanja pa takoj vrne. Pri razlagi preklicov, ki dovoljujejo le eno ali dve šestnajsterični števkoma, uporabite ``hex_digit`` za branje posameznega znaka, dovoljena je obe obliki pisave.
