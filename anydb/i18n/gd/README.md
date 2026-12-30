<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliog gus bunait-dàta sgapte AnyDB a dh'fheuchainn" />
    </picture>
  </a>
</p>

# AnyDB

Ann an ùine an eangailein dàimheil, tha na cleachdaichean prìomhach de dh'bhunaitichean-dàta ag atharrachadh bho dhaoine gu ginealaichean.

Aon chriathrag, aon tasg, aon chruthachadh aplacaid – cruthaichear bunaitichean-dàta suidh is seò, agus tha iad a' fàs gun sgòr.

Tha an modh ùr seo de bhunaitichean-dàta gun chrìoch a' briseadh gu dìreach troimhe chruthachd bunait-dàta traidiseanta:

- Micro-bunaitichean ann an àireamhan nach gabh dèiligeadh riutha:

  Tha bunaitichean-dàta traidiseanta a' roinn pròiseasan, cuimhne cho-roinnte is baidean ceangail a rèir instans, agus eadhon nuair a tha iad a' ruith falamh, thathar a' cleachdadh mòran chomharran chomharran.

  An aghaidh nan micro-dàta-bhàsaich gun chrìoch air an cruthachadh aig gach àite, a' còradh airson ùine fhada, 's an t-uidirean air a bhaist gu fìor-thuigse, a' planndachadh aig a' mhuir.

- Dùbhlanachd obrachaidh àrd:

  Mar a tha cosgais leasachaidh a' tuiteam, tha "àit-lìn le aon fhacal" a' bhith àbhaisteach.

  A bhith a' togail àrainneachd do ginealaichean is a' cur foirmleann nan eileag, tha seo a' tighinn gu bhith na chosgais obrachaidh ùr.

  Bunaitichean-dàta, stòradh raon, daimh, teisteanasan, puist-d is ghnìomhan taigh-ama, msaa msaa.

  Tasglannan de sheirbheisean a' dol dhan aghaidh a chèile, cosgais cùraim àrd.

- Leudachadh cuingealaichte:

  Tha planaichean mar [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) air an togail air SQLite is stòradh raon – ged a tha iad a' tòiseachadh aotrom, chan eil ach 10 GB mar chrìoch gach bunait, agus tha sgrìobhadh cuingealaichte gu sreath singilte.

  Aon uair 's gu bheil sruth aon aplacaid air a cruthachadh air an làimh a' leum is gu bheil dàta a' fàs gu tur, bualaidh e ris an t-sùilean àirde cruthachd còmhdach is tairbhe sa bhad.

Feumaidh an t-àm ùr cruthachd ùr.

Chaidh AnyDB a chruthachadh airson seo; air a thogail bho dhùn ann am Rust, taca iomlan airson dàta-bhàsaichean gun chrìoch ann an t-ùine AI.

AnyDB = stòradh raon + bunait-dàta + ruith gun-fhostaire + ghnìomhan taigh-ama + seirbheiseach puist-d + iarrtas teisteanais fèin-ghluasadach + mìneachadh daimh + …

## Buntàistean a' chràithe

### A' cur taic ri dàta-bhàsaichean gun chrìoch is clàran gun chrìoch

Ann an dàta-bhàsaichean traidiseanta, feumaidh gach dàta-bhàsa no clàr ùr tuiseanan ùra is iomadh faile fiosaigeach a chruthachadh sa mhiotagair-fhailean, cothaidhean siostam a mhùthachadh, iomadh MB de dh'umhaireachd a chleachdadh cuideachd ri còrr a ghluasad is làimh-sgrìobhainnean faile; nuair a bhios deichean mhìlean air an cruthachadh, tuitidh am nod.

Ann an AnyDB, is e roimh-phàirtean àireimh an-asgaidh ann an spàs-iuchrach aon-ghnàth a tha gach eagrachadh, dàta-bhàsa is clàr; chan eil failean fiosaigeach air an cruthachadh, is chan eil pròiseis onair no bogsa còrr sguirichte.

