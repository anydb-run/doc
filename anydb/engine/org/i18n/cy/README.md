# Catlog Sefydlogi AnyDB

Rhannir sefydlogi rhwng peiriannau. Mae catalog y system yn eilichu ffynonellau dibynadwy a rhifau bino o fewn ffynonell at rif sefydlogi. Gall gwahanol ffynonellau ddefnyddio'r un rhif bino. Mae systemau busnes yn cadw'u aelodau, eu prosiectau a'u perthynasau talu eu hunain.

## Cyflwr Sefydlogi

Mae `TiKvOrgStore::set_org_suspended` yn diweddigo cofnod prif sefydlogi yn unig. Mae mewngofnodi, derbyn cysylltiadau, bino defnyddwyr a chreu llyfrgelloedd yn ailddefnyddio `OrgMeta::check_engine`, gan wirio cyrchwedder y sefydlogi yn gyntaf, yna gwirio hawliadau peiriant. Ar adfer sefydlogi, cadwir peiriannau a mewngofnodiadau a ddioddefwyd yn unigol. Nid yw ailbrawf creu sefydlogi yn ailosod cyflwr.

Mae atodi sefydlogi yn ysgrifennu cofnod unigol yn unig; nid yw gosodiadau ailadroddus yn ysgrifennu. Ar ôl i weithiwr gael dilysu digwyddiad atodi, tynnwch gysylltiadau hen yn ôl rhif sefydlogi a stamp amser y derbyniad cyntaf. Pan fydd cysylltiadau gwlyb yn deffro, ddefnyddir yr un stamp amser. Caiff atodi adferi eu trin yn wahanol hyd yn oed o fewn yr un grŵp hysbysiadau; nid dylai hysbysiad atodi hwil chwalu cysylltiadau a ailddilyswyd ar ôl adferiad. Nid oes angen i ymchwiliadau arferol edrych yn ôl at gatalog sefydlogi at y bresennol.

Pan fydd gorchymyn gweinyddol yn dychwelyd, mae cyflwr y sefydlogi wedi'i gyfaddawdu. Mae tynnu rhwng nodiannau yn dal yn dibynnu ar gyrraedd hysbysiadau. Mae cyfrifon darllen politic a defnydd a baratoi'n annibynnol angen eu difrwyd yn unigol.

## Creu Llyfrgell Ddata

Mae `TiKvOrgStore::create_db` yn diddwblygu yn ôl ffynonell, sefydlogi, cyflwr enw a rhif tocyn. Mae enwau arddangos yn unigol yn ôl sefydlogi, gofod a pheiriant. Mae peiriannau'n gosod adnoddau drwy `DbEngine` mewn ffordd idempotidd; mae catalog y system yn cyhoeddi defnyddwyr a mewngofnodiadau penodol yn olaf. Ar ôl diddolen, ailddefnyddir yr un paramedrau a llinell dilysu. Nid yw ailchwytho yn ailosodi cyfrineigion na'n adfer awdurdodau a ddifrwydwyd.

Mae enw llyfrgell ffisegol a enw mewngofnodi rhagosodiadol yn defnyddio `db_<rif_llyfrgell>`. Dim ond ystod allweddion y llyfrgell hon sy'n cael effaith gan rif llyfrgell lojigol Valkey; nid yw newid llyfrgell lojigol yn newid sefydlogi, rhif llyfrgell na defnyddiwr bilio. Nid yw ymchwiliadau busnes arferol yn datrys adnoddau drwy enw arddangos.

## Bino'r un defnyddiwr i ddau fewngofnodiad

Mae'r rhaglen weinyddol yn dilysu yn gyntaf, gan gadarnhau bod y ddau fewngofnodiad yn perthyn i'r sefydlogi presennol. Mae'r enghraifft isod yn cysylltu mewngofnodiad Valkey i fewngofnodiad PostgreSQL presennol cyn agor cysylltedd. Gweler `examples/bind_user.rs` ar gyfer yr enghraifft lawn.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Pan ragorir `None`, daw mewngofnodiad heb ei bino ar gael rhif defnyddiwr newydd. Pan ragorir mewngofnodiad ffynhonnell, rhaid i'r ffynhonnell fod eisoes wedi'i bino. Rhaid i'r ddau fewngofnodiad ganiatáu mewngofnodi. Mae bino ailadroddus yn dychwelyd y rhif gwreiddiol; bydd ailbino at ddefnyddiwr arall yn methu.
- Rhowch rif sefydlogi a `owner.get()` i lyfrgell y weinydd. Dim ond o fewn peiriant y mae rhifau rhol yn ddilys; nid yw enw na rhif unigol yn profi perthynas i'r un defnyddiwr. Pan fo mewngofnodiad hen heb ei bino, dim ond y grŵp rhagosodiol sy'n cael ei ddefnyddio.
- Mae `TiKvOrgStore::bind_user` yn dychwelyd rhif defnyddiwr a stamp amser cyfaddawd dethol. Pan fo ysgrifennu, rhaid diwydu cache mewngofnodi. Pan weithredu trwy `EngineCtx::bind_user` ar y gweinydd PostgreSQL, hysbysir cacheiau mewngofnodi cofrestredig. Rhaid i sesiynau mewngofnodedig ailddilysu i gael yr hunaniau newydd.
- Cofnodir rhifau defnyddwyr gyda chofnodion mewngofnodi yn TiKV. Yn y cam presennol, rhaid i bino alw rhyngwyneb Rust. Gellir mynd at bilitig a defnydd drwy `hivk` neu `valkey-cli`.
