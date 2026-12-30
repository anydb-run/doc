# Carga en caliente y envío a múltiples destinos

Una vez completada la emisión o renovación del certificado, AnyDB lo distribuye automáticamente a los servicios internos y a los nodos de borde externos, evitando la copia manual de la clave privada o el reinicio de procesos en producción.

## Integración sin reinicio con el servicio de correo

El servicio de correo de AnyDB (`465` TLS implícito y `587` STARTTLS explícito) lee directamente los certificados y claves privadas almacenados de forma cifrada en la tabla del sistema `anydb.tls_cert_store`:

- Tras completar la emisión o renovación en el flujo automatizado de certificados, se escribe el certificado más reciente en `anydb.tls_cert_store`.
- El servicio de correo detecta la actualización de versión del certificado y lo carga en caliente automáticamente; las conexiones en producción no se interrumpen y no es necesario reiniciar el proceso.
- Si es necesario escribir el certificado manualmente o desde un pipeline externo, también se puede llamar a la interfaz del puerto de administración `POST /api/v1/tls-cert/upsert` (versiones posteriores incluirán funciones SQL cifradas equivalentes; ver [División de responsabilidades del plano de control y tokens](../deploy/control.md)).

## Vinculación con CDN en la nube y envío TCP

- Vinculación con CDN: al crearse o actualizarse un certificado, el disparador genera tareas de nueva generación para todas las vinculaciones CDN habilitadas, admitiendo la sincronización automática de certificados y la limpieza diaria de certificados caducados en la nube en Alibaba Cloud CDN / ESA, Cloudflare SaaS y Tencent EdgeOne.
- Envío TCP: se admite el envío del certificado a puntos de destino externos configurados; al habilitarse un destino o actualizarse el certificado, el disparador `anydb.invoke('/cert/push')` activa automáticamente el flujo de envío.

## Alertas y solución de incidencias

- Cuando se agotan los reintentos de las tareas de emisión, envío o limpieza diaria, se registra en `ops.err_log` y el disparador `anydb.invoke('/cert/alert')` activa la función de alertas para enviar notificaciones.
- Si la función está temporalmente no disponible, la tarea de escaneo programado registrada `cert-scan` asumirá automáticamente las tareas pendientes una vez que la función se restablezca.
- Los registros de fallo o fusibles anti-ciclo relacionados con la propia entrega del disparador pueden consultarse en `anydb.trigger_error` según [Disparador que llama a función](../fn/trigger.md).

## Siguientes pasos

- [Provisionado y despliegue](./provision.md): revise los pasos de despliegue de la tabla de estado de certificados, los disparadores y las tareas programadas.
- [Provisionado de correo y verificación de dominio](../mail/provision.md): active el envío y la recepción de correo cifrado utilizando los certificados de dominio ya preparados automáticamente.
