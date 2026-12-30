# Recarga en quente e envío a múltiples destinos

Unha vez completada a emisión ou renovación do certificado, AnyDB distribúe automaticamente o certificado aos servizos internos e aos nodos de bordo externos, evitando a copia manual da chave privada ou o reinicio de procesos en produción.

## Coordinación sen reinicio co servizo de correo

O servizo de correo de AnyDB (`465` TLS implícito e `587` STARTTLS explícito) le directamente os certificados e chaves privadas almacenados de forma cifrada na táboa do sistema `anydb.tls_cert_store`:

- Unha vez que o fluxo automatizado de certificados completa a emisión ou renovación, escribe o certificado máis recente en `anydb.tls_cert_store`.
- Ao detectar unha actualización da versión do certificado, o servizo de correo fai unha recarga en quente automática; as conexións en produción non se interrumpen e non é necesario reiniciar procesos.
- Se é necesario escribir certificados manualmente ou desde un fluxo de traballo externo, tamén se pode chamar a `POST /api/v1/tls-cert/upsert` no porto de administración (versiones posteriores ofrecerán tamén funcións SQL cifradas; ver [División do plano de control e tokens](../deploy/control.md)).

## Vinculación con CDN na nube e envío TCP

- Vinculación con CDN: ao engadir ou actualizar un certificado, os disparadores xeran tarefas de nova xeración para todas as vinculacións CDN activadas, soportando a sincronización automática de certificados en Alibaba Cloud CDN / ESA, Cloudflare SaaS e Tencent EdgeOne, e a limpeza diaria de certificados obsoletos na nube.
- Envío TCP: soporta enviar certificados a puntos de destino externos configurados; ao activar un destino ou actualizar un certificado, o disparador `anydb.invoke('/cert/push')` desperta automaticamente o fluxo de envío.

## Alertas e diagnóstico de fallos

- Unha vez esgotados os reintentos das tarefas de emisión, envío ou limpeza diaria, escrítese en `ops.err_log` e o disparador `anydb.invoke('/cert/alert')` desperta a función de alertas para enviar a notificación.
- Se a función está temporalmente non dispoñible, a tarefa de escaneo periódico rexistrada `cert-scan` asumirá automaticamente as tarefas pendentes cando a función estea dispoñible de novo.
- Os fallos ou rexistros de cortacircuitos anti-buclo relacionados co propio envío do disparador poden consultarse en `anydb.trigger_error`, segundo [Funcións chamadas por disparadores](../fn/trigger.md).

## Próximos pasos

- [Activación e implantación](./provision.md): repasar os pasos de implantación da táboa de estado de certificados, disparadores e tarefas programadas.
- [Activación de correo e verificación de dominio](../mail/provision.md): usar o certificado de dominio xa preparado automaticamente para activar o envío e a recepción de correo cifrado.
