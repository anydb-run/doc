# anydb_parser

PostgreSQL 19 SQL-edun: yksivaiheinen DFA-leksikko, tasainen `AstArena` ja rekursiivinen alamäki-jäsentäjä.

Kattaa kyselyt, DML:n, DDL:n, oikeudet, transaktiot, diagnostikkalauseet, monijärjestölaajennukset ja loogiset replikaatiokomennot; tukee laajennettuja kokonaislukupyykkiä `i8`–`u128` sekä `$n` / `:name`-parametreja.

Identifikaattorit ja literaalit lainataan suoraan lähteen koodista; avainsanat luokitellaan käännösaikataululla `phf`. Lause-, lauseke- ja lauseosan knotit asuvat yhtäittäisessä knotiallassa, osoituksena `StmtId`, `ExprAstId` ja `NodeList`; yksittäinen knoti ei varaa `Box`ia tai sisäkkäisiä `Vec`-rakenteita.

## Käyttö

Jäsennä kysely ja tarkista CTE:t ja joukko-operaatiot:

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

Jäsennä DML ja tarkista konfliktinkäsittely ja `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Monirivinen VALUES, ON CONFLICT ja RETURNING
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

Kun jäsennetään vain lauseke, käytä `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Laajennetyypit ja nimetyt parametrit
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

- `SELECT`: `WITH [RECURSIVE]`, joukko-operaatiot, ryhmäytysjoukot, ikkunat, `ORDER BY`/`LIMIT`/`FETCH`, rivilukot, `FROM`-funktiot, `WITH ORDINALITY` ja `ROWS FROM`.
- Vektorikomentot `<->`, `<=>`, `<#>` ja `<+>` jäsennetään yleisellä komentoprioriteetilla; niitä voi esiintyä kohderivissä, `WHERE`- ja `ORDER BY`-osissa.
- `INSERT`: monirivin `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19:n `DO SELECT`-syntaksiovetus: puuttuva `RETURNING`, puuttuva ratkaistu kohde tai `RETURNING WITH`-aliaskonflikti palauttavat jäsennysvaiheessa virhekoodin `42601`; kun vain toinen puoli on kirjoitettu uudelleen, eksplisiittinen alias, joka on ristiriidassa toisen puolen oletusarvojen `old`/`new` kanssa, aiheuttaa myös virheen.
- `UPDATE`: `SET`-lisäys, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-lähde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/polku/`PROGRAM`, kyselytietolähde sekä kaikki vaihtoehdot.

DDL ja oikeudet:

- `CREATE/ALTER/DROP ORG`, `USE ORG` sekä istuntoparametrit, jotka asetetaan `SET`/`SHOW`/`RESET`-komennoilla (kuten `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sarakehdot, taulukkokohd, ensisijaiset avaimet / vierasavaimet, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` yhdessä `STORED`/`VIRTUAL`-valinnon kanssa, `UNIQUE NULLS [NOT] DISTINCT` sekä tunnistesarakkeet.
- `INDEX` yhdessä `UNIQUE`, `CONCURRENTLY` ja `INCLUDE`-valinnon kanssa, osaindekseet sekä pääsymentot (mukaan lukien `hnsw`/`ivfflat` `vector_l2_ops`-, `vector_cosine_ops`- ja `vector_ip_ops`-operaattoriluokat).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sarakkelista ja `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: yhteysmerkkijono, julkaisulista, `REFRESH`, `ENABLE`/`DISABLE` sekä vaihtoehdot.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rivitasoinen tietoturvallisuus: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Hallinta ja diagnostiikka:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` yhdessä `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT`-valinnon kanssa, sekä `DO $$ ... $$`.
- Utility-lauseet: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-lauseet, joita ei ole mallinnettu erikseen (esim. `REINDEX`), tallennetaan `Stmt::Generic`-muotoon niiden avainsanan ja alueen perusteella, kun sulkujen vastinpäritys on todennettu; virheelliset lauseet, jotka alkavat tuntemattomalla sanalla tai numerolla, hylätään virheenä.

walsenderin tekstireplikaatioprotokolla jäsennetään omistavan sisäänpääsypisteen kautta, joka ohittaa SQL-leksikon ja kattaa komennot `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ja `START_REPLICATION`.

## Käyttöliittymät

### Sisäänpääsypisteet

- `parse`: jäsennää useat `;`-merkin erottamat lauseet ja palauttaa yhden `Parsed`-arvon (joka sisältää `AstArena`:n ja ylätasolla olevan `StmtId`-listan).
- `parse_with`: jäsennää useita lauseita `ParseOpt`-asetusten perusteella; rekursiivisen syvyyden rajaa voidaan pienentää.
- `parse_expression`: jäsennää yhden lausekkeen ja palauttaa areenan sekä yhden `ExprAstId`:n.
- `parse_expression_with`: jäsennää yhden lausekkeen `ParseOpt`-asetusten perusteella.
- `parse_replication_cmd`: jäsennää walsenderin replikaatiokomennot ja palauttaa yhden `ReplicationCmd`-arvon.
- `Lexer`: tuottaa `Token`-merkit yksi kerrallaan.
- `lookup`: Tarkistaa käännösajan avainsanataulukkoa.

### Node pools

- `AstArena`: yhtäittäinen knotiallas ja aliknotien linkkiallas; tarjoaa `push`, `push_expr`, `push_stmt` ja `push_list`-menetelmät.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksikahvat; `Span` tallentaa tavuvälin.
- `NodeList`: yhtäittäinen aliknotien väli; `list_slice` ja `list_iter` eivät vaadi muistinvarausta.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Lausekkeet

- `Expr`: sarakkeenviittaukset, literaalit, parametrit, yksi- ja kaksijakoiset operaatiot, `IS`-perheen predikaatit, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tyyppimuunnokset, alaindeksit, kentänvalinnat, funktiokutsut, `CASE`, taulukot, rivikonstruktori, alikyselyt, `EXISTS`, `COLLATE`, `AT TIME ZONE` ja `DEFAULT`.
- `TypeName`: kvalifioitu nimi, tyyppimuokkaajat, taulukon ulottuvuus sekä luodun `SqlType`.

### Diagnostiikka

- `Error`: luokka, viesti, rivinumero, sarakenumero ja tavun siirto; `sqlstate` palauttaa arvon `42601`, `54001` tai `22025`; `to_pg_diag` sisältää sijaintitiedot.
- Jos satautumissyvyys ylittää `ParseOpt::max_depth`-rajan (oletusarvo 192; nolla palauttaa oletusarvon), palautetaan virhe `stack depth limit exceeded`.

## Regressioraja

Integrointitestit lataavat kaikki ensimmäisen tason testipaketit tiedostosta `tool/pg_manifest.json` ja parsivat jokaisen lauseen `pg/src/test/regress/sql`-hakemosta.

Ohitetaan vain ne negatiiviset esimerkit, jotka on merkitty `expected`-tiedostossa virheiksi, sekä ne fixture-palat, joita ei koskaan lähetetä palvelimelle (kuten psql-muuttujien laajennukset (`:name`) ja `\p`-/`\r`-kyselypuskurikomennot); kaikkien muiden ensimmäisen tason lauseiden on parsittava onnistuneesti ilman yhtäkään epäonnistumista.
