# Camada de almacenamento de obxectos

A camada de almacenamento de obxectos é a base de persistencia de todo o sistema. Emprega un deseño de nodos pares, sen depender de servizos externos para establecer o consenso, almacena os datos mediante código de borrado e compresión transparente estratificada, e admite a ampliación en liña sen interrupción do servizo.

## Compatibilidade co protocolo S3

- Interface estándar lista para usar:

  Compatibilidade nativa co protocolo S3: autenticación por sinatura, carga por fragmentos, control de versións, cifraxe no lado do servidor, estratexias de acceso, configuración CORS e limpeza automática por expiración do ciclo de vida.

  Os clientes e ferramentas S3 existentes en calquera lingua poden conectarse directamente sen modificacións.

- Optimización integrada de obxectos pequenos e grandes:

  Os obxectos pequenos agrúpanse e compactan automaticamente antes da escritura, evitando que unha cantidade masiva de ficheiros pequenos desborde o índice; os obxectos grandes empregan lectura e escritura en fluxo, sen gardar o ficheiro completo en memoria.

  Os metadatos dos baldes e obxectos reutilizan a capa de chave-valor distribuída; os bloques de datos reais escríbense directamente na capa de almacenamento de obxectos.

## Almacenamento con código de borrado

- Configuración flexible segundo a escala do clúster:

  O código de borrado divide un conxunto de datos en `K` fragmentos de datos e calcula `M` fragmentos de paridade, en total `K+M` fragmentos, distribuídos en diferentes nodos ou discos.

  Se o que se estroga son fragmentos de datos ou de paridade, mentres non se perdan máis de `M` á vez, calquera conxunto de `K` fragmentos restantes permite reconstruír os datos orixinais na súa totalidade.

  Por exemplo, `2+1` son 3 fragmentos en total: se falla calquera 1, cos outros 2 xa se pode recuperar; `4+2` son 6 en total, e mesmo con 2 en fallo simultáneo de calquera tipo a recuperación é completa.

  Nun nodo individual, a opción predeterminada é escritura directa (`1+0`), sen redundancia adicional.

  Cantos máis nodos teña o clúster, máis fragmentos de paridade se poden repartir sobre máis fragmentos de datos, reducindo o custo por unidade de almacenamento efectivo.

  Un clúster pequeno de 3 nodos pódese configurar en `2+1`, só require 1,5 veces o espazo, aforra un 50 % de discos fronte a tres réplicas; con 6 ou máis discos pódese usar `4+2`, que con igual 1,5 veces o espazo tolera a falla simultánea de dous discos; os clústers grandes de 10 ou máis discos admiten `8+2` ou `16+4`, só requiren 1,25 veces o espazo, aforrendo máis dun 58 % de discos fronte a tres réplicas.

- Salto de discos lentos e lectura concurrente:

  O sistema segue en tempo real a situación de cada disco; ao detectar un disco lento ou en fallo, omítese automaticamente.

  Na lectura, a recuperación procede de varios discos en paralelo; en cuanto se recollan `K` fragmentos, os datos completos reconstrúense de inmediato, sen que un disco lento frene a resposta global.

- Autocuración en segundo plano e cesión automática:

  En segundo plano faise unha inspección periódica e reparanse os fragmentos de datos danados ou perdidos.

  Ao detectar que a lectura e escritura en liña está ocupada, as tarefas de autocuración reducen automaticamente a súa velocidade para non disputar a banda aos servizos de negocio.

## Compresión transparente estratificada

- Compresión por niveis quente/frío:

  A capa inferior integra `mzstd` (Zstandard) en Rust puro e LZ4.

  Os datos quentes usan compresión ultrarrápida para manter a latencia baixa; os datos templados e fríos usan `mzstd` con alta ratio de compresión e admiten diccionarios compartidos; para datos habituais como rexistros de bases de datos, JSON, rexistros de actividade e texto, xeralmente aforránsese un 50 % a un 75 % adicionais de espazo.

