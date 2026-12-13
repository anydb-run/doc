# Gosodiad Cyfansylledig a Rhyddhau Delweddau AnyDB

Darparu delweddau cyfansylledig aml-architecture ar gyfer AnyDB, clwstwr arddangos lleol a drefnir, a thoffel rhyddhau cyhoeddus.

Mae'r delwedd yn seiliedig ar wrthodiad gweithredol dyleu mwyaf, gan gydbalau maint cyfath a galluoedd ystodol allanol, ac yn barod i gysylltu â chlustwr TiKV i brofi gwasanaethau protocol PostgreSQL, MariaDB a Valkey.

## Eglurhad Rhagor

- `.dockerignore` : rhestr wen cyd-destun adeiladu, yn dim ond caniatáu cynnyrch cyfarch a rhagor osodiant rhagosodol
- `.env` : label delwedd rhagosodol a newidynnau amgylchedd porth mapio gweinydd goel ar gyfer trefniad arddangos
- `Dockerfile` : diffiniad delwedd gweithredol hwyrdd ar gyfer pacio cynnyrch rhyng-architecture
- `Dockerfile.source` : diffiniad adeiladu ffynhonnell aml-gradfa annibynnol ar gyfer amgylchedd heb gyfarch croes
- `dist.js` : sgript cyfarch rhyng-architecture a gosod i storffordd gyhoeddus yn seiliedig ar Bun
- `docker-compose.yml` : ffeil trefni clwstwr arddangos un-nod, yn cysylltu rhagor data cyddal yn fwriadol
- `conf/anydb.nt` : rhwyll osodiant gwasanaeth prif o fewn y cyfansylled, yn cysylltu â nod PD yn yr un rhwydwaith yn rhagosodol
- `conf/pd.toml` : osodiad gwasanaeth PD un-adorannol
- `conf/tikv.toml` : osodiad storio TiKV â rhyngwyneb ail genhedlaeth a TTL ar gael

## Dewis Delwedd a Stratheg Adeiladu

- Defnyddia'r sail weithredol amrywiad dim bwerus [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), yn dim ond cadw llyfrgelloedd gweithredol dyleu mwyaf a thystysgrifau, gan dynnu dehonglydd gorchymyn a rheolydd pecynnau, yn lleihau maint tra'n cadw gallu llwytho dyleu estyniadau PostgreSQL allanol
- Ar y pwyth cyfarch, caiff optimeiddio cysylltu llawn, un adran cyfarch, stratega gwrthod uniongyrchol a thoriad symbolau eu galluogwn; ar ôl cyfarch croes ar y gweinydd goel i gynhyrchu ffeiliau gweithredol dwy-architecture, llwythir yn uniongyrchol i'r delwedd sail
- Yn nhermau llinell sail gorchymynion prosesydd, mae platfformau gwyneb a gweinydd yn gofyn cefnogaeth i setiau gorchymyn AVX2 a AES, tra bod platfformau mewnosodol a gweinyddiau dwysedd uchel yn gofyn cefnogaeth i setiau gorchymyn amgryptio estynedig a vector

## Lansiadu Clwstwr Arddangos

Bydd y trefniad canlynol yn lansio nod trefnu metadata, nod storio allwedd-gwerth dosbarthol a'r gwasanaeth prif ar yr un pryd, gan gysylltu rhagor data cyddal yn uniongyrchol â rhagor gwaith y gweinydd goel, i ffwyddo gwylio ysgrifennu disg a chadw cyflwr ar ôl adeiladu'r cyfansylled eto.

1. Creu rhagor cysylltu cyddal y gweinydd goel a lansio'r clwstwr yn y cefndir:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Perthynas mapio cwl data gweinydd goel a chyfansylled fel a ganlyn:

- Caiff `./data/pd` ei gysylltu at `/pd-data` ar y nod trefnu, i cadw toffaoleg y clwstwr a chyflwr dosynnu amrc yn barhaus
- Caiff `./data/tikv` ei gysylltu at `/tikv-data` ar y nod storio, i cadw data allwedd-gwerth a log is-lefel yn barhaus

3. Gwiriadu cyflwr iechyd y clwstwr a phrobe gwrthodol mewnol:

