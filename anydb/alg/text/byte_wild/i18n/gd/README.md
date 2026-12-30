# Co-fhreagairt wildcards bait

Tha e a' co-fhreagairt gu dìreach ri sreathan bait sam bith, a' gabhail a-steach neoni bait agus UTF-8 neo-dhligheach, gun de-chòdadh caractaran. Tha e freagarrach airson ceadachadh iuchraichean, riaghailtean host agus deuchainnean `LIKE` ann an SQL. Tha a' cho-fhreagairt a' còmhdach an t-srutha iomlan, gun a bhith a' cur cuimhne ris idir.

## Wildcards bait

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

Tha `glob_match` a' dèanamh eadar-dhealachadh eadar litrichean mòra is beaga. Tha `*` a' co-fhreagairt ri fad sam bith, agus tha `?` a' co-fhreagairt ri aon bhait. Tha `[a-z]` agus `[z-a]` a' ciallachadh an raon aon chuideachd; tha `^` aig an toiseach a' tionndadh an t-suidheachadh a' chruinneachaidh. Tha an slais a' tionndadh an ath bhait; ma tha bràcaid chlì gun chrìoch, thèid a chomharrachadh mar litreachas.

## LIKE ann an SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // Tha `%` a' co-fhreagairt ri grunn charactaran sam bith, agus tha `_` a' co-fhreagairt ri aon charactar, chan e aon bhait.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Chan eil ach litrichean Beurla a' tionndadh eadar mòr is beag.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // Tha `ESCAPE '%'` a' tionndadh a' chomharra saothair a thig sa bhad às dèidh gu luach litreachais.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Chan fhaod am pàtran crìochnachadh le caractar-eadar-theangachaidh.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: a' dèanamh eadar-dhealachadh eadar litrichean mòra is beaga, agus a' cleachdadh slais mar an àbhaist airson eadar-theangachadh.
- `like_match_ci`: chan eil e a' dèanamh eadar-dhealachadh eadar litrichean mòra is beaga Beurla, agus a' cleachdadh slais mar an àbhaist airson eadar-theangachadh.
- `like_match_with`: a' leigeil le caractar-eadar-theangachaidh a shònrachadh; cuir `None` a-steach airson eadar-theangachadh a chur dheth, agus `Fold::Ascii` airson litrichean Beurla a thionndadh.

Tha `_` a' cunntadh a rèir puingean Unicode; gabhaidh aon charactar Sìneach no emoji aon `_` gach fear. Thèil an dearbhadh eadar-theangachaidh a dhèanamh ron wildcard, agus mar sin faodaidh `ESCAPE '%'` co-fhreagairt ri comharra saothair fìor. Ma tha feum air tionndadh Unicode iomlan eadar litrichean mòra is beaga, tionndaidh an dà cheann gu litrichean beaga an toiseach, agus an uair sin cleachd `like_match`.

## Roghainnean

Tha `LIKE` dìreach a' cumail suidheachadh tilleadh a' `%` mu dheireadh, agus chan eil an tilleadh a' gluasad ach air adhart. Nuair a tha am pàtran stèidhichte, bidh an ùine a' fàs gu loidhneach le fad an teacsa; anns a' chùis as miosa, cha bhi e nas àirde na fad an teacsa iomaichte le fad a' phàtrain. Thèil coimeas sreath aon uair a dhèanamh airson an litreachais aig an toiseach, agus thèil lorg charactar aon uair a dhèanamh airson sreathan litreachais leantainneach a tha a' dèanamh eadar-dhealachadh eadar mòr is beag às dèidh `%`.

Tha wildcards bait cuideachd dìreach a' clàradh suidheachadh an wildcard fada-atharraichte mu dheireadh, ach faodaidh an tilleadh coimeas a dhèanamh ri deireadh a' phàtrain a-rithist; faodaidh pàtrain fhada agus inntrigidhean ath-aithriseach an ùine a mheudachadh.

Tha an dà chuid air an dealbhadh airson pàtrain agus teacsa goirid. Ma tha feum air an aon phàtran a chleachdadh iomadh turas air teacsa fada, bu chòir clàr-innse cùl-taice no abairt-riaghailt ro-chompìl a chleachdadh an àite.
