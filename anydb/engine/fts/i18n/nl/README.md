# anydb_fts

De drie secundaire capaciteiten van anydb: fulltextzoekopdrachten, beveiliging op rijniveau en clustergebeurtenismeldingen.

De drie subsystemen zijn onafhankelijk van elkaar en zijn allemaal ontworpen met single-core-eigendom: sessies, plan-caches en storage-handles worden niet gedeeld over threads; over kernen heen worden berichten alleen via `hio_mesh` doorgegeven.

## Fulltextzoekopdrachten

`TsVector` bewaart tokens, posities en gewichten in woordenboekvolgorde; `TsQuery` ondersteunt `&`, `|`, `!` en `<->` voor positionele zinsneden.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

De Engelse configuratie verwijdert stopwoorden, maar de positietelling gaat gewoon door, zodat de afstand tussen zinsneden die stopwoorden overspannen identiek is aan die van PostgreSQL. Tokenisatie voert alleen ASCII-lowercase-conversie uit; multibyte-tekens blijven behouden in hun oorspronkelijke bytes.

Het omgekeerde index plaatst niet een volledige posting list in één sleutel. Alle rijen delen het prefix `t{phys}_i{idx}{scope}`. `ShardedGin::with_prefix` maakt het voor niet-SQL-engines mogelijk om over te schakelen op een logisch prefix van `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48-shard`: gecomprimeerde shard; de waarde is `roaring::RoaringBitmap`, met maximaal `2^16` documentoffsets per shard.
- `\x02 || doc_id`: een compacte rij van document naar handle; `\x03 || type || handle`: een rij van handle naar documentnummer.
- `\x04 || token || \x01 || doc_id`: een online geschreven increment van `+1` / `-1`.
- `\x06 || doc_id`: de volledige `tsvector`, die alleen wordt gelezen bij zinsneden of bij nauwkeurige sorteercontroles.
- `\x07 || doc_id`: BM25-statistiekrij, die de documentlengte en de termfrequentie van elk token codeert, zodat voor sorteren de volledige vector niet opnieuw gelezen hoeft te worden.

Documentnummers worden toegewezen door de `GinDoc`-sequentie van `anydb_autoid`; herstarts, verwijderingen en compressie zorgen niet voor terugloop.

Boolean-evaluatie compileert de query eerst naar een postfix-programma en voert dit vervolgens iteratief uit, zonder voor elk knooppunt een boxed future aan te maken. `Not` scant de documentrijen met een gestreamd complement en materialiseert niet langer alle documenten; negatieve termen in `And` worden rechtstreeks afgetrokken van de resultaten van de voorgaande term. Voor het omkeren van zinsneden en gewogen termen is nog steeds een nauwkeurige controle op basis van positie of gewicht nodig. Daarom wordt de volledige kandidaatset behouden en via terugverwijzing naar de tabel verfijnd. De terugverwijzingscontrole leest vectors en handles pagina voor pagina volgens `SCAN_PAGE`; bij brede queries blijven niet alle vectors tegelijk in het geheugen.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

In productieomgevingen bindt `TiKvGinStore` de `GinStore` aan de huidige `SqlTxn`. Elke lees- of schrijfmethode controleert en past eerst de `TimeoutBudget` van de aanroeper toe; een verstreken budget levert vóór het verzenden van batchverzoeken `Error::Timeout` op. De rest van de `GinStore`-implementatie kan worden gebruikt voor inbedding en testen.

## Beveiliging op rijniveau

`RlsPolicy` komt overeen met één rij in `pg_policy`. `RlsPlanner::compile` compileert een `RlsRequest` naar `using`, `check`, een beveiligingsbarrière en een sleutel voor de plan-cache.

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

