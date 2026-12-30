# Tempo de execución das funcións e servizos de extensión

Sobre a base de almacenamento de obxectos e base de datos relacional, AnyDB integra no mesmo proceso un tempo de execución de funcións sen servidor, tarefas programadas distribuídas e a infraestrutura de comunicación e dominio habitual para os backends de sitios web.

## Camada de tempo de execución de funcións sen servidor

Intégrase o motor aberto [workerd](https://github.com/cloudflare/workerd) de Cloudflare como tempo de execución de funcións sen servidor, permitindo executar directamente código JavaScript e WebAssembly, para que os axentes e os desenvolvedores poidan despregar a lóxica de negocio xusto ao carón dos datos.

- Conexión directa no mesmo proceso á base de datos, ao almacenamento de obxectos e ao correo:

  As funcións execútanse dentro do mesmo sistema de servizos de AnyDB e, mediante enlazamentos integrados, pódese acceder directamente á base de datos da organización (só lectura ou lectura e escritura), aos cubos de almacenamento de obxectos e á capacidade de envío de correo.

  O código de negocio xa non ten que ensamblar cadeas de conexión externas nin un conxunto de claves de API de terceiros, e tampouco sofre o atraso adicional de pasar por porteiros de rede externa.

  Ofrécese tamén a xestión de chaves cifradas, peticións `fetch` estándar e control da estratexia de rede de saída.

- Publicación atómica e activación por eventos transaccionais:

  Os paquetes de código publicanse e cambian de forma atómica mediante un manifest de versións, e ao despregar síncronase automaticamente a configuración das tarefas programadas asociadas.

  Mecanismo integrado de activación por eventos baseado na caixa de envío transaccional da base de datos: ao escribir na base de datos, regístrase o evento de activación dentro da mesma transacción, garantindo a estrita coherencia entre a confirmación dos datos e a activación da función; os fallos de envío reintentan automáticamente con retroceso exponencial.

- Aislamento multinquin e gardeas de recursos:

  Execútase nun sandbox illado de V8, controlando o número de instancias simultáneas por núcleo e estabellendo límites de memoria por instancia (64 MB por defecto) e de tempo de execución (30 segundos por defecto), para evitar que scripts anómalos derruben o nodo.

## Camada de tarefas programadas

Camada de planificación unificada construída sobre a base distribuída de pares chave-valor; un único motor cobre á vez as tarefas periódicas da base de datos e a activación programada de funcións sen servidor, sen necesidade de despregar separadamente un sistema de planificación externo.

- Compatibilidade con `pg_cron` e planificación inter-servizos:

  A base de datos é nativamente compatible con `pg_cron` 1.6 e permite xestionar tarefas periódicas e programadas dunha soa vez mediante SQL estándar, así como consultar o histórico de execución.

  O mesmo motor de planificación pode activar directamente funcións sen servidor ou fluxos de eventos segundo un calendario, ideal para a limpeza periódica de datos, a xeración programada de informes de resumo e a activación periódica de axentes.

- Prevención distribuída de execucións duplicadas e recuperación automática ante avarías:

  O estado de planificación permánese en fragmentos da base distribuída de pares chave-valor, combinando barreiras de era de fragmentos e concesións de tarefas (30 segundos por defecto) para reclamar a execución.

  Cada tarefa vencida só é reclamada unha vez, no mesmo instante, polo nodo principal lexitimo; se o nodo de execución falla a metade, ao caducaren a concesión outro nodo tómao o relevo automaticamente, sen deixar tarefas sen executar nin duplicar execucións.

- Activación por eventos e control de concorrencia:

  O bucle de planificación adormece e desperta con precisión no vencemento máis próximo, responde inmediatamente cando se escribe unha nova tarefa ou se cambia un fragmento, evitando o consumo de CPU por sondeos baleiros de alta frecuencia; ao mesmo tempo restrínxese o número máximo de concorrencia por máquina, para impedir que activacións concentradas aboquen os servizos de baixo.

## Correo, certificados e resolución de dominios

Para o escenario de «publicar un sitio web completo cunha soa orde», actívase a demanda para completar a infraestrutura de rede e comunicación habitual dos backends de sitios web, compartindo o mesmo sistema de almacenamento e permisos multinquin:

- Servizo de correo: actívase a demanda a capacidade de recepción de correo entrante e envío de correo saínte, e pódese combinar con funcións sen servidor para o procesamento de correo.
- Solicitude automatizada de certificados: validación centralizada, almacenamento e distribución de certificados TLS de dominios, simplificando a xestión de HTTPS en múltiples dominios.
- Resolución autoritativa de dominios: servizo integrado de resolución autoritativa de dominios por UDP/TCP que, xunto coa base de datos e o almacenamento de obxectos, permite completar o aloixamento de sitios web nunha soa plataforma.

## Próximos pasos

- [Visión xeral da arquitectura](./overview.md): repaso da estrutura por capas, o goberno multinquin e os mecanismos de integración entre capas.
- [Ambiente de desenvolvemento](../deploy/dev.md): arranque rápido dun nodo único con Docker para probalo.
- [Referencia de ficheiros de configuración](../deploy/config.md): consulta das especificacións de configuración de `worker.nt`, `cron.nt`, `mail.nt` e `dns.nt`.
- [Activación e despliegue do tempo de execución de funcións](../fn/provision.md): publicación de funcións, configuración de expresións programadas e xestión de chaves.
- [Resolución de dominios](../dns/provision.md): zonas autoritativas, rexistros e rexistros dinámicos compostos.
- [Automatización de certificados](../cert/provision.md): renovación automática de emisión e recarga en quente sen reinicio.
- [Servizo de correo](../mail/provision.md): activación do servizo de correo, verificación de dominios e configuración de contas de enrutamento.
