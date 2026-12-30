# anydb_fts

Les tres capacitats secundàries d'anydb: cerca de text complet, seguretat a nivell de fila i notificacions d'esdeveniments del clúster.

Els tres subsistemes són independents entre si i estan dissenyats segons el principi de propietat d'un únic nucli: les sessions, la memòria cau de plans i els descriptors d'emmagatzematge no es comparteixen entre fils; entre nuclis només es transmeten missatges mitjançant `hio_mesh`.

## Cerca de text complet

`TsVector` conserva els tokens ordenats segons l'ordre diccionari, així com les seves posicions i pesos; `TsQuery` admet `&`, `|`, `!` i frases de posició amb `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

La configuració en anglès descarta les paraules buides, però el recompte de posicions continua amb normalitat; per tant, la distància entre les paraules d'una frase que les travessa coincideix amb la de PostgreSQL. La segmentació només converteix a minúscules els caràcters ASCII; els caràcters de diversos bytes es conserven tal com són.

L'índex invertit no emmagatzema una llista de publicacions sencera dins d'una única clau. Totes les files comparteixen el prefix `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` permet que motors que no siguin SQL substitueixin aquest prefix per un prefix lògic de la forma `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || fragment u48`: fragment comprimit, amb un valor de tipus `roaring::RoaringBitmap`; cada fragment conté com a màxim `2^16` desplaçaments de documents.
- `\x02 || doc_id`: fila compacta que associa un document a un descriptor; `\x03 || tipus || descriptor`: associa un descriptor a un número de document.
- `\x04 || token || \x01 || doc_id`: increment de `+1` / `-1` escrit en línia.
- `\x06 || doc_id`: `tsvector` complet, que només es llegeix quan cal verificar frases o fer comprovacions precises per a la classificació.
- `\x07 || doc_id`: fila d'estadístiques BM25, que codifica la longitud del document i la freqüència de cada token, de manera que la classificació no necessita tornar a llegir el vector complet.

Els números de document són assignats per la seqüència `GinDoc` d'`anydb_autoid`; els reinicis, les eliminacions i la compressió no en fan retrocedir el comptador.

L'avaluació booleana primer compila la consulta en un programa en notació postfix i després l'executa iterativament, sense crear un future empaquetat per a cada node. `Not` escaneja les files de documents mitjançant un complement en flux, en lloc de materialitzar primer tots els documents; els termes negats d'`And` es resten directament dels resultats del terme anterior. La negació de frases i la negació ponderada encara requereixen comprovacions precises segons la posició o el pes; per tant, es manté el conjunt complet de candidats i es redueix mitjançant la verificació a partir de la taula. Aquesta verificació llegeix vectors i descriptors per pàgines segons `SCAN_PAGE`, de manera que les consultes àmplies no mantenen tots els vectors residents alhora.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

En entorns de producció, `TiKvGinStore` vincula `GinStore` al `SqlTxn` actual; cada mètode de lectura o escriptura comprova i aplica primer el `TimeoutBudget` del cridant, i si el pressupost s'ha exhaurit, retorna `Error::Timeout` abans d'emetre sol·licituds en lot. La resta de la implementació de `GinStore` es pot utilitzar per a integració i proves.

## Seguretat a nivell de fila

`RlsPolicy` correspon a una fila de `pg_policy`. `RlsPlanner::compile` compila una `RlsRequest` en `using`, `check`, una barrera de seguretat i una clau per a la memòria cau de plans.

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

La combinació de regles segueix la mateixa lògica que PostgreSQL: les polítiques `PERMISSIVE` s'avaluen primer mitjançant `OR`, les polítiques `RESTRICTIVE` mitjançant `AND`, i els dos grups es combinen amb `AND`. Si no hi ha cap política aplicable de tipus permissiu, l'accés queda denegat per defecte. Un `role_li` buit en una política indica `PUBLIC`.

`WITH CHECK` afecta `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` i `COPY FROM`. Si una instrucció d'actualització no inclou `WITH CHECK`, es torna a `USING`. Una comprovació fallida retorna `Error::RlsViolation`, amb SQLSTATE `42501`; l'informe d'error assenyala la primera política que realment va aportar una expressió `WITH CHECK`, i no pas les polítiques que només van participar en `USING` o que només es van utilitzar per a `SELECT`.

La barrera `LEAKPROOF` divideix les condicions de la política en dues parts:

- `barrier.pushdown` només conté expressions leakproof, de manera que es poden desplaçar de manera segura cap a l'emmagatzematge o l'índex;
- `barrier.local` conté la resta d'expressions i s'ha d'avaluar obligatòriament per damunt de la barrera.

Les condicions no leakproof proporcionades per l'usuari mai no s'executen abans que les condicions de la política; en `1 / (secret - 10)` no es poden veure les files ocultes per la política. Els termes d'una expressió `AND` es divideixen individualment; si alguna de les branques d'`OR` no és leakproof, tot l'`OR` es manté a l'àmbit local.


