# anydb_plpgsql

Compilateur, interpréteur et moteur de sous-transactions exceptionnelles de PL/pgSQL pour PostgreSQL 19.

Il compile les instructions `CREATE FUNCTION`, `CREATE PROCEDURE` ainsi que les blocs `DO` anonymes en une représentation intermédiaire (IR) indexée, exécutée sur le réacteur `hio` associé ; les emplacements des variables sont numérotés à la compilation et lus directement par index à l'exécution via `Vec<OwnedDatum>`, sans recherche par nom.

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

  // Un cache par cœur ; en cas de correspondance, l'IR déjà compilée est directement réutilisée.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'exécuteur réel connecte prepare/execute aux transactions et au catalogue de TiKV.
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

## Fonctionnalités

- Paramètres et valeurs de retour : `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalaires, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de contrôle : `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dynamique.
- Gestion des exceptions : l'entrée dans un bloc comportant `EXCEPTION` pousse un point de sauvegarde implicite ; après interception, seules les écritures exécutées et les verrous pessimistes nouvellement acquis au sein de ce bloc sont annulés, les variables locales sont conservées et la transaction reste utilisable (sans passer à l'état `25P02`), avec remplissage de `GET STACKED DIAGNOSTICS`.
- Contrôle des transactions : seuls les appels `CALL procedure()` non atomiques de haut niveau autorisent `COMMIT`/`ROLLBACK` ; les transactions explicites, les fonctions ordinaires, les déclencheurs et les blocs `EXCEPTION` renvoient tous `2D000`. Les curseurs `FOR rec IN SELECT` traversant un `COMMIT` sont matérialisés au début de chaque itération.
- Analyse intégrée de `LANGUAGE sql` : `InlineEligibility` vérifie la mutabilité, la réévaluation, la conformité `STRICT`, `SECURITY DEFINER`, les `SET` au niveau de la fonction ainsi que les cycles d'appel récursif.

## Sémantique

- `DECLARE ... CONSTANT` doit avoir une valeur initiale ; toute affectation à une constante est rejetée à la compilation ; l'écriture de `NULL` dans une variable `NOT NULL` déclenche `22004`.
- `GET CURRENT DIAGNOSTICS` n'accepte que `ROW_COUNT` ; `GET STACKED DIAGNOSTICS` accepte les champs d'exception et lève `0Z002` lorsqu'aucun gestionnaire actif n'existe.
- `AND` / `OR` effectuent une évaluation paresseuse conformément à la logique ternaire de SQL ; ainsi, `false AND expr` n'évalue pas `expr`.
- Les emplacements des variables déclarées dans un bloc sont réinitialisés à son entrée ; dans un bloc `DECLARE` situé à l'intérieur d'une boucle, les variables sont vides au début de chaque itération.
- Le libellé `END` doit correspondre à celui du bloc ou de la boucle dans lequel il se trouve ; les blocs imbriqués doivent se terminer par un point-virgule.
- Une fonction `RETURNS SETOF record` avec des paramètres `OUT` renvoie des lignes via `RETURN NEXT;` ; une fonction scalaire avec des paramètres `OUT` renvoie les lignes de sortie lorsque l'exécution atteint la fin.

## Conception

`PlSqlHost` est un trait `!Send` sans surcoût ; l'appelant le transmet via une dispatch statique au sein d'un même cœur. L'interpréteur ne transmet à l'hôte que le texte SQL et les paramètres ; les appels de fonctions et les conversions de types dans les expressions sont également effectués par l'hôte, de sorte que cette couche ne dépend ni du catalogue ni de l'E/S de types.

`LoweredRoutine` est un point d'entrée figé obtenu après réduction de la sortie de compilation vers `anydb_sql_vm` : il stocke le nom de la routine et le bloc d'entrée de la machine virtuelle partagée ; `run` s'exécute sur le cœur d'appel avec la sémantique des expressions PostgreSQL. La représentation compilée peut continuer d'évoluer, tandis que l'appelant ne dépend que de cette signature unique.

La profondeur des points de sauvegarde de `EXCEPTION` est exposée via `PlSqlHost::savepoint_depth` ; lorsque cette profondeur est supérieure à zéro, `TableStore` retarde le `kv_flush` optimiste afin d'éviter que des clés déjà persistées ne deviennent impossibles à annuler localement.

Le cache des fonctions est indexé par OID ou par hachage du texte source, et maintient une liste LRU au moyen d'une liste chaînée intrusive ; la recherche, la promotion et l'éviction s'exécutent toutes en `O(1)`.