De combinatieregels zijn identiek aan die van PostgreSQL: `PERMISSIVE`-beleidsregels worden eerst met `OR` gecombineerd, `RESTRICTIVE`-beleidsregels met `AND`, en de twee groepen worden vervolgens met `AND` gecombineerd. Als er geen enkele toepasbare permissieve beleidsregel is, wordt standaard geweigerd. Een lege `role_li` in een beleidsregel duidt op `PUBLIC`.

`WITH CHECK` heeft invloed op `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` en `COPY FROM`. Als een update-instructie geen `WITH CHECK` bevat, wordt teruggevallen op `USING`. Een mislukte controle levert `Error::RlsViolation` op, met SQLSTATE `42501`; het foutrapport vermeldt de eerste beleidsregel die daadwerkelijk bijdroeg aan de `WITH CHECK`-expressie, niet een regel die alleen deelnam aan `USING` of uitsluitend voor `SELECT` werd gebruikt.

De `LEAKPROOF`-barrière splitst de beleidsvoorwaarde in twee delen:

- `barrier.pushdown` bevat alleen leakproof-expressies en kan veilig worden doorgevoerd naar de storage of index;
- `barrier.local` bevat de overige expressies en moet boven de barrière worden geëvalueerd.

Door de gebruiker opgegeven niet-leakproof-voorwaarden worden nooit vóór de beleidsvoorwaarde uitgevoerd; `1 / (secret - 10)` kan de door het beleid verborgen rijen niet zien. `AND` wordt per term opgesplitst; zolang één tak in `OR` niet-leakproof is, blijft de gehele `OR` lokaal.


De sleutel voor de plan-cache, `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }`, bevat de effectieve rol na analyse van de beveiligingscontext van de view, evenals het scope van patroon A dat in de voorwaarde is vastgelegd. Een `SECURITY DEFINER`-view matcht beleidsregels op basis van de eigenaarsrol en draagt expliciet de `bypass_rls`/`is_owner`-vlaggen van de eigenaar via `SecurityMode::definer`. Daardoor kan een aanroeper met `BYPASSRLS` of de status van tabel-eigenaar de rechten van deze functie niet verhogen; `SECURITY INVOKER` gebruikt de vlaggen van de aanroeper zelf.

`INSERT ... ON CONFLICT DO UPDATE` en `MERGE` kunnen binnen één instructie meerdere takken volgen. `RlsPlan::branch_check_li` en `branch_using_li` bewaren voor elke actie een afzonderlijke voorwaarde; `enforce_branch` en `visible_branch` controleren alleen de daadwerkelijk uitgevoerde tak, terwijl `enforce` de conservatieve `AND` van alle takken behoudt.

`FilterPlan::barrier` geeft aan of er na het samenvoegen van de beleidsvoorwaarde en de gebruikersvoorwaarde nog steeds een barrière nodig is. Zelfs als de beleidsregels volledig leakproof zijn, blijft dit vlaggetje waar zolang de gebruikersvoorwaarde niet leakproof is.

## Clustermeldingen

`NotifyBuffer` bewaart `NOTIFY`-berichten tijdelijk binnen een transactie:

- maximale payload van 8000 bytes, maximale kanaalnaam van 63 bytes;
- binnen dezelfde transactie wordt `(kanaal, payload)` gededupliceerd;
- `SAVEPOINT` legt de diepte vast; `RELEASE` voegt de meldingen van de binnenste laag samen met die van de bovenliggende laag, terwijl `ROLLBACK TO` alleen de binnenste laag verwijdert;
- `commit_buffer` schrijft de in-leven-melding pas in de `MutationOverlay` van dezelfde transactie wanneer de aanroeper `COMMIT` uitvoert.

