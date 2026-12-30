# ഓബ്ജക്റ്റ് സ്റ്റോറേജ് പാളി

ഓബ്ജക്റ്റ് സ്റ്റോറേജ് പാളി മുഴുവൻ സിസ്റ്റത്തിന്റെയും persistence അടിസ്ഥാനമാണ്; peer-to-peer നോഡ് ഡിസൈൻ സ്വീകരിക്കുന്നു, ബാഹ്യ സേവനങ്ങളെ ആശ്രയിക്കാതെ consensus ഉടലെടുത്തു കേറുന്നു; erasure coding, layered transparent compression എന്നിവ അടിസ്ഥാനമാക്കി ഡാറ്റ സംരക്ഷിക്കുന്നു; സർവീസ് തടസ്സപ്പെടാതെ online hot expansion സാധ്യമാക്കുന്നു.

## S3 പ്രോട്ടോക്കോളിനോട് അനുഗ്രഹ്യത

- സ്റ്റാൻഡർഡ് ഇന്റർഫേസ് തയ്യാറായി കാത്തിരിക്കുന്നു:

  പുറമേ native-മായി S3 പ്രോട്ടോക്കോൾ അനുഗ്രഹിക്കുന്നു; signed authentication, multipart upload, version control, server-side encryption, access policy, CORS configuration, lifecycle auto-expiry cleanup എന്നിവ പിന്തുണയ്ക്കുന്നു.

  നിലവിലുള്ള എല്ലാ ഭാഷകളിലെയും S3 ക്ലയന്റുകളും ഉപകരണങ്ങളും മാറ്റങ്ങളില്ലാതെ നേരിട്ട് ബാൻഡ് ചെയ്യാം.

- ചെറു-വലു ഓബ്ജക്ടുകളുടെ ഏകീകൃത ഒപ്റ്റിമൈസേഷൻ:

  ചെറു ഓബ്ജക്ടുകളെ എഴുതുന്നതിന് മുൻപ് automatic-മായി package ചെയ്ത് merge ചെയ്യുന്നു; എണ്മനേക്കാത്ത ചെറു ഫയലുകൾ index അധഃസ്ഥമാക്കാതെ വരുത്തുന്നു; വലു ഓബ്ജക്ടുകൾക്ക് streaming read/write ഉപയോഗിക്കുന്നു, മുഴുവൻ ഫയലും memory-യിൽ cache ചെയ്യുന്നില്ല.

  Storage bucket, object metadata എന്നിവ distributed key-value പാളി reuse ചെയ്യുന്നു; യഥാർത്ഥ data block-കൾ നേരിട്ടെ ഓബ്ജക്റ്റ് സ്റ്റോറേജ് പാളിയിലേക്ക് എഴുതുന്നു.

## Erasure coding സ്റ്റോറേജ്

- ക്ലസ്റ്റർ വലുതായതനുസരിച്ച് elasticky കോൺഫിഗറേഷൻ:

  Erasure coding ഒരു ഡാറ്റയെ `K` data block-കളായി വിഭജിക്കുന്നു, പിന്നീട് `M` parity block-കൾ കണക്കാക്കുന്നു; ആകെ `K+M` shards വിവിധ നോഡുകളിലോ ഹാർഡ് ഡിസ്ക്കുകളിലോ scatter ചെയ്ത് സൂക്ഷിക്കുന്നു.

  data block ആയിരോ parity block ആയിരോ തകർന്നതായാലും, ഒരേസമയം `M`-ൽ കുറച്ചോ തുല്യമോ തകരാറുകൾ ഉള്ളടോളം, ബാക്കിയിരിക്കുന്ന ഏതെങ്കിലും `K` shards ഉപയോഗിച്ച് original data പൂർണ്ണമായി recover ചെയ്യാം.

  ഉദാ: `2+1` എന്നത് ആകെ 3 shards; ഏതെങ്കിലും 1 shard തകർന്നാൽ, ബാക്കി 2 shards ഉപയോഗിച്ച് recover ചെയ്യാം; `4+2` എന്നത് ആകെ 6 shards; ഒരേസമയം ഏതെങ്കിലും 2 shards തകർന്നാലും പൂർണ്ണമായി recover ചെയ്യാം.

  Single-node-ൽ default-മായി direct write (`1+0`); അധിക redundancy ഇല്ല.

  ക്ലസ്റ്ററിൽ നോഡുകൾ അധികമാകുന്നതിനുൾടെ parity block-കൾ കൂടുതൽ data block-കളിലേക്ക് distribute ചെയ്യാം; unit effective storage cost കുറയുന്നു.

  3-നോഡ് ചെറുക്ലസ്റ്ററിന് `2+1` configure ചെയ്യാം; 1.5x space മാത്രം മതി, three-replica-ക്കാണ് 50% ഹാർഡ് ഡിസ്ക് ലാഭിക്കുന്നു; 6+ ഡിസ്ക്കുകൾക്ക് `4+2` configure ചെയ്യാം, അതേ 1.5x space-ൽ 2 ഡിസ്ക് fail-ലും tolerate ചെയ്യാം; 10+ ഡിസ്ക് വലുക്ലസ്റ്ററിന് `8+2` അല്ലെങ്കിൽ `16+4` configure ചെയ്യാം, 1.25x space മാത്രം മതി, three-replica-ക്കാണ് 58%-ലും കൂടുതൽ ഹാർഡ് ഡിസ്ക് ലാഭിക്കുന്നു.

