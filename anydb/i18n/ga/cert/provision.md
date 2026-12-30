# Seirbhíseagú agus Suiteáil

Uaschúrtíonn aonad uathoibríochta teastais AnyDB ar «tábla staidse sonraíochta + trígíre SQL + scanú cianúil + cúlra rith gnáthphunktaí» chun an próiseas foirmlithe agus athnuachtaí teastas a chomhlánú go hiomlán go huathoibríoch, agus scríobhann sé an teastas isteach i `anydb.tls_cert_store` chun uirlís the a bhaint amach as seirbhís ríomhphoist agus as an sonraíochta gan athshocraí.

Tá foinse an aonaid suite i `proto/cert/`, agus daonchaítear staid na gluaithne go hiomlán i dtáblaí an sonraíochta, gan brath ar chomhscáth chun staid tasg a stóráil; is féidir aiseagar uathoibríoch tar éh athshocraí próisis.

## Comhghreonna agus Brath

- `pg_cron`: Nuair a chumhdaítear `cron.nt`, úsáidtear tasc cianúil chun scanú iomlán a ghlacadh suas go cianúil (`worker:///cert/scan`).
- Cúlra rith gnáthphunktaí: Cumhdaigh `worker.nt`, suiteáil gnáthphunktaí uathoibríochta teastais agus ceangail é leis an sonraíochta.
- Eanglaimhe DNS ainmheach: Tacaíonn le léamh, scríobh agus glan uathoibríoch ar thaifid deimhniú `DNS-01` ACME `TXT` trí API cló DNS Alibaba, Huawei, Tencent.

## Céimeanna Suiteála

1. Iompáigh scriptúis toghaisc atá faoi `proto/cert/sql/` isteach sa sonraíochta sprioc (táblaí a bhunú, gnáthphunktaí staidse, trígíreanna agus tasc scanaithe cianúil).
   - Glaonn trígíreanna ar `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` chun gnáthphunktaí a ghlacadh suas; féach ar [Gnáthphunktaí a ghlaoch trí thrígíreanna](../fn/trigger.md) ar son tuilleadh.
   - Cláraíonn script tasc cianúil `50_cron.sql` tasc scanaithe gach nóiméad:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Suiteáil gnáthphunktaí uathoibríochta teastais (`proto/cert/package/worker/`), cinntigh go bhfuil an chosúil a úsáidtear ag `anydb.invoke` comhcheangailte leis an ionad istigh céanna, agus suigh eochair an ghnáthphunktaí de réir [Seirbhíseagú agus Suiteáil](../fn/provision.md) (caithchearta DNS cló agus eochair chuntas ACME a stóráil trí chrioptáil chonairín, gan iad a scríobh isteach sa phacáiste còd).
3. Cláraigh ainmheach ar teastas a bhfuil gá le bainistiú uathoibríoch agus a chuntas DNS comhfhreagrach i dtáblaí staidse `cert.*`.

Tá importáil SQL agus gluaisne suiteála gnáthphunktaí incapsáilte cheana ag `proto/cert/deploy.js`, agus is féidir é a úsáid go díreach mar ionad istigh suiteála uathoibríochta.

## Meicniúil Staidse Foirmlithe agus Glantacháin

- Foirmliú teastas: Téann sé trí ordú nua a chruthú, fanacht go mbeadh deimhniú DNS i réim, polláil ord ACME, CSR a seoladh agus teastas a shábháil; ar theip, téann sé isteach i slándáil easponantúil, agus nuair a sholáthrófar na triail, scríobhtar isteach i `ops.err_log` agus gníomhófar gnáthphunktín rabhdhairt.
- Glantachán deimhníochta DNS: Nuair a abhrónnaíonn taifid deimhniúcháin, téann siad go huathoibríoch isteach i gcéadlann glantacháin; sula n-athraítear DNS, deimhnigh an taifead iníochta ar dtús chun scriosain mhícheart ar thaifid `TXT` nach mbainistítear ag an gcóras seo a chur ar sona.

## Céimeanna Ar aghaidh

- [Uirlís The agus Scaipeadh Il-Pheointe](./sync.md): Tuig conas a n-uirlíonn teastas te isteach sa seirbhís ríomhphoist, a scaipeadh chuig CDN cló nó spriocanna TCP.
- [Seirbhíseagú Ríomhphoist agus Deimhniú Ainmheach](../mail/provision.md): Úsáid arís teastas TLS a foirmlothaigh go huathoibríoch sa seirbhís ríomhphoist.
