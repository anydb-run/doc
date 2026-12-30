<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg" width="100%" alt="Кликните да испробате дистрибуирану базу података AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

У ери вештачке интелигенције, главни корисници база података прелазе са људских бића на агента.

Један разговор, један задатак, једно генерисање апликације – база података се креира било где и било када и непрекидно расте.

Овај нови модел безграничних база података директно руши традиционалну архитектуру база података:

- Неиздржива огромна количина микро-база података:

  Традиционалне базе података по инстанци додељују процесе, заједничку меморију и базен веза; чак и празан инстанс заузима значајну количину меморије.

  Suочени s neograničenim brojem mikrobaza koje se mogu u svakom trenutku kreirati, a zatim dugo ostati neaktivne, hardverski resursi su

- Комплексност операције је висока:

  Како се трошкови развоја стално смањују, „једном реченицом направити сајт“ постаје норма.

  Подешавање средине за агента и конфигуришење кључева постаје нови оперативни трошак.

  Базе података, објектно складиште, домени, сертификати, пошта и закажани задаци, и тако даље и даље.

  Више независних услуга које раде свака сама за себе, а трошак одржавања је висок.

- Ограничена скалирабилност:

  Решења попут [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) изграђена су на SQLite-у и објектном складишту; иако су лака за почетак, максималан капацитет једне базе износи само 10 GB, а уписи су ограничени једном тачком и серијским протоком.

  Чим апликација створена на лету доживи експлозиван раст саобраћаја и података, брзо се упира у архитектурски plafon капацитета и пропусне способности.

Ново доба захтева нову архитектуру.

AnyDB je stvoren upravo za to – izgrađen od nule na Rustu, kao svestrani temelj prilagođen dobu veštačke inteligencije koji podržava neograničen broj baza podataka.

AnyDB = објектно складиште + база података + безсерверски рантим за функције + закажани задаци + мејл сервер + аутоматско издавање сертификата + DNS резолуција + …

## Предности архитектуре

### Podrška za neograničen broj baza podataka i tabela

Kod konvencionalnih baza podataka svaka nova baza ili tabela zahteva kreiranje novog direktorijuma i više fizičkih datoteka u sistemu datoteka, kopiranje sistemskih direktorijuma, zauzimanje nekoliko MB disk prostora uz značajan utrošak memorije i ručica datoteka – pri desetinama hiljada objekata čvor postaje nestabilan.

U AnyDB-u svaka organizacija, baza podataka i tabela predstavljaju samo lak numerički prefiks u ujednačenom prostoru ključeva – ne kreiraju se fizičke datoteke niti se dodeljuju nezavisni procesi ili fiksni memorijski pool.

Kreiranje prazne organizacije ili prazne baze podataka dodaje na disku samo oko 1 KB metapodataka; prazna tabela dodaje samo nekoliko stotina bajtova metapodataka.

Podaci i metapodaci se učitavaju po potrebi i automatski izbacuju u neaktivnom stanju: čak i ako u klasteru leže stotine hiljada baza i tabela koje su agenti kreirali i dugo nisu aktivni, trošak memorije bez zahteva je blizu nule, a po dolasku zahteva odgovor je trenutni.

### Једна основа покрива цео стек и смањује трошкове одржавања

Једна слика садржи комплетне компоненте позадинског система веб-сајта, које се омогућавају по потреби:

- Distribuirana relacionalna baza podataka (kompatibilna sa PostgreSQL, ugrađena vektorska i punotekstualna pretraga)
- Valkey за читање и писање кључ-вредности, Lua скрипте и само за читање реплика
- Objektno skladište kompatibilno sa S3
- Serverless okruženje za izvršavanje funkcija
- Distribuirani planirani zadaci
- Server za elektronsku poštu
- Automatizovano izdavanje sertifikata
- Autoritativno rešavanje domena (DNS)

Уједињено управљање овлашћењима, лимитима и повлачењима свих услуга у оквиру једне организације.

Sprezanjem serverless okruženja za funkcije, engine-a baze podataka i objektnog skladišta u istom procesu direktno se eliminišu troškovi međusluge komuniciranja, što donosi značajno poboljšanje performansi:

- Eliminacija višestrukih mrežnih skokova i troškova gateway-a:

  U tradicionalnim cloud arhitekturama, kada funkcija pristupa bazi podataka, podrazumeva se mrežni saobraćaj, TLS pregovaranje i posrednik poola veza (u istom centru podataka obično 1–5 ms, preko regija ili HTTP gateway-a često 10–30 ms); čitanje/pisanje objektnog skladišta iz funkcije ili baze podataka dodatno zahteva HTTPS, potpisanu autentikaciju i forwardovanje preko gateway-a (pojedinačno 10–50 ms, dugi rep često 50–150 ms).

  Poslovna transakcija koja sadrži nekoliko pristupa bazi i jedan ili dva čitanja/pisanja datoteka troši samim mrežnim RTT-om između servisa nekoliko do stotinjak milisekundi.

