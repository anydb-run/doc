# Luchdadh Teuth is Putadh Gu Iomairtean

Nuair a bhios foillsicheadh no ath-nuadhachadh an deirbhaidh air a chrìochnachadh, sgaoilear an dearbhadh gu seirbheisean a-staigh is nodan oir-mach gu fèin-ghnìomhach le AnyDB, gus euchd-dìomhaill a chòdhadh gu làimh no pròiseasan air-loidhne ath-thòiseachadh a sheachnachd.

## Ceangal Gun Ath-thòiseachadh Ri Seirbheis Phuist-d

Leughaidh seirbheis phuist-d AnyDB (`465` TLS foisgichte is `587` STARTTLS soilleir) dearbhaidhean is euchdan-dìomhaill crioptaichte gu dìreach à clàr-cuimhneachd siostaim `anydb.tls_cert_store`:

- Nuair a bhios an sreath fèin-ghnìomhaich a' crìochnachadh foillsicheadh no ath-nuadhachadh, sgrìobhar an dearbhadh as ùire a-steach do `anydb.tls_cert_store`.
- Nuair a nì seirbheis phuist-d dearbhadh gun deach dreach an deirbhaidh a nuadhachadh, nì i luchdadh teuth gu fèin-ghnìomhach — chan fheum ceanglaichean air-loidhne a bhriseadh, agus chan fheum pròiseasan ath-thòiseachadh.
- Ma tha feum air dearbhaidhean a sgrìobhadh gu làimh no tro phìob-lìn a-mach, faodaidh tu an eadar-aghaidh air a' phort-manaidsearachd `POST /api/v1/tls-cert/upsert` a ghairm (bidh gnìomhan SQL crioptaichte air an toirt seachad aig an aon àm ann an dreachan san àm ri teachd, faic [Ro-innleachd Aghaidh-smachd is Token](../deploy/control.md)).

## Ceangal CDN Sgòtha is Putadh TCP

- Ceangal CDN: nuair a chuireas tu dearbhadh ùr ris no nuair a nì thu ùrachadh air aon, nì an trugaire obair gine ùr a' gineadh airson gach ceangal CDN a chaidh a chur an comas, a' toirt taic do Alibaba Cloud CDN / ESA, Cloudflare SaaS, is Tencent Cloud EdgeOne gus dearbhaidhean a shioncronachadh gu fèin-ghnìomhach agus gus dearbhaidhean sgòtha a dhùmhaich a ghlanadh gu làitheil.
- Putadh TCP: thathar a' cur taic ris dearbhaidhean a phutadh gu crìoch-rainnean a-mach a chaidh an cur an sàs; nuair a chuireas tu crìoch-rainn an comas no nuair a nì thu ùrachadh air dearbhadh, thèid an sreath-phutaidh a bhrosnachadh gu fèin-ghnìomhach tro trugaire `anydb.invoke('/cert/push')`.

## Rabhaidhean is Dearbhadh Fàilligeadh

- Nuair a bha ath-iarrtasan airson foillsicheadh, putadh no glanadh làitheil air a crìochnachadh, sgrìobhar a-steach do `ops.err_log` agus thèid gnìomh-rabhaidh a bhrosnachadh tro trugaire `anydb.invoke('/cert/alert')` gus innse a chur a-mach.
- Ma chan eil an gnìomh ri fhaighinn airson àite, gabhaidh an tasg-scan `cert-scan` a chaidh a chlàradh ris obairean a-rithist gu fèin-ghnìomhach nuair a bhios an gnìomh a' tilleadh.
- Faodaidh tu `anydb.trigger_error` a sgrùdadh gus fàilligeadhan no eachdraidhean dìon-fuasgail a bha an sàs ann an lìbhrigeadh nan trugairean fhèin a lorg, a' leantainn [Trugairean a' Gairm Gnìomhan](../fn/trigger.md).

## An Ath Cheum

- [Fosgladh is Suidheachadh](./provision.md): sealladh air ais air ceumannan suidheachaidh an clàir stàid deirbhaidh, nan trugairean, is nan tasgan-ùine.
- [Fosgladh Puist-d is Dearbhadh Ainm-làrach](../mail/provision.md): cuir an comas seinn is faighinn puist-d crioptaichte leis na dearbhaidhean-làrach a chaidh a chur an deas gu fèin-ghnìomhach.