De sleutel van `SYS_NOTIFY_LOG` is:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alle scans en GC gaan uit van het prefix `(org_id, database_id)` en zijn niet zichtbaar tussen organisaties. Tijdvakken worden per 60 seconden opgebouwd op basis van de fysieke milliseconden van TSO; GC verwijdert alleen volledige vakken en raakt het huidige vak niet aan.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` ontvangt bij constructie de start-`now_tso` en begint vanaf dat tijdstempel te abonneren zonder vroegere geschiedenis opnieuw af te spelen. `poll` scant bij elke aanroep opnieuw vanaf dat waterpeil en dedupliceert op basis van de persistente sleutel: sleutels zijn gesorteerd op `start_ts`, maar transacties zijn zichtbaar in vastleggingsvolgorde; als de sleutelvolgorde als waterpeil wordt gebruikt, worden langlopende transacties die later zijn vastgelegd permanent overgeslagen. De deduplicatieverzameling is de prijs voor deze correctheid; `advance_since_ts` brengt het waterpeil naar de GC-veilige vastleggingsgrens en verwijdert alle sleutels daaronder, zodat de verzameling bij langdurige abonnementen begrensd blijft.

`poll` plaatst frame `'A'` in de wachtrij van de doelsessie en wekt via de `CoreWakeGate` van `WakeMatrix` de bijbehorende Worker Core wakker; een draaiende core genereert geen systeemaanroepen, alleen de overgang van slaap naar actief wekt daadwerkelijk wakker. `drain_core_frame_li` geeft alle te verzenden frames van een core door aan de Infra Core, die ze via mesh verstuurt; de `SessionNotifyQueue` wordt uiteindelijk door de Worker Core zelf beheerd en vrijgegeven via `ready_for_query`.

Frames van elke sessie worden alleen uitgezonden op de `ReadyForQuery('I')`-grens. De `T`- of `E`-grens blijft in de cache, zodat kennisgevingen niet tussen regels van een meerregelige `DataRow` worden ingevoegd.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Gebruiksbeperkingen

- Eén index en één kanaal-abonnementverzameling worden door één core aangehouden; schrijvers delen geen geheugen, en overdracht tussen cores verloopt via `hio_mesh`.
- Documentposities gebruiken `u16`; een enkel document kan 16383 tokenposities representeren.
- Tokenisatie zet alleen ASCII-hoofd- en -kleine letters om; de tokenizer voert geen stemming uit, en de `english`-configuratie filtert alleen stopwoorden.
- Operanden van een positionele frase moeten tokens of een fraseketen zijn; wanneer een booleaanse subexpressie deelneemt aan `<->`, kan er geen positioneel bereik worden opgegeven.
- `NotifyHub` abonneert zich op basis van het waterpeil op Hub-niveau en garandeert via sleutel-deduplicatie dat laat vastgelegde transacties niet verloren gaan; het persistente logboek zelf is geen wachtrij in vastleggingsvolgorde.
- `drain_core_frame_li` is het overdrachtspunt tussen cores: frames verlaten de Hub-mapping en bereiken via mesh de Worker die de betreffende sessie aanhoudt.
- GC werkt per volledig tijdsvak; het huidige vak wordt niet vervroegd opgeruimd.

## Tests

`engine/fts/tests/` dekt:

- Doorsnede van veelvoorkomende woorden over shards heen en gecomprimeerde samenvoeging. De test start met het toewijzen van documentnummers vóór de shardgrens en verifieert automatische samenvoeging, handmatig wissen van incrementen en de consistentie van de treffersets vóór en na de samenvoeging;
- Frase `<->` en afstand `<N>`, tombstones en herbouw;
- RLS-losse/strenge combinaties, standaard weigering, `42501` bij `WITH CHECK`, validatie van ON CONFLICT/`MERGE`-takken, `LEAKPROOF`-barrières, het bereik van patroon A en de cache-sleutel van het plan;
- Deduplicatie van kennisgevingen, terugdraaien met `SAVEPOINT`, schrijven van logboekregels bij vastlegging/terugdraaien, isolatie van organisaties en databases, geen herhaling van startgeschiedenis, laat vastgelegde transacties, frameoverdracht tussen cores, het wakker maken van cores in slaaptoestand en de framegrens van `ReadyForQuery('I')`.
