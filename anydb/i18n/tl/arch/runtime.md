# Function Runtime at mga Extension Service

Sa itaas ng pundasyon ng object storage at relational database, pinagsasama ng AnyDB sa iisang proseso ang serverless function runtime, distributed scheduled tasks, at ang mga karaniwang communication at domain infrastructure para sa backend ng website.

## Awtomatikong Serverless Function Runtime Layer

Pinagsama ang open-source na engine ng Cloudflare na [workerd](https://github.com/cloudflare/workerd) bilang serverless function runtime, na sumusuporta sa direktang pagpapatakbo ng JavaScript at WebAssembly code, upang maaaring ipag-deploy ng mga agent at developer ang business logic direkta sa tabi ng datos.

- Direktang koneksyon sa database, object storage, at email sa iisang proseso:

  Ang mga function ay gumagana sa iisang serbisyo system ng AnyDB; sa pamamagitan ng built-in bindings, maaaring direktang i-access ang database (read-only o read-write) ng organisasyong ito, ang mga object storage bucket, at ang kakayahang magpadala ng email.

  Hindi na kailangan ng business code na mag-assemble ng external connection string at maraming third-party API key, at naiiwasan ang karagdagang latency dahil sa paglamig sa external gateway.

  Nagbibigay din ito ng encryption key management, standard na `fetch` request, at outbound network policy control.

- Atomic release at transaksyon-base na event trigger:

  Ang mga code package ay iinililipat nang atomic gamit ang version manifest; sa pag-deploy, awtomatikong sinasincronize ang kaugnay na scheduled task configuration.

  May built-in na event trigger mechanism na batay sa database transaction outbox: habang binubuhusan ang datos sa database, narehiistro ang trigger event sa parehong transaksyon, upang tiyak na magkasama ang data commit at function trigger; kung may pagkabigo sa pag-deliver, awtomatikong na-uuslit gamit ang exponential backoff.

- Multi-tenant isolation at resource guardrail:

  Gumagana ito sa V8 isolated sandbox; kinokontrol ang bilang ng concurrent instance bawat core, at may limitasyon sa memory ng bawat instance (default 64 MB) at timeout ng single execution (default 30 segundo) upang maiwasang ma-overload ang node dahil sa anomalous na script.

## Scheduled Task Layer

Iisang unified scheduling layer na nakatayo sa ibabaw ng distributed key-value foundation; isang engine lamang na saklaw nito ang database periodic tasks at serverless function scheduled wake-up, kaya hindi na kailangan ng hihiwalay na external scheduling system.

- Compatibility sa `pg_cron` at cross-service scheduling:

  Natively supported ang `pg_cron` 1.6 sa loob ng database; gamit ang standard SQL, maammanuhay ang periodic at one-time scheduled tasks, at ma-access ang execution history.

  Ang iisang scheduling engine ay maaaring i-trigger direkta ang serverless functions o event streams ayon sa schedule, na angkop para sa periodic data cleanup, scheduled report aggregation, at scheduled agent wake-up.

- Distributed na anti-duplicate execution at fault self-healing:

  Ang scheduling state ay persisted sa distributed key-value shard; gamit ang shard epoch fence at task lease (default 30 segundo) upang kilalanin at linawin ang execution.

  Bawat nag-due na task ay isang beses lamang ang kukuha ng legal na master node sa iisang puntong oras; kung mamati ang execution node sa gitna ng proseso, pag-expire ng lease, awtomatikong tinatanggap ng ibang node—walang napawalang pag-eexecute, walang paulit na pag-eexecute.

- Pagsiglang na base sa pangyayari at kontrol ng concurrency:

  Ang scheduling loop ay pumipigil nang eksakto base sa pinakamaagang due date, agad na sumasagot kapag may bago na task na isinusulat o paglipat ng shard, upang maiwasan ang mabilisang walang-ulos na polling na nag-a-consume ng CPU; sabay, inililimit ang maximum concurrency sa isang machine, upang maiwasan ang masigla na simultaneous trigger na mapagot ang downstream.

## Email, Certificate, at Domain Resolution

Para sa scenario ng "iisang pangungusap upang i-launch ang buong website," sapat na ang pag-enable ayon sa kailangan upang kubuhin ang network at communication infrastructure na karaniwang ginagamit sa website backend, na nakikibahagi ng iisang storage at multi-tenant permission system:

- Serbisyo ng Email: Pagsagana ng inbound at outbound email capability ayon sa kailangan, kasama ang suporta sa pag-process ng email sa pamamagitan ng serverless function.
- Awtomatong Pagkuha ng Certificate: Sentralisadong pag-verify, pag-imbak, at pag-issue ng domain TLS certificate, upang mas madali ang multi-domain HTTPS operations.
- Authoritative Domain Resolution: Built-in UDP/TCP authoritative DNS service, kasama ang database at object storage, para sa isang-stop na website hosting.

## Susunod na Hakbang

- [Arkitektura Overview](./overview.md): Pagsusuri ng layered structure, multi-tenant governance, at integration mechanism ng bawat layer.
- [Dev Environment](../deploy/dev.md): Mabilisang pag-launch ng single-node experience gamit ang Docker.
- [Config File Reference](../deploy/config.md): Tingnan ang config documentation ng `worker.nt`, `cron.nt`, `mail.nt`, at `dns.nt`.
- [Function Runtime Provision at Deployment](../fn/provision.md): Pag-publish ng function, pag-configure ng cron expression, at pag-manage ng keys.
- [Domain Resolution](../dns/provision.md): Authoritative zones, records, at dynamically synthesized records.
- [Certificate Automation](../cert/provision.md): Awtomatong issuance, renewal, at zero-restart hot reload.
- [Email Service](../mail/provision.md): Pagsagana ng email service, domain verification, at routing account configuration.
