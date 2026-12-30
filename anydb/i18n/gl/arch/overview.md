# Visión xeral da arquitectura

AnyDB integra a conexión de protocolos, o runtime de funcións, a base de datos relacional e o almacén de obxectos con codificación de corrección de erros nun mesmo proceso base, e pódese dividir en nodos de papel escalables de forma independente segundo a necesidade.

```mermaid
flowchart TD
  subgraph app["Runtime de funcións e servizos de extensión"]
    direction LR
    WEB["DNS / certificados / correo<br>activación baixo demanda"]
    WK["Runtime de funcións<br>workerd integrado"]
    CRON["Tarefas programadas<br>pg_cron / disparadores"]
  end

  subgraph db["Capa de base de datos e interfaces"]
    direction LR
    PG["Protocolo PostgreSQL<br>pgvector / busca de texto completo"]
    KV["Pares chave-valor distribuídos e transaccións<br>LSM / caché híbrida de dous niveis"]
    S3["Pasarela de obxectos S3<br>9000"]
  end

  subgraph obj["Capa de almacenamento de obxectos"]
    direction LR
    OBJ[("Almacén de obxectos con codificación de corrección de erros<br>compresión por niveles / ampliación en quente en liña")]
    CON["Consenso QuePaxa<br>encamiñamento MementoHash"]
  end

  subgraph base["Motor base"]
    direction LR
    HIO["Runtime asíncrono hio<br>io_uring / asignación a núcleos / hibernación de conexións"]
    DISK["Medio de almacenamento<br>directorio local / NVMe a pel en Linux"]
  end

  WEB --> WK
  CRON -. activación .-> WK
  WK ==>|Lectura/escritura SQL| PG
  WK ==>|Lectura/escritura de obxectos| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. miembros topolóxicos .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navegación da documentación por capas

- [Capa de almacenamento de obxectos](./storage.md): compatible co protocolo S3, codificación de corrección de erros, compresión por niveles, ampliación en quente, encamiñamento por consenso e escritura directa a disco a pel.
- [Capa de base de datos relacional](./db.md): compatible con PostgreSQL, motor de pares chave-valor orientado ao almacenamento de obxectos, caché de dous niveis, computación sen estado e transaccións distribuídas.
- [Runtime de funcións e servizos de extensión](./runtime.md): runtime de funcións `workerd` integrado, tarefas programadas distribuídas, correo, certificados e resolución de nomes de dominio.

## Como se integran as capas

A estratificación non implica que múltiples servizos microsvc se dean entre si. AnyDB integra todas as capacidades nun conxunto mediante dous mecanismos.

- Chamadas directas no mesmo proceso e conmutación transparente entre nodos:

  Nun despliegue de un só nodo, as capas chámase directamente dentro do mesmo proceso, sen sobrecarga de serialización de rede.

  Ao dividirse en varios equipos, a mesma interface conmuta automaticamente a chamadas de rede QUIC entre nodos (na rede interna, sen cifrado por defecto + verificación CRC32C para reducir a sobrecarga; na rede pública, autenticación cifrada TLS bidireccional), mantendo a lóxica superior inalterada.

- Recorte baixo demanda e orquestración de papeis por directorio:

  O servidor admite recortar módulos en tempo de compilación baixo demanda; en tempo de execución, só hai que colocar o ficheiro `.nt` correspondente no directorio de configuración para definir o papel do nodo local.

  Coa mesma imaxe, pode iniciarse un nodo monolítico de capacidades completas ou dividirse en nodo de almacenamento puro, nodo testemuño de consenso, nodo de consolidación en segundo plano ou pasarela de protocolo sen estado.

## Gobernanza multitenante

Un mecanismo multitenante unificado percorre todos os protocolos, permitindo a un gran número de organizacións compartir con seguridade o mesmo clúster.

- Aillamento lixeiro: os espazos de datos e os permisos aíllanse por organización e base de datos; as organizacións ociosas ocupan case ningunha subfío permanente nin memoria.
- Temporizacións e cotas: restricións de
- Medición en tempo real: estatísticas continuas por organización sobre o uso de cómputo, lectura/escritura e almacenamento, para facilitar a conexión directa con a facturación e a repartición de custos.

## Próximos pasos

- [Capa de almacenamento de obxectos](./storage.md): coñecer en profundidade o deseño da base de persistencia.
- [Capa de base de datos relacionais](./db.md): coñecer en profundidade os mecanismos de transaccións distribuídas e caché.
- [Tempo de execución de funcións e servizos de extensión](./runtime.md): coñecer en profundidade o tempo de execución de funcións e as tarefas programadas.
- [Ambiente de desenvolvemento](../deploy/dev.md): iniciar rapidamente unha instancia de nodo único en local con Docker.
