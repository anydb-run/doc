# Activación y despliegue

El módulo de automatización de certificados de AnyDB, basado en «tabla de estado de base de datos + disparadores SQL + escaneo programado + tiempo de ejecución de funciones», permite la emisión y renovación automática del flujo completo, y escribe los certificados en `anydb.tls_cert_store` para su recarga en caliente sin reinicio en los servicios de correo y la base de datos.

El código fuente del módulo se encuentra en `proto/cert/`; todo el estado del flujo se persiste en tablas de base de datos, sin depender de la memoria para guardar el estado de las tareas, por lo que tras un reinicio del proceso se recupera automáticamente.

## Componentes y dependencias

- `pg_cron`: tras habilitar `cron.nt`, se utilizan tareas programadas para despertar periódicamente el escaneo completo (`worker:///cert/scan`).
- Tiempo de ejecución de funciones: habilitar `worker.nt`, desplegar la función de automatización de certificados y vincularla a la base de datos.
- Interfaz de DNS de dominios: permite leer, escribir y limpiar automáticamente los registros `TXT` de verificación ACME `DNS-01` a través de las APIs de DNS en la nube de Alibaba Cloud, Huawei Cloud y Tencent Cloud.

## Pasos de despliegue

1. Importar en la base de datos de destino los scripts de inicialización de `proto/cert/sql/` (creación de tablas, funciones de estado, disparadores y tareas de escaneo programado).
   - Los disparadores invocan las funciones mediante `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` y `anydb.invoke('/cert/alert')`; para más información, ver [Invocación de funciones por disparadores](../fn/trigger.md).
   - El script de tareas programadas `50_cron.sql` registra una tarea de escaneo por minuto:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Desplegar la función de automatización de certificados (`proto/cert/package/worker/`), asegurarse de que la ruta utilizada por `anydb.invoke` mapee a la misma entrada de función y configurar la clave de la función según [Activación y despliegue](../fn/provision.md) (las credenciales de DNS en la nube y la clave de la cuenta ACME se almacenan mediante cifrado de sobre y no se incluyen en el paquete de código).
3. Registrar en las tablas de estado `cert.*` los dominios que requieren gestión automática de certificados y las cuentas DNS correspondientes.

`proto/cert/deploy.js` encapsula el flujo de importación SQL y despliegue de funciones descrito anteriormente y puede usarse directamente como punto de entrada para el despliegue automatizado.

## Máquina de estados de emisión y limpieza

- Emisión de certificados: en orden, creación del pedido, espera de que el desafío DNS entre en vigor, sondeo del pedido ACME, envío del CSR y guardado del certificado; en caso de fallo se aplica un retiro exponencial y, agotados los reintentos, se escribe en `ops.err_log` y se dispara la función de alerta.
- Limpieza de desafíos DNS: una vez que el registro de verificación caduca, pasa automáticamente a la cola de limpieza; antes de modificar el DNS, se verifica el registro de pertenencia para evitar eliminar por error registros `TXT` no gestionados por este sistema.

## Siguientes pasos

- [Recarga en caliente y multidestino](./sync.md): comprenda cómo se cargan los certificados en caliente en los servicios de correo y se empujan a CDNs en la nube o destinos TCP.
- [Activación del correo y verificación de dominio](../mail/provision.md): reutilice los certificados TLS emitidos automáticamente en los servicios de correo.
