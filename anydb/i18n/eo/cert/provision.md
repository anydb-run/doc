# Aktivigo kaj deplojo

La aŭtomatizita certumo-modulo de AnyDB, bazite sur «bazdatuma estado-tabelo + SQL-aktivigilo + perioda skanado + funkcia rulumtempo», plenumas la tutfluan aŭtomatan elsendon kaj renovigon de certoj, kaj enmetas la certojn en `anydb.tls_cert_store` por varmŝargado sen restarto por la poŝta servo kaj la bazdatumo.

La font-kodo de la modulo situas en `proto/cert/`; la flua stato estas tute daŭripigita en bazdatuma tabelo, ne dependante de memoro por konservi task-staton, kaj aŭtomate resaniĝas post proceza restarto.

## Konsisto kaj dependecoj

- `pg_cron`: Post aktivigo de `cron.nt`, periodaj taskoj vekiĝas por plenskani (skani `worker:///cert/scan`).
- Funkcia rulumtempo: Aktivigu `worker.nt`, deploju la certumajn aŭtomatizajn funkciojn kaj ligu ilin al la bazdatumo.
- Domena DNS-interfaco: Subtenas aŭtomatan legadon, skribadon kaj purigon de ACME `DNS-01` verifadaj `TXT` registoj per la kluvaj DNS-APIoj de AliCloud, HuaweiCloud kaj TencentCloud.

## Deploja paŝoj

1. En la celbazdatumo enportu la inicialajn skriptojn sub `proto/cert/sql/` (tabelkreado, stato-funkcioj, aktivigiloj kaj periodaj skanadaj taskoj).
   - La aktivigiloj vekas la funkciojn per `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; vidu [aktivigilo voka funkcio](../fn/trigger.md).
   - La perioda taska skripro `50_cron.sql` registros minutan skanadan taskon:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Deploju la certumajn aŭtomatizajn funkciojn (`proto/cert/package/worker/`), certigu ke la vojo uzata de `anydb.invoke` mapas al la sama funkcienirejo, kaj konfiguru la funkciajn ŝlosilojn laŭ [Aktivigo kaj deplojo](../fn/provision.md) (kluvaj DNS-credencialoj kaj ACME-kaŝŝlosiloj estas konservitaj per envaja ĉifrado, ne enmetitaj en la kodopaĵo).
3. En la `cert.*` stato-tabeloj registu la domenojn, kies certoj devas esti aŭtomate administrataj, kaj la korespondajn DNS-kontojn.

`proto/cert/deploy.js` jam enkapsulas la supra SQL-enportan kaj funkciajn deplojan fluen, kaj povas servi kiel aŭtomatizata deploja enirejo por referenco.

## Esenda kaj puriga statmaŝino

- Certumo-elsendo: Sekve tra kreado de novaordo, atendado ĝis DNS-defio ekvaliĝas, interpurado de ACME-ordoj, submetado de CSR kaj konservado de la certoj; je malsukceso oni eniras eksponentan retariĝon, kaj post elĉerpitaj ripetoj oni enmetas en `ops.err_log` kaj aktivigas la alerta funkciojn.
- DNS-defia purigo: Post la veno de la verifada registro, ĝi aŭtomate eniras la purigan kolonon; antaŵ ol modifi la DNS-on, unue kontrolu la posedaĵo-registon por eviti misforigon de `TXT` registoj ne administrataj de tiu sistema.

## Sekvanta paŝo

- [Varmŝargado kaj plur-eca puŝo](./sync.md): Komprenu, kiel certoj varmŝargas en la poŝta servon kaj puŝas al kluva CDN aŭ TCP-celoj.
- [Poŝta aktivigo kaj domena verifado](../mail/provision.md): Reuzu la aŭtomate elsenditajn TLS-certojn en la poŝta servo.
