# Togail ìomhaighean aonadach AnyDB is foillseachadh poblach

Tabhainn soilleireachaidhean ìomhaighean aonadach ioma-structar airson AnyDB, rèiteachaidhean seirbheis bhunaiteach, agus uidsichean tionalaidh is cur-a-mach fèin-ghluasadach.

Tha an ìomhaigh air a phacadh air bonn ruith-dinamach a tha cho beag 's ghabhar, a' cumail comas luchdachadh modularan earrachaidh a-muigh gu dinimigeach fhad 's a tha e a' lughdachadh meud. Faodar a cheangal ri cruinneachadh stòrais earrach-aodach sgaoilte dìreach às a' bhogsa, a' toirt seirbheisean protocol co-fhreagarrach.

## Mìneachadh Earrachan

- `.dockerignore`: Liosta geal co-theacsa togail – chan eil ach toraidhean tionalaidh-chothromach is pasgan ri-ràtaidh àbhaisteach a' faighinn cead
- `` `Dockerfile`: Mìneachadh ìomhaigh ruith-ama saor airson pacadh toraidhean ioma-argamaid``
- `` `Dockerfile.source`: Mìneachadh togail tùis-iarrtais ioma-then euslaichte airson àrainneachd gun iompadh-eadar-argamaid``
- `dist.js`: Sgriobh tionalaidh ioma-structar stèidhichte air Bun, cur-a-mach do stòr poblach agus co-aontachadh duilleag-mìneachaidh
- `conf/anydb.nt`: Taisbeanal ri-ràtaidh seirbheiseachail àbhaisteach a tha air a phacadh san ìomhaigh

## Tòiseachadh luath cruinneachaidh aonadan

Tha an stòras cur an gnìomh an urra ri bhith a' togail agus a' foillseachadh ìomhaighean PD, TiKV. Chan eil ìomhaigh AnyDB a' pacadh ach a frithealaiche, a neach-cleachdaidh agus na suidheachaidhean àbhaisteach. Faodar a' chlàr-taice a thòiseachadh le bhith a' clonadh an stòrais cur an gnìomh.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Tòisich a' chlàr-taice taisbeanaidh as sìmplidhe (thèid an dàta a chumail ann an ./data/pd agus ./data/tikv)
./up.js

# No tòisich àrainneachd leasachaidh aon-bhrùghaidh ionadail aig a bheil consol pgAdmin gun fhacal-faire agus consol phpMyAdmin (gluaisidh i gu fèin-obrachail a rèir cànan an t-siostaim)
./dev.js
```

Nuair nach eil GitHub ri fhaighinn, faodar an seòladh AtomGit a chleachdadh airson cluineadh: `https://atomgit.com/anydb/docker.git`. Airson tuilleadh fiosrachaidh mu phasgan is roghainnean, chì [stòr-cur-a-muigh aonadan](https://github.com/anydb-run/docker).

## Taghadh Ìomhaigh is Siostam Togail

- Tha an bonn ruith a' cleachdadh eadar-aghaidh neo-ùghdhrach [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), a' cumail nan leabharlannan dinimigeach ruith as lugha is teistasan a-mhàin, a' toirt air falbh mìnichear-òrdugh is riaghailteachair pàigeadan, fhad 's a tha e a' cumail comas luchdachdh earrachaidhean a-muigh gu dinimigeach
- Aig ùine iompaidh, thèid optimisation ceangail gu lèir, aonad iompaidh aon, poileasaidh stad tuiseal is gearradh comharran a chur an gnìomh; às dèidh iompadh-eadar-argamaid air an òise a chruthachadh nan cruthan-eileamaid ioma-argamaid, thèid sin a chur gu dìreach a-steach don ìomhaigh bhonndu
- Ann an bun-loidhne stiùiriche, feumar taic airson seata-ordughan AVX2 is AES air foirmealan deasg is seirbheise, agus taic airson seata-ordughan crioptaraidh leudach is vector air foirmealan ann-usb is seirbheiseach àrd-dùmhlachd

## Co-dhèan agus leasaich chun an lìon pooblach

### Feumalachdan an àrainneachd

