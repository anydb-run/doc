# anydb_sysview

PostgreSQL 19-ის ვირტუალური სისტემური კატალოგი: რეალურ დროში სინთეზირებს `pg_catalog` და `information_schema`-ს, დისკზე არ იწერს, არ კოპირებს, სინქრონიზაციას არ ელოდება.

ის ხსნის სისტემური ცხრილების გაფართოების პრობლემას მრავალ ორგანიზაციულ სცენარში: მილიონი ცხრილი არ წარმოქმნის მილიონ ფიზიკურ კატალოგის სტრიქონს, ხოლო კლიენტისთვის ხილული ობიექტები ყოველთვის მიმდინარე კატალოგს შეესაბამება.

## სკანირება

`VirtualSysTableScan` ბლოკების მიხედვით ხიმივად იგზავნის სტრიქონებს. მონათლვისას მეხსიერება მუდმივია; წინაპირობა `oid = X`, `attrelid = X` ან `(relnamespace, relname)` ერთ `SYS_META_OID` წერტილოვან ძიებად გადაიყვანება, მთლიან ნაქვარდს არ გადის.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth`-ის `RoleScope` განსაზღვრავს ფიზიკურად ხილულ სფეროს: ბაზის დონის როლები წივს მხოლოდ მიმდინარე ბაზას, ორგანიზაციის ადმინისტრატორი — მთელ ორგანიზაციას, კლასტერის სუპერმომხმარებელი — ორგანიზაციებს შორის. ორგანიზაციებს შორის იზოლაცია SQL-ის `WHERE`-ზე არ ეყრდნობა.

სტატიკური ლექსიკონები კომპილაციის დროს იქმნება: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` და სხვები; ძიებები ჰიპ მეხსიერებას არ ანიჭებენ.

## კატალოგის გაფართოება

- ძირითადი კატალოგი მოიცავს PG 17/18/19 სვეტების ევოლუციას: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ცხრილის წრებულ უსაფრთხოების გარდამაბ), `pg_attribute.attgenerated`, ასვე იმპლიციური `tableoid`, `xmin`.
- სეკვენციების, შეზღუდვების, ნაგულისხმევი მნიშვნელობების, სტრატეგიებისა და ტრიგერების OID ერთი და იგივე სნაპშოტის დონის განაწილების ცხრილიდან ფიქსირებული წესით იქმნება: FNV-1a ნაშთი და ლინიური სწრაფვა; ჯერ ინახება შენახული OID, მრავალი ობიექტი არასოდეს იღებს იმავე ნომერს.
- `pg_roles`, `pg_user`, `pg_authid` და `pg_db_role_setting` შედგება ორგანიზაციის როლების კატალოგიდან: კავშირის ზედა ზღვარი, მოქმედების ვადა და ნებართვის ნიშნები იღება როლის მეტამონაცემებიდან, მონაცემთა ბაზისა და როლის ტაიმ-აუტის ზედა ზღვრები ცალ-ცალკე პროექციდება პარამეტრების სტრიქონებად; როდესაც წყარო არ უზრუნველყოფს როლის მეტამონაცემებს, სათადარიგოდ გამოიყენება სესიის საკუთარი როლი.
- `pg_database.datconnlimit` ასახავს მონაცემთა ბაზის კავშირების ზღვარს; `0` (მემკვიდრეობითი/ზღვრის გარეშე) `-1`-ად იქცევა.
- მონიტორინგის ხედები მოიცავს pgAdmin 4-ის ინსტრუმენტულ პანელსა და ობიექტის ხეს: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` და სხვ. `rolbypassrls` ასახავს როლის რეალურ `BYPASSRLS` ატრიბუტს; superuser-ის შემთხვევაში true-ად იქცევა.
- სრული `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` და სხვ.
- `pg_trigger` გარე გადამსგავსებლებგან შიგნითა ტრიგერების სტრიქონებს ქმნის; `pg_policy`/`pg_policies` პოლიტიკის ბრძანებებს, ტოლერანტულ ან შეზღუდვით რეჟიმსა და როლების სიას იპროექციებს; `pg_policies.schemaname` ცხრილის მფარველი სქემიდან იგნება; `information_schema.triggers` და `information_schema.sequences` ცხრილისა და სეკვენციების კატალოგებიდან რეალურ დროში სინთეზდება.

## საფასო ხედები

`pg_stat_org_usage` (9001)-დან `pg_billing_current` (9005)-მდე არის მხოლოდ წაკითხვის ვირტუალური ხედები, რომლებიც თითო ორგანიზაციაში ნულოვან საცავს იკავებს.

`storage_byte_sec` იყენებს `u128`-ს და გადატანის დაყოვნებას: უქმე ბაზებში ცარიელი კონტეინერები არ იწერება, წაკითხვისას მიმდინარე ლოგიკური ზომა მრავლდება გასულ წამებზე. `pg_stat_org_usage` ერთი და იგივე ორგანიზაციის ყველა ხილულ ბაზას ერთ სტრიქონად აერთიანებს; `pg_billing_current`-ის `storage_gb_month` და `storage_gib_month` ასევე გამოითვლება გადატანილი ბაიტ-წამების საფუძველზე.

## სისტემური ფუნქციები

`SysFuncEval` აფასებს `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ნებართვებისა და აღწერის ფუნქციებს და სხვ. ტრიგერების, წესებისა და პარტიციების აღმწერები `MetaSource`-ის არააუცილებელი მეთოდებით OID-ის მიხედვით მოიძებნება; ინდექსებისა და შეზღუდვების ძიება მოიცავს სესიის ხილულ სფეროს (ორგანიზაციის ადმინისტრატორებსა და კლასტერის სუპერმომხმარებლებს ბაზებს შორის წვდომა აქვთ), ხოლო დაკარგვის შემთხვევაში დაბრუნდება შეცდომა „არ მოიძებნა“. `pg_get_viewdef` ასევე იღებს ხედის OID-ს; `pg_database_size` მოძებნის მიმდინარე ხილულ ბაზაში და ინდექსების ბაიტებსაც ითვლის. `set_config`-ით შესული ცვლილებები იმავე სესიაში ხილულია.
