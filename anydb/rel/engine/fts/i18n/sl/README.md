# anydb_fts

Tri sekundarne zmogljivosti sistema anydb: celotno besedilno iskanje, varnost na ravni vrstic in obvestila o dogodkih v klasterju.

Trije podsystemi so med seboj neodvisni in so zasnovani po načelu lastništva enega jedra: seje, predpomnjenje načrtov in ročice za shranjevanje se ne delijo med nitmi, med jedri pa se sporočila prenašajo samo prek `hio_mesh`.

## Celotno besedilno iskanje

`TsVector` shranjuje termine, njihove položaje in uteži, razporejene po leksikografskem redu; `TsQuery` podpira `&`, `|`, `!` in `<->` stavčne izraze po položaju.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Angleška konfiguracija zavrne stopnice, vendar štetje položajev poteka normalno, zato je razdalja med stavčnimi izrazi, ki jih ločujejo stopnice, enaka kot v PostgreSQLu. Razčlenjevanje izvaja samo pretvorbo znakov ASCII v male črke; večbajtni znaki se ohranijo v prvotni obliki.

Invertirani indeks celotnega seznama objav ne shrani v eni ključni vrednosti. Vse vrstice delijo predpono `t{phys}_i{idx}{scope}`, `ShardedGin::with_prefix` pa omogoči, da ne-SQL pogoni namesto nje uporabijo logično predpono `v{org}{db}V{ver}`:

- `\x00 || termin || \x01 || u48 razcep`: stisnjeni razcep, katerega vrednost je `roaring::RoaringBitmap`; vsak razcep vsebuje največ `2^16` premikov dokumentov.
- `\x02 || doc_id`: kompaktna vrstica, ki dokument povezuje z ročico; `\x03 || vrsta || ročica`: ročico poveže z ID-jem dokumenta.
- `\x04 || termin || \x01 || doc_id`: inkrementi `+1` / `-1` pri zapisovanju v živo.
- `\x06 || doc_id`: celoten `tsvector`, ki se bere samo ob natančni preveritvi stavčnih izrazov ali razvrščanja.
- `\x07 || doc_id`: vrstica s statistiko BM25, ki kodira dolžino dokumenta in frekvenco vsakega termina, zato pri razvrščanju ni treba znova brati celotnega vektorja.

ID-je dokumentov dodeljuje zaporedje `GinDoc` sistema `anydb_autoid`; ponovni zagoni, brisanje in stiskanje jih ne povrnejo nazaj.

Ocenjevanje logičnih izrazov najprej prevede poizvedbo v postfiksni program, nato pa ga iterativno izvede, ne da bi za vsako vozlišče ustvarjal zapakirane future. `Not` vrstice dokumentov pregleduje s pretokom komplementa, namesto da bi najprej materializiral vse dokumente; negativni členi `And` se neposredno odštejejo od rezultatov prejšnjega člena. Negacija stavčnih izrazov in uteženih izrazov še vedno zahteva natančno preverjanje po položaju ali uteži, zato se ohrani celoten nabor kandidatov, ki ga nato zoči preverjanje z vračilom v tabelo. Preverjanje z vračilom v tabelo vektorje in ročice bere po stranicah v skladu s `SCAN_PAGE`, zato široke poizvedbe ne morejo hkrati zadržati vseh vektorjev v pomnilniku.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

V produkcijskem okolju `TiKvGinStore` poveže `GinStore` s trenutnim `SqlTxn`; vsaka metoda za branje in pisanje najprej preveri in uporabi `TimeoutBudget` kličujoče strani, pretečeni časovni proračun pa pred oddajo množičnih zahtev vrne `Error::Timeout`. Preostali del implementacije `GinStore` je mogoče uporabiti za vdelavo in testiranje.

## Varnost na ravni vrstic

`RlsPolicy` ustreza eni vrstici v `pg_policy`. `RlsPlanner::compile` `RlsRequest` prevede v `using`, `check`, varnostno pregrado in ključ predpomnjenja načrta.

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

