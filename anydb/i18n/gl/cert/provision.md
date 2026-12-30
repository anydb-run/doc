# Activación e despliegue

O módulo de automatización de certificados de AnyDB baséase en «taba de estado de base de datos + disparador SQL + análise programada + tempo de execución de funcións» para realizar a expedición e renovazón automática en todo o fluxo, e escribe os certificados en `anydb.tls_cert_store` para a recarga en quente sen reinicio tanto no servizo de correo como na base de datos.

O código fonte do módulo está en `proto/cert/`; todo o estado do fluxo está persistido nas tablas da base de datos, sen dependencia da memoria para gardar o estado das tarefas, permitindo a recuperación automática tras un reinicio do proceso.

## Composición e dependencias

- `pg_cron`: tras activar `cron.nt`, úsanse tarefas programadas para despertar periodicamente a análise completa (`worker:///cert/scan`).
- Tempo de execución de funcións: activar `worker.nt`, desplegar a función de automatización de certificados e asociar a base de datos.
- Interface DNS de dominios: admite a lectura, escrita e limpeza automáticas dos rexistros `TXT` de validación `DNS-01` de ACME mediante as APIs de DNS en núbel de Alibaba Cloud, Huawei Cloud e Tencent Cloud.

## Pasos de despliegue

1. Importar na base de datos obxectivo os scripts de inicialización de `proto/cert/sql/` (creación de tablas, funcións de estado, disparadores e tarefas de análise programada).
   - Os disparadores invocan as funcións mediante `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` e `anydb.invoke('/cert/alert')`; ver máis detalles en [Invocación de funcións por disparador](../fn/trigger.md).
   - O script de tarefa programada `50_cron.sql` rexistra unha tarefa de análise cada minuto:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Desplegar a función de automatización de certificados (`proto/cert/package/worker/`), asegurando de que a ruta usada por `anydb.invoke` se mapee á mesma entrada de función, e configurando as chaves de función segundo [Activación e despliegue](../fn/provision.md) (as credenciais de DNS en núbel e a chave da conta de ACME gárdanse mediante cifrado de sobre, sen escribirse no paquete de código).
3. Rexistrar nas tablas de estado `cert.*` os dominios que requiren xestión automática de certificados e as respectivas contas DNS.

`proto/cert/deploy.js` encapsula o fluxo de importación SQL e despliegue de funcións descrito antes, e pode usarse directamente como referencia para a entrada de despliegue automatizado.

## Máquina de estados de expedición e limpeza

- Expedición de certificados: pásase sucesivamente por creación dun pedido novo, agarda a que o desafío DNS estea activo, consulta polo pedido de ACME, envía o CSR e garda o certificado; en caso de fallo, actívasse o retroceso exponencial e, agotados os reintentos, escríbese en `ops.err_log` e dispara a función de alerta.
- Limpeza de desafíos DNS: os rexistros de validación entran automaticamente na cola de limpeza ao chegar a súa caducidade; antes de modificar o DNS, verifícase o rexistro de propiedade para evitar a eliminación por engano de rexistros `TXT` non xestidos por este sistema.

## Próximos pasos

- [Recarga en quente e envío a múltiples destinos](./sync.md): coñecer como os certificados se cargan en quente no servizo de correo e se envían a unha CDN en núbel ou a obxectivos TCP.
- [Activación do correo e validación de dominio](../mail/provision.md): reutilizar no servizo de correo os certificados TLS xa expedidos automaticamente.