Nuair a chreuthtar eagrachadh fola no dàta-bhàsa fola, chan eil ach ~1 KB de mhiota-dhàta air a chur ris air an umhair; nuair a chreuthtar clàr fola, chan eil ach ceudan de bhiota de mhiota-dhàta air an cur ris.

Tha dàta is miota-dhàta air an luchdachadh air iarraidh, air an toirt air falbh gu fèin-ghnàth nuair a tha iad gun chleachdadh: eadhon ma tha milleanan de dhàta-bhàsaichean is clàra a chruthaich gilearan, a' còradh airson ùine fhada anns a' chùl, 's e còrr còrr faisg air neoni nuair nach eil iarraidhean ann, agus freagairt sa bhad nuair a thig iarraidh.

### Aon bhun-chloich a' còmhdhainn an t-siostam gu lèir, cosgais obrachaidh a lughdachadh

Aon ìomhaigh a' giùlan gach comas a dh'fheumas cùl-ghnàth làraich-lìn, air a chur an gnìomh air iarraidh:

- Dàta-bhàsa co-sgaoilte co-mhanaidhte (co-thaobhail ri PostgreSQL, le lorg bheactairean is lorg slàn-ainm a-staigh)
- Leughadh is sgrìobhadh iuchair-luach Valkey, sgriobtannan Lua agus lethbhreacan leughaidh a-mhàin (air an cur an gnìomh air iarrtas)
- Tùs-dhàta co-thaobhail ri S3
- Gun seirbheis: còrr-rèit fincshon
- Obair phlanntaichte co-sgaoilte
- Seirbheiseach puist-d
- Iarrtas fèin-ghnàth air teisteanasan
- Mìneachadh ìomhaigh àrd-oifis

Chan eil feum a bhith a' dearbhadh iuchraichean eadar deich seirbheis cùlaidh taobh a-muigh; faodaidh tu cead, crìoch is toirt air ais le aon bhrùthadh a dhèanamh ann an aon eagrachd.

Le còrr-rèit fincshon gun seirbheis, innse-dhàta-bhàsa is tùs-dhàta co-sgaoilte san aon phròiseis, 's urrainn cosgais còmhradh eadar-seirbheiseach a thoirt air falbh gu dìreach, le leasachadh mòr air co-dhèanamh:

- Cosgais ioma-chur na h-ìomhaigh is muin-neach a thoirt air falbh:

  Ann an seòrsa iom-fhillte traidiseanta, feumaidh fincshon an dàta-bhàsa a lorg tro làmh, comasachadh TLS is pròiseag puil-chèangal (mar as trice 1 gu 5 ms sa chlàr-cnap, gu tric 10 gu 30 ms eadar roinnean no tro gheata HTTP); leughadh/sgrìobhadh tùs-dhàta saicheil leis an fincshon no an dàta-bhàsa tro HTTPS, dearbhadh foirmailte is cur a-steach gheata (10 gu 50 ms gach uair, an t-seargadh geur gu tric 50 gu 150 ms).

  Ma tha beagan lorga air an dàta-bhàsa is aon no dà uair leughadh/sgrìobhadh faile ann an aon iarrtas gnothaich, bheir siubhal eadar-seirbheiseach tro làmh a' chòrr mhìltean gu cearcall gu còrr de mhìltean de mhìlighean.

