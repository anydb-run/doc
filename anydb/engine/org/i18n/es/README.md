# Directorio de organizaciones de AnyDB

Compartido entre motores para las organizaciones. El directorio del sistema mapea las fuentes de confianza y los números de vinculación dentro de dichas fuentes a los números de organización. Diferentes fuentes pueden usar el mismo número de vinculación. Los sistemas de negocio conservan sus propios miembros, proyectos y relaciones de pago.

## Estado de las organizaciones

`TiKvOrgStore::set_org_suspended` solo actualiza el registro principal de la organización. El inicio de sesión, el acceso a la conexión, la vinculación de usuarios y la creación de bases de datos reutilizan `OrgMeta::check_engine`: primero se comprueba que la organización esté disponible y luego los permisos del motor. Al reanudar la organización se conservan los motores y inicios de sesión desactivados por separado. Reintentar la creación de la organización no restablece su estado.

Desactivar una organización solo escribe un registro; las configuraciones repetidas no se vuelven a escribir. Tras recibir el evento de desactivación, el nodo de trabajo cierra las conexiones antiguas según el número de organización y la marca de tiempo del primer acceso. Al reactivar una conexión inactiva se reutiliza dicha marca de tiempo. La desactivación y la reanudación se procesan por separado incluso dentro del mismo lote de notificaciones; una notificación de desactivación tardía no debe cerrar una conexión que ya se ha vuelto a autenticar tras la reanudación. Las consultas habituales no necesitan volver a consultar el directorio de organizaciones para ello.

Cuando los comandos de administración devuelven un resultado, el estado de la organización ya se ha confirmado. La desconexión entre nodos sigue dependiendo de la entrega de las notificaciones. Las políticas y las cuentas de lectura de consumo en despliegues independientes deben revocarse por separado.

## Creación de bases de datos

`TiKvOrgStore::create_db` elimina duplicados según la fuente, la organización, el espacio de nombres y el número de ticket. El nombre de presentación es único por organización, espacio y motor. El motor instala los recursos de forma idempotente mediante `DbEngine`; al final, el directorio del sistema publica el usuario y el inicio de sesión exclusivos. Tras una desconexión se reutilizan los mismos parámetros y la misma cadena de verificación. La repetición no restablece la contraseña ni recupera los permisos ya revocados.

El nombre físico de la base de datos y el nombre de inicio de sesión predeterminado adoptan el formato `db_<número_de_base_de_datos>`. El número de base de datos lógica de Valkey solo afecta al rango de claves de esa base de datos; cambiar de base de datos lógica no modifica la organización, el número de la base de datos ni el usuario facturado. Las consultas habituales de negocio no resuelven los recursos mediante el nombre de presentación.

## Vincular dos inicios de sesión al mismo usuario

El programa de administración primero realiza la autenticación y confirma que ambos inicios de sesión pertenecen a la organización actual. El siguiente ejemplo asocia un inicio de sesión de Valkey a un inicio de sesión de PostgreSQL ya existente antes de abrir la conexión. El ejemplo completo se encuentra en `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Cuando se pasa `None`, el inicio de sesión no vinculado obtiene un nuevo número de usuario. Si se pasa un inicio de sesión de una fuente, dicha fuente debe estar ya vinculada. Ambos inicios de sesión deben tener permitido el acceso. Una vinculación repetida devuelve el número original; cambiar la vinculación a otro usuario provoca un fallo.
- Para la base de datos de administración se pasan el número de organización y `owner.get()`. El número de rol solo es válido dentro del motor; que el nombre o el número coincidan no demuestra que pertenezcan al mismo usuario. Cuando un inicio de sesión antiguo no está vinculado, solo se utiliza el grupo predeterminado.
- `TiKvOrgStore::bind_user` devuelve el número de usuario y, opcionalmente, la marca de tiempo de confirmación. Si hay escrituras pendientes, es necesario invalidar la caché de inicios de sesión. Al realizar la operación mediante `EngineCtx::bind_user` del host de PostgreSQL, se notifica a las cachés de inicios de sesión registradas. Las sesiones ya conectadas deben volver a autenticarse para obtener la nueva identidad.
- El número de usuario se almacena junto con el registro de inicio de sesión en TiKV. En la fase actual, la vinculación requiere llamar a la interfaz de Rust. Las políticas y el consumo pueden consultarse mediante `hivk` o `valkey-cli`.
