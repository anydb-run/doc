# Awtos ng Object Storage

Ang awtos ng object storage ang pundasyon ng pag-persist ng buong sistema, gumagamit ng peer-to-peer na disenyo ng mga node, kaya maaaring magtayo ng consensus nang walang pag-depend sa panlabas na serbisyo; pinupupasan ang datos gamit ang erasure coding at pantakin na transparenteng compression, at sumusuporta sa online na hot expansion nang walang downtime.

## Pangkasama sa S3 Protocol

- Standard na interface, handa na agad sa paggamit:

  Panglabas na native-compatible sa S3 protocol; sumusuporta sa signed authentication, multipart upload, version control, server-side encryption, access policy, cross-origin configuration, at awtomatikong lifecycle expiration cleanup.

  Mga umiiral na S3 client at tools sa iba't ibang wika ay maaaring direktang kumonekta nang walang pagbabago.

- Isang optimisasyon para sa malaki at maliit na object:

  Ang maliit na object ay awtomatikong pinapakete at pinagsasama bago i-write upang maiwasan ang pag-overflow ng index dahil sa maraming maliliit na file; ang malalaking object ay gumagamit ng streaming read/write, hindi nini-cache ang buong file sa memorya.

  Ang storage bucket at metadata ng object ay muling ginagamit ang distributed key-value layer; ang aktwal na data block ay direkta sa object storage layer.

## Erasure Coding Storage

- Maaaring i-configure ayon sa laki ng cluster:

  Pinuputol ng erasure coding ang isang datos sa `K` na data block, pagkatapos inuukit ang `M` na parity block; kabuuang `K+M` na shard, pinapanatili nang natatangi sa iba't ibang node o disk.

  Hindi pag-aalalan kung ang nasira ay data block o parity block, habang ang sabay-sabay na sirang hindi lumalampas sa `M`, ang sinumang `K` natirang shard ay ganap na maaaring i-reconstruct ang orihinal na datos.

  Halimbawa, `2+1` ay 3 kabuhaan; kapag nawala ang 1, ang natirang 2 ay sapat na para mag-recover; `4+2` ay 6 kabuhaan; kahit sabay na nawala ang 2, ganap pa rin mag-recover.

  Single-node default na direct write (`1+0`), walang karagdagang redundancy.

  Higit pang node sa cluster, higit pang maaaring i-distribute ang mga parity block sa higit pang data block, mas mababa ang per-unit na effective storage cost.

  Ang 3-node na maliit na cluster ay maaaring `2+1`, kailangan lang ng 1.5x space, 50% pangbebe ng disk kumpara sa 3-replica; 6 disk pataas ay maaaring `4+2`, sa parehong 1.5x space, maaaring sabay-sabay na tumanggap ng 2 disk failure; ang 10 disk pataas na malaking cluster ay maaaring `8+2` o `16+4`, kailangan lang ng 1.25x space, 58% pangbebe o higit ng disk kumpara sa 3-replica.

- Pag-iwas sa mabagal na disk at concurrent read:

  Sinusundan ng sistema ang kalusugan ng bawat disk sa real-time; kapag may mabagal o masirap na disk, awtomatikong nilalampasan ito.

  Sa pagbabasa, ang maraming disk ay magkasabay na kukuha; kapag nakumpeta na ang `K` na shard, agad na binubuo ang ganap na datos, hindi paipipilit ng isang mabagal na disk ang reaksyon ng buong sistema.

- Background self-healing at awtomatikong pagpapatunggo:

  Ang background ay regular na inspeksyon at pag-aayos ng nasira o nawalang data shard.

  Kapag nakikitang puno ang online na read/write, ang self-healing task ay awtomatikong bumabagal upang magbigay-daan, hindi kumukurang bandwidth ng negosyo.

## Layered Transparent Compression

- Hot at cold tiered compression:

  Ang ibabang layer ay pinagsama ang pure Rust implementation ng `mzstd` (Zstandard) at LZ4.

  Ang hot na datos ay gumagamit ng ultra-fast compression upang panatilihin ang latency; ang warm at cold na datos ay gumagamit ng high-ratio `mzstd` na sumusuporta sa shared dictionary; para sa karaniwang datos tulad ng database record, JSON, log, at text, madalas pa ring maipagkatiwala ng 50% hanggang 75% na space.