- Директна веза унутар процеса знатно смањује кашњење:

  AnyDB ugrađuje `workerd` runtime za funkcije, engine baze podataka i objektno skladište u isti proces i deli isti `hio` event loop; pristup bazi, skladištu i triggerima na istom čvoru ide direktno kroz kanal unutar procesa – nula HTTP, nula dodatno šifrovano pregovaranje, nula forwardovanje preko spoljnog gateway-a.

  Pojedinačni pristup bazi i čitanje/pisanje objekata na istom čvoru spušta se na nivo 0,1–0,5 ms (međučvorni pristup preko internog QUIC-a unutar klastera takođe samo 0,5–2 ms).

  У поређењу са традиционалном архитектуром састављеном од више услуга, кашњење једног поступка комуникације за чување и упит базе података може се смањити од 10 до 50 пута; за типичне интерфејсе и задатке паметних агената који у оквиру једног захтева узастопно извршавају упите базе, читају и пишу датотеке и покрећу повратне позиве, укупна брзина одзива обично се повећава од 5 до 20 пута, а дугмешто кашњење при великој истовремености такође се знатно смањује.

### Значајно смањење трошкова складиштења

- Objektno skladište: kod korekcije grešaka i višeslojna transparentna kompresija

  U odnosu na tradicionalne tri replike koje zauzimaju 3× disk prostor, kod korekcije grešaka traži samo 1,5× (mali klasteri `2+1`, `4+2`) ili čak 1,25× (veliki klasteri `8+2`, `16+4`) – sam načinom redundancije štedi se 50% do 58% i više prostora.

  Dodatno, višeslojna transparentna kompresija čistim Rustom (`mzstd` i LZ4) za log datoteke, JSON i tekstualne objekte obično štedi još 50%–75% (već komprimovani audio, video i slike automatski se preskaču, bez potrošnje računskih resursa).

- Relacionalna baza podataka: značajno sniženje troškova u odnosu na tradicionalne tri replike PostgreSQL-a

  Tradicionalno visoko dostupno PostgreSQL okruženje obično koristi postavu jedan primary i dva replica (tri replike); podaci tabela, indeksi i logovi čuvaju se u trostruko kopijama.

  Takođe, PostgreSQL po osobi aktivira kompresiju pojedinačnih vrednosti (TOAST, korišćenjem `pglz` ili `lz4`) samo za polja koja prelaze 2 KB; uobičajene poslovne tabele sa velikim brojem malih redova, kratkim tekstom i stranicama indeksa ostaju uglavnom nekomprimirane.

  AnyDB tabele i indekse tretira kao cele podatkovne blokove i vrši višeslojnu kompresiju (topli sloj – LZ4, mladi i hladni sloj – `mzstd` sa boljim odnosom kompresije i podrškom za shared dictionary), zatim ih upisuje na disk pomoću korekcije grešaka (1,5× ili 1,25×), a pozadinski proces zahteva samo jedno spajanje (compaction).

  Kombinovani efekat kompresije i korekcije grešaka: čak i kad poslovanje prevagira velikim tekstovima (gde PostgreSQL već aktivira TOAST kompresiju), ukupan disk zauzeće obično iznosi jednu trećinu do jednu petinu u odnosu na tradicionalne tri replike; kad su pretežno mali redovi i više indeksa, zauzeće može pasti na jednu petinu do jednu desetinu.

### Прелазак преко граница једне базе и глатко хоризонтално проширење

- Почетак је изузетно лак, а раст не захтева пресељавање:

  AnyDB na najnižem nivou prirodno zasniva skladištenje na distribuiranim shardovima.

  Микробазе података створене на лету аутоматски се проширују преко фрагмената и чворова при naglom скоку промета, и то онлајн, без заустављања система.

- Stateless sloj za izračunavanje:

  Svi perzistentni podaci se skladište u sloju objektnog skladišta; na čvoru za izračunavanje lokalno postoji samo keš za ubrzanje koji se u bilo koji trenutak može odbaciti.

  Рачунарски чворови могу се повећавати или смањивати у сваком тренуту у складу са прометом. Након што чвор не ради, по истеку рока закупа (подразумевано 15 секунди, конфигурабилно) други чворови аутоматски преузимају контролу, без икаквог губитка већ потврђених трансакција.

