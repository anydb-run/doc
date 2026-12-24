# Katalog organizací AnyDB

Organizace se sdílí mezi enginy. Systémový katalog mapuje důvěryhodné zdroje a vazební čísla uvnitř zdroje na čísla organizací. Různé zdroje mohou používat stejné vazební číslo. Obchodní systémy si uchovávají vlastní členy, projekty a vztahy plateb.

## Stav organizace

`TiKvOrgStore::set_org_suspended` aktualizuje pouze hlavní záznam organizace. Přihlášení, přístupové oprávnění k připojení, vazba uživatelů a otevírání databází znovu používají `OrgMeta::check_engine`: nejprve se ověří dostupnost organizace, poté oprávnění enginu. Při obnovení organizace se zachovávají samostatně zakázané enginy i přihlášení. Opakovaný pokus o vytvoření organizace nenastaví stav zpět.

Zakázání organizace vyžaduje pouze jeden zápis; opakované nastavení se nezapisuje. Po obdržení události zakázání jádro pracovního procesu odpojí stará připojení podle čísla organizace a časového razítka prvního přístupu. Při probuzení uspaného připojení se použije stejné časové razítko. Zakázání a obnovení se zpracovávají odděleně i v rámci stejné dávky oznámení; opožděné oznámení o zakázání nesmí odpojit připojení, která byla po obnovení znovu ověřena. Běžné dotazy kvůli tomu nemusí znovu vyhledávat v katalogu organizací.

Při vrácení výsledku správcovského příkazu je stav organizace již odeslán. Přerušení spojení mezi uzly stále závisí na doručení oznámení. Strategie a čtení spotřeby pro samostatně nasazené instance vyžadují samostatné zrušení oprávnění účtu.

## Vytvoření databáze

`TiKvOrgStore::create_db` odstraňuje duplikáty podle zdroje, organizace, prostoru a čísla účtu. Zobrazované jméno je jedinečné podle organizace, prostoru a enginu. Engine prostřednictvím `DbEngine` idempotentně instaluje prostředky; systémový katalog nakonec zveřejní exkluzivní uživatele a přihlášení. Po přerušení spojení se znovu použijí stejné parametry a ověřovací řetězec. Opakované odeslání nenastaví heslo zpět ani neobnoví již zrušená oprávnění.

Fyzické názvy databází a výchozí přihlašovací jména používají formát `db_<číslo databáze>`. Číslo logické databáze Valkey ovlivňuje pouze rozsah klíčů v dané databázi; přepnutí logické databáze nemění organizaci, číslo databáze ani účtovaného uživatele. Běžné obchodní dotazy nerozlišují prostředky podle zobrazovaného jména.

## Vázání dvou přihlášení ke stejnému uživateli

Správcovský program nejprve ověří oprávnění a potvrdí, že obě přihlášení patří do aktuální organizace. Následující příklad před otevřením připojení propojí přihlášení Valkey s již existujícím přihlášením PostgreSQL. Úplný příklad najdete v `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Při předání `None` získá nevázané přihlášení nové číslo uživatele. Při předání přihlášení ze zdroje musí být zdroj již vázán. Obě přihlášení musí mít povolené přihlášení. Opakované vázání vrátí původní číslo; změna vazby na jiného uživatele selže.
- Pro správcovskou databázi předávejte číslo organizace a `owner.get()`. Číslo role je platné pouze uvnitř enginu; shodný název nebo číslo neprokazuje, že patří ke stejnému uživateli. Pokud staré přihlášení není vázáno, používá se pouze výchozí skupina.
- `TiKvOrgStore::bind_user` vrací číslo uživatele a volitelné časové razítko potvrzení. Při zápisu je nutné zneplatnit mezipaměť přihlášení. Při operaci `EngineCtx::bind_user` prostřednictvím hostitele PostgreSQL se upozorní registrované mezipaměti přihlášení. Přihlášená relace musí znovu ověřit totožnost, aby získala nové oprávnění.
- Číslo uživatele se spolu se záznamem přihlášení ukládá do TiKV. V současné době vyžaduje vázání volání rozhraní Rust. Strategie a spotřebu lze získat pomocí `hivk` nebo `valkey-cli`.