Pravila združevanja so enaka kot v PostgreSQLu: politike `PERMISSIVE` se najprej združijo z `OR`, politike `RESTRICTIVE` z `AND`, med skupinama pa se uporabi `AND`. Če ni nobene ustrezne politike z blažilnimi pravili, je dostop privzeto zavrnjen. Prazna vrednost `role_li` v politiki pomeni `PUBLIC`.

`WITH CHECK` zajema `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` in `COPY FROM`. Če poizvedba za posodobitev ne vsebuje `WITH CHECK`, se uporabi `USING`. Neuspešno preverjanje vrne `Error::RlsViolation` s SQLSTATE `42501`; v poročilu o napaki se navede prva politika, ki je dejansko prispevala izraz `WITH CHECK`, ne pa politika, ki je sodelovala samo v `USING` ali se je uporabljala samo za `SELECT`.

Pregrada `LEAKPROOF` predikate politike razdeli na dva dela:

- `barrier.pushdown` vsebuje samo leakproof izraze, zato ga je mogoče varno spustiti v shranjevanje ali indeks;
- `barrier.local` vsebuje preostale izraze, ki jih je treba ovrednotiti nad pregrado.

Korisnikovi ne-leakproof pogoji se nikoli ne izvedejo pred predikati politike; izraz `1 / (secret - 10)` ne more videti vrstic, ki jih politika skriva. `And` se razčleni po členih; če je v `or` prisotna vsaj ena ne-leakproof veja, celoten `or` ostane lokalno.


Ključ predpomnjenja načrta `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` vključuje veljavno vlogo, določeno po razčlenitvi varnostnega konteksta pogleda, ter domeno načrta A, utrjeno v predikatu. Pogledi `SECURITY DEFINER` politike ujamejo z vlogo lastnika in prek `SecurityMode::definer` eksplicitno prenašajo lastnikove zastavice `bypass_rls`/`is_owner`, zato kličujoči z `BYPASSRLS` ali statusom lastnika tabele ne morejo zvišati dovoljenj te funkcije; `SECURITY INVOKER` uporablja lastne zastavice kličujoče strani.

Poizvedbi `INSERT ... ON CONFLICT DO UPDATE` in `MERGE` lahko v eni sami izvedbi sledi več vej. `RlsPlan::branch_check_li` in `branch_using_li` za vsako dejanje ohranijo ločene predikate; `enforce_branch` in `visible_branch` preverjata samo dejansko izvedeno vejo, `enforce` pa ohrani konservativni `AND` vseh vej.

`FilterPlan::barrier` označuje, ali je po združitvi predikatov politike in uporabniških pogojev še vedno potrebna pregrada; tudi če so vsi predikati politike leakproof, je ta zastavica resnična, če kateri od uporabniških pogojev ni leakproof.

## Obvestila v klasterju

`NotifyBuffer` med trajanjem transakcije začasno shranjuje `NOTIFY`:

- Nosilnost je omejena na 8000 bajtov, ime kanala pa na 63 znakov;
- V isti transakciji se pari `(kanal, nosilnost)` odstranijo kot dvojčki;
- `SAVEPOINT` beleži globino, `RELEASE` obvestila iz notranje ravni združi z ravnjo starša, `ROLLBACK TO` pa zavrne samo notranjo raven;
- `commit_buffer` obvestilo o preživetju zapisal v `MutationOverlay` iste transakcije le, kadar klicatelj izvede `COMMIT`.

