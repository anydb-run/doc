# anydb_fts

Tri sekundarne sposobnosti sustava anydb: punotekstovno pretraživanje, sigurnost na razini retka i obavijesti o događajima u klasteru.

Tri podsustava međusobno su neovisna i svi su osmišljeni prema načelu vlasništva jednog jezgre: sesije, predmemorija planova i ručke za pohranu ne dijele se između niti, a između jezgri poruke se prenose isključivo putem `hio_mesh`.

## Punotekstovno pretraživanje

`TsVector` pohranjuje tokene, njihove položaje i težine poredane prema rječničkom redu; `TsQuery` podržava operatore `&`, `|`, `!` te pozicijske fraze s `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Engleska konfiguracija odbacuje zaustavne riječi, ali brojanje položaja nastavlja se normalno, pa je razmak fraza koje obuhvaćaju zaustavne riječi isti kao u PostgreSQLu. Tokenizacija provodi samo pretvaranje ASCII znakova u male slove; višebajtni znakovi ostaju sačuvani u izvornom obliku bajtova.

Invertirani indeks ne pohranjuje cijelu posting listu u jednu ključnu vrijednost. Svi retci dijele prefiks `t{phys}_i{idx}{scope}`, a `ShardedGin::with_prefix` omogućuje ne-SQL mehanizmima zamjenu logičkim prefiksom `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 fragment`: komprimirani fragment, čija je vrijednost `roaring::RoaringBitmap`, a svaki fragment sadržava najviše `2^16` ofsjeda dokumenata.
- `\x02 || doc_id`: kompaktni redak koji povezuje dokument s ručkom; `\x03 || tip || ručka`: povezuje ručku s brojem dokumenta.
- `\x04 || token || \x01 || doc_id`: inkrementi `+1` / `-1` za online zapisivanje.
- `\x06 || doc_id`: cjeloviti `tsvector`, koji se čita samo pri preciznoj provjeri fraza ili sortiranja.
- `\x07 || doc_id`: redak s BM25 statistikama, koji kodira duljinu dokumenta i učestalost svakog tokena, pa pri sortiranju nije potrebno ponovno čitati cjeloviti vektor.

Brojeve dokumenata dodjeljuje sekvenca `GinDoc` sustava `anydb_autoid`; ponovno pokretanje, brisanje i kompresija ne uzrokuju povlačenje brojeva.

Booleova evaluacija najprije kompilira upit u postfiksni program, a zatim ga iterativno izvršava, bez stvaranja boxed future za svaki čvor. `Not` koristi streamski komplement za skeniranje redaka dokumenata umjesto da najprije materijalizira sve dokumente; negativni članovi u `And` izravno se oduzimaju od rezultata prethodnog člana. Negacija fraza i negacija s težinama i dalje zahtijevaju preciznu provjeru prema položaju ili težini, pa se zadržava cjeloviti skup kandidata, a on se sužava tabličnom provjerom. Tablična provjera čita vektore i ručke stranicu po stranicu prema `SCAN_PAGE`, pa široki upiti neće istodobno zadržati sve vektore u memoriji.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

U produkcijskom okruženju `TiKvGinStore` povezuje `GinStore` s trenutačnim `SqlTxn`; svaka metoda za čitanje ili zapisivanje najprije provjerava i primjenjuje `TimeoutBudget` pozivatelja, a istekni rok prije slanja grupnog zahtjeva vraća `Error::Timeout`. Ostatak implementacije `GinStore` može se koristiti za embedding i testiranje.

## Sigurnost na razini retka

`RlsPolicy` odgovara jednom retku u `pg_policy`. `RlsPlanner::compile` kompilira `RlsRequest` u `using`, `check`, sigurnosnu barijeru i ključ predmemorije plana.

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

Kombiniranje pravila odvija se u skladu s PostgreSQLom: strategije `PERMISSIVE` najprije se povezuju operacijom `OR`, strategije `RESTRICTIVE` operacijom `AND`, a te dvije skupine međusobno operacijom `AND`. Ako nije dostupna nijedna primjenjiva popustljiva strategija, pristup se prema zadanim pravilima odbija. Ako je `role_li` strategije prazan, to označava `PUBLIC`.

`WITH CHECK` obuhvaća `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` i `COPY FROM`. Ako instrukcija za ažuriranje ne sadržava `WITH CHECK`, vraća se na `USING`. Neuspjela provjera vraća `Error::RlsViolation` s SQLSTATE-om `42501`; u izvješću o pogrešci navodi se prva strategija koja je stvarno pridonijela izrazu `WITH CHECK`, a ne strategija koja je sudjelovala samo u `USING` ili je služila isključivo za `SELECT`.

Barijera `LEAKPROOF` dijeli predikat strategije na dva dijela:

- `barrier.pushdown` sadržava samo leakproof izraze i može se sigurno spustiti do razine pohrane ili indeksa;
- `barrier.local` sadržava preostale izraze i mora se evaluirati iznad barijere.

Korisnički navedeni uvjeti koji nisu leakproof nikada se ne izvršavaju prije predikata strategije; izraz `1 / (secret - 10)` ne može vidjeti retke skrivene strategijom. `AND` se razlaže po članovima, a ako i jedna grana u `OR` nije leakproof, cijeli `OR` ostaje na lokalnoj razini.


Ključ predmemorije plana `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` sadržava valjane uloge nakon razrješavanja sigurnosnog konteksta prikaza, kao i domenu načina rada A koja je učvršćena u predikatu. Prikaz `SECURITY DEFINER` povezuje strategije s ulogom vlasnika te eksplicitno prenosi njegove zastavice `bypass_rls`/`is_owner` putem `SecurityMode::definer`, stoga pozivatelj s ovlastima `BYPASSRLS` ili statusom vlasnika tablice ne može povećati ovlasti te funkcije; `SECURITY INVOKER` koristi zastavice samog pozivatelja.

Jedna instrukcija `INSERT ... ON CONFLICT DO UPDATE` ili `MERGE` može proći kroz više grana. `RlsPlan::branch_check_li` i `branch_using_li` za svaku radnju čuvaju zaseban predikat; `enforce_branch` i `visible_branch` provjeravaju samo grane koje su se stvarno izvršile, dok `enforce` zadržava konzervativan `AND` svih grana.

`FilterPlan::barrier` označava je li i nakon spajanja predikata strategije s korisničkim uvjetima i dalje potrebna barijera; čak i ako su svi predikati strategije leakproof, ta je zastavica istinita sve dok korisnički uvjeti nisu leakproof.

## Obavijesti u klasteru

`NotifyBuffer` privremeno pohranjuje `NOTIFY` unutar transakcije:

- maksimalna duljina opterećenja iznosi 8000 bajtova, a naziv kanala najviše 63 znaka;
- unutar iste transakcije uklanjaju se duplikati `(kanal, opterećenje)`;
- `SAVEPOINT` bilježi dubinu, `RELEASE` spaja obavijesti iz unutarnje razine s roditeljskom, a `ROLLBACK TO` odbacuje samo obavijesti iz unutarnje razine;
- `commit_buffer` zapisuje obavijest o preživljavanju u `MutationOverlay` iste transakcije samo kada pozivatelj izvrši `COMMIT`.

Ključevi za `SYS_NOTIFY_LOG` su:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Sva skeniranja i GC započinju s prefiksom `(org_id, database_id)` i nisu vidljivi između organizacija. Vremenske kante dijele se na temelju TSO-a u fizikalnim milisekundama po 60 sekundi; GC briše samo cijele kante i ne dira trenutnu kantu.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` pri izgradnji prima početni `now_tso` i od tog vremenskog žiga započinje pretplatu, ne reproducirajući raniju povijest. `poll` svaki put ponovno skenira od te vodene razine i uklanja duplikate prema trajno pohranjenim ključevima: ključevi su poredani po `start_ts`, ali transakcije su vidljive redoslijedom potvrde; ako bi se vodena razina određivala redoslijedom ključeva, kasnije potvrđene duge transakcije trajno bi se preskakale. Skup za uklanjanje duplikata upravo je cijena te ispravnosti; `advance_since_ts` pomiče vodenu razinu do granice sigurne potvrde za GC i čisti sve ključeve ispod nje, čime se veličina skupa održava ograničenom pri dugotrajnoj pretplati.