- An rèiteachd-ruith Bun a tha riatanach airson an sgeòil leasachaidh a ruith
- Cruthachadh suite-innealan a shuidhich an t-seachdaineachan co-dhèanaiche Rust den tùs aig a' bharainn sònraichte le pàirtean tùs an stòrais-lìonra inbheach
- Zig is togadair-lùbair airson co-dhèanadh eadar-structar
- Àrainneachd einnsean container far a bheil dearbhadh-loghadh an stòrais ìomhaighean pooblach air a chrìochnachadh roimhe

### Pròiseas leasachaidh le aon bhuanna

An dèidh a dhol a-steach don phasgan-pacadh ìomhaighe, faodar eadar-aghaidh, cur-a-mach oifigeil poblach, ùrachadh duilleag-mìneachaidh a-mhàin, no dearbhadh aon-structar ionadail a dhèanamh a rèir feum:

```bash
cd anydb/docker/anydb

# Ro-shealladh air a' cho-theacs a chomharrachadh, ainm an stòrais, àireamh a' bharainn is an t-siudh chumhachd a tha ri ruith
./dist.js --dry-run

# Tionalaidh-chothromach toraidhean dà-structar, dèan ìomhaigh lìosta measgaichte, cuir a-mach do stòr poblach is co-aontaich duilleag-mìneachaidh Bheurla
./dist.js

# Co-aontaich duilleag-mìneachaidh Bheurla stòr do Docker Hub a-mhàin, gun a bhith a' tionndadh no a' cur a-mach ìomhaigh
./dist.js --readme-only

# Tog ìomhaigh an structair làithreach sa bhaile a-mhàin airson dearbhadh, gun putadh chun an lìon poiblach
./dist.js --no-push --platforms linux/arm64
```

Mìneachadh air roghainnean cumanta an sgeòil:

- `--image`: cuir an àite ainm stòrais ìomhaighean san amharc, nuair nach eil air a chur, gabh caochladair àrainneachd no stòras àileagan an acaunt a tha air a logadh a-steach a-rèir na prìomhaireachd
- `--tag`: cùm tag ìomhaighe a' leasachaidh a shuidhich, gu àileagan cuir a-mach tag barainn, tag barainn le geàrr-chunntas cùm-pàighe is tag mu dheireadh àileagan aig an aon àm
- `--platforms`: cuir an àite liosta nan cruthan-togail san amharc, gu àileagan còmhas structaran pròiseasair cumanta air PC is òstair sgàin
- `--glibc`: cuir an àite earbsan barainn as ìsle co-chòrdail an stòrais-lìonra bunasach san amharc
- `--context`: seòl ainm co-theax einnsean container gu soilleir, nuair nach eil air a chur, lorg aon-à-àon a' chnothain bheidh chruinn
- `--builder`: cuir an àite ainm eisimpleir togadair ioma-structar
- `--skip-build`: leum an t-atharrachadh togail a' cho-dhèanaiche, cleachd na toradh leasachaidh a tha ann mu thràth san fho-luchd targaid ionadail gu dìreach airson an pacach a dhèanamh a-rithist
- `--no-push`: dhùn an gnìomh putadh poiblach, nuair a thogaidh tu aon phlata-form, luchdaich a-steach gu dìreach san stòras ìomhaighean ionadail
- `--readme`: Sònrachadh follaiseach slighe doiceas airson duilleag-mìneachaidh stòr Docker Hub a bhith ga ùrachadh (gu àbhaisteach, cleachd doiceas freumh stòr-cur-a-muigh an toiseach; nuair a thèid an t-sìneadh a bhriseadh, till air ais chun a' phrìomh-shreath Bheurla a-staigh)
- `--readme-only`: Co-aontaich duilleag-mìneachaidh stòr Docker Hub a-mhàin, leum thar tionalaidh is cur-a-mach ìomhaighe
- `--no-readme`: An dèidh an ìomhaigh a chur a-mach, leum thar co-aontachadh duilleag-mìneachaidh stòr Docker Hub
- `--dry-run`: thoir a-mach toraidhean an parsaidh is phlan nan àireamhan a-mhàin, gun a bhith a' toirt thairbh co-dhèan fìor no putadh ìomhaighe

### Togail iom-obrach à tharsainn-labhairt neo-eisimeileach

Ann an àrainn co-aontachaidh leantainneach far nach eil tionaladair-chothromach air a chur ann ro-làimh, faodar an t-eadar-aghaidh ioma-ghiùlain àbhaisteach a ruith ann am pasgan freumh farais-còd a' chiad ùine gus an cur-pacadh is cur-a-mach a chrìochnachadh:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