- Slow-disk skip ഉം concurrent read ഉം:

  സിസ്റ്റം ഓരോ ഹാർഡ് ഡിസ്കിന്റെയും health status real-time-ൽ track ചെയ്യുന്നു; slow-disk അല്ലെങ്കിൽ faulty disk കണ്ടെത്തിയാൽ automatic-മായി skip ചെയ്യുന്നു.

  Read ചെയ്യുമ്പോൾ multiple disks-ൽ concurrent-മായി fetch ചെയ്യുന്നു; `K` shards കിട്ടിയിടെ ഉടൻ complete data reconstruct ചെയ്യുന്നു; ഒറ്റ slow-disk overall response-നെ മന്ദഗതിയിലാക്കുന്നില്ല.

- Background self-heal ഉം auto yield ഉം:

  Background-ൽ regular-മായി inspect ചെയ്ത് corrupt അല്ലെങ്കിൽ missing data shards repair ചെയ്യുന്നു.

  Online read/write congested-തായത് detect ചെയ്താൽ, self-heal task automatic-മായി speed കുറച്ച് yield ചെയ്യുന്നു; business bandwidth reserve ചെയ്യുന്നില്ല.

## പാളികളായ സുതാര്യമായ അമർത്തൽ

- ചൂട്/തണുപ്പ് ടിയേർഡ് അമർത്തൽ:

  അടിസ്ഥാന പാളിയിൽ pure Rust-ൽ implement ചെയ്ത `mzstd` (Zstandard) ഉം LZ4 ഉം integrate ചെയ്തിട്ടുണ്ട്.

  Hot data-യ്ക്കെ ultra-fast compression-ൽ latency maintain ചെയ്യുന്നു; warm/cold data-യ്ക്കെ high compression ratio `mzstd` ഉപയോഗിക്കുന്നു, shared dictionary പിന്തുണയ്ക്കുന്നു; database records, JSON, logs, text മുതലായ common data-യ്ക്കെ സാധാരണയെ 50% മുതൽ 75% വരെ അധിക space ലാഭിക്കാം.

- Compress ചെയ്യാൻ കഴിയാത്ത data automatic-മായി skip ചെയ്യുന്നു:

  JPEG, PNG, WebP, MP4, GZIP മുതലായ compressed formats, encrypted high-entropy data എന്നിവ automatic-മായി identify ചെയ്യുന്നു; compress ചെയ്യാൻ കഴിയാത്തപോൾ as-is-ൽ disk-ൽ write ചെയ്യുന്നു, CPU വഴക്കില്ല; compression benefit അൽപമാണെങ്കിലും automatic-മായി original store ചെയ്യുന്നു.

- Stacked cost reduction:

  Erasure coding + transparent compression, traditional uncompressed three-replica-ക്കാണ് common text, structured data എന്നിവയുടെ disk usage സാധാരണയെ 1/4 മുതൽ 1/8 വരെ കുറക്കാം.

## Online hot expansion ഉം graceful offline ഉം

- പുതിയ pool online upgrade (ഉദാ: `2+1` → `8+2`):

  നിലവിലുള്ള storage pool-ന്റെ `K+M` disk-ൽ locked; expansion-നോടുകൂടെ പുരാതന disk-കൾ പുനർനിർമ്മിക്കാതെ data recompute ചെയ്യാം.

  ക്ലസ്റ്റർ ചെറുകൂട്ടത്തിൽ നിന്ന് വ്യാപിക്കുമ്പോൾ, പുതിയ machines-െ more space-efficient wide ratio-ൽ (ഉദാ: `8+2`) പുതിയ pool-മായി organise ചെയ്യുന്നതു മാത്രം മതി; system pre-check എല്ലാ പുതിയ nodes-ഉം online ആണെന്ന്, disk count match ആണെന്ന്, address conflict ഇല്ലെന്ന് verify ചെയ്ത ശേഷം atomic-മായി online ചെയ്യുന്നു; മുഴുവൻ process-ലും service stop ചെയ്യുന്നില്ല.

  ഓരോ node-ഉം background-ൽ continuously cluster topology changes monitor ചെയ്യുന്നു; node add/remove അല്ലെങ്കിൽ address change ആവുമ്പോൾ automatic-മായി hot-refresh connections ചെയ്യുന്നു, service restart ആവശ്യമില്ല.