Ključ za `SYS_NOTIFY_LOG` je:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Vsa skeniranja in GC se začneta s predpono `(org_id, database_id)` in nista vidna med organizacijami. Časovni zarci se delijo po TSO v fizikalnih milisekundah na vsakih 60 sekund; GC izbriše le cele zarce in se ne dotakne trenutnega zarka.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` ob konstrukciji prejme začetni `now_tso` in začne naročanje od tega časovnega žiga, pri čemer ne predvaja zgodovine pred njim. `poll` vsakič znova skenira od te vodne gladine in odstranjuje podvajanja glede na trajne ključe: ključi so razporejeni po `start_ts`, vendar so transakcije vidne v vrstnem redu oddaje. Če bi se za vodno gladino uporabil vrstni red ključev, bi se pozneje oddane dolgotrajne transakcije trajno izpustile. Množica za odstranjevanje podvajanj je cena te pravilnosti; `advance_since_ts` pomakne vodno gladino do varne meje oddanih transakcij za GC in očisti vse ključe pod njo, tako da velikost množice pri dolgotrajnem naročanju ostane omejena.

`poll` vstavi sličico `'A'` v čakalno vrsto ciljne seje, nato pa prek `CoreWakeGate` v `WakeMatrix` prebudi ustrezno delovno jedro. Jedro, ki je v teku, ne povzroči sistemskega klica; do dejanskega prebujanja pride le ob prestopu v stanje spanja. `drain_core_frame_li` vsa pripravljena sličica enega jedra preda infrastrukturnemu jedru, ki jih pošlje prek mesha; `SessionNotifyQueue` nazadnje ostane v lasti delovnega jedra, ki nato pokliče `ready_for_query` in jo sprosti.

Sličice vsake seje se pošljejo le ob meji `ReadyForQuery('I')`. Ob mejah `T` ali `E` se še naprej predpomnijo, zato obvestila ne bodo vstavljena sredi več vrstic `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Omejitve uporabe

- En indeks in ena množica naročil na kanalu sta v lasti enega jedra; pisalci si ne delijo pomnilnika, med jedri pa se podatki dostavljajo prek `hio_mesh`.
- Položaji v dokumentu se uporabljajo z `u16`, zato lahko en dokument predstavlja 16383 položajev tokenov.
- Tokenizacija združuje le velike in male začetnice ASCII; tokenizator ne izvaja stemiranja, konfiguracija `english` pa filtrira le ustavne besede.
- Operandi položajnih fraz morajo biti tokeni ali verige fraz; boolevska podizraza, ki sodelujejo pri `<->`, ne morejo podati položajnega intervala.
- `NotifyHub` se naroča glede na vodno gladino na ravni huba in z odstranjevanjem podvajanj po ključih zagotavlja, da pozneje oddane transakcije ne bodo izpuščene; trajni dnevnik sam po sebi ni vrsta po vrstnem redu oddaje.
- `drain_core_frame_li` je točka predaje med jedri: sličice zapustijo preslikavo huba in prek mesha prispejo do delovnega jedra, ki je lastnik te seje.
- GC deluje po celih časovnih zarcih; trenutnega zarka ne očisti predčasno.

## Testiranje

`engine/fts/tests/` zajema:

- Presek visokofrekvenčnih besed med fragmenti ter stiskanje in združevanje. Testiranje se začne s podeljevanjem številk dokumentov pred mejo fragmentov ter preverja samodejno združevanje, ročno izpraznitev inkrementov in skladnost množic zadetkov pred in po združevanju;
- Fraze `<->` in razdalje `<N>`, grobne oznake ter ponovna izgradnja;
- Kombinacije ohlapnega in strogega RLS, privzeta zavrnitev, `42501` pri `WITH CHECK`, preverjanje vej ON CONFLICT/`MERGE`, pregrada `LEAKPROOF`, obseg načrta A in ključi predpomnjenja načrtov;
- Odstranjevanje podvajanj obvestil, vračanje s `SAVEPOINT`, zapisovanje oddaj in vračil, izolacija organizacij in baz podatkov, nepredvajanje zgodovine ob zagonu, pozneje oddane transakcije, predaja sličic med jedri, prebujanje zaspanih jeder ter meje sličic `ReadyForQuery('I')`.
