# Suidheachadh Soitrich is Foillseachadh Ìomhaighean AnyDB

A' toirt seachad ìomhaighean soitrich ioma-argamaid, cruinneachadh eagar taisbeanaidh ionadail, agus innealan foillseachaidh eadar-lìn phùbail airson AnyDB.

Tha an ìomhaigh stèidhichte air ceàrnag ruith-ama dinimiseach as lugha, a' cothlamadh meud teann ri comas leudachaidh sheacharra, deiseil as a' bhogsa airson ceangal ri cruinneachadh TiKV agus eòlas air seirbheisean aont PostgreSQL, MariaDB is Valkey.

## Mìneachadh Earrachan

- `` `.dockerignore`: Liosta geal co-theacsa togail, a' cheadachadh a-mhàin toraidhean iompadaidh is earrachan cur-ràta àbhaisteach``
- `` `.env`: Clàran ìomhaigh àbhaisteach is caochladairean àrainneachd port-mapadh òise airson an eagar taisbeanaidh``
- `` `Dockerfile`: Mìneachadh ìomhaigh ruith-ama saor airson pacadh toraidhean ioma-argamaid``
- `` `Dockerfile.source`: Mìneachadh togail tùis-iarrtais ioma-then euslaichte airson àrainneachd gun iompadh-eadar-argamaid``
- `` `dist.js`: Sgrìobhainn iompaidh ioma-argamaid stèidhichte air Bun, a' put gu stòr eadar-lìn phùbail``
- `` `docker-compose.yml`: Faile eagar cruinneachaidh taisbeanaidh aon-nòda, a' glacadh earrachan dàta maireannaich gu dearbhte``
- `` `conf/anydb.nt`: Teamplaid cur-ràta seirbheis phrìomhach anns an soitrich, le nòdan PD san eadar-lìon aon-usha mar an àbhaist``
- `` `conf/pd.toml`: Cur-ràta seirbheis PD le aon-èisteachd``
- `` `conf/tikv.toml`: Cur-ràta stòraidh TiKV le eadar-aghaidh an dara ginealach is TTL air``

## Taghadh Ìomhaigh is Siostam Togail

- Tha am bonn ruith a' cleachdadh an t-seòrsa neo-phrìobaid [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), a' cumail a-mhàin na leabharlannan dinimiseach as lugha is teistasan, a' toirt air falbh mìneachairean àraimn is stàlraichean pacaid, a' lùghdachadh a' mheid ach a' cumail comas leudachadh seacharra PostgreSQL a luchdachadh gu dinimiseach
- Aig ùine iompaidh, thèid optimisation ceangail gu lèir, aonad iompaidh aon, poileasaidh stad tuiseal is gearradh comharran a chur an gnìomh; às dèidh iompadh-eadar-argamaid air an òise a chruthachadh nan cruthan-eileamaid ioma-argamaid, thèid sin a chur gu dìreach a-steach don ìomhaigh bhonndu
- Ann an bun-loidhne stiùiriche, feumar taic airson seata-ordughan AVX2 is AES air foirmealan deasg is seirbheise, agus taic airson seata-ordughan crioptaraidh leudach is vector air foirmealan ann-usb is seirbheiseach àrd-dùmhlachd

## Tòisich air an Cruinneachadh Taisbeanaidh

Thèid an t-eagar a leanas nòd seilbhidh meata-dhàta, nòd stòraidh iuchair-luach sgaoilte, is a' phrìomh-sheirbheis a thogail aig an aon àm, agus na h-earrachan dàta maireannaich a ghlacadh gu dìreach gu earrach-obrach an òise, gus sgrùdadh sgrìobhadh diosca a dhèanamh furasta agus staid a chumail às dèidh an soitrich a thogail a-rithist.

1. Cruthaich earrachan glacadh maireannach an òise agus tòisich air a' chruinneachadh sa chùl:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Seo mapadh dàta-rolan òise gu soitrich:

- `` `./data/pd` glacadh gu `/pd-data` an nòd seilbhidh, airson stòradh maireannach toposaid a' chruinneachaidh is staid stàmp-ùine``
- `` `./data/tikv` glacadh gu `/tikv-data` an nòd stòraidh, airson stòradh maireannach dàta iuchair-luach is loian bonnarach``

3. Sgrùd slàinte a' chruinneachaidh is snaidhmean probe a-staigh:

```bash
# Faic staid ruith an soitrich is sgrùdadh slàinte
docker compose ps

# Runn innealan deighinios a-staigh, dearbhaich ceangal nòd meata-dhàta, eidsin stòraidh is luisneach aont
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Fosgail snaidhmean slàinte is beatha an roinn rianachd
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Ceangail ris na portaichean luisneach aont airson eòlas leugh-sgrìobh:

```bash
# Ceangail ris a' phort aont PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Ceangail ri port pròtacail MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Ceangail ri port pròtacail Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Seall am fo-luchd seasmhach, stad is ath-shuidhich an dàta:

```bash
# Dèan sgrùdadh air faidhlichean dàta seasmhaich fo an fho-luchd ceangailte air an òstair
ls -lh data/tikv data/pd

# Stad is thoir an container a-mach a-mhàin, an dàta-dascaidh an òstair a chumail airson ath-ghabhail an ath-thuras
docker compose down

# Glan am fo-luchd dàta ionadail nuair a tha ath-thòiseachadh slàn a' chlàstar riatanach
rm -rf data/pd data/tikv
```

Ma tha co-theacs daemon le ainm neo-eisimeileach air an òstair, cuir a-steach an t-argamaid `--context` no àirich an caochladair àrainneachd co-fhreagair roimhe gu bheil na h-òrdughan cruinneilteachd a' ruith。

## Co-dhèan agus leasaich chun an lìon pooblach

### Feumalachdan an àrainneachd

- An rèiteachd-ruith Bun a tha riatanach airson an sgeòil leasachaidh a ruith
- Cruthachadh suite-innealan a shuidhich an t-seachdaineachan co-dhèanaiche Rust den tùs aig a' bharainn sònraichte le pàirtean tùs an stòrais-lìonra inbheach
- Zig is togadair-lùbair airson co-dhèanadh eadar-structar
- Àrainneachd einnsean container far a bheil dearbhadh-loghadh an stòrais ìomhaighean pooblach air a chrìochnachadh roimhe

### Pròiseas leasachaidh le aon bhuanna

An dèidh dol a-steach don fho-luchd container, faodaidh tu ro-shealladh, putadh poiblach foirmileach no dearbhadh aon-structar ionadail a ruith mar a dh'fheumas tu:

```bash
cd anydb/docker/anydb

# Ro-shealladh air a' cho-theacs a chomharrachadh, ainm an stòrais, àireamh a' bharainn is an t-siudh chumhachd a tha ri ruith
./dist.js --dry-run

# Co-dhèan toradh dà-structar gu h-eadar-structar, dèan ìomhaigh liosta-mheasgaichte is put a stòras pooblach
./dist.js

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
- `--dry-run`: thoir a-mach toraidhean an parsaidh is phlan nan àireamhan a-mhàin, gun a bhith a' toirt thairbh co-dhèan fìor no putadh ìomhaighe

### Togail iom-obrach à tharsainn-labhairt neo-eisimeileach

Ann an àrainneachd cuingilheach leantainneach gun cho-dhèanaiche eadar-structar ro-mhàth, faodaidh tu faidhle-mìneachaidh iom-obrach inbheach a ruith bhon fho-luchd freumh an t-seòrsa-innleachaidh gus am paca is a' phutadh a chrìochnachadh:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