- Awtomatikong iwasan ang hindi maaaring i-compress na datos:

  Awtomatikong kinikilalan ang mga compressed format tulad ng JPEG, PNG, WebP, MP4, GZIP, at encrypted high-entropy na datos; kung hindi ma-compress, direkta na isasulat sa disk nang walang pagwaste ng CPU; kapag kaunting benepisyum ng compression, awtomatikong isinisulat ang orihinal.

- Pagsamang pagbabawas ng gastos:

  Ang erasure coding na pinagsama sa transparent compression, kumpara sa tradisyonal na hindi compressed na 3-replica na solusyon, ang disk usage ng karaniwang text at structured data ay maaaring bumaba sa ika-4 na bahagi hanggang ika-8 na bahagi ng orihinal.

## Online Hot Expansion at Graceful Decommissioning

- Online na pag-upgrade ng pool (hal., `2+1` upang sa `8+2`):

  Ang `K+M` on-disk layout ng umiiral na storage pool ay naka-lock; ang expansion ay hindi kailangang pawi muna ang lumang disk at i-recompute ang datos.

  Pagkatapos lumago ang cluster mula sa maliit na sukat, sapat na ang pag-organisa ng mga bagong machine bilang bagong pool na may mas malawak na ratio (hal., `8+2`); pag natapos ng system ang pre-check na online ang lahat ng bagong node, tumugma ang disk count, walang conflict sa address, maaaring atomic na i-bring online, buong proseso ay walang downtime.

  Bawat node sa background ay patuloy na nakikinig sa pagbabago ng cluster topology; kapag may naidagdag o nalistaan na node o palitan na address, awtomatikong hot-refresh ang connection, hindi kailangan mag-restart ng serbisyo.

- Pag-direkso ng bagong datos base sa weight:

  Bawat pool ay maaaring mag-ayos ng sariling write weight. Pagkatapos mag-online ang bagong pool at itaas ang weight, ang bagong datos ay awtomatikong pupunta sa bagong pool na mas mababaw ang space; ang lumang datos ay mananatili sa orihinal na pool at normal na babasain.

- Rate-limited drain at ligtas na decommissioning ng lumang pool:

  Kung kailangang i-decommission ang lumang `2+1` pool o i-retire ang lumang machine, i-set sa 0 ang weight ng lumang pool upang pumasok sa drain state.

  Ang background ay rate-limited na ililipat ang lumang datos sa bagong pool, sumusuporta sa resume at content verification; pagkatapos i-switch ang index, burahin ang lumang datos; kapag may concurrent write, awtomatikong mag-iwan; pag ganap nang ilipat, maaari nang ligtas na i-decommission ang lumang pool o i-reclaim ang lumang machine.

## Consensus Protocol at Consistent Routing

- QuePaxa witness consensus:

  Batay sa sarili nating [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) sa pamamahala ng cluster membership, shard ownership, at primary-standby failover, hindi nakadepende sa hiwalay na metadata cluster.

  Sa normal na kondisyon, isang round-trip ng network sapat na upang kumpirmahin ang commit; kapag may network jitter o node failure, awtomatikong mag-suswit at mag-converge, upang maiwasan ang split-brain.

- MementoHash consistent routing:

  Batay sa [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) na pinapantay ang mga shard sa bawat node, hindi na kailangan ng mabigat na virtual node ring.

  Kapag may naidagdag o nalistaan na node, ililipat lang ang maliit na bahagi ng datos na nakapekita, upang maiwasan na ang expansion na mag-cause ng buong-network na data migration.

## Local Directory at Linux Raw Disk Direct Write

Ang development at lightweight deployment ay direkta ang pagbabasa at pagsulat sa local directory, out of the box na gamitin.

Ang Linux production cluster ay maaaring direkta kumonekta sa raw disk, i-bypass ang filesystem upang bawasan ang additional overhead.

## Susunod na Hakbang

- [Awtos ng Relational Database](./db.md): Alamin ang distributed key-value engine na nakatayo sa object storage, two-level cache, at PostgreSQL-compatible implementation.
- [Provisioning at Deployment ng Object Storage](../storage/provision.md): I-configure ang storage pool at access key.
- [Pagbabasa, Pagsulat, at Client Access](../storage/usage.md): Gumamit ng AWS CLI at SDK sa pagbabasa at pagsulat ng object.
- [Online Expansion at Operations](../storage/ops.md): Pre-check, pag-mount ng bagong pool, weight-based routing, at pag-drain ng lumang pool.
- [Reference ng Configuration File](../deploy/config.md): Tingnan ang ganap na listahan ng configuration items ng `obj.nt` at `s3.nt`.