`poll` stavlja okvir `'A'` u red ciljne sesije, a zatim putem `CoreWakeGate` u `WakeMatrix` budi odgovarajuću radnu jezgru. Aktivna jezgra ne generira sistemske pozive; pravo buđenje događa se tek na granici spavanja. `drain_core_frame_li` predaje sve okvirice koje jedno jezgro treba poslati infrastrukturnoj jezgri, koja ih zatim šalje putem mreže; konačno, `SessionNotifyQueue` zadržava sama radna jezgra i poziva `ready_for_query` radi oslobađanja.

Okvirice svake sesije šalju se isključivo na granici `ReadyForQuery('I')`. Granice `T` ili `E` nastavljaju ih međupamtitati, pa obavijesti neće biti umetnute između više redaka `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Ograničenja upotrebe

- Jedan indeks i jedan skup pretplata na kanale pripadaju jednoj jezgri; pisaca ne dijele memoriju, a prijenos između jezgri obavlja se putem `hio_mesh`.
- Pozicije u dokumentu koriste `u16`, pa jedan dokument može prikazati 16383 pozicije tokena.
- Tokenizacija spaja isključivo ASCII velika i mala slova; tokenizator ne provodi stemiranje, a konfiguracija `english` samo filtrira stop-riječi.
- Operandi pozicijskih fraza moraju biti tokeni ili lanci fraza; kad booleanski podizraz sudjeluje u `<->`, nije moguće navesti pozicijski raspon.
- `NotifyHub` se pretplaćuje prema vodenoj razini na razini čvora, a uklanjanje duplikata prema ključevima jamči da kasnije potvrđene transakcije neće biti izgubljene; sam trajno pohranjeni log nije redoslijed potvrda.
- `drain_core_frame_li` točka je prijenosa između jezgri: okvirice napuštaju preslikavanje čvora i putem mreže dolaze do radne jezgre koja posjeduje tu sesiju.
- GC radi u cjelovitim vremenskim kantama, a trenutna kanta ne čisti se unaprijed.

## Testiranje

`engine/fts/tests/` obuhvaća:

- Presjek visokofrekventnih riječi između shardova i komprimirano spajanje. Test započinja dodjeljivanjem brojeva dokumenata prije granice sharda i provjerava automatsko spajanje, ručno brisanje inkrementa te dosljednost skupova pogodaka prije i nakon spajanja;
- Fraza `<->` i udaljenost `<N>`, grobne oznake i ponovna izgradnja;
- Kombinacije RLS-a u opuštenom i strogom načinu, zadan odbijanje, `42501` za `WITH CHECK`, provjere grana ON CONFLICT/`MERGE`, barijera `LEAKPROOF`, opseg obrasca A i ključ predmemorije plana;
- Uklanjanje duplikata obavijesti, povlačenje na `SAVEPOINT`, zapisivanje potvrda i povlačenja u log, izolacija organizacija i baza podataka, neprepoznavanje povijesti pri pokretanju, kasnije potvrđene transakcije, prijenos okvirica između jezgri, buđenje uspavanih jezgri te granice okvirica `ReadyForQuery('I')`.
