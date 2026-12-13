# Orchestreiddio Cynhwysyddion AnyDB ac Amgylchedd Datblygu Lleol

Gosodiadau orchestreiddio cynhwysyddion ar gyfer cychwyn clwstwr arddangos AnyDB yn gyflym a chreu amgylchedd datblygu a dadfygio lleol un-stop, gyda mowntiadau cyfaint data hydrefol sy'n gweithio allan y blwch a mynediad adeiledig i'r bwrdd gweinyddu.

## Cloni'r Cynnulliad Gweithredu

Clonwch y cyfeiriadur gweithredu o'r cynnulliad cod cyhoeddus i ddechrau ar unwaith—does dim angen lawrlwytho'r cynnulliad cod llawn:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Ar rwydweithiau sy'n seiliedig yn Tsieina, gallwch hefyd glonio o'r ffynhonnell AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Trosolwg o'r Cyfeiriaduron

- `.env.example`: Ffeil enghraifft o newidynnau amgylchedd ar gyfer y clwstwr arddangos, gan gynnwys tagiau delweddau rhagosodedig, portiau host wedi'u mapio'n loopback, a chredydau enghraifft
- `docker-compose.yml`: Ffeil orchestreiddio ysgafn ar gyfer y clwstwr arddangos sy'n cychwyn y trefnydd metaddata, nodau storio allwedd-gwerth, a'r prif wasanaeth yn dilyn ei gilydd
- `conf/anydb.nt`: Templed cyfluniad y prif wasanaeth y tu mewn i'r cynhwysydd, a gyfluniwyd yn rhagosodedig i gysylltu â'r trefnydd yn yr un rhwydwaith ac i ddatgelu portiau protocol cydnawsedd
- `conf/pd.toml`: Cyfluniad trefnydd metaddata un-atgynhyrch
- `conf/tikv.toml`: Cyfluniad storio gwasgaredig gyda rhyngwynebau genhedlaeth yr ail a glanhau seiliedig ar TTL wedi'i alluogi
- `conf/pgadmin/servers.json`: Rhestr rag-gyfluniadol o baramedrau cysylltu heb gyfrinair; mae cyfrineiriau mewngofnodi'r cefndir yn cael eu chwistrellu'n awtomatig drwy newidynnau amgylchedd
- `dev/docker-compose.yml`: Ffeil orchestreiddio ar gyfer datblygu a dadfygio lleol sy'n ychwanegu gwasanaeth bwrdd gweinyddu heb fewngofnodi uwchben y clwstwr arddangos
- `dev/up.js`: Sgript un-clic i gychwyn allweddi a iaith y system, ac yna lansio'r holl wasanaethau datblygu
- `dev/down.js`: Sgript i roi'r gorau i'r clwstwr datblygu; mae cyfeiriaduron data hydrefol lleol yn cael eu cadw'n rhagosodedig

## Amgylchedd Datblygu Lleol Un-Clic

Delfrydol ar gyfer datblygu lleol bob dydd a phrofi integreiddio; mae'n cychwyn y nod metaddata, y peiriant storio, y prif wasanaeth, a'r bwrdd gweinyddu adeiledig ar yr un pryd:

```bash
cd dev
./up.js
```

Mae'r sgript cychwyn yn gwneud y gosodiadau canlynol yn awtomatig:

- Ar y tro cyntaf, mae'n cynhyrchu ffeil cyfluniad amgylchedd lleol y gall y defnyddiwr cyfredol ei darllen yn unig, gan ysgrifennu cyfrineiriau cysylltu ar hap ar gyfer y gronfa ddata a'r storfa cefndir er mwyn cadw credydau allan o argymhellion llinell gorchymyn neu hanes y cynnulliad
- Fe ddetektir yn awtomatig iaith rhyngwyneb system weithredol y gwesteiwr ac yn ei ysgrifennu i'r dewisiadau console, gan ddileu'r angen i newid ieithoedd â llaw na rhoi manylion mewngofnodi console
- Mae cofnod cysylltiad wedi'i gynllunio ymlaen llaw yn y console, felly gallwch agor rhyngwyneb rheoli'r gronfa ddata a'r tablau'n uniongyrchol heb lenwi cyfeiriadau gwesteiwr na phaswyddau cronfa ddata â llaw
- Unwaith y bydd y cychwyn wedi'i gwblhau, agorir porwr yn awtomatig mewn amgylcheddau bwrdd gwaith i agor y console, a phrintir holl gynnwys cysylltu protocoli ynghyd â phaswd mynediad y cach