```bash
# Gweld Cyflwr Gweithrediad a Gwrthod Iechyd y Cyfansylled
docker compose ps

# Gweithredu offer diagnoswcydd mewnol, cadarnhau cysylltedd nod metadata, injan storio a chlywed protocol
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Myned i brob iechyd a byw terfyn rhagosodol
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Cysylltu â phorthi clywed protocol gwahanol ar gyfer brofi darllen a chofnodi:

```bash
# Cysylltu â phorth protocol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Cysylltu â phorth protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Cysylltu â phorth protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Gweld rhagor cyddal, ateb a hailosod data:

```bash
# Gwiriadu ffeiliau data cyddal o dan rhagor cysylltu'r gweinydd goel
ls -lh data/tikv data/pd

# Dim ond ateb ac ehodi'r cyfansylled, cadw data disg y gweinydd goel ar gyfer adferiad nesaf
docker compose down

# Pori rhagor data lleol pan fod angen dehollio clwstwr yn llawn newydd
rm -rf data/pd data/tikv
```

Os mae gweinydd goel wedi galluogwn cyd-destun gwyliwr enwigun annibynnol, ychwanegwch y newidyn `--context` neu allforwch y newidyn amgylchedd cyfatebol cyn gweithredu'r gorchymyn trefni.

## Cyfarch a Rhyddhau i'r Rhwydwaith Cyhoeddus

### Gofynion Amgylchedd

- Gweithrediad Bun sydd ei angen i weithredu'r sgript rhyddhau
- Y gadwyn offer wedi'i osod gyda chyfarwr Rust noson o fersiwn benodol a chymunedau ffynhonnell llyfrgell safonol
- Zig a'r adeiladwr pecynnu ar gyfer cyfarch croes rhyng-architecture
- Amgylchedd injan cyfansylled sydd wedi gwblhau mewngofnodi dilysrwydd i storffordd delweddau cyhoeddus targed yn gynnar

### Broses Rhyddhau Un-Tag

Ar ôl myned i rhagor y cyfansylled, gellir gweithredu rhagolygiad, gosodiad ffurfiol i'r rhwydwaith cyhoeddus neu ddilysrwydd un-architecture lleol yn ôl anghenion:

```bash
cd anydb/docker/anydb

# Rhagolygu'r cyd-destun a adnabyddir, enw storffordd, rhif fersiwn a dilyniad gorchymynion i'w gweithredu
./dist.js --dry-run

# Cyfarch croes cynnyrch dwy-architecture, creu delwedd llwythol gymhlyg a'i gosod i storffordd gyhoeddus
./dist.js

# Dim ond adeiladu delwedd platfform presennol yn lleol ar gyfer dilysrwydd, heb gosod i'r rhwydwaith cyhoeddus
./dist.js --no-push --platforms linux/arm64
```

Eglurhad o opsiynau sgript cyffredin:

- `--image` : gorwedd enw storffordd delwedd targed; os heb ei ddefnyddio, darllenir newidyn amgylchedd neu storffordd rhagosodol cyfrif mewngofnod presennol yn gyntaf
- `--tag` : ychwanegu label delwedd rhyddhau benodedig; yn rhagosodol, rhyddheir label fersiwn, label fersiwn a chrynodeb cyflwyniad a label diweddaraf rhagosodol ar yr un pryd
- `--platforms` : gorwedd rhestr platfformi adeiladu targed; yn rhagosodol yn egin cyfansylcheddau prosesydd PC personol a gweinydd ymwlod cyffredin
- `--glibc` : gorwedd olrhagen fersiwn cydnabodwch leiaf llyfrgell sail targed
- `--context` : penodi enw cyd-destun injan cyfansylled yn fwriadol; os heb ei ddefnyddio, caiff nodi byw eu canfod yn awtomatig un ar un
- `--builder` : gorwedd enw ffenwydd adeiladwr aml-architecture
- `--skip-build` : heidio cam adeiladu cyfarwr, aildefnyddio cynnyrch rhyddhau sydd eisoes yn y rhagor targed lleol i ail-pecynnu
- `--no-push` : cau gweithred gosod i'r rhwydwaith cyhoeddus; ar adeilad un-platfform, llwythir yn uniongyrchol i lyfrgell delweddau lleol
- `--dry-run` : dim ond argraffu canlyniadau dadansoddi a chynllun gorchymynion, heb ddeffro cyfarch go iawn neu gosod delwedd

### Adeiladu Ffynhonnell Aml-Graddfa Annibynnol

Yn amgylchedd cydgylchedd parhaus heb gyfarwr croes wedi'i osod yn gynnar, gellir gweithredu ffeil disgrifiad aml-gradfa safonol o'r rhagor gwreiddiol o'r gweithle cod i gwblhau pecynnu a gosod:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
