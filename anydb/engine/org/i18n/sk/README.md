# Adresár organizácie AnyDB

Organizácie sú zdieľané naprieč engine. Systémový adresár mapuje spoľahlivé zdroje a čísla väzby v rámci zdroja na čísla organizácie. Rôzne zdroje môžu používať rovnaké čísla väzby. Obchodné systémy si zachovávajú vlastných členov, projekty a platobné vzťahy.

## Stav organizácie

`TiKvOrgStore::set_org_suspended` aktualizuje iba hlavný záznam organizácie. Prihlasovanie, prístup k spojeniam, viazanie používateľov a otváranie databázy opätovne využívajú `OrgMeta::check_engine` – najprv sa skontroluje dostupnosť organizácie, potom oprávnenia engine. Obnovenie organizácie si zachováva samostatne zakázané engine a prihlásenia. Opätovné vytvorenie organizácie stav nezruší.

Zastavenie organizácie zapíše iba jeden záznam; opätovné nastavenie sa nezapíše. Po prijatí udalosti zastavenia pracovný uzol podľa čísla organizácie a časového pečiatky prvého prístupu ukončí staré spojenia. Prebudeneé spánkované spojenia používajú tú istú časovú pečiatku. Zastavenie a obnovenie sa aj v rámci tej istej dávky oznámení spracúvajú samostatne; oneskorené oznámenie o zastavení by nemalo ukončiť spojenia, ktoré sa po obnovení preautentizovali. Bežné dotazy netreba preto spätne overovať v adresári organizácií.

Keď administratívny príkaz vráti, stav organizácie je už odoslaný. Ukončenie spojení medzi uzlami stále závisí od doručenia oznámenia. Nezávisle nasadené účty na čítanie politik a meraní používania je treba zrušiť osobitne.

## Vytvorenie databázy

`TiKvOrgStore::create_db` odstraňuje duplicity podľa zdroja, organizácie, menného priestoru a čísla lístka. Zobrazené meno je jedinečné podľa organizácie, priestoru a engine. Engine pomocou `DbEngine` idempotente nainštaluje zdroje; systémový adresár nakoniec zverejní venované používateľské konto a prihlásenie. Po prerušení spoľahlosti sa opäť použijú rovnaké parametre a overovací reťazec. Prehranie nezruší heslá ani neobnoví zrušené oprávnenia.

Fyzické meno databázy a predvolené prihlasovacie meno používajú tvar `db_<číslo_databázy>`. Logické číslo databázy vo Valkey ovplyvňuje len rozsah kľúčov tejto databázy; prepnutie logického čísla nezmení organizáciu, číslo databázy ani fakturačného používateľa. Bežné obchodné dotazy neanalyzujú zdroje podľa zobrazeného mena.

## Priradiť dve prihlásenia tomu istému používateľovi

Správca najprv overí prístup a potvrdí, že obe prihlásenia patria do aktuálnej organizácie. Nasledujúci príklad spája Valkey prihlásenie s existujúcim PostgreSQL prihlásením pred otvorením pripojenia. Úplný príklad pozrite v `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ak sa preda `None`, nepriradené prihlásenie získa nové používateľské číslo. Ak sa prede zdrojové prihlásenie, zdroj musí byť už priradený. Obe prihlásenia musia povoľovať prihlasovanie. Opakované priradenie vráti pôvodné číslo, presun na iného používateľa zlyhá.
- Do manažérskej databázy prenáša sa číslo organizácie a `owner.get()`. Číslo roly je platné len v rámci enginea; rovnaký názov alebo číslo nedokazuje, že ide o toho istého používateľa. Ak staršie prihlásenie nie je priradené, použije sa len predvolaná skupina.
- `TiKvOrgStore::bind_user` vráti používateľské číslo a voliteľný časový odznak commitu. Pri zápise je potrebné zneplatiť cache prihlásení. Pri operácii cez `EngineCtx::bind_user` na hostiteľovi PostgreSQL sa upozorňujú registrované cache prihlásení. Prihlásená relácia musí prejsť znovoverifikáciou, aby zísкала novú identitu.
- Používateľské číslo sa ukladá do TiKV spolu s záznamom o prihlásení. V súčasnej fáze vyžaduje priradenie volanie rozhrania v jazyku Rust. Politiky a spotreba sú prístupné cez `hivk` alebo `valkey-cli`.