La clau de la memòria cau de plans `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inclou el rol vàlid després de resoldre el context de seguretat de la vista, així com l'àmbit del mode A incorporat de manera fixa a les condicions. Les vistes `SECURITY DEFINER` relacionen les polítiques amb el rol propietari i transmeten explícitament, mitjançant `SecurityMode::definer`, els indicadors `bypass_rls`/`is_owner` del propietari; per tant, ni els cridants amb `BYPASSRLS` ni els que tenen la identitat del propietari de la taula poden elevar els privilegis d'aquesta funció. Les vistes `SECURITY INVOKER` utilitzen els indicadors del propi cridant.

Una única instrucció `INSERT ... ON CONFLICT DO UPDATE` o `MERGE` pot seguir diverses branques. `RlsPlan::branch_check_li` i `branch_using_li` conserven condicions independents per a cada acció; `enforce_branch` i `visible_branch` només comproven les branques efectivament executades, mentre que `enforce` conserva el `AND` conservador de totes les branques.

`FilterPlan::barrier` indica si, després de fusionar les condicions de la política amb les de l'usuari, encara cal una barrera; encara que totes les condicions de la política siguin leakproof, aquest indicador continua sent veritable si alguna condició de l'usuari no ho és.

## Notificacions del clúster

`NotifyBuffer` emmagatzema temporalment els `NOTIFY` dins d'una transacció:

- Límit de 8000 bytes per a la càrrega útil i de 63 bytes per al nom del canal;
- Desduplicació de `(canal, càrrega útil)` dins de la mateixa transacció;
- `SAVEPOINT` registra la profunditat; `RELEASE` fusiona les notificacions de les capes internes amb les del pare, mentre que `ROLLBACK TO` només descarta les internes;
- Només quan el cridant executa `COMMIT`, `commit_buffer` escriu l'avís de supervivència al `MutationOverlay` de la mateixa transacció.

La clau de `SYS_NOTIFY_LOG` és:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tots els escanejos i el GC comencen pel prefix `(org_id, database_id)` i no són visibles entre organitzacions. Els intervals temporals es divideixen en trams de 60 segons segons els mil·lisegons físics del TSO; el GC només elimina trams complets i no toca el tram actual.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` rep `now_tso` durant la construcció i comença a subscriure's a partir d'aquesta marca de temps, sense reproduir dades històriques anteriors. Cada `poll` torna a escanejar des d'aquest nivell i elimina duplicats segons la clau de persistència: les claus s'ordenen per `start_ts`, però les transaccions es fan visibles segons l'ordre de commit; si s'utilitzés l'ordre de les claus per establir el nivell, les transaccions llargues enviades tard s'ometrien permanentment. El conjunt d'eliminació de duplicats és el preu d'aquesta correcció; `advance_since_ts` avança el nivell fins al límit de commit segur per al GC i neteja totes les claus per sota d'aquest límit, de manera que la mida del conjunt es manté limitada en subscripcions prolongades.

`poll` insereix el fotograma `'A'` a la cua de la sessió de destinació i, a través del `CoreWakeGate` de `WakeMatrix`, desperta el Worker Core corresponent; els nuclis en execució no generen trucades al sistema, i només el pas a l'estat d'espera produeix realment un desvetllament. `drain_core_frame_li` lliura tots els fotogrames pendents d'un nucli a l'Infra Core, que els envia mitjançant mesh; finalment, `SessionNotifyQueue` queda en mans del mateix Worker Core, que l'allibera mitjançant `ready_for_query`.

Els fotogrames de cada sessió només s'envien al límit de `ReadyForQuery('I')`. Als límits `T` o `E` continuen emmagatzemats en memòria cau, de manera que els avisos no s'intercalen entre diverses línies de `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Restriccions d'ús

- Un índex i un conjunt de subscripcions de canals són propietat d'un únic nucli; els escriptors no comparteixen memòria i es comuniquen entre nuclis mitjançant `hio_mesh`.
- La posició dins del document s'expressa amb `u16`, de manera que un sol document pot representar 16383 posicions de tokens.
- L'estemmatització només normalitza les majúscules i minúscules ASCII; el tokenitzador no fa stemming, i la configuració `english` només filtra les paraules buides.
- Els operands d'una frase de posició han de ser tokens o cadenes de frases; quan una subexpressió booleana participa en `<->`, no es pot proporcionar un interval de posicions.
- `NotifyHub` se subscriu segons el nivell de tot el Hub i garanteix que no es perdin transaccions enviades tard mitjançant l'eliminació de duplicats per clau; el registre persistent en si mateix no és una cua d'ordre de commit.
- `drain_core_frame_li` és el punt de lliurament entre nuclis: els fotogrames abandonen el mapatge del Hub i arriben, a través de mesh, al Worker que gestiona la sessió.
- El GC opera per trams temporals complets i no neteja anticipadament el tram actual.

## Proves

`engine/fts/tests/` cobreix:

- Intersecció de paraules d'alta freqüència entre fragments i fusió comprimida. Les proves comencen a assignar números de document abans de la frontera entre fragments i verifiquen la fusió automàtica, el buidatge manual incremental i la coherència del conjunt de coincidències abans i després de la fusió;
- Frases `<->`, distàncies `<N>`, tombes i reconstrucció;
- Combinacions laxes/estrictes de RLS, denegació per defecte, `42501` de `WITH CHECK`, validació de les branques ON CONFLICT/`MERGE`, barreres `LEAKPROOF`, àmbit del patró A i claus d'emmagatzematge en memòria cau dels plans;
- Eliminació de duplicats d'avisos, retrocés amb `SAVEPOINT`, registre d'escriptura en commit/rollback, aïllament d'organitzacions i bases de dades, no reproducció de l'històric d'inici, transaccions enviades tard, lliurament de fotogrames entre nuclis, desvetllament de nuclis en espera i límits de fotogrames de `ReadyForQuery('I')`.