- Omisión automática de datos incompresibles:

  Recoñece automaticamente formatos xa comprimidos como JPEG, PNG, WebP, MP4, GZIP, e datos cifrados de entropía alta; se non se pode comprimir, escríbese tal cal no disco sen desperdicio de CPU; cando o rendemento da compresión é mínimo, tamén se garda o orixinal.

- Aforro acumulado:

  O código de borrado combinado coa compresión transparente, comparado co plano de tres réplicas sen compresión, reduce a ocupación de discos para texto e datos estruturados xeralmente a entre un cuarto e un oitavo do orixinal.

## Ampliación en liña e retiro elegante

- Ampliación en liña de pools novos (p. ex., de `2+1` a `8+2`):

  O `K+M` dos pools de almacenamento existentes queda fixado no disco; a ampliación non require reescritura dos datos antigos.

  Despois de ampliar o clúster desde unha escala pequena, só é necesario engadir as máquinas novas como un novo pool cunha relación máis aforrada (p. ex. `8+2`); o sistema fai unha preverificación de que todos os novos nodos están en liña, que o número de discos coincide e que non hai conflitos de enderezo, e entón o pool ponse en liña de forma atómica, todo sen cortar o servizo.

  Cada nodo supervisa en segundo plano os cambios da topoloxía do clúster; cando se engade, retira ou cambia o enderezo dun nodo, as conexións actízanse automaticamente sen reiniciar o servizo.

- Redirixión de novos datos por peso:

  Cada pool pode axustar de forma independente o seu peso de escritura. Despois de que un pool novo entre en liña, ao subir o seu peso, os novos datos diríxense automaticamente cara ao pool máis aforrador; os datos antigos permanecen no seu pool orixinal e seguen a lerse con normalidade.

- Escarceamento con límite de velocidade e retiro seguro de pools antigos:

  Para retirar un pool `2+1` antigo ou substituír máquinas obsoletas, pon o peso do pool antigo a 0 para que entre en estado de esvazamento.

  En segundo plano migránsen os datos antigos ao novo pool cun límite de velocidade, admitindo reanudación desde onde se cortou e verificación de contido; tras cambiar o índice, elimínase o dato antigo; ante escrituras concurrentes faise un baleiro, e unha vez baleirado, o pool antigo pódese retirar con seguridade ou as máquinas poden reciclarse.

## Protocolo de consenso e enrutado consistente

- Consenso de testemuño QuePaxa:

  Baseado en [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), desenvolvido internamente, xestiona a membresía do clúster, a asignación de fragmentos e a conmutación primario/replicante, sen depender dun clúster de metadatos independente.

  En condicións normais, un só percorrido de rede basta para confirmar o compromiso; ante oscilacións de rede ou fallos de nodos, o protocolo conmuta automaticamente para evitar a escisión cerebral.

- Enrutado consistente MementoHash:

  Baseado en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), distribúe os fragmentos de forma uniforme entre os nodos, sen necesidade de manter un anel pesado de nodos virtuais.

  Ao engadir ou retirar un nodo, só se migra a pequena parte de datos afectada, evitando que a ampliación provoque unha migración global de datos.

## Directorios locais e escritura directa en discos crús de Linux

Para desenvolvemento e despregues leves, lectura e escritura directas sobre directorios locais, listo para usar.

Os clústers de produción en Linux poden xestionar discos crús directamente, saltando o sistema de ficheiros para reducir a sobrecarga adicional.

## Próximo paso

- [Capa de base de datos relacional](./db.md): coñecer o motor de chave-valor distribuído construído sobre o almacenamento de obxectos, a caché de dous niveis e a implementación compatible con PostgreSQL.
- [Acto e despregue do almacenamento de obxectos](../storage/provision.md): configurar pools de almacenamento e chaves de acceso.
- [Lectura/escritura e conexión de clientes](../storage/usage.md): usar AWS CLI e SDK para ler e escribir obxectos.
- [Ampliación en liña e operacións](../storage/ops.md): preverificación, conexión de novos pools, redirixión por peso e esvazamento de pools antigos.
- [Referencia de ficheiros de configuración](../deploy/config.md): ver a descrición completa das opcións de `obj.nt` e `s3.nt`.
