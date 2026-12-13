# Rêxistinkirina Konteynerên AnyDB û Jîngeha Pêşxistina Herêmî

Konfîgurasyonên rêxistinkirina konteyneran ji bo bilez avakirina komeke ceribandina AnyDB û jîngeheke yek-cihî ya pêşxistin û çareserkirina xeletiyên herêmî, bi montajên amade yên hecma daneyên domdar û gihîştina navxweyî ya konsola rêveberî.

## Klonekirina Depoya Cîbirkirinê

Dirêjeya cîbirkirinê ji depoya giştî ya hostinga kodê klone bikin da ku yekser dest pê bikin—pêdivî bi daxistina tevahiya depoya çavkaniyê tune ye:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Li ser torên li Çînê, hûn dikarin ji çavkaniya AtomGit jî klone bikin:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Nêrîna Giştî ya Dirêjeyan

- `.env.example`: Pelê guherokên hawîrdorê yê nimûneyî ji bo komeke ceribandinê, ku nîşanên standard ên wêneyan, portên hostê yên bi loopback ve girêdayî û krediyên nimûneyî dihewîne
- `docker-compose.yml`: Pêleke sivik a rêxistinkirina komeke ceribandinê ku bi rêzê dest bi xebatandina planerê metadaneyan, girêkên depokirina key-value û xizmeta sereke dike
- `conf/anydb.nt`: Şablona konfîgurasyona xizmeta sereke di hundirê konteynerê de, ku bi awayê standard ji bo girêdana bi planerê metadaneyan ê di heman torê de û vekirina portên protokola lihevhatî hatiye saz kirin
- `conf/pd.toml`: Konfîgurasyona planerê metadaneyan a bi replîkaya yekane
- `conf/tikv.toml`: Konfîgurasyona depokirina belavkirî bi navgînên nifşa duyemîn û paqijkirina bingeha TTL-ê veçirandî
- `conf/pgadmin/servers.json`: Lîsteya parametreyên girêdanê yên ji berê ve hatine saz kirin û bêşîfre; şîfreyên têketina backendê bi awayê xweber bi guherokên hawîrdorê tên xistin
- `dev/docker-compose.yml`: Pêleke rêxistinkirina pêşxistin û çareserkirina xeletiyên herêmî ku li ser komeke ceribandinê xizmeta konsolê ya bê-têketin zêde dike
- `dev/up.js`: Skriptek bi yek-klikê ji bo destpêkirina mifteyan û zimanê pergalê, paşê jî hemû xizmetên pêşxistinê vedike
- `dev/down.js`: Skriptek ji bo rawestandina komeke pêşxistinê; dirêjeyên daneyên domdar ên herêmî bi awayê standard tên parastin

## Jîngeha Pêşxistina Herêmî bi Yek-Klikê

Ji bo pêşxistina herêmî ya rojane û ceribandinên entegrekirinê guncaw e; girêka metadaneyan, motorê depokirinê, xizmeta sereke û konsola rêveberî ya navxweyî bi hev re vedike:

```bash
cd dev
./up.js
```

Skripta destpêkirinê bi awayê xweber ev sazkirinên jêrîn pêk tîne:

- Di cara yekem de, ew pelek konfîgurasyona hawîrdorê ya herêmî diafirîne ku tenê ji aliyê bikarhênerê heyî ve tê xwendin, û şîfreyên girêdanê yên rasthatî yên bingeha daneyan û pêşkêşkarê pêşbîniyê dinivîse da ku kredî nekevin nav argumanên xeta fermanê an jî dîroka depoyê
- Bi awayekî xweber zimanê UI-ya pergala xebitandina mêvandar tespît dike û wê nav tercîhên konsolê dinivîse, û hewcedariya guhertina ziman bi dest an nivîsandina agahiyên danîna konsolê ji holê radipe
- Têkiliyek di konsolê de ji berê ve hatiye saz kirin, ji ber vê yekê hûn dikarin navgîna rêvebirina bingehdane û tabloyan rasterast vekin bêyî ku bi destan navnîşanên mêvandar an şîfreyên bingehdaneyan dagirin
- Piştî ku destpêkirin qediya, di hawîrdorên sermaseyê de bi awayekî xweber browserek tê vekirin da ku konsolê veke, û hemû fermanên têkiliyê yên protokolan bi şîfreya gihîştina cache re tên çapkirin

Şiroveyên parametreyên hevpar:

- `--pull`: Berî destpêkirinê wêneya herî nû ji refêjêrê giştî bikişîne
- `--no-open`: Piştî ku destpêkirin û sazkirina ziman qediya, vekirina xweber a pencereya browserê derbas bike
- `--context`: Navê konteksta motora konteynerê bi awayekî eşkere diyar bike; heke neyê diyarkirin, daemonên berdest bi xweber tên tespîtkirin
- `--lang`: Koda zimanê UI-ê bi destan guherîne; heke neyê diyarkirin, bi zimanê pergala mêvandar re bi xweber lihev tê

Klastera pêşxistinê rawestîne:

```bash
# Tenê konteyneran rawestîne û jê bibe; daneyên mayînde û sazkirina şîfreyê ya herêmî tên parastin
./down.js

# Konteyneran rawestîne û herwiha peldanka daneyên mayînde paqij bike
./down.js --clean
```

## Destpêkirina Klastera Demo

Orkestrasyona li jêr ji bo piştrastkirina herî kêm an ceribandina serwerê guncaw e û peldankên mayînde bi awayekî eşkere li peldanka xebata mêvandar ve girêdide:

1. Peldanka montaja mayînde ava bike û di paşxaneyê de dest pê bike:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Hevberdana volumên daneyan ji mêvandar ber bi konteyneran ve wiha ye:

- `./data/pd` li peldanka konteynerê planer `/pd-data` tê montajkirin û topolojiya klasterê û rewşa demjimêrê bi awayekî mayînde diparêze
- `./data/tikv` li peldanka konteynerê depokirinê `/tikv-data` tê montajkirin û daneyên bingehîn ên mifte-nirx û logan bi awayekî mayînde diparêze

Orkestrasyona demo bi awayê bingehîn tenê bi navnîşana loopback a mêvandar ve girêdide û bi navgîniya guherokên hawîrdorê gihîştina ceribandinê ya herêmî ya bêşîfre çalak dike; ji bo vekirina wê ji bo giştê an bicihkirina wê di hawîrdora hilberînê de, li pelê mînakî yê hawîrdorê binêre da ku agahiyên gihîştinê bi serbixwe saz bikî û nîşana bêşîfre rake

3. Rewşa klasterê kontrol bike û endpointan biceribîne:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Ji bo ceribandinê bi her portekî protokola lihevhatinê ve girêbe:

```bash
# Bi portê protokola PostgreSQL ve girêbe
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Bi porta protokola MariaDB ve girê bidin
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Bi porta protokola Valkey ve girê bidin
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Nivîsandina dîskê kontrol bikin, rawestînin an daneyan ji nû ve saz bikin:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Koda Çavkaniyê ya Wêne û Weşanên Giştî

Wêneyên demkariyê yên sivik ên pir-avahî, li ser bingeha jîngeheke demkariyê ya dînamîk, bê-desthilat û minimal a Debian tên pakêtkirin. Skriptên têkildar ên avakirinê û pelên danasînê di binberfa pakêtkirina konteyneran a depoya sereke ya çavkaniyê de tên parastin: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) û [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
