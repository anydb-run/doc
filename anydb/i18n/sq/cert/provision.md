# Aktivizimi dhe implementimi

Moduli i automatizimit të certifikatave në AnyDB bazohet në 「tabelë gjendjesh e bazës së të dhënave + trigger SQL + skanim i programuar + runtime funksionesh» për të realizuar emetimin dhe rinovimin automatik të të gjithë procesit, dhe shkruan certifikatat në `anydb.tls_cert_store` për ngarkim të ngrohtë pa restart te shërbimi i postës dhe baza e të dhënave.

Burimi i modulit ndodhet në `proto/cert/`; të gjitha gjendjet e procesit janë të ruajtura qëndrueshmërisht në tabelat e bazës së të dhënave, pa varësi nga memorja për ruajtjen e gjendjes së detyrave — pas ri-nisjes së procesit, rikthehen automatikisht.

## Përbërësit dhe varësit

- `pg_cron`: pas aktivizimit të `cron.nt`, përdoret një detyrë e programuar për të zgjuar me rregullsi skanimin e plotë (`worker:///cert/scan`).
- Runtime i funksioneve: aktivizon `worker.nt`, implementon funksionet e automatizimit të certifikatave dhe i lidh me bazën e të dhënave.
- Interfaçi DNS i domain-eve: mbështet leximin, shkrimin dhe pastrimin automatik të regjistereve `TXT` të verifikimit ACME `DNS-01` përmes API-ve DNS në cloud të Aliyun, Huawei Cloud dhe Tencent Cloud.

## Hapat e implementimit

1. Në bazën e të dhënave synore, importoni skriptet fillestare nga `proto/cert/sql/` (krijimi i tabelave, funksionet e gjendjes, trigger-at dhe detyrat e skanimit të programuar).
   - Trigger-at zgjojnë funksionet përmes `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; shihni [Trigger-at që aktivizojnë funksionet](../fn/trigger.md).
   - Skripti i detyrës së programuar `50_cron.sql` regjistron detyrën e skanimit çdo minutë:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Implementoni funksionet e automatizimit të certifikatave (`proto/cert/package/worker/`), sigurohuni që shtegu i përdorur nga `anydb.invoke` të hapet te i njëjti hyrje funksioni, dhe konfigurohani kyçet e funksioneve sipas [Aktivizimi dhe implementimi](../fn/provision.md) (kredencialet e DNS-it në cloud dhe kyçi i llogarisë ACME ruhen me enkriptim të tipit envelope, nuk shkruhen në pakentin e kodit).
3. Në tabelat e gjendjes `cert.*`, regjistroni domain-et që kërkojnë menaxhim automatik të certifikatave dhe llogaritë përkatëse DNS.

`proto/cert/deploy.js` inkapsulon procesin e importit SQL dhe implementimit të funksioneve më lart; mund të përdoret direkt si pikë hyrjeje për implementim automatik.

## Maşinajra e gjendjes për emetimin dhe pastrimin

- Emetimi i certifikatave: përshkon me radhë krijimin e porosisë së re, pritjen që sfida DNS të hyjë në forcë, kontrollin e vazhdueshëm të porosisë ACME, dërgimin e CSR dhe ruajtjen e certifikatës; në rast dështimi hyn në çelje eksponenciale, dhe pas përdorimit të të gjitha përpjekjeve shkruan në `ops.err_log` dhe aktivizon funksionin e alarmit.
- Pastrimi i sfidave DNS: pas skadimit të regjistrit të verifikimit, ai hyn automatikisht në radhën e pastrimit; para ndryshimit të DNS verifikohet fillimisht regjistri i përkatësisë, për të shmangur fshirjen gabim të regjistereve `TXT` që nuk menaxhohen nga kjo sistem.

## Hapi tjetër

- [Ngarkimi i ngrohtë dhe transmetimi në shumë përfundimisha](./sync.md): për të kuptuar se si certifikatat ngarkohen në mënyrë të ngrohtë te shërbimi i postës dhe transmetohen te CDN në cloud ose synime TCP.
- [Aktivizimi i postës dhe verifikimi i domain-eve](../mail/provision.md): ripërdorimi i certifikatave TLS të emetuara automatikisht në shërbimin e postës.