Disgrifiadau paramedrau cyffredin:

- `--pull`: Tynnwch y dellwedd ddiweddaraf o'r cofrestr gyhoeddus cyn cychwyn
- `--no-open`: Neidio o agor ffenestr porwr yn awtomatig ar ôl i'r cychwyn a'r gosodiad iaith gael eu cwblhau
- `--context`: Nodwch enw cyd-destun y peiriant cynhwysydd yn benodol; os caiff ei hepgor, canfyddir y daemoniau sydd ar gael yn awtomatig
- `--lang`: Gorsafnwch god iaith y rhyngwyneb â llaw; os caiff ei hepgor, mae'n cyd-fynd yn awtomatig ag iaith system y gwesteiwr

Rhowch ben i'r clwstwr datblygu:

```bash
# Rhowch ben a thynnu'r cynhwysyddion yn unig; cadir ddata parhaol a gosodiadau paswd lleol
./down.js

# Rhowch ben i'r cynhwysyddion a chliriwch hefyd y cyfeiriadur data parhaol
./down.js --clean
```

## Cychwyn y Clwstwr Dema

Mae'r trefniadaeth ganlynol yn addas ar gyfer gwirio lleiafol neu brofion gweinydd, gan fowntio cyfeiriaduron parhaol yn benodol i gyfeiriadur gweithio'r gwesteiwr:

1. Crëwch y cyfeiriadur mowntio parhaol a chychwyn yn y cefndir:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mae mapio cyfaint data o'r gwesteiwr i'r cynhwysydd fel a ganlyn:

- `./data/pd` wedi'i fowntio i gyfeiriadur y cynhwysydd trefnydd `/pd-data`, gan gadw topoleg y clwstwr a chyflwr stamp amser yn barhaol
- `./data/tikv` wedi'i fowntio i gyfeiriadur y cynhwysydd storio `/tikv-data`, gan gadw data allwedd-gwerth sylfaenol a logiau yn barhaol

Mae'r trefniadaeth dema'n rhwymo i gyfeiriadur cylchdroi'r gwesteiwr yn unig yn ddiofyn ac yn galluogi mynediad profi cyflym lleol heb fanylion mewngofnodi trwy newidynnau amgylchedd; i'w agor i'r cyhoedd neu'i gyflwyno i gynhyrchu, cyfeiriwch at y ffeil amgylchedd enghraifft i gonfiguro manylion mynediad yn annibynnol a dileu'r fanwl heb fanylion mewngofnodi.

3. Gwiriwch statws y clwstwr a prawf pwyntiau terfyn:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Cysylltwch â phob porth protocol cydnawsedd ar gyfer profiad:

```bash
# Cysylltwch â phorth protocol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Cysylltu â phort protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Cysylltu â phort protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Gwiriwch ysgrifennu disgiau, stopiwch, neu ailosodwch ddata:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Cod ffynhonnell a Rhyddhadau Cyhoeddus y Delwedd

Mae delweddau amser rhedeg ysgafn aml-architektur yn cael eu pecynnu ar sail amgylchedd amser rhedeg dynamig, heb fuddugoliaeth, sy'n seiliedig ar Debian. Mae'r sgriptiau adeiladu a'r ffeiliau disgrifio cyfatebol yn cael eu cynnal yn is-ddosrwydd pecynnu cynhwysydd y prif repo ffynhonnell: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) a [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
