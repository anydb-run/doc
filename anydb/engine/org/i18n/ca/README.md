# Directori d'organitzacions d'AnyDB

Les organitzacions són compartides entre motors. El directori del sistema mapeja els orígens de confiança i els identificadors d'enllaç dins de cada origen als identificadors d'organització. Diferents orígens poden utilitzar el mateix identificador d'enllaç. Els sistemes de negoci conserven les seves relacions de membres, projectes i pagaments.

## Estat de l'organització

`TiKvOrgStore::set_org_suspended` només actualitza el registre principal de l'organització. L'inici de sessió, l'admissió de connexions, l'enllaç d'usuaris i la creació de bases de dades reutilitzen `OrgMeta::check_engine`, primer verificant la disponibilitat de l'organització i després els permisos del motor. En recuperar l'organització, es conserven els motors i accés individualment desactivats. Reintentar la creació de l'organització no reinicia l'estat.

La suspensió d'una organització només escriu un registre; la configuració repetida no s'escriu. Un cop el node de treball rep l'esdeveniment de suspensió, tanca les connexions antigues mitjançant el número d'organització i el segell de temps de la primera admissió. Les connexions en repòs que es desperten reutilitzen aquest segell de temps. La suspensió i la recuperació es processen per separat, fins i tot si arriben en el mateix lot de notificacions; una notificació de suspensió endarrerida no ha de tancar connexions que s'hagin reautenticat després de la recuperació. Les consultes habituals no cal que consultin el directori d'organitzacions per això.

Quan les ordres d'administració tornen, l'estat de l'organització ja s'ha confirmat. El tancament de connexions entre nodes encara depèn del lliurament de la notificació. Els comptes de lectura de política i consum en desplegaments independents cal revocar-los per separat.

## Creació de bases de dades

`TiKvOrgStore::create_db` elimina duplicats segons origen, organització, espai de noms i número de ticket. El nom de presentació és únic per organització, espai i motor. El motor instal·la recursos de forma idempotent mitjançant `DbEngine`; el directori del sistema publica finalment l'usuari i l'accés dedicats. Després d'una pèrdua de connexió, es reutilitzen els mateixos paràmetres i la cadena de verificació. La reemissió no reinicia contrasenyes ni restaura permisos revocats.

El nom físic de la base de dades i el nom d'accés per defecte segueixen el patró `db_<número_de_base>`. El número de base lògica de Valkey només afecta l'abast de claus d'aquesta base; canviar de base lògica no modifica l'organització, el número de base ni l'usuari facturable. Les consultes de negoci habituals no resolen recursos pel nom de presentació.

## Enllaçar dos accés a l'mateix usuari

El programa d'administració primer verifica l'autorització i confirma que els dos accés pertanyen a l'organització actual. A l'exemple següent, abans d'obrir la connexió, s'associa l'accés de Valkey a un accés existent de PostgreSQL. Consulteu l'exemple complet a `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- En passar `None`, l'accés sense enllaç obté un nou número d'usuari. En passar un accés d'origen, aquest ha d'estar ja enllaçat. Els dos accés han de permetre inici de sessió. Un enllaç repetit retorna el número original; canviar l'enllaç a un altre usuari fracassarà.
- Passar el número d'organització i `owner.get()` a la base de dades d'administració. El número de rol només és vàlid dins del motor; tenir el mateix nom o número no demostra que pertanyi al mateix usuari. Si un accés antic no està enllaçat, s'utilitza només el grup per defecte.
- `TiKvOrgStore::bind_user` retorna el número d'usuari i un segell de temps de compromís opcional. Quan hi ha escriptura, cal invalidar la memòria cau d'accés. En operar mitjançant `EngineCtx::bind_user` de l'amfitrió de PostgreSQL, es notifica la memòria cau d'accés registrada. Les sessions autenticades cal que es reautenticin per obtenir la nova identitat.
- El número d'usuari es desa a TiKV amb el registre d'accés. En aquesta etapa, l'enllaç requereix cridar la interfície Rust. Les polítiques i el consum es poden accedir mitjançant `hivk` o `valkey-cli`.
