# Directorio de organizacións de AnyDB

As organizacións compártense entre motores. O directorio do sistema remapa as orixes de confianza e os identificadores de ligazón dentro dunha orixe aos identificadores de organización. Orixes distintas poden empregar o mesmo identificador de ligazón. Os sistemas de negocio conservan os seus membros, proxectos e relacións de facturación.

## Estado da organización

`TiKvOrgStore::set_org_suspended` actualiza só o rexistro principal da organización. A autenticación, a concesión de conexións, a ligazón de usuarios e a creación de bases reutilizan `OrgMeta::check_engine`, comprobando primeiro a dispoñibilidade da organización e despois os permisos do motor. Ao restablecer a organización, consérvanse os motores e os accesos desactivados individualmente. Reintentar a creación da organización non reinicia o estado.

Suspender unha organización escribe un só rexistro; repetir a configuración non produce escritura. Despois de que o proceso traballador reciba o evento de suspensión, corta as conexións antigas segundo o número de organización e a marca de tempo da primeira concesión. As conexións inactivas ao despertarse conservan esa marca de tempo. A suspensión e a restauración trátanse por separado aínda que estean no mesmo conxunto de notificacións; unha notificación de suspensión tardía non debe cortar as conexións reautenticadas despois da restauración. As consultas ordinarias non precisan revisar o directorio de organizacións para iso.

Ao devolver o comando de administración, o estado da organización xa está comprometido. O corte de conexións entre nodos segue a depender da entrega de notificacións. As contas de lectura de políticas e de consumo en despliegue independente deben revocarse por separado.

## Crear unha base de datos

`TiKvOrgStore::create_db` elimina duplicados segundo a orixe, a organización, o espazo de nomes e o número de ticket. O nome de mostraxe é único por organización, espazo e motor. O motor instala recursos de forma idempotente a través de `DbEngine`; o directorio do sistema publica por último o usuario e o acceso dedicados. Tras unha desconexión, reutilízanse os mesmos parámetros e a cadea de comprobación. A repetición non reinicia as contrasíns nin restaura permisos revogados.

Os nomes físicos das bases e os nomes de acceso por omisión usan `db_<nro_da_base>`. O número de base lóxica de Valkey só afecta ao intervalo de chaves desta base; cambiar a base lóxica non modifica a organización, o número da base nin o usuario de facturación. As consultas de negocio ordinarias non resolven recursos segundo o nome de mostraxe.

## Ligar dous accesos ao mesmo usuario

O programa de administración autentica primeiro e confirma que dous accesos pertencen á organización actual. O exemplo de abaixo asocia un acceso de Valkey a un acceso de PostgreSQL xa existente antes de abrir a conexión. Véxase `examples/bind_user.rs` para un exemplo completo.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Ao pasar `None`, un acceso sen ligazón obtén un novo número de usuario. Ao pasar un acceso de orixe, a orixe debe estar xa ligada. Ambos os accesos deben permitir o ingreso. Repetir a ligazón devolve o número orixinal; religar a outro usuario fallará.
- Pásase o número de organización e `owner.get()` á base de administración. O número de rol só é válido dentro do motor; un nome ou número igual non demostra que pertence ao mesmo usuario. Se un acceso antigo non está ligado, úsase só o grupo por omisión.
- `TiKvOrgStore::bind_user` devolve o número de usuario e unha marca de tempo de compromiso opcional. Cando hai escritura, a caché de accesos debe invalidarse. Ao operar a través de `EngineCtx::bind_user` nun anfitrión de PostgreSQL, notícase á caché de accesos rexistrada. As sesións coa autenticación activa deben reautenticarse para obter a nova identidade.
- O número de usuario guárdase en TiKV xunto co rexistro de acceso. Neste momento, a ligazón require chamar á interface de Rust. As políticas e o consumo poden accederse con `hivk` ou `valkey-cli`.
