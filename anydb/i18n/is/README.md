# AnyDB

AnyDB er dreifður, fjölreglu gagnagrunnur skrifaður alfarið í Rust. Hann byggist á [TiKV](https://github.com/tikv/tikv) lykil-gildi geymslu og læsilausri kjarnamiðri áætlan, veitir núna PostgreSQL (PG) og Valkey (Redis) sem aðalframboð og eflir stöðugt sameiginlegan grunn fyrir stofnanir, vöruskrá, viðskipti, vísanir og ruslsöfnun. MariaDB (MySQL) og Oracle (IvorySQL) hafa útfærslur og prófanir en eru óvirk sjálfgefið og færð á stefnumót.

Hann sameinar margar samskiptareglur á einum grunn fyrir dreifða geymslu, fjölmargra leigjenda og mælingar, sem eyðir þörfinni fyrir að viðhalda aðskildum klösum fyrir mismunandi vélar. Hann styður einnig sléttan láréttan vöxt upp í tugir milljóna eininga og getur hýst milljónir óvirkra tenginga.

Auk þess að keyra sem sjálfstæðan aðalgagnagrunn getur AnyDB verið tengdur beint sem afrit af núverandi PostgreSQL (PG) eða Valkey (Redis) aðalgagnagrunni til öryggisafritunar á öðrum stað, afbyrgðar lestur-og-aðeins greininga og stigvaxandi flutnings. Sömu möguleikar fyrir MariaDB og Oracle eru enn á stefnumótinu.

## Stuðningur við samskiptareglur

PostgreSQL og Valkey eru virk sjálfgefið á þjóninum og hægt er að útiloka þeim að vild með Cargo-eiginleikafána. MariaDB og Oracle eru ekki hluti af sjálfgefnu eiginleikamenginu og krefjast skýrrar virkjunar. Hver samskiptaregl hlustar á sérstakan höfn og einangrar sitt eigið lykilsvæði með stillanlegu forskeyti, sem gerir einum TiKV-klasa kleift að hýsa mörg AnyDB-tilvik án mótsögunnar.

| Samskiptaregl | Sjálfgefin höfn | Eiginleikafáni | Sjálfgefin staða | Samkvæmni og endurritunarumfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Virkt | PostgreSQL 19-samskiptaregl og tvíhliða rökfræðileg endurritun með `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Virkt | Valkey 9.2-samskiptaregl (sjálfgefið RESP2, með uppfærslu í RESP3 með `HELLO 3`), Lua 5.1/Fall (sjálfgefið RESP2, með RESP3 virkjuð með `setresp(3)`), og `PSYNC2`/AOF-endurritun |
| MariaDB(MySQL) | `3306` | `mariadb` | Óvirkt, á stefnumótinu | MariaDB 11.8-samskiptaregl og tvíhliða Binlog-endurritun |
| Oracle(IvorySQL) | `1521` | `oracle` | Óvirkt, á stefnumótinu | Merkingar byggðar á [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-samskiptaregl og rökfræðilegum breytingastreymum |

Endurteknar endir-til-endir prófanir sem ná yfir samkvæmni kjarnavinnslu við opinn hugbúnað og stjórnunartæki eru tiltækar í [compat](https://atomgit.com/anydb/compat).

## Afrit og öryggisafritun á öðrum stað

Með því að lesa upprunalegan endurgreiningarstraum hvers sniðar, getur AnyDB samræmt gögn sem afrit án þess að breyta tilteknum ræðugagnagrunnum eða forritakóða:

- Björgunaruppitökur á öðrum stað: skrá þig í breytingar frá efri ræðugagnagrunni milli gagnaveri og geyma þær varanlega miðlað í sama TiKV-hópi.
- Útsending aðeins-lésra og skýrslugerðar: meðhöndla aðeins-lésri viðskiptafyrirspurnir, tölfræðilegar útflutningar og uppitökur til að minnka álag á ræðugagnagrunninum.
- Tvíhlið forðun af endurgreiningarskrúfum og skrefvís skipti: nota upprunamerki viðskipta til að forðast endurgreiningarskrúfur, með stuðningi við tvöfald skrifamiðlanir og skiptaæfingar við flutning.

## Fjölheimilisnotkun og stjórnun

- Aðskilnað stofnraðna og gagnagrunna: styðji `u64` auðkenni stofnraðna og `u64` auðkenni gagnagrunna. Virkt stofnurður eyðir aðeins um 1 KB af lýsigögnum og fær ekki eigin þræði né tóm svæði.
- Tengistjórna og þurrkun: útfæri kjarnatengsl og skilgreiningarlausa netviðburðarskrúfur með [hio](https://crates.io/crates/hio). Virkt tengistástand má þurrka og parkera til að halda minnissviði undir stjórn.
- Fjögurra stiga tímamarka stjórnun: minnsta núllhlutfallið yfir stofn-, gagnagrunns-, notenda- og seintstigin er notað sem tímamörk, veiti samræmdar takmarkanir á hægum fyrirspurnum og langvinnum viðskiptum.
- Notkunarmæling og kostadilning: veitir rauntímatölfræði um lestur og skrifa, reiknistörf og geymslunotkun eftir stofn, gagnagrunn og notenda, gerir auðvelt að byggja fjölstofnunargjaldkerfi.

## Stórar mælingar í gagnkössum og kínversk orðskipting

- Geymsla fyrir hundruðum milljóna gagnkassa: Hash, Set, ZSet, List, Stream og Bitmap kassarnir í Valkey (Redis) skiptast í útgáfluðir undirlykla og geymast í TiKV. Stórir kassar eru eyttir með útgáfuskipti samstillt við óbeina bakgrunnsiðranir, meðan vekjarar fyrir blokkandi kónar eru knúnir af breytingastraumum og milli-kjarna viðvörunum.
- Kínversk orðskipting og heildartextaleit: SQL heildartextaleit og Valkey Search nota bæði [mcut](https://crates.io/crates/mcut) fyrir kínverska orðskiptingu og [lexf](https://crates.io/crates/lexf) fyrir orðformajöfnun til að byggja umvöndar vísar.

## Ferleið: MariaDB og Oracle

Notendaaðgengilegt afhendingarumfang í þessu skrefi er PostgreSQL, Valkey og sameiginlegur grunnur. Ferlaleiðir, mállíkön, kerfissýnir, endurritun og samhæfnisþróttar fyrir MariaDB og Oracle haldast í birgðasafninu og afturköllunargáttinni, en þeir eru ekki hluti af sjálfgefinni útgáfu:

- Sjálfgefnir Cargo-eiginleikar í `app/srv` og `app/embed` innihalda aðeins `pg`, `valkey`, `builtin_all` og `pg_abi`; til að smíða MariaDB eða Oracle þarf skýran `mariadb`- eða `oracle`-eiginleika.
- Í stillingum fyrir ílát og staðbundna þróun eru `mariadb.enabled` og `oracle.enabled` sjálfgefið sett á `false`; sérstakar samþættingarstillingar geta kveikt þær aftur.
- Verkefnakort þeirra eru undir `issue/next/`, flokkuð eftir samhæfnisþrótti, stjórnun, endurritun, vistkerfisforritum og afkastagetu. Núverandi aðallína sendir ekki verkefni til samhliða teyma fyrir þau.
- `./test.sh` og `./sh/clippy.sh` halda áfram að nota `--all-features`, svo núverandi prófanir fyrir báðar vélar haldast sem afturköllunargátt fremur en sem núverandi samþykkismarkmið.

Til að kveikja á þeim aftur þarf að losa P0/P1-baklandi PostgreSQL, Valkey og sameiginlega grunnins, útvega að minnsta kosti eina endurframkvæmanlega samþykkisleið fyrir raunverulegt forrit og staðfesta að þau taki ekki aftur yfir sameiginlegar útfærsluleiðir eða ferlaleiðir.

## Einingaruppbygging

| Mótsóki | Hlutverk |
| --- | --- |
| `core/` | Ferlaóháðar gerðir, talningarkóðun, töfulraðun og vigrað mat á tjáningum |
| `codec/` | Tæki fyrir tvíundarkóðun og kóðagerð |
| `kv/` | Flutningslaga TiKV gRPC, flæðistýring, Keyspace-handfærslur og samstilling viðskipta |
| `engine/` | Vistgagnaumsýsla, AutoID, vísilar, viðskiptageymsla, DDL á netinu, skipting og heildartextaleit |
| `pg/` | PostgreSQL-virkaferill, netinngangur, SPI, rökrétt endurritun og þjónn |
| `sql/` | SQL-greining, fínstýring, gerð útfærsluáætlana, kerfissýnir, forritunarmál og hvatar |
| `plugin/` | Innbyggð viðbótarsnið og samsvörunarhæfileikar fyrir PG C ABI |
| `app/` | Innbyggður keyrslumótall, þjónustudæmon og skipalínutæki |
| `tests/` | Grundvallarskilyrði fyrir samhæfni og heildarprófunartilvik |

## Fljótleg upphaf með ílátum

Afritið sjálfstæða [AnyDB-ílátadreifingarsafnið](https://github.com/anydb-run/docker) til að ræsa sýnishóp eða staðbundna þróunarumhverfi með innbyggðum stýriborði með einum smelli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Lágmarkskjarnaklústur (gagnavistun fest við ./data/pd og ./data/tikv)
./up.js

# Eða ræstu staðbundna þróunarumhverfið með einum smelli, með lykilorðslausu pgAdmin 4 og phpMyAdmin-stýriborði
./dev.js
```

Fyrir netkerfi á meginlandi Kína má nota AtomGit-URL-tilvísunina `https://atomgit.com/anydb/docker.git` í staðinn; sjá [docker](https://atomgit.com/anydb/docker) fyrir frekari upplýsingar um stillingarmöguleika og stika.

## Smíði og keyrsla

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Stillingarskrár nota [NestedText](https://nestedtext.org/)-skjalaform og eru greindar með [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Nafn lyklarýmis í API v2.
- `auto_create_keyspace`: hvort búið skuli verða við lyklarýmið sjálfkrafa með PD ef það vantar.
- `worker_core_cnt`: Fjöldi vinnukjarna. Ein viðbótarinnviðakjarna er úthlutað sjálfkrafa fyrir CDC og GC.
- `plain_listen`: Hlustunarfangstaður fyrir ódulkóðaðar þjónustur.
- `admin_listen`: Hlustunarfangstaður fyrir stjórnunarviðmót og eftirlitsmælikvarða.
- `default_org_timeout`: Sjálfgefin tímatakmarkunarsniðmát fyrir nýstofnaðir stofnanir, í millisekúndum (`0` þýðir engin takmörk).
- `tls_mode`: Öryggisgerð flutnings; styður `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: Kommulögd listi yfir fangstöðvar PD-núta.

Sjá [bench](https://atomgit.com/anydb/bench) fyrir álagspróf og samanburðarniðurstöður.
