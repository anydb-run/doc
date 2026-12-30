# Fosgailadh is Stàladh

Tha earrann fèin-ghluasadach dearbainn AnyDB stèidhichte air 「clàr-staid bheagan-dàta + trigsan SQL + sganadh cèinnteach + àm-rèith ghnìomhan» gus dearbhadh is ùrachadh a’ phròiseis gu lèir a dhèanamh gu fèin-ghluasadach, agus sgrìobhaidh i an dearbhainn ann an `anydb.tls_cert_store` airson seirbheis puist-d is bheagan-dàta le luchdadh teth gun ath-thòiseachadh.

Tasgadh an t-usàid air a’ chòd stòrais ann an `proto/cert/`, tha staid na pròiseise againn air a chumail ann an clàran bheagan-dàta, chan eil i an urra ris an cuimhne airson staid obrach a ghleidheadh, faodar ath-thaghadh fèin-ghluasadach às deidh ath-thòiseachadh an phròiseis.

## Structar is Buaidhean

- `pg_cron`: Às deidh `cron.nt` a chur an comas, cleachdar obraichean cèinnteach gus sganadh slàn (`worker:///cert/scan`) a thogail gu cèinnteach.
- `Àm-rèith ghnìomhan`: Cuir `worker.nt` an comas, stalaidh ghnìomhan fèin-ghluasadach dearbhadh agus ceangail ri bheagan-dàta.
- `Eadar-aghaidh DNS dàimh-innse`: Tha taic ri leughadh, sgrìobhadh is glanadh fèin-ghluasadach dearbhadh `TXT` ACME `DNS-01` tro API DNS sa Ghàrradh aig Alibaba Cloud, Huawei Cloud, Tencent Cloud.

## Ceumannan Stàlaidh

1. Cuir a-steach na sgriobhteannan tòiseachaidh fo `proto/cert/sql/` (dàmhachadh clàran, ghnìomhan staid, trigsanan is obra cèinnteach sganadh) san bheagan-dàta targaid.
   - Tha trigsanan a’ togail ghnìomhan tro `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`, faic [Trigsanan a’ cur ghnìomhan an gnìomh](../fn/trigger.md).
   - Sgriobh obrach cèinnteich `50_cron.sql` a’ clàradh obrach sganadh gach mionaid:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Stalaidh ghnìomhan fèin-ghluasadach dearbhadh (`proto/cert/package/worker/`), dèan cinnteach gu bheil slighe `anydb.invoke` a’ ceangal ris an aon ionad-tòiseachaidh gnìomh, agus socraich iuchraichean ghnìomhan a rèir [Fosgailadh is Stàladh](../fn/provision.md) (chumail creideas DNS sa Ghàrradh is iuchraichean cunntais ACME le crìonadh cèibh, gun an sgrìobhadh san phacaid chòd).
3. Clàraich dàimh-innse agus cunntas DNS freagarrach airson dearbhainnean a bhith air an stiùireadh gu fèin-ghluasadach ann an clàran-staid `cert.*`.

Tha `proto/cert/deploy.js` a’ còmhdach pròiseas cuir a-steach SQL agus stalaidh ghnìomhan gu h-àrd, faodaidh e a bhith air a chleachdadh gu dìreach mar ionad-tòiseachaidh stalaidh fèin-ghluasadach mar ùidh-sheallaidh.

## Machdainn Staid Fothainn is Glanadh

- Fothainn dearbainn: a’ dol tro òrduigh ùr, a’ feitheamh ri dualchas DNS a bhith an comas, a’ cur sgrùdaidh air òrduigh ACME, a’ cur CSR an gnìomh is a’ stòradh an dearbhainn; nuair a dh’fhaillicheas, thèid seachad thar ceud-slàinodeachd, às deidh ath-shuidheachadh a bhith air a chur thair sgrìobhaidh ann an `ops.err_log` agus a’ togail gnìomh rabhaidh.
- Glanadh dualchas DNS: thèid dearbhadh-chaibideil a-steach gu ciadhaire glanaidh gu fèin-ghluasadach às deidh a’ chuing a bhith air a ghèill; mus tèid DNS a dhèanamh, dèan cinnteach mu dualchas-foillsigh mus tèid sguabadh `TXT` nach eil an siostam seo ga stiùireadh a dh’fhalbhadh.

## An Ath-cheum

- [Luchdadh teth is putadh ioma-phort](./sync.md): Faigh a-mach mar a nì dearbhainnean luchdadh teth a-steach don t-seirbheis puist-d, putadh gu CDN sa Ghàrradh no targaid TCP.
- [Fosgailadh puist-d is dearbhadh dàimh-innse](../mail/provision.md): Cleachd a-rithist dearbhainnean TLS a chaidh a fhosgladh gu fèin-ghluasadach san t-seirbheis puist-d.
