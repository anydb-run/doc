# anydb_fts

Die drie sekondêre vermoëns van anydb: volteksoek, ryvlakbeveiliging en klusterevenementkennisgewings.

Die drie substelsels is onafhanklik van mekaar en word almal volgens die enkelkern-eienaarskapsontwerp gebou: sessies, planneerkas en bergingshandvatsels word nie oor draadjies gedeel nie; oor kerse heen word slegs boodskappe deur `hio_mesh` oorgedra.

## Volteksoek

`TsVector` bewaar tokens, posisies en gewigte in woordeboekvolgorde; `TsQuery` ondersteun `&`, `|`, `!` en die posisiefraase-operator `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Die Engelse konfigurasie laat stopwoorde weg, maar die posisietaelling gaan gewoon deur; gevolglik stem die afstand tussen frases wat stopwoorde oorspan ooreen met PostgreSQL. Woordsegmentering voer slegs ASCII-kleinletter-omskakeling uit; veelbytekarakters word in hul oorspronklike bytvorm behou.

Die omgekeerde indeks plaas nie 'n volledige posting-list in een sleutel nie. Alle rye deel die voorvoegsel `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` laat nie-SQL-enjins toe om dit met die logiese voorvoegsel `v{org}{db}V{ver}` te vervang:

- `\x00 || token || \x01 || u48-skyf`: gekompakteerde skyf; die waarde is `roaring::RoaringBitmap`, met hoogstens `2^16` dokumentverskuiwings per skyf.
- `\x02 || doc_id`: 'n kompakte ry van dokument na handvat; `\x03 || tipe || handvat`: handvat na dokumentnommer.
- `\x04 || token || \x01 || doc_id`: `+1` / `-1`-inkremente wat aanlyn geskryf word.
- `\x06 || doc_id`: die volledige `tsvector`, slegs gelees vir frases of presiese rangskikkingsverifikasie.
- `\x07 || doc_id`: BM25-statistiekry wat dokumentlengte en die frekwensie van elke token kodeer; rangskikking vereis nie die volledige vektor te herlees nie.

Dokumentnommers word deur die `GinDoc`-sekwens van `anydb_autoid` toegeken; herstarts, verwyderings en kompressie veroorsaak nooit 'n terugdraai nie.

Booleaanse evaluering kompileer eers die navraag na 'n postfiksprogram en voer dit dan iteratief uit, sonder om vir elke nodus 'n ingepakte future te skep. `Not` skandeer dokumentrye stroomgewys met 'n komplement en materialiseer nie meer alle dokumente vooraf nie; negatiewe terme in `And` word direk van die voorafgaande resultate afgetrek. Omgekeerde frases en gewogte omkering vereis steeds presiese verifikasie volgens posisie of gewig en behou dus die volledige kandidaatversameling, wat deur terug-tabelverifikasie ingeperk word. Terug-tabelverifikasie lees vektore en handvatsels in bladsye volgens `SCAN_PAGE`; breë navrae hou nie alle vektore gelyktydig in geheue nie.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

In produksieomgewings bind `TiKvGinStore` `GinStore` aan die huidige `SqlTxn`; elke lees- of skryfmetode ondersoek en pas eers die aanroeper se `TimeoutBudget` toe. 'n Vervalde begroting lewer `Error::Timeout` terug voordat massavrae uitgestuur word. Die res van die `GinStore`-implementasie is vir ingebedde gebruik en toetsing beskikbaar.

## Ryvlakbeveiliging

`RlsPolicy` stem ooreen met een ry in `pg_policy`. `RlsPlanner::compile` kompileer 'n `RlsRequest` na `using`, `check`, 'n veiligheidsbarrière en 'n planneerkassleutel.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Die kombinasies reëls stem met PostgreSQL ooreen: `PERMISSIVE`-beleid word eers met `OR` gekombineer, `RESTRICTIVE`-beleid met `AND`, en die twee groepe onderling met `AND`. Wanneer geen toepaslike PERMISSIVE-beleid bestaan nie, word toegang standaard geweier. 'n Leë `role_li` in 'n beleid dui `PUBLIC` aan.

`WITH CHECK` dek `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` en `COPY FROM`. Wanneer `WITH CHECK` in 'n update-instruksie weggelaat word, word `USING` as verstek gebruik. 'n Mislukte verifikasie lewer `Error::RlsViolation` met SQLSTATE `42501`; die foutrapport gee die eerste beleid aan wat werklik 'n bydrae tot die `WITH CHECK`-uitdrukking gelewer het, eerder as 'n beleid wat slegs aan `USING` deelgeneem het of slegs vir `SELECT` gebruik is.

Die `LEAKPROOF`-barrière verdeel die beleidspredikaat in twee dele:

- `barrier.pushdown` bevat slegs leakproof-uitdrukkings en kan veilig na die berging of indeks afgedwing word;
- `barrier.local` bevat die oorblywende uitdrukkings en moet bo die barrière geëvalueer word.

Gebruikersverskafde nie-leakproof-bedingings word nooit voor die beleidspredikaat uitgevoer nie; `1 / (secret - 10)` sien nie die rye wat deur die beleid verborge word nie. `AND` word term vir term ontleed; solank een tak in `OR` nie-leakproof is, bly die hele `OR` lokaal.


Die planneerkassleutel `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` bevat die geldige rolle wat ná ontleding van die sigting se veiligheidskonteks bepaal word, asook die modus-A-werkingsgebied wat in die predikaat ingebou is. `SECURITY DEFINER`-sigtings pas beleid volgens die eienaarsrol toe en dra die eienaar se `bypass_rls`/`is_owner`-vlagte eksplisiet deur `SecurityMode::definer`, sodat 'n aanroeper met `BYPASSRLS` of tabel-eienaarsidentiteit nie die funksie se magte kan verhoog nie; `SECURITY INVOKER` gebruik die aanroeper se eie vlagte.

`INSERT ... ON CONFLICT DO UPDATE` en `MERGE` kan binne een instruksie verskeie takke volg. `RlsPlan::branch_check_li` en `branch_using_li` behou afsonderlike predikate vir elke aksie; `enforce_branch` en `visible_branch` verifieer slegs die takke wat werklik uitgevoer word, terwyl `enforce` die konserwatiewe `AND` van alle takke behou.

`FilterPlan::barrier` dui aan of 'n barrière steeds nodig is nadat die beleidspredikaat met die gebruikersvoorwaardes saamgevoeg is; selfs al is die hele beleid leakproof, bly die vlag waar solank die gebruikersvoorwaardes nie leakproof is nie.

## Klusterkennisgewings

`NotifyBuffer` bewaar `NOTIFY`-boodskappe tydelik binne 'n transaksie:

- die lading is beperk tot 8000 grepe en die kanaalnaam tot 63 grepe;
- (kanaal, lading)-pare word binne dieselfde transaksie gedupliseervry gemaak;
- `SAVEPOINT` teken die diepte aan; `RELEASE` voeg die binnevlak se kennisgewings by dié van die ouer vlak, terwyl `ROLLBACK TO` slegs die binnevlak se kennisgewings verwerp;
- Die `commit_buffer` skryf slegs ’n lewensduurkennisgewing in dieselfde transaksie se `MutationOverlay` wanneer die oproeper `COMMIT` aanroep.

Die sleutel van `SYS_NOTIFY_LOG` is:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alle skanderinge en GC begin by die `(org_id, database_id)`-voorvoegsel en is nie tussen organisasies sigbaar nie. Tydbakke word volgens TSO se fisiese millisekondes elke 60 sekondes verdeel; GC verwyder slegs volledige bakke en raak nie die huidige bak aan nie.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Wanneer `NotifyHub` gekonstrueer word, ontvang dit die opstart-`now_tso` en begin dit vanaf daardie tydstempel te inteken; vroeër geskiedenis word nie herspeel nie. `poll` skandeer elke keer vanaf daardie watermerk en onttel volgens die persistente sleutel: sleutels word volgens `start_ts` gesorteer, maar transaksies word volgens hul indieningsvolgorde sigbaar; indien die sleutelvolgorde as watermerk gebruik word, sal laat ingediende lang transaksies permanent oorgeslaan word. Die onttelversameling is die prys vir hierdie korrektheid; `advance_since_ts` skuif die watermerk vorentoe tot die GC-veilige indieningspunt en skoon alle sleutels daaronder, sodat die versameling se grootte by langdurige intekening beperk bly.

`poll` plaas die `'A'`-raam in die teikensessie se tou en ontwaak dan die ooreenstemmende Worker Core deur `CoreWakeGate` in `WakeMatrix` te gebruik; ’n kern wat reeds aan die gang is, genereer geen stelselaanroepe nie, slegs die slaaprand ontwaak werklik. `drain_core_frame_li` gee al ’n kern se uitstaande rame aan die Infra Core, wat dit deur die mesh stuur; uiteindelik word `SessionNotifyQueue` self deur die Worker Core besit en deur `ready_for_query` vrygestel.

’n Raam van elke sessie word slegs op die `ReadyForQuery('I')`-rand uitgestuur. `T`- of `E`-rande word steeds gebuffer, sodat kennisgewings nie tussen verskeie `DataRow`-reëls ingevoeg word nie.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Gebruikbeperkings

- ’n Indeks en ’n kanaalintekenversameling word elkeen deur een kern besit; skrywers deel nie geheue nie, en lewering oorkerne skied deur `hio_mesh`.
- Dokumentposisies gebruik `u16`; ’n enkele dokument kan 16383 tokenposisies verteenwoordig.
- Tokenisering vou slegs ASCII-hoof- en kleinletters saam; die tokeniseerder doen nie stamvorming nie, en die `english`-konfigurasie filter slegs stopwoorde.
- Die operande van ’n posisiefraas moet tokens of ’n ketting van frases wees; wanneer ’n booleaanse subuitdrukking aan `<->` deelneem, kan geen posisie-interval gegee word nie.
- `NotifyHub` teken volgens die Hub-vlak-watermerk in en verseker deur sleutelonttel dat laat ingediende transaksies nie verlore gaan nie; die persistente logboek self is nie ’n indieningsvolgorde-tou nie.
- `drain_core_frame_li` is die oordragspunt oorkerne: rame verlaat die Hub-mapping en bereik, deur die mesh, die Worker wat die sessie besit.
- GC werk in eenhede van volledige tydbakke; die huidige bak word nie vooraf skoongemaak nie.

## Toetsing

`engine/fts/tests/` dek:

- Die deursnit en samgeperste samesmelting van hoëfrekwensiewoorde oor fragmente. Die toets begin voor die fragmentgrens om dokumentnommers toe te ken en verifieer outomatiese samesmelting, die inkrementele skoonmaak ná ’n handmatige skoonmaak, sowel as die konsekwentheid van die trefversameling voor en ná samesmelting;
- frases `<->` en afstand `<N>`, grafstene en heropbou;
- RLS se losse/strak kombinasies, standaardweiering, `WITH CHECK` se `42501`, takverifikasie vir ON CONFLICT/`MERGE`, die `LEAKPROOF`-versperring, die werkingssfeer van Modus A en die plaankas-sleutel;
- Kennisgewingonttel, `SAVEPOINT`-terugdraaiing, indiening/terugdraaiing-logboeksryf, organisasie- en databasisisolering, geen herspeel van opstartgeskiedenis nie, laat ingediende transaksies, oordrag tussen kerne en rame, wekker van slapende kerne, `ReadyForQuery('I')`-raamgrense.
