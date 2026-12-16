# anydb_plpgsql

Compilateur, interpréteur et moteur de sous-transactions d'exceptions de PL/pgSQL pour PostgreSQL 19.

Il compile les blocs `CREATE FUNCTION`, `CREATE PROCEDURE` et `DO` anonymes en IR indexée, qui s'exécute sur le réacteur `hio` propriétaire ; les emplacements de variables sont numérotés à la compilation et lus directement par index via `Vec<OwnedDatum>` à l'exécution, sans recherche par nom.

## Utilisation

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Un cache par cœur ; en cas d'intersection, l'IR compilée est réutilisée directement.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Le véritable exécuteur connecte prepare/execute aux transactions TiKV et au catalogue.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Capacités

- Paramètres et retours : `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalaires, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de contrôle : `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dynamique.
- Exceptions : l'entrée dans un bloc avec `EXCEPTION` pousse un savepoint implicite ; après une capture, seuls les écritures et les nouveaux verrous pessimistes effectués dans ce bloc sont annulés, les variables locales sont préservées, la transaction reste utilisable (sans entrer dans `25P02`), et `GET STACKED DIAGNOSTICS` est renseignée.
- Contrôle des transactions : seul un `CALL procedure()` non atomique de niveau supérieur autorise `COMMIT`/`ROLLBACK` ; les transactions explicites, les fonctions ordinaires, les déclencheurs et les blocs `EXCEPTION` renvoient `2D000`. Un curseur `FOR rec IN SELECT` qui englobe un `COMMIT` est matérialisé au début de la boucle.
- Analyse en ligne de `LANGUAGE sql` : `InlineEligibility` vérifie la volatilité, l'évaluation répétée, l'alignement `STRICT`, `SECURITY DEFINER`, le `SET` de niveau fonction et les cycles d'appels récursifs.

## Sémantique

- `DECLARE ... CONSTANT` doit avoir une valeur initiale ; l'affectation à une constante est rejetée à la compilation ; l'écriture de `NULL` dans une variable `NOT NULL` déclenche `22004`.
- `GET CURRENT DIAGNOSTICS` n'accepte que `ROW_COUNT` ; `GET STACKED DIAGNOSTICS` accepte les champs d'exception et déclenche `0Z002` lorsqu'aucun gestionnaire actif n'existe.
- `AND` / `OR` court-circuitent selon la logique ternaire SQL, de sorte que `false AND expr` n'évalue pas `expr`.
- L'entrée dans un bloc réinitialise les emplacements qu'il a déclarés ; un bloc `DECLARE` à l'intérieur d'une boucle démarre avec des variables vides à chaque itération.
- Un libellé `END` doit correspondre au libellé de son bloc ou de sa boucle ; les blocs imbriqués doivent se terminer par un point-virgule.
- Une fonction `RETURNS SETOF record` avec des paramètres `OUT` renvoie des lignes via `RETURN NEXT;` ; une fonction scalaire avec des paramètres `OUT` renvoie la ligne de sortie lorsque l'exécution atteint la fin.

## Conception

`PlSqlHost` est un trait `!Send` sans surcharge ; les appelants le transmettent par dépouillement statique au sein d'un cœur unique. L'interpréteur ne transmet au hôte que le texte SQL et les paramètres, et les appels de fonctions ainsi que les conversions de types dans les expressions passent également par le hôte, de sorte que cette couche ne dépend ni des catalogues ni des E/S de types.

`LoweredRoutine` est le point d'entrée figé après abaissement de la sortie compilée vers `anydb_sql_vm` : il stocke le nom de la routine et le bloc d'entrée de la machine virtuelle partagée, et `run` s'exécute sur le cœur appelant avec la sémantique des expressions PostgreSQL. La représentation de compilation peut continuer à évoluer, tandis que les appelants ne dépendent que de cette seule signature.

La profondeur de point de sauvegarde pour `EXCEPTION` est exposée via `PlSqlHost::savepoint_depth` ; lorsque la profondeur est supérieure à zéro, `TableStore` diffère le `kv_flush` optimiste afin d'éviter de rendre les clés déjà persistées impossibles à extraire localement.

Le cache de fonctions est indexé par OID ou par hachage du texte source et maintient une liste LRU via une liste chaînée intrusive ; les recherches, les promotions et les évictions sont toutes en `O(1)`.