- Podržava vruće skaliranje:

  Чворови за складиштење и складишни пулови подржавају онлајн проширење; током проширења читање и писање настављају се без прекида, а стари подаци остају на месту.

  Na primer, na početku se sa 3 mašine napravi `2+1` pool skladištenja; kako podaci rastu, dodaju se nove mašine i može se direktno montirati novi pool sa štedljivijim omjerom `8+2` – podizanjem težine novog poola, novi podaci automatski teku tamo.

  Када је потребно деактивирати стари пул, смањите његову тежину на 0 како би ушао у стање `Draining` и престао да прима нова писања; постојећи подаци и даље се читају све док постоји најмање `K` копија фрагмената. Аутоматско преносење података између пулова још није повезано са серверском страном.

- Одвођење позадинског спајања од упита у реалном времену:

  Intenzivne disk operacije poput spajanja podataka i oporavka otpada mogu se odvojiti na jeftinije mašine i pokretati asinhrono, bez oduzimanja računskih resursa i disk bandwidth-a od online upita, čime se osigurava stabilnost latencije pod visokom konkurencijom.

### Samorazvijen runtime na najnižem nivou i hibernacija veza

- Samorazvijen asinhroni runtime i mrežna biblioteka:

  Osnovano na samorazvijenoj [hio](https://atomgit.com/anydb/hio), koja obuhvata asinhrono raspoređivanje, I/O datoteka, kao i TCP, UDP, TLS, HTTP i QUIC mrežni stek; na Linuxu podrazumevano koristi `io_uring` i automatski je kompatibilno sa `epoll`.

  Arhitektura jednog thread-a po jezgru: radni threadovi su jedan-na-jedan vezani za CPU jezgre, svako jezgro ima isključiv event loop i memorijski pool, čime se eliminišu mehanizmi zaključavanja i prekid konteksta na vrućim putanjama.

  У поређењу на 11 стварних машина различитих платформи и у 103 сценарија бенчмарка, просечно је убрзан ×1.4 у односу на водеће Rust асинхроне рунтајмове.

- Велики број неактивних веза готово да не заузима меморију:

  Merenjem na Linuxu, 20.000 idle TCP veza zauzima samo 311,2 KiB heap memorije, što iznosi 15 bajtova po vezi.

  Када веза није активна, систем ослобађа кеш за читање и писање и контекст извршавања, задржавајући само минималну ознаку ради даљег слушања порта.

  Dugo neaktivne veze imaju sesiono stanje koje se dodatno konsoliduje i pakuje; oslobođena fizička memorija se redovno uredi i vrati operativnom sistemu.

  Čim klijent pošalje novi zahtev, sistem trenutno budi i restaurira stanje – posao to ne primećuje.

## Brzo probajte

Komandom sa Dockerom pokrenite jednočvorni instance sa perzistentnim volumenom (zamenite lozinku svojom):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Намене мапираних локалних портова су следеће:

- `127.0.0.1:5432`: Улазна тачка за протокол PostgreSQL, компатибилна са `psql` и стандардним драјверима; подразумевани корисник и база података су `anydb`.
- `127.0.0.1:6379`: Улазна тачка за протокол Valkey (компатибилна са Redis клијентима), са аутентификацијом преко броја ресурса закупца и токена.
- `127.0.0.1:9000`: HTTP капи за објектно складиштење компатибилан са S3; подразумевано је омогућена провера потписа SigV4.
- `127.0.0.1:9187`: Улазна тачка за оперативно управљање и праћење, пружа сонде `/livez` и `/healthz`, метрике `/metrics` и управљачке интерфејсе.

Za lokalni razvoj, proveru zdravlja i Compose orkestraciju pogledajte [dev okruženje](./deploy/dev.md); za instalaciju binarnog na goleskom hardveru i visokodostupni klaster pogledajte [production klaster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` служи искључиво за подешавање подразумеване лозинке за PostgreSQL; приступни кључ за S3 треба прибавити преко [Иницијализације и управљања поверљивим подацима](./deploy/init.md), док се ресурси и токени за Valkey морају омогућити у PostgreSQL-у у складу са [Активирањем и овлашћењем за Valkey](./valkey/provision.md).

## Навигација кроз документацију

- [Преглед архитектуре](./arch/overview.md): позиционирање слојева целог стека, управљање више корисника и механизми интеграције свих слојева у оквиру истог процеса.
- [Слој објектне складишне меморије](./arch/storage.md): компатибилност са S3 протоколом, код елиминације грешака, вишеслојна компресија, топло проширење, консензусно рутовање и директно писање на сирове дискове.
- [Слој релационе базе података](./arch/db.md): компатибилност са PostgreSQL-ом, кључ-вредносни механизам за објектно засновано складиштење, двостепени кеш, рачунање без стања и дистрибуиране трансакције.
- [Радно окружење за функције и проширене услуге](./arch/runtime.md): уграђено радно окружење за функције `workerd`, дистрибуиране временски планиране задатке, електронску пошту, сертификате и разрешавање домена.
- [Развојно окружење](./deploy/dev.md): брзо покретање на једном чвору помоћу Docker-а, провера перзистенције, управљање више организација и оркестрација помоћу Compose-а.
- [Кластер у производном окружењу](./deploy/cluster.md): инсталациони пакет у Linux бинарном формату и деплојмент помоћу systemd-а, висока расположивост на три чвора и кластер са одвојеним складиштењем и рачунањем.
- [Иницијализација и управљање поверљивим подацима](./deploy/init.md): лозинка за један чвор, иницијализација свих механизама (PostgreSQL и S3 кључеви) и опоравак администратора са коренским правима.
- [Дељење улога на контролној површини и токени](./deploy/control.md): дељење задатака између базе података и HTTP интерфејса, изворна ауторизација улога и јединствени модел токена.
- [Активација PostgreSQL-а и доделу права](./pg/provision.md): управљање више организација и више база података, доделу права улогама и уграђена проширења.
- [Покретање и ауторизација Valkey-а](./valkey/provision.md), укључујући [повезивање и читање/записивање](./valkey/usage.md), [извршавање Lua скрипти](./valkey/lua.md), [реплике само за читање](./valkey/replica.md) и [упит за потрошњу](./valkey/metering.md).
- [Активирање и деплојмент објектног складишта](./storage/provision.md): складишни пулови, приступни кључеви, повезивање клијената, онлајн проширење и [опоравак после квара](./storage/recovery.md).
- [Активација и деплојмент радног окружења за функције](./fn/provision.md): објављивање функција, позиви тригера и везивање унутар процеса.
- [Референца конфигурационих датотека](./deploy/config.md): потпуна упутства за датотеку `node.nt` и датотеке `.nt` за сваку од могућих улога, као и за променљиве окружења.
- [Разрешавање домена](./dns/provision.md): ауторитативне зоне и записи, као и динамичко генерисање записа за електронску пошту.
- [Аутоматизација сертификата](./cert/provision.md): аутоматско издавање и обнављање преко ACME-а, топло учитавање и пошиљање на више крајева.
- [Услуга електронске поште](./mail/provision.md): активација домена за електронску пошту, DKIM, рутовање и прослеђивање, као и налози за слање порука.

## Изградња из изворног кода

Ако желите да смањите обим бинарне датотеке у складу са улогом или да учествујете у развоју језгра, можете директно да клонирајте отворени репозиторијум `anydb` и направите изградњу (унапред инсталирајте Rust алатни ланац и [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Преузмите закључану верзију независног workerd-а (потребна за разрешавање зависности радног простора апликације)
./sync.js

# Направите изградњу сервера (anydbd) и командно-редног алата (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Подразумевана изградња обухвата PostgreSQL, Valkey, S3, објектно складиште, дистрибуирано кључ-вредносно складиште, консензус, временски планиране задатке, разрешавање домена и могућност слања електронске поште, а зависи искључиво од Rust алатног ланца. Ако желите да уградите и време извршавања безсерверских функција (`workerd`), након инсталирања Bazel-а довољно је омогућити карактеристику `worker_workerd`.

Пример независне изградње комбиновањем улога:

```sh
# Изградите само складишни основни слој (објекте, кључ-вредност, консензус и компактификацију)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Изградите само PostgreSQL и S3 гејтвеј
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ако желите да учествујете у развоју и покренете пакет тестова, извршите `./init.sh` да инсталирате заједничке развојне скрипте, а затим покрените `./test.sh`; пре изградње можете користити и `./sync.js --dry-run` за претходну проверу директоријума радног простора. Више информација о провери радног простора, тестирању по модулима и ванмрежној изградњи наћи ћете у [Изградњи и тестирању у једном репозиторијуму](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Повезани репозиторијуми и додатна литература

- [Званични имиџи на Docker Hub-у](https://hub.docker.com/r/anydb/anydb): унапред припремљени имиџи за Linux AMD64 и ARM64 архитектуру.
- [Оркестрација контејнера и развојно окружење једним кликом](https://github.com/anydb-run/docker): оркестрација развоја на једном чвору и са две базе, поредно окружење са изворним PostgreSQL-ом и веб-конзола.
- [Скуп тестова компатибилности](https://atomgit.com/anydb/compat): провера компатибилности са стварним драјверима и апликацијама отвореног кода.
- [Радни простор за мерење перформанси](https://atomgit.com/anydb/bench): референтни тестови са мешовитим оптерећењима YCSB, TPC-H и објектног складишта.
