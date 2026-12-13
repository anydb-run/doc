# Sefyll a chyhoeddi delweddau cynhwysydd AnyDB ar y rhyngrwyd cyhoeddus

Darperir diffiniadau delweddau cynhwysydd aml-adeilad ar gyfer AnyDB, cyfluniadau gwasanaethau sylfaenol a thulliau cyfleu awtomatig ar gyfer compilio a phwsho.

Mae'r delwedd wedi'i phacio ar sail sylfaen weithredol ddeinamig syml iawn; er ei bod yn lleihau maint, mae'n cadw'r gallu i lwytho modwlau estyniad allanol yn ddeinamig. Ar ôl ei hagor, gall gysylltu'n uniongyrchol â chlystyrau storio allwedd-gwerth dosbarthiedig a darparu gwasanaethau sy'n cydymffurfio â'r protocolau perthnasol.

## Eglurhad Rhagor

- `.dockerignore`: rhestr gwyn cyd-destun bacio, sy'n caniatáu dim ond cynnyrch compilio croes a'r cyfeiriadur cyfluniadau rhagosodedig
- `Dockerfile` : diffiniad delwedd gweithredol hwyrdd ar gyfer pacio cynnyrch rhyng-architecture
- `Dockerfile.source` : diffiniad adeiladu ffynhonnell aml-gradfa annibynnol ar gyfer amgylchedd heb gyfarch croes
- `dist.js`: sgript compilio ar draws adeiladau, pwsho i storfeydd cyhoeddus a chysoni tudalen gyflwyniad ar sail Bun
- `conf/anydb.nt`: templed cyfluniad gwasanaethwr rhagosodedig a gynnwysir yn y delwedd

## Cychwyn cyflym clystyrau cynhwysyddion

Mae'r amgylchedd datblygu un-clic lleol ar gyfer profi dyddiol, trefniadau arddangos a phanel rheoli wedi'i drosglwyddo i adfeiliad unigol ar wahân. Cloniwch yr adfeiliad gosod hwn yn uniongyrchol i'w gychwyn:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cychwyn clystywr arddangos ysgafn (mewngludiad awtomatig o ./data/pd a ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Neu defnyddiwch y sgript datblygu a gwallgynnal un-clic i gychwyn yr amgylchedd lleol cyflawn sy'n cynnwys panel rheoli mewnol
cd dev && ./up.js
```

Os na ellir cyrchu GitHub, gellir defnyddio cyfeiriad AtomGit i'w gloni: `https://atomgit.com/anydb/docker.git`. Am fwy o wybodaeth am gyfeiriaduron a dewisiadau, gweler [Adfeiliad Gosod Cynhwysyddion](https://github.com/anydb-run/docker).

## Dewis Delwedd a Stratheg Adeiladu

- Mae'r sylfaen weithredol yn defnyddio newidig heb hawliau arbennig o [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), sy'n cadw dim ond y llyfrgelloedd dynamig weithredol a'r tystysgrifau mwyaf sylfaenol, gan ddileu'r dehonglydd gorchymyn a'r rheolydd pecynnau, ond yn dal i gadw'r gallu i lwytho estyniadau allanol yn ddeinamig
- Ar y pwyth cyfarch, caiff optimeiddio cysylltu llawn, un adran cyfarch, stratega gwrthod uniongyrchol a thoriad symbolau eu galluogwn; ar ôl cyfarch croes ar y gweinydd goel i gynhyrchu ffeiliau gweithredol dwy-architecture, llwythir yn uniongyrchol i'r delwedd sail
- Yn nhermau llinell sail gorchymynion prosesydd, mae platfformau gwyneb a gweinydd yn gofyn cefnogaeth i setiau gorchymyn AVX2 a AES, tra bod platfformau mewnosodol a gweinyddiau dwysedd uchel yn gofyn cefnogaeth i setiau gorchymyn amgryptio estynedig a vector

## Cyfarch a Rhyddhau i'r Rhwydwaith Cyhoeddus

### Gofynion Amgylchedd

- Gweithrediad Bun sydd ei angen i weithredu'r sgript rhyddhau
- Y gadwyn offer wedi'i osod gyda chyfarwr Rust noson o fersiwn benodol a chymunedau ffynhonnell llyfrgell safonol
- Zig a'r adeiladwr pecynnu ar gyfer cyfarch croes rhyng-architecture
- Amgylchedd injan cyfansylled sydd wedi gwblhau mewngofnodi dilysrwydd i storffordd delweddau cyhoeddus targed yn gynnar

### Broses Rhyddhau Un-Tag

Ar ôl mynd i mewn i gyfeiriadur pacio'r delwedd, gellir, yn ôl yr angen, gynnal rhagolwg, pwsho swyddogol i'r rhyngrwyd cyhoeddus, diweddaru'r dudalen gyflwyniad yn unig, neu brofi ar un adeilad yn lleol:

```bash
cd anydb/docker/anydb

# Rhagolygu'r cyd-destun a adnabyddir, enw storffordd, rhif fersiwn a dilyniad gorchymynion i'w gweithredu
./dist.js --dry-run

# Compilio croes cynnyrch ar gyfer dau adeilad, creu delwedd â rhestr gymysg, pwsho i storfeydd cyhoeddus a chysoni'r dudalen gyflwyniad Saesneg
./dist.js

# Dim ond cysoni'r dudalen gyflwyniad Saesneg o'r stôr i Docker Hub, heb ysgogi compilio na phwsho'r delwedd
./dist.js --readme-only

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
- `--readme`: nodi'n benodol y llwybr dogfen i'w ddefnyddio i ddiweddaru tudalen gyflwyniad storfeydd Docker Hub (fel arfer, defnyddir y ddogfen wreiddiol yn adfeiliad y gosod yn flaenoriaethol; os yw'n rhoi dros y terfyn, dychwelir i'r ddogfen ffynhonnell Saesneg fewnosodedig)
- `--readme-only`: dim ond cysoni a diweddaru tudalen gyflwyniad storfeydd Docker Hub, gan neidio dros y compilio a phwsho'r delwedd
- `--no-readme`: ar ôl pwsho'r delwedd, neidio dros gysoni tudalen gyflwyniad storfeydd Docker Hub
- `--dry-run` : dim ond argraffu canlyniadau dadansoddi a chynllun gorchymynion, heb ddeffro cyfarch go iawn neu gosod delwedd

### Adeiladu Ffynhonnell Aml-Graddfa Annibynnol

Mewn amgylcheddau integreiddio parhaus heb gompiliwr croes wedi'i osod ymlaen llaw, gellir rhedeg y ffeil disgrifiadol aml-gam safonol yn nhybrwyn y gwaithgornel god brifol i gwblhau pacio a phwsho:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
