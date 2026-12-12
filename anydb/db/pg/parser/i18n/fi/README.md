# anydb_parser

PostgreSQL 19 SQL-etuosa: yksikertaisen skannauksen DFA-sananalajiin, litteä `AstArena` ja rekursiivinen laskeva parsija.

Kattaa kyselyt, DML:n, DDL:n, käyttöoikeudet, transaktiot, diagnostiikkalauseet, moni-tenant-laajennukset ja loogisen replikoinnin komennot sekä tarjoaa laajennetut kokonaislukutyypit `i8`..`u128` ja parametrit `$n` ja `:name`.

Tunnisteet ja literaalit lainataan suoraan lähdekoodista, ja avainsanat luokitellaan käännösaikaisella `phf`-taulukolla. Lauseiden, lausekkeiden ja clausejen solmut sijaitsevat yhtenäisessä solmupoolissa ja osoitetaan tunnuksilla `StmtId`, `ExprAstId` ja `NodeList`; yksittäinen solmu ei tuota `Box`- tai sisäkkäistä `Vec`-rakennetta.

## Käyttö

Parsi kysely ja tarkista CTE:t sekä joukko-operaatiot:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsi rekursiivinen CTE
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Parsi DML ja tarkista konfliktinkäsittely sekä `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Usean rivin VALUES, ON CONFLICT ja RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Käytä `parse_expression`-funktiota, kun halutaan parsia vain lauseke:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Laajennetut tyypit ja nimetyt parametrit
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Lausekattavuus

Kyselyt ja datan käsittely:

- `SELECT`: `WITH [RECURSIVE]`, joukko-operaatiot, ryhmitysjoukot, ikkunat, `ORDER BY`/`LIMIT`/`FETCH`, rivilukot, `FROM`-funktiot, `WITH ORDINALITY` ja `ROWS FROM`.
- Vektorioperaattorit `<->`, `<=>`, `<#>` ja `<+>` pataan yleisten operaattorien prioriteettien mukaisesti, ja niitä voidaan käyttää kohdetaulukoissa, `WHERE`-osassa sekä `ORDER BY`-osassa.
- `INSERT`: usean rivin `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` sekä `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19:n `DO SELECT`-syntaksin tarkistukset: puuttuva `RETURNING`, puuttuva sovittelutavoite tai `RETURNING WITH`-aliasen ristiriita tuottavat kaikki parsinta-asteella virheen `42601`. Kun vain toista puolta muokataan, myös eksplisiittisen aliaksen ja toisen puolen oletusarvoisen `old`/`new`-nimen päällekkäisyys aiheuttaa virheen.
- `UPDATE`: `SET`-arvoitus, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, lähteen yhdistäminen, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/polku/`PROGRAM`, kyselylähde ja kaikki vaihtoehtomuodot.

DDL ja käyttöoikeudet:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` sekä `SET`/`SHOW`/`RESET`-komentojen `tenant`-istuntoparametrit.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sarakerajoitteet, taulurajoitteet, pää- ja vierasavaimet, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` -kohtien `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identiteettisarakkeet.
- `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, osittaiset indeksit ja hakumenetelmät, mukaan lukien `hnsw`/`ivfflat`-indeksien `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops`-operaattoriluokat.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sarakeluettelo ja `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: yhteysmerkkijono, julkaisuluettelo, `REFRESH`, `ENABLE`/`DISABLE` ja vaihtoehdot.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rivitason tietoturva: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Hallinta ja diagnostiikka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT`-vaihtoehdot, sekä `DO $$ ... $$`.
- Rakenteelliset työkalukomennot: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-lauseet, joita ei ole mallinnettu yksitellen (kuten `REINDEX`), säilytetään avainsanoineen ja laajuutensa mukana muodossa `Stmt::Generic`, kun sulkuparien tarkistus onnistuu; tuntemattomilla sanoilla tai numeroilla alkavat virheelliset lauseet aiheuttavat suoraan virheen.

walsender-tekstiprotokollan kopiointikomennot käsitellään erillisestä päätepisteestä ilman SQL-sanaleksikkoa; niihin kuuluvat `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ja `START_REPLICATION`.

## Käyttöliittymä

### Päätepisteet

- `parse`: käsittelee `;`-merkillä erotellut useat lauseet ja palauttaa `Parsed`-arvon (`AstArena` ja ylimmän tason `StmtId`-luettelo).
- `parse_with`: käsittelee useat lauseet `ParseOpt`-asetusten mukaisesti; rekursiosyvyyden ylärajaa voidaan pienentää.
- `parse_expression`: käsittelee yksittäisen ilmaisun ja palauttaa arena-alueen sekä `ExprAstId`-tunnisteen.
- `parse_expression_with`: käsittelee yksittäisen ilmaisun `ParseOpt`-asetusten mukaisesti.
- `parse_replication_cmd`: käsittelee yhden walsender-kopiointikomennon ja palauttaa `ReplicationCmd`-arvon.
- `Lexer`: tuottaa `Token`-arvoja yksi kerrallaan.
- `lookup`: hakee tietoja käännösajan avainsanataulukosta.

### Solmupooli

- `AstArena`: yksi solmupooli ja alisolmujen linkkipooli; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksikäsittelyt; `Span` tallentaa tavualueen.
- `NodeList`: yhtenäinen alisolmualue; `list_slice` ja `list_iter` eivät vaadi erillistä muistinvarausta.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Ilmaisut

- `Expr`: sarakkeenviittaukset, literaalit, parametrit, yksi-/kaksitermaiset operaatiot, `IS`-sarjan predikaatit, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tyypinmuunnos, indeksointi, kentän valinta, funktion kutsuminen, `CASE`, taulukot, rivirakenteet, alikyselyt, `EXISTS`, `COLLATE`, `AT TIME ZONE` ja `DEFAULT`.
- `TypeName`: rajoitettu nimi, tyypin modifikaattorit, taulukon ulottuvuudet ja käsitelty `SqlType`.

### Diagnostiikka

- `Error`: luokka, viesti, rivi, sarake ja tavusyrjäytymä; `sqlstate` palauttaa `42601`, `54001` tai `22025`, ja `to_pg_diag` sisältää virhesijainnin.
- Jos lomittumissyvyys ylittää `ParseOpt::max_depth`-arvon (oletusarvo 192; nolla palauttaa oletusarvon), palautetaan `stack depth limit exceeded`.

## Regressiotarkistuksen raja

Integraatiotestit lukevat kaikki Tier-1-testipaketit tiedostosta `tool/pg_manifest.json` ja käsittelevät kansion `pg/src/test/regress/sql` lauseet yksi kerrallaan.

Ainoastaan `expected`-merkinnällä virheelliseksi merkityt negatiiviset tapaukset sekä psql-muuttujoiden laajennukset (`:name`), `\p`- ja `\r`-kyselypuskurit ja muut palvelimelle lähetettäväksi ei tarkoitettujen testipohjien osat ohitetaan; kaikki muut Tier-1-lauseet käsitellään ilman virheitä.