- Còrr-rèit dìreach a-staigh, luathachadh iomlan-tacsaichte gu mòr:

  Nì AnyDB an còrr-rèit fincshon `workerd` a-staigh, innse-dhàta-bhàsa is tùs-dhàta co-sgaoilte san aon phròiseis, co-roinn an aon `hio` slighe-fhois; nuair a chì fincshon an dàta-bhàsa, tùs-dhàta no gineadair foise air an nod fhèin, siubhail iad tro shlighe a-staigh, gun HTTP, gun chomasachadh geur eile, gun gheata seach.

  Air an nod fhèin, tuitidh aon lorg-dhàta is leughadh/sgrìobhadh tùs-dhàta chun raon 0.1 gu 0.5 ms (tro QUIC air an lìon seach eadar-nod anns a' chùl, chan eil ach 0.5 gu 2 ms).

  An coimeas ri seòrsa iom-fhillte ioma-seirbheis traidiseanta, faodaidh còrr aon stòraidh is còmhradh-dhàta tuiteam 10 gu 50 uair; airson gnìomhan gnìomh is obair gilearan far a bheil lorg iomlan air an dàta-bhàsa, leughadh/sgrìobhadh faile is gineadh gairm air ais ann an aon iarrtas, 's urrainn luathachadh iomlan-tacsaichte 5 gu 20 uair, is tuitidh an t-seargadh geur fo ioma-chomann gu mòr.

### Cosgais stòraidh a' tuiteam gu mòr

- Tùs-dhàta: còd-crioch is sgìonadh sùbhailte iomlan-tacsaichte

  An coimeas ri seachdadh trì-eisimpleir a tha a' cleachdadh 3x cnap, chan eil ach 1.5x aig còd-crioch (cùlan beaga `2+1`, `4+2`) no eadhon 1.25x (cùlan mòra `8+2`, `16+4`), a' sàbhaileadh 50% gu 58%+ den àite tro dhòigh co-dhèanamh a-mhàin.

  Cuir ris `mzstd` is LZ4 sgìonadh sùbhailte iomlan-tacsaichte, air an dèanamh gu lèir ann an Rust; airson logan, JSON is seòrsaichean teacsa, faodaidh tu 50% gu 75% eile a shàbhaileadh (bidh fios, video is dealbhichean air an sgioblachadh gu fèin-ghnàth, gan duilgheadas fho-sgeul).

- Dàta-bhàsa co-sgaoilte: cosgais a tha gu mòr nas ìsle na trì-eisimpleir PostgreSQL traidiseanta

  Mar as trice, bidh PostgreSQL àrd-ìomhaigh a' cleachdadh aon phrìomh is dà leantainn, trì-eisimpleir; faodar dàta clàran, ùrachaidhean is loga a stòradh ann an trì còpan gu lèir.

  Aig an aon àm, chan eil PostgreSQL a' cur sgìonadh luach aonair an sàs ach air raonan mòra os cionn 2 KB (TOAST, le `pglz` no `lz4`); ann an clàran gnothaich cumanta, 's e mòran ràithean beaga, teacsa giorra is ùrachaidhean a th' ann, gun sgìonadh.

  Nì AnyDB sgìonadh iomlan-tacsaichte air clàran is ùrachaidhean mar bhlOCA (teth: LZ4, fuar: `mzstd` le dictionary co-roinneach), agus an uair sin sgrìobhadh gu cnap tro còd-crioch (1.5x no 1.25x), aon thursan a-mhàin a dhìth air an t-air.

  Cothlamhadh sgìonadh is buannachd còd-crioch: eadhon ma tha gnothaich mòr teacsa a' cumail aghaidh (far a bheil TOAST ann an PostgreSQL mu thràth), 's e aon trì gu aon ciar de na trì-eisimpleir traidiseanta a th' air an cnap mar as trice; ma tha mòran ràithean beaga is ùrachaidhean a' cumail aghaidh, faodaidh an cnap tuiteam chun aon ciar gu deicheamh pàirt.

### Thuit fo bhriseadh aon leabharlann, leudachadh còmhsaichte còmhla

- Tòisich beag, chan fheum tu leabharlann a ghluasad nuair a tha an sruth a' bàsachadh:

  Tha bun-ghnàth AnyDB stèidhichte air stòradh gearr co-sgaoilte.

  Bidh leabharlann a chuir thu air dòigh gu luath a' leudachadh gu fèin-ghluasadach eadar phroifilean is nòdan nuair a tha an sruth a' bàsachadh, gun stad no gluais eadar einninsinean.

- Còrr-rèit gun staid:

  Tha a h-uile dàta seasmhach a' fàgail a' chnap aig a' chòrr stòraidh; chan eil ach còrr luathachadh aig an àite as urrainn a chur air falbh aig còrr aig aon àite aig a' nod còrr-rèit.

  Faodaidh còrr-rèit a bhith a' sìneadh no a' tuiteam aig gach àite a-rèir còm; eadhon ma tuitiodh e gu h-atharraichte, chan fheum cnap aig an àite a chur air ais; nuair a bhios an casaid a' dol seachad (15 dhiogan mar as trice, faodar a dhealbhadh), gabhaidh nod eile a chur an gnìomh gu fèin-ghnàth, gun chall gnothach a chaidh a chur an cèill.

- Co-thaobhail ri leudachadh beò:

  Tha còrr-rèit is pòla stòraidh a' cur taic ri leudachadh beò gun stad, gun dhòigh a dh'fheumadh stad, cur a-steach no ath-thogail dàta sean.

  Mar eisimpleir, a' tòiseachadh le 3 mheacanairean gus pòla `2+1` a thogail; nuair a bhios dàta a' fàs is meacanairean ùra air an cur ris, ghabh pòla ùr a chur air a' phròiseas aig an co-mheas `8+2` nas èifeachdaiche, le pòla ùr nas àirde, a' dèanamh gnothachadh dàta ùr gu fèin-ghnàth gu pòla ùr.

  Nuair a bhios feum air meacanairean a-staigh a chur a-mach, cuir pòla aithreachas chun 0; nì an t-air gluasad dàta sean gu pòla ùr le luathachadh fo chòmhrag, a' toirt aghaidh do leughadh/sgrìobhadh beò; nuair a bhios e falamh, ghabh pòla a-staigh a chur a-mach gu sàbhailte.

- Còmhla cùlaig is sgrùdadh beò air fhaicinn:

  Faodaidh cothlamadh dhàta is cruinneachadh sgudail a tha trom air a' chnap a bhith air an toirt a-mach gu meacanairean saor-thrachd neo-ghnàth air an t-air, gun còrr-rèit a ghabhail còrr is bann-tarsgnaidh cnap aig iarraidhean beò, a' cumail còrr seasmhach fo ioma-chomann àrd.

### Còrr-rèit is còrr-dùthchaidh fèin-dhèanta

- Còrr-rèit asynchroun is leabharlann lìon fèin-dhèanta:

  Stèidhichte air [hio](https://atomgit.com/anydb/hio) fèin-dhèanta, a' còmhdach slighe-fhois asynchroun, I/O failean, agus slighean lìon TCP, UDP, TLS, HTTP is QUIC; air Linux, tha `io_uring` air a chur an gnìomh mar as trice le co-thaobhachd `epoll` fèin-ghnàth.

  Architeactar aon-ùrlar gach niùclas, ùrlaran-obrach air an ceangal aon gu aon ri niùclas CPU, gach niùclas a' gabhail an aon slighe-fhois is bogsa còrr air fhaighinn, a' toirt air falbh coinneachadh eadar-niùclas is tionndadh còrr air slighean teth.

  Ann an 11 comhairle eadar-plataform, ann an 103 susbaint bhun-stèidh, tha e ×1.4 nas luaithe na cùrsa-fadainn as trice Rust far-procaisear.

- Cearcallan an-còmhnaidh mòr cha dhèid iad ach beagan chomharran:

  Air Linux, 20,000 ceangal TCP a tha gun chleachdadh a' gabhail a-mhàin 311.2 KiB de bhogsa còrr, a tha 15 bytes gach ceangal.

  Nuair a bhios ceangal gun chleachdadh, nì an siostam a' chòrr-leughadh/sgrìobhadh is còrr-rèit a chur air falbh, chan eil ach comharra beag a' cumail aghaidh air a' phòrt, gun chòrr a chleachdadh barrachd.

  Airson ceanglaichean a tha gun ghuth airson ùine fhada, bidh staid seisean air a chur gu lèir ann an aon phacaid; bidh còrr fiosaigeach air a chur air ais gu siostam-obrach gu ruigsinneach.

  Nuair a thig iarrtas ùr bhon chliant, nì an siostam a dhèanamh beò sa bhad is an làraich a ath-chur, gun bhuaidh air an t-seirbheis.

## Tuigse luath

Aon àithne Docker gus aon nod le cnap-pùdar a thogail (cuir am facal-faire agad an àite an facal-faire sa chòd):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Airson barrachd mu leasachadh ionadail, sgrùdadh fallmachd is cruth-ghnàth Compose, faic [Tàl-Làraich](./deploy/dev.md); airson stàladh cnap-bhunaiteach gu cruinn is cùl àrd-ìomhaigh, faic [Cùl-cruinn](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` airson dìreach am facal-faire àbhaisteach PostgreSQL a shuidheachadh; ma tha feum agad air iuchairan ruigsinn stòraidh-oibseactan S3 a thòiseachadh aig an aon àm, faic [Tòiseachadh agus Stiùireadh Creidseachd](./deploy/init.md).

## Seòladh na Sgrìobhainne

- [Sealladh-farsaing Arsiteactair](./arch/overview.md): suidheachadh sreathach an t-sreath-iomlan, riaghladh ioma-ionadach agus uidheaman amalaichte aon-phròiseis anns gach sreath.
- [Sreath Stòraidh-oibseactan](./arch/storage.md): co-chòrdalachd ri protacal S3, còd dì-lèineachaidh, brùthadh sreathach, leudachadh beòth, ruathar co-sheirm agus sgrìobhadh dìreach air diosg lom.
- [Sreath Bunait-dàta Chonaltraidh](./arch/db.md): co-chòrdalachd ri PostgreSQL, einnsean iuchair-luach stòraidh oibseact-oidhirpeach, tasgadh-bìdh dà-ìre, coimpiutaireachd gun staid agus gnothaichean sgaoilte.
- [Àrainneachd Ruith Fhiancagan agus Seirbheisean Leudachaidh](./arch/runtime.md): àrainneachd ruith fhiancagan `workerd` in-leabaithe, gnìomhan ùineachaidh sgaoilte, post-d, teisteanasan agus rèiteachadh ainmean-ùrlair.
- [Àrainneachd Leasachaidh](./deploy/dev.md): tòiseachadh luath aon-nòd le Docker, dearbhadh seasmhachd, riaghladh ioma-eagrachaidh agus òrdachadh Compose.
- [Clasair Oidhirpeach](./deploy/cluster.md): pacaid stàlaidh binnearach Linux agus stàladh systemd, àrd-ruigsinneachd trì-nòd agus clasair le stòradh is coimpiutaireachd air an sgaradh.
- [Tòiseachadh agus Stiùireadh Creidseachd](./deploy/init.md): facal-faire aon-inneil, tòiseachadh a h-uile einnsean (PostgreSQL agus iuchairan S3) agus ath-mhullachadh an rianadair-rìgh.
- [Roinneadh obrach a’ phlèana smachd agus tòcanan](./deploy/control.md): roinneadh obrach eadar an stòr-dàta agus an eadar-aghaidh HTTP, ùghdarrasachadh dreuchdan dùthchasach agus modail tòcan aonaichte.
- [Cuir PostgreSQL air Bhog agus Ceadan](./pg/provision.md): riaghladh ioma-eagrachaidh ioma-bhunait-dàta, ceadachadh dreuchdan agus leudachaidhean togte.
- [Solar Valkey agus ùghdarrasachadh](./valkey/provision.md), a’ gabhail a-steach [ceangal agus leughadh-sgrìobhadh](./valkey/usage.md), [sgriobt Lua a ruith](./valkey/lua.md), [lethbhreacan leughaidh a-mhàin](./valkey/replica.md) agus [ceasnachadh cleachdaidh](./valkey/metering.md).
- [Cuir Stòradh-oibseactan air Bhog agus Stàladh](./storage/provision.md): pùil stòraidh, iuchairan ruigsinn, ceangal luchd-cleachdaidh agus leudachadh air-loidhne.
- [Cuir Àrainneachd Ruith Fhiancagan air Bhog agus Stàladh](./fn/provision.md): foillseachadh fiancagan, gairmean brosnachaidh agus ceangal taobh a-staigh a' phròiseis.
- [Tagradh Sgrìobhainnean Suidheachaidh](./deploy/config.md): mìneachadh iomlan air `node.nt` agus gach sgrìobhainn `.nt` dreuchd roghnach a bharrachd air caochladairean àrainneachd.
- [Rèiteachadh Ainmean-ùrlair](./dns/provision.md): raointean ùghdarrasach agus clàran, clàran post-d a chruthachadh gu dinimigeach.
- [Awtomaigeachd Teisteanasan](./cert/provision.md): foillseachadh agus ùrachadh fèin-ghluasadach ACME, luchdadh beò agus putadh gu ioma-chrìoch.
- [Seirbheis Post-d](./mail/provision.md): cuir ainm-ùrlair post-d air bhog, DKIM, ath-stiùireadh agus cunntasan cur-puist.

## Togail bho thùs-còd

Ma tha thu airson meud a' bhinnearaich a ghearradh a rèir dreuchd no pàirt a ghabhail ann an leasachadh a' chridhe, faodaidh tu an stòras tùs-fosgailte `anydb` a chlonaich gu dìreach agus a thogail (stàlaich an t-sreath-innealan Rust agus [Bun](https://bun.sh) ro làimh):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Luchdaich a-steach workerd neo-eisimeileach aig an tionndadh glèidhte (feumail airson eisimeileachdan àrainneachd-obrach an aplacaid a rèiteachadh)
./sync.js

# Tog an frithealaiche (anydbd) agus an t-inneal-làimhe (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Tha an togail àbhaisteach a' gabhail a-steach PostgreSQL, S3, stòradh-oibseactan, iuchair-luach sgaoilte, co-sheirm, gnìomhan ùineachaidh, rèiteachadh ainmean-ùrlair agus comasan post-d, agus chan eil feum air Bazel a stàladh. Ma tha thu airson àrainneachd ruith fhiancagan gun fhrithealaiche (`workerd`) a chur a-steach cuideachd, stàlaich Bazel agus cuir comas `worker_workerd` air.

Eisimpleir de thogail neo-eisimeileach a rèir chothlamadh dhreuchd:

```sh
# Togail bun-structair stòraidh a-mhàin (oibseactan, iuchair-luach, co-sheirm agus dùmhlachadh)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Togail PostgreSQL agus geata S3 a-mhàin
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ma tha thu airson pàirt a ghabhail ann an leasachadh agus an t-sreath deuchainnean a ruith, ruith `./init.sh` gus na sgriobtaichean leasachaidh co-roinnte a stàladh, agus an uair sin ruith `./test.sh`; mus tòisich thu air togail, faodaidh tu `./sync.js --dry-run` a chleachdadh gus pasgan an àrainneachd-obrach a sgrùdadh ro làimh. Airson tuilleadh fiosrachaidh mu dhearbhadh àrainneachd-obrach, deuchainnean a rèir modail agus togail far-loidhne, faic [Togail agus Deuchainn ann an Aon Stòras](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Reic co-cheangailte agus leughadh a bharrachd

- [Ìomhaighean oifigeil Docker Hub](https://hub.docker.com/r/anydb/anydb): ìomhaighean ro-thogte airson Linux AMD64 is ARM64.
- [Eagrachadh coimeadaichean is àrainn leasachaidh le aon bhriog](https://github.com/anydb-run/docker): eagrachadh leasachaidh aon-inneal is dà-stòr-dàta, àrainn iompair PostgreSQL thùsail, agus còmhdal-lìn.
- [Paca deuchainn co-chòrdalachd](https://atomgit.com/anydb/compat): dearbhadh co-chòrdalachd ceann-ri-ceann airson dràibhearan fìor is aplacaidean stòr-fosgailte.
- [Àrainn-obrach measaidh coileanaidh](https://atomgit.com/anydb/bench): deuchainnean-mionaid YCSB, TPC-H is luchdan-mheasgaichte stòraidh-oibseactan.
