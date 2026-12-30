# Aktibazioa eta deploy

AnyDB-ren ziurtagiri automatizazio modulua «datu-base egoera taula + SQL trigger + denborezko eskaneatzea + funtzio-runtime» oinarri du, prozesu osoaren emititze automatikoa eta berritzea lortzeko, eta ziurtagiriak `anydb.tls_cert_store`-n idazten ditu posta zerbitzuario datu-baseak hot-reload gabe kargatzeko.

Moduluaren iturri-kodea `proto/cert/` dago.

## Osagaiak eta menpekotasunak

- `pg_cron`: `cron.nt` gaituta, zeregin periodiko bidez eskaneatze osoa (`worker:///cert/scan`) erregularki pizten da.
- Funtzioen exekuzio-egokia: `worker.nt` gaitu, ziurtagiri-automatizazio funtzioak deployatu eta datu-basearekin lotu.
- Domeinu DNS interfazea: Alibaba Cloud, Huawei Cloud eta Tencent Cloud-en hodei DNS API bidez, ACME-ren `DNS-01` balioztapen `TXT` erregistroak automatikoki irakurtzen, idazten eta garbitzen dira.

## Deployerako urratsak

1. Helburu datu-basean `proto/cert/sql/` azpiko hasierako scriptak inportatu (taula-egiturak, egoera-funtzioak, trigger-ak eta eskaneatze periodikoak).
   - Trigger-ek funtzioak `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` eta `anydb.invoke('/cert/alert')` bidez pizten ditu; xehetasunak [Triggerrek funtzioak deitzea](../fn/trigger.md) ikus.
   - Zeregin periodikoaren `50_cron.sql` scriptak minuturoko eskaneatze zeregina erregistratzen du:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Ziurtagiri-automatizazio funtzioak deployatu (`proto/cert/package/worker/`), ziurtatu `anydb.invoke` erabiltzen den bideak funtzio berraren sarrera-puntura zuzentzen duela, eta [Abian jarri eta deployatu](../fn/provision.md) arabera funtzio-gakoak konfiguratu (hodei DNS kredentzialak eta ACME kontu-gakoak enkapsulatu-zifratze bidez gordetzen dira, kode pakoraino ez idazten).
3. Ziurtagiriak automatikoki kudeatzeko domeinuak eta haietarako DNS kontuak `cert.*` egoera-tauletan erregistratu.

`proto/cert/deploy.js`-ek goiko SQL inportazioa eta funtzio-deployerako prozesua bildu ditu; zuzenean automatizatu deployerako sarrera gisa erabil daiteke.

## Eman eta garbiketako egoera-makina

- Ziurtagiri-emitzea: orden berria sortu, DNS errondata indarreratzea itxaron, ACME ordera inprimatu, CSR-a bidali eta ziurtagiria gorde; huts egin orduan erretasuna biderkatzaile moduan aplikatu, saiakerak agortu ondoren `ops.err_log`-an idatzi eta alerta funtzioa aktibatu.
- DNS errondategi garbiketa: balioztapen-erregistroak iraungitzen direnean automatikoki garbiketako hilerean sartzen dira; DNS aldatu aurretik jabetza-erregistroak egiaztatu, sistemak ez kudeatutako `TXT` erregistroak akatsuan ez ezabatzeko.

## Hurrengo pausoak

- [Eguneratze beroa eta anitz helburutara bidaltzea](./sync.md): ziurtagiriak nola eguneratze beroarekin postazko zerbitzura kargatzen diren eta hodei CDN edo TCP helburuetara bidaltzen diren jakiteko.
- [Posta abian jarri eta domeinua egiaztatu](../mail/provision.md): automatikoki emititutako TLS ziurtagiriak postazko zerbitzuan berriro erabili.
