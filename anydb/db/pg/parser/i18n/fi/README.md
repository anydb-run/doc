# anydb_parser

PostgreSQL 19:n SQL-frontend: yhden läpäisyn DFA-leksiikkatulkitsin, tasainen `AstArena` ja rekursiivinen laskeva parsija.

Kattaa kyselyt, DML:n, DDL:n, käyttöoikeudet, transaktiot, diagnostiikkalauseet, usean organisaation laajennukset sekä loogisen replikoinnin komennot. Tuki laajennetuille kokonaisluku-tyypeille `i8`..`u128` sekä `$n` / `:name` -parametreille.

Tunnisteet ja literaalit lainataan suoraan lähteestä; avainsanat luokitellaan käännösaikaisella `phf`-taulukolla. Lause-, lauseke- ja lausekkeen osien solmut sijaitsevat yhtenäisessä solmupoolissa, johon viitataan `StmtId`-, `ExprAstId`- ja `NodeList`-tunnisteilla; yksittäinen solmu ei varaa `Box`ia tai sisäkkäisiä `Vec`-rakenteita.

## Käyttö

Parsi kysely ja tarkastele CTE:tä sekä joukko-operaatioita:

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

Parsi DML ja tarkastele ristiriitojen käsittelyä sekä `RETURNING`-osaa:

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

Käytä `parse_expression`-funktiota, kun haluat parsia vain lausekkeita:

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

## Lauseiden kattavuus

Kyselyt ja datan käsittely:

- `SELECT`: `WITH [RECURSIVE]`, joukko-operaatiot, ryhmitysjoukot, ikkunat, `ORDER BY`/`LIMIT`/`FETCH`, rivien lukitus, `FROM`-funktiot, `WITH ORDINALITY` sekä `ROWS FROM`.
- Vektorioperaattorit `<->`, `<=>`, `<#>`, `<+>` pataan yleisen operaattoriprioriteetin mukaisesti, ja niitä voi esiintyä kohdekentissä, `WHERE`-osassa sekä `ORDER BY`-osassa.
- `INSERT`: monirivin `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` -syntaksirajoitukset: puuttuva `RETURNING`, puuttuva sovittelukohde tai `RETURNING WITH` -aliaskonflikti palauttavat kaikki koodin `42601` parserin vaiheessa; kun vain toinen puoli on uudelleenkirjoitettu, eksplisiittinen alias, joka törmää toisen puolen oletusarvoon `old`/`new`, aiheuttaa myös virheen.
- `UPDATE`: `SET`-lisäys, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-lähde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/polku/`PROGRAM`, kyselyn lähde ja kaikki vaihtoehdot.

DDL ja oikeudet:

- `CREATE/ALTER/DROP ORG`, `USE ORG` sekä istunnon parametrit, kuten `org`, komennon `SET`/`SHOW`/`RESET` kautta.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sarakkeiden rajoitukset, taulun rajoitukset, pääavaimet ja vieraat avaimet, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` -lauseen `STORED`/`VIRTUAL` -muodot, `UNIQUE NULLS [NOT] DISTINCT` sekä tunnistesarakkeet.
- `INDEX` -lauseen `UNIQUE`, `CONCURRENTLY`, `INCLUDE` -avainsanat, osittaisindekset ja pääsymenetelmät, mukaan lukien `hnsw`/`ivfflat` -indekseille tarkoitetut `vector_l2_ops`, `vector_cosine_ops` ja `vector_ip_ops` -operaattoriluokat.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sarakkeluettelo ja `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: yhteysmerkkijono, julkaisuluettelo, `REFRESH`, `ENABLE`/`DISABLE` sekä vaihtoehdot.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rivitasoinen tietoturvallisuus: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Hallinta ja diagnostiikka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` -lauseen `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT` -vaihtoehdot sekä `DO $$ ... $$`.
- Käyttölausunnot: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-lauseet, joita ei ole mallinnettu erikseen (esim. `REINDEX`), säilyttävät avainsanansa ja laajuutensa `Stmt::Generic`-muodossa hakasulkeiden vastaavuustarkistuksen läpäisyn jälkeen; virheelliset lauseet, jotka alkavat tuntemattomalla sanalla tai numerolla, hylätään virheinä.

Walsender-tekstireplikaatioprotokolla jäsennetään erillisen sisääntulopisteen kautta, joka ohittaa SQL-lekserin ja kattaa komennot `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ja `START_REPLICATION`.

## Käyttöliittymät

### Sisääntulopisteet

- `parse`: Jäsentää useita puolipisteellä `;` eroteltuja lauseita ja palauttaa `Parsed`-rakenteen (`AstArena` sekä luettelo ylimmän tason `StmtId`-tunnisteista).
- `parse_with`: Jäsentää useita lauseita `ParseOpt`-asetusten mukaisesti; rekursiosyvyysrajaa voidaan laskea.
- `parse_expression`: Jäsentää yhden lausekkeen ja palauttaa areenan sekä `ExprAstId`-tunnisteen.
- `parse_expression_with`: Jäsentää yhden lausekkeen `ParseOpt`-asetusten mukaisesti.
- `parse_replication_cmd`: Jäsentää walsender-replikaatiokäskyn ja palauttaa `ReplicationCmd`-rakenteen.
- `Lexer`: Tuottaa `Token`-tunnisteita yksi kerrallaan.
- `lookup`: Tarkistaa käännösajan avainsanataulukkoa.

### Node pools

- `AstArena`: Yksi solmupooli ja alisolmojen linkkipooli; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksitunnisteet; `Span` kirjaa tavun alueen.
- `NodeList`: Jatkuva alisolmojen alue; `list_slice` ja `list_iter` eivät vaadi muistinvarauksia.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Lausekkeet

- `Expr`: Sarakereferenssit, kiertoluvut, parametrit, unaarit/binaarit operaatiot, `IS`-perheen predikaatit, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, castaukset, indeksit, kenttien valinta, funktiokutsut, `CASE`, taulukot, rivikonstruktorit, alaikilausekkeet, `EXISTS`, `COLLATE`, `AT TIME ZONE` ja `DEFAULT`.
- `TypeName`: Kvalifioitujen nimet, tyyppimodifikaattorit, taulukon ulottuvuudet ja tulkittu `SqlType`.

### Diagnostiikka

- `Error`: Luokka, viesti, rivi, sarake ja tavun poissyrjäys; `sqlstate` palauttaa `42601`, `54001` tai `22025`; `to_pg_diag` sisältää suoranaisen sijainnin.
- Jos sisennys syvyys ylittää `ParseOpt::max_depth` (oletus 192; nollan arpo palauttaa oletusarvon), palautetaan `stack depth limit exceeded`.

## Regressioraja

Integraatiotestit lataavat kaikki Tier-1-testipaketit tiedostosta `tool/pg_manifest.json` ja parsivat jokaisen lauseen hakemostossa `pg/src/test/regress/sql` yksitellen.

Ainoastaan `expected`-tiedostoissa virheiksi merkityt negatiiviset esimerkit ja fixture-fragmentit, jotka ei koskaan lähetetä palvelimelle—kuten psql-muuttujien laajennukset (`:name`) ja `\p`/`\r`-kyselypuskinkomennot—ohitetaan; kaikkien jäljelle jäävien Tier-1-lauseiden on parsittava ilman virheitä.
