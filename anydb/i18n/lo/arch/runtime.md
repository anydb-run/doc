# ຕົວ runtime ຂອງ function ແລະ ບໍລິການຂະຫຍາຍ

ເທິງພື້ນຖານ object storage ແລະ ເມຄອບຄວບຂໍ້ມູນແບບ relational, AnyDB ໄດ້ປະກອບຕົວ runtime ຂອງ serverless function, ການ schedule jobs ແບບ distributed, ແລະ ໂຄງການຜູກຝາກການຄອມມູນິເຄຽນ ແລະ domain ທີ່ໃຊ້ທົ່ວໄປໃນ website backends ໃນ process ດຽວກັນ.

## ລະດັບຕົວ runtime ຂອງ serverless function

ປະກອບ engine ແຫຼ່ງເປີດ [workerd](https://github.com/cloudflare/workerd) ຂອງ Cloudflare ເປັນຕົວ runtime ສຳລັບ serverless functions, ຮອງຮັບການ run ແບບ JavaScript ແລະ WebAssembly ໂດຍກົງ, ເຮັດໃຫ້ agents ແລະ developers ສາມາດ deploy business logic ໃສ່ຢູ່ກາງ data ໄດ້.

- ເຊື່ອມໂຍງຊື້ງ database, object storage ແລະ ການສົ່ງອີເມວ ໃນ process ດຽວກັນ:

  Functions ເຮັດວຽກຢູ່ໃນລະບົບບໍລິການຂອງ AnyDB ດຽວກັນ, ຜ່ານ built-in bindings ເພື່ອ direct access ໄປຫາ organization's database (read-only ຫຼື read-write), object storage buckets ແລະ email capabilities ໄດ້ໂດຍກົງ.

  Business code ບໍ່ຈຳເປັນຕ້ອນໜຶ່ງ connection strings ຕ່າງໆ ແລະ ຈຳນວນ API keys ຫຼາຍເກີນໄປ, ຍັງ reduce latency ຈາກ external gateway ໄດ້.

  ຍັງມີ cryptographic key management, standard `fetch` requests ແລະ outbound network policy controls ດ້ວຍ.

- Atomic publishing ແລະ transaction event triggers:

  Code packages ຖືກ publish ແລະ switch ແບບ atomic ພ້ອມ version manifests, ເວລາ deploy ຈະ auto-sync cron job configurations ທີ່ກ່ຽວຂ້ອງ.

  ມີ event trigger mechanisms ທີ່ອີງໃສ່ database transaction outboxes ດ້ານໃນ: ເວລາ business code ຂຽນຂໍ້ມູນ, ຈະ trigger events ໃນ transaction ເດັ່ດຽວກັນ, ຮັບປະກັນວ່າ data commits ແລະ function triggers ສອດຄ່ອງກັນ, delivery ທີ່ແລ້ວຈະ auto-retry ແບບ exponential backoffs.

- Multi-tenant isolation ແລະ resource guardrails:

  ໃຊ້ V8 isolation sandboxes ເພື່ອ run, limit concurrent instances ຕາມ cores, ແລະ set limits ສຳລັບ instance memory (default 64 MB) ແລະ single execution timeout (default 30 seconds) ເພື່ອປ້ອງກັນ anomalous scripts ຈະ drag down nodes.

## ລະດັບການ schedule jobs

ຕັ້ງຂຶ້ນເທິງ distributed key-value store, ເປັນ unified scheduling layer, single engine ປະກອບທັງ database periodic jobs ແລະ serverless function scheduled wakes, ບໍ່ຈຳເປັນ deploy external scheduling systems ເພີ່ມ.

- ສອດຄ່ອງກັບ `pg_cron` ແລະ cross-service scheduling:

  ໃນ database ເຂົ້າໃຈ `pg_cron` 1.6 ໂດຍກົງ, ໃຊ້ standard SQL ເພື່ອ manage periodic jobs ແລະ one-time scheduled jobs, ແລະ query execution histories ໄດ້.

  ຕົວ scheduling engine ດຽວກັນຍັງ trigger serverless functions ຫຼື event streams ຕາມ schedules ໄດ້ໂດຍກົງ, ເໝາະກັບ periodic data cleanups, scheduled report aggregations ແລະ agent scheduled wakes.

- Distributed duplicate-run prevention ແລະ auto-recovery:

  Scheduling states ຖືກ persisted ໃນ distributed key-value shards, ໃຊ້ shard epoch fences ແລະ task leases (default 30 seconds) ເພື່ອ claim executions.

  Each due job ໃນ same timestamp ຈະຖືກ claimed ໂດຍ legitimate master node ເທົ່າໃດ; ຖ້າ execution node ແລ້ວ crashed ທາງກາງ, ເມື່ອ lease ແລ້ວ expired, ຈະ auto-taken-over ໂດຍ nodes ອື່ນ, ທັງບໍ່ run ລຶ່ງ ແລະ ບໍ່ duplicate executions.

- Event-driven wakes ແລະ concurrency controls:

  Scheduling loops ຍັບສະຫງົບຕາມ earliest due time ເພື່ອ precise wake-ups, ເມື່ອ new jobs ແລ້ວ written ຫຼື shard switchover ແລ້ວ happened, ຈະ immediate response, ຫຼຸດ busy-polling ທີ່ຜິດ CPU; ຍັງ limit max concurrency ຕາມ node ເພື່ອປ້ອງກັນ burst triggers ຈະ overload downstreams.

## Emails, TLS Certificates ແລະ Authoritative DNS

ສຳລັບ use case "ສ້າງເວັບໄຊໄວ້ ແລ້ວ launch ໄວ້ ໃນຟີ່ງ", ເມື່ອໃຊ້ກໍ່ enable ໂຄງການຜູກຝາກ network ແລະ communications ທີ່ໃຊ້ທົ່ວໄປໃນ website backends, ວາງຮ່ວມກັນໃນ storage ແລະ multi-tenant permission systems ດຽວກັນ:

- ບໍລິການອີເມວ: ເມື່ອໃຊ້ກໍ່ enable inbound ແລະ outbound email capabilities, ແລະ integrate ກັບ serverless functions ເພື່ອ process emails.
- TLS certificate auto-provisioning: ເກາະໂຄງ verify, store ແລະ distribute domain TLS certificates, ເພື່ອ simplify multi-domain HTTPS ops.
- Authoritative DNS resolution: ມີ UDP/TCP authoritative DNS resolution services ດ້ານໃນ, ໃຊ້ database ແລະ object storage ເພື່ອ complete one-stop site hosting.

## ຂັ້ນຕອນຕໍ່ໄປ

- [Architecture overview](./overview.md): ກ່ອນກຽບ layered architecture, multi-tenant governance ແລະ integration mechanisms ຂອງແຕ່ລະ layer.
- [Development environment](../deploy/dev.md): ໃຊ້ Docker ເພື່ອ rapid-start single-node ຕົວດົ້ວ.
- [Configuration reference](../deploy/config.md): ຫາງເບິ່ງ configuration ຂອງ `worker.nt`, `cron.nt`, `mail.nt` ແລະ `dns.nt`.
- [Function runtime provisioning ແລະ deployment](../fn/provision.md): publish functions, configure cron expressions ແລະ manage keys.
- [Domain resolution](../dns/provision.md): Authoritative zones, records ແລະ dynamic synthetic records.
- [TLS certificate automation](../cert/provision.md): Auto issuance, renewals ແລະ zero-restart hot loading.
- [Email service](../mail/provision.md): Enable email service, domain verification ແລະ routing account configuration.
