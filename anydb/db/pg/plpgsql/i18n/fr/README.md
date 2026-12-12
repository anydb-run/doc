# anydb_plpgsql

Compilateur, interpréteur et moteur de sous-transactions exceptionnelles pour PL/pgSQL de PostgreSQL 19.

Il compile `CREATE FUNCTION`, `CREATE PROCEDURE` et les blocs anonymes `DO` en IR indexé, exécuté sur le réacteur `hio` correspondant ; les emplacements de variables sont numérotés à la compilation et lus directement par index sur `Vec<OwnedDatum>` à l'exécution, sans recherche par nom.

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

  // Un cache par cœur ; en cas de succès, l'IR déjà compilé est réutilisé directement.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// L'exécuteur réel relie prepare/execute aux transactions et au répertoire de TiKV.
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

- Paramètres et retours : `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalaires, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de contrôle : `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dynamique.
- Exceptions : l'entrée dans un bloc `EXCEPTION` empile un point de sauvegarde implicite ; après interception, seules les écritures et les verrous pessimistes nouveaux de ce bloc sont annulés, les variables locales sont conservées et la transaction reste utilisable (sans basculer en `25P02`), avec remplissage de `GET STACKED DIAGNOSTICS`.
- Contrôle transactionnel : seuls les `CALL procedure()` non atomiques au niveau supérieur autorisent `COMMIT`/`ROLLBACK` ; dans les transactions explicites, les fonctions ordinaires, les déclencheurs et les blocs `EXCEPTION`, le code `2D000` est renvoyé. Un curseur `FOR rec IN SELECT` traversant un `COMMIT` est matérialisé dès l'entrée dans la boucle.
- Analyse intégrée de `LANGUAGE sql` : `InlineEligibility` vérifie la mutabilité, la réévaluation, l'alignement `STRICT`, `SECURITY DEFINER`, les `SET` au niveau fonctionnel et les cycles d'appel récursif.

## Sémantique

- `DECLARE ... CONSTANT` doit comporter une valeur initiale ; toute affectation à une constante est rejetée à la compilation ; l'écriture de `NULL` dans une variable `NOT NULL` génère `22004`.
- `GET CURRENT DIAGNOSTICS` n'accepte que `ROW_COUNT` ; `GET STACKED DIAGNOSTICS` accepte les champs d'exception et renvoie `0Z002` en l'absence de gestionnaire actif.
- `AND` / `OR` effectuent un court-circuit selon la logique à trois valeurs de SQL ; ainsi, `false AND expr` n'évalue pas `expr`.
- À l'entrée dans un bloc, les emplacements déclarés dans ce bloc sont réinitialisés ; un bloc `DECLARE` à l'intérieur d'une boucle repart de variables vides à chaque itération.
- Le libellé `END` doit correspondre au libellé du bloc ou de la boucle, et les blocs imbriqués doivent se terminer par un point-virgule.
- Une fonction `RETURNS SETOF record` avec des paramètres `OUT` renvoie des lignes via `RETURN NEXT;` ; une fonction scalaire avec des paramètres `OUT` renvoie les lignes de sortie à la fin de l'exécution.

## Conception

`PlSqlHost` est un trait `!Send` sans surcoût, transmis par le point d'appel via une dispatch statique au sein d'un même cœur. L'interpréteur ne transmet à l'hôte que le texte SQL et les paramètres ; les appels de fonctions et les conversions de types dans les expressions passent également par l'hôte, ce qui élimine ici toute dépendance au répertoire et à l'E/S des types.

`LoweredRoutine` est l'entrée figée, issue de la réduction du produit de compilation vers `anydb_sql_vm` : elle conserve le nom de la routine et le bloc d'entrée de la machine virtuelle partagée ; `run` l'exécute sur le cœur d'appel selon la sémantique des expressions PostgreSQL. La représentation de compilation peut évoluer ultérieurement, le point d'appel ne dépendant que de cette signature.

La profondeur des points de sauvegarde de `EXCEPTION` est exposée via `PlSqlHost::savepoint_depth` ; lorsque cette profondeur est supérieure à zéro, `TableStore` reporte le `kv_flush` optimiste pour éviter que des clés déjà validées sur disque ne puissent être retirées localement.

Le cache des fonctions est indexé par OID ou par hachage du texte source ; une liste chaînée intrusive y maintient l'ordre LRU, rendant la recherche, la promotion et l'éviction toutes en `O(1)`.
