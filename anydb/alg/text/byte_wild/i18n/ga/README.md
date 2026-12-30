# Meaitheáil le haghaidh leithscéalta baithe

Tá meaitheáil dhíreach ann le haon sreang bhaithe, lena n-áirítear nialas baithe agus UTF-8 neamhbhailí, gan deachú carachtar a bheith riachtanach. Oiriúnach do scagadh eochair, do rialacha óstaí agus do bhreithiúnais `LIKE` in SQL. Clúdaíonn an meaitheáil an t-ionchur ar fad, gan aon chuipe a leithdháileadh.

## Leithscéalta baithe

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

Idirdhealaíonn `glob_match` de réir uachair agus íochraidh. Meaitheálann `*` fad ar bith, agus meaitheálann `?` baithe amháin. Ciallaíonn `[a-z]` agus `[z-a]` an raon céanna; nuair a bhíonn `^` ag tús an chnuasaithe, inbhéartaítear é. Scúradh an fána chúil ar an mbaithe a leanas, agus má bhíonn bráca chlé neamhchlaonta, meaitheáiltear é go litreach.

## LIKE in SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // Meaitheálann `%` aon líon carachtar, agus meaitheálann `_` carachtar amháin seachas baithe amháin.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Ní dhéantar ach comhchuibhisiú uachair agus íochraidh litreacha Béarla.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // Tiontaíonn `ESCAPE '%'` an comhartha céateigin a leanann é ina litreacha.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Ní féidir le patrún críochnú le carachtar scurtha.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: idirdhealaíonn de réir uachair agus íochraidh; úsáideann an fána chúil mar shainrogha chun scuradh a dhéanamh.
- `like_match_ci`: ní dhéanann idirdhealú de réir uachair agus íochraidh litreacha Béarla; úsáideann an fána cúil mar shainrogha chun scuradh a dhéanamh.
- `like_match_with`: carachtar scurtha saincheaptha; cuir `None` chun scuradh a dhíchumasú, nó úsáid `Fold::Ascii` chun litreacha Béarla a chomhchuibhisiú.

Áirítear `_` de réir phointí Unicode; glacann gach carachtar Síneach nó gach emoji aon `_` amháin. Déantar an scuradh a mheaitheamh sula ndéantar leithscéalta, mar sin is féidir le `ESCAPE '%'` meaitheáil ar an gcomhartha céateigin go litreach. Chun comhchuibhisiú iomlán Unicode uachair agus íochraidh a dhéanamh, tiontaigh an dá cheann go íochraidh ar dtús, agus ansin úsáid `like_match`.

## Roghanna

Coinníonn `LIKE` suíomh cúltarraingthe an `%` deireanach amháin, agus ní dhéanann an cúltarraingt ach chun cinn. Nuair atá an patrún seasta, fásann an t-am rite go líneach le fad an téacs, agus sa chás is measa, ní sháraíonn sé fad an téacs iolraithe le fad an phatrúin. Déantar comparáid scoilte amháin don ábhar litreacha ag an tús, agus tar éis `%` cuairtear ar suíomh na sraithe litreacha leanúnacha idirdhealaithe de réir uachair agus íochraidh le cuardach carachtair amháin.

Coinníonn leithscéalta baithe suíomh an leithscéil fad-athraithe deireanach amháin freisin, ach d'fhéadfadh comparáidí a bheith á n-athdhéanamh ar dheireadh an phatrúin le linn cúltarraingthe; méadaíonn patrúin fhada agus ionchur atá déanta arís an t-am rite.

Beartaítear an dá mhodh le patrúin gearra agus téacs gearr. Má tá an patrún céanna le meaitheáil arís agus arís eile ar théacs an-fhada, ba chóir innéacs inbhéartach nó slonn rialta réamhchomhcheilgthe a úsáid in ionad.