- Weight അനുസരിച്ച് പുതിയ data route ചെയ്യുന്നു:

  ഓരോ pool-ഉം independently write weight adjust ചെയ്യാം; പുതിയ pool online-യ്ക്ക് ശേഷം weight ഉയർത്തുമ്പോൾ, പുതിയ data automatic-മായി more space-efficient pool-ലേക്ക് flow ചെയ്യുന്നു; പഴയ data original pool-ൽ തന്നെ readable-മായി നിലനിൽക്കുന്നു.

- Rate-limited drain ഉം safe retirement of old pool ഉം:

  പുരാതന `2+1` pool retire ചെയ്യേണ്ടതോ പഴയ machines decommission ചെയ്യേണ്ടതോ ആണെങ്കിൽ, old pool-ന്റെ weight 0-ലേക്ക് set ചെയ്ത് drain mode-ൽ കടക്കുന്നു.

  Background-ൽ rate-limited-മായി old data-കൾ new pool-ലേക്ക് migrate ചെയ്യുന്നു; resume transfer, content verification പിന്തുണയ്ക്കുന്നു; index switch-യ്ക്ക് ശേഷം old data delete ചെയ്യുന്നു; concurrent write-കൾ detect ചെയ്താൽ automatic-മായി yield ചെയ്യുന്നു; migrate complete-യ്ക്കും ശേഷം old pool-െ safe-മായി retire ചെയ്യാം അല്ലെങ്കിൽ old machines reclaim ചെയ്യാം.

## Consensus protocol ഉം consistent routing ഉം

- QuePaxa witness consensus:

  സ്വന്തമായി വികസിപ്പിച്ച [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) അടിസ്ഥാനമാക്കി cluster membership, shard ownership, primary/secondary failover എന്നിവ manage ചെയ്യുന്നു; standalone metadata cluster-െ ആശ്രയിക്കുന്നില്ല.

  സാധാരണ നിലയിൽ ഒരു network round-trip-ൽ commit confirm ചെയ്യാം; network jitter അല്ലെങ്കിൽ node fault-ൽ automatic failover, converge ചെയ്ത് split-brain ഒഴിവാക്കുന്നു.

- MementoHash സമർത്ഥത-മാർഗ്ഗനിർദ്ദേശനം:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) അടിസ്ഥാനമാക്കി shards-െ even-മായി വിവിധ nodes-ലേക്ക് map ചെയ്യുന്നു; heavy virtual node ring maintain ചെയ്യാനുള്ള ആവശ്യമില്ല.

  Node add ചെയ്യുമ്പോൾ അല്ലെങ്കിൽ remove ചെയ്യുമ്പോൾ affected-നായ ചെറിയ data portion മാത്രം migrate ചെയ്യുന്നു; expansion മൂലം full data migration ഉണ്ടാകുന്നില്ല.

## ലോക്കൽ ഡയറക്ടറി ഉം Linux raw disk direct write ഉം

Development, lightweight deployment-കൾക്ക് local directory-ൽ direct read/write ചെയ്യാം; out-of-the-box തയ്യാർ.

Linux production cluster-കൾ raw hard disks-െ direct-മായി take over ചെയ്യാം; filesystem bypass ചെയ്ത് additional overhead കുറയ്ക്കുന്നു.

## അടുത്ത ഘട്ടം

- [രേലേഷൻലോക്കൽ ഡാറ്റാബേസ് പാളി](./db.md): ഓബ്ജക്റ്റ് സ്റ്റോറേജിന് മുകളിൽ build ചെയ്ത distributed key-value engine, two-level cache, PostgreSQL-compatible implement എങ്ങനെ function ചെയ്യുന്നു അറിയാൻ.
- [ഓബ്ജക്റ്റ് സ്റ്റോറേജ് provisioning ഉം deployment ഉം](../storage/provision.md): storage pool, access key configure ചെയ്യാൻ.
- [Read/write ഉം client integration ഉം](../storage/usage.md): AWS CLI, SDK ഉപയോഗിച്ച് objects read/write ചെയ്യാൻ.
- [Online expansion ഉം operations ഉം](../storage/ops.md): pre-check, new pool mount, weight routing, old pool drain.
- [കോൺഫിഗ് ഫയൽ റഫറൻസ്](../deploy/config.md): `obj.nt`, `s3.nt`-ന്റെ complete configuration items, explanations കാണാൻ.
