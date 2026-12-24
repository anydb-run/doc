# anydb_usage

CPU čas in spremembe shrambe različnih organizacij se skupno zapišejo v TiKV. Prosječni zahtevi posredujejo le pripetke v lokalno vrsto. Storitve PostgreSQL in Valkey uporabljajo `UsageReceiver::into_metered` ter zapišejo le postavke obračuna in napredek oddaje. Diagnozske metrike, kot so prijavne vloge, omrežni promet in število operacij branja in pisanja, ostanejo v spominski predstavitvi na upraviteljski strani.

## Povzetek CPU po uporabnikih

Dejanski CPU nanosekunde niti se skupno obračunajo po organizaciji, dvigalu, instanci baze podatkov, uri UTC in številki uporabnika baze podatkov. Ko več povezav, vlog ali vozlov uporablja isto številko uporabnika, se združijo. Različne organizacije, dvigala ali instance baz z isto številko so samostojne. Zahtevki brez pripete številke uporabnika se vodijo ločeno. Sistemski zahtevki in namensko upravljavska baza se ne obračunavajo.

`TiKvUsageStore::cpu_usage` po `UsagePeriod` prebere celoten urni interval ene baze, vključno s začetkom, brez konca. Z enim iskanjem po razponu ključev in stránkovanjem se preberejo skupne nanosekunde vseh uporabnikov; `None` v povrnjeni vrednosti pomeni nepridržano rabo. Skupna vrednost cele baze je vsota vseh postavk, brez dodatnega shranjevanja ali obračuna za celo bazo. Pretvorba enot se izvede šele ob izpisu; dve stavki po 500 nanossekund za vsako skupaj znašata 1 mikrosekundо.

`cpu_usage`, `storage_usage` in `database_usage` so osnutevni vmesniki za usklajevanje, ki uporabljajo interval, ki ga poda kličujoča stran. Za izdajo računa se uporablja `confirmed_usage`, hkrati pa se preveri trajni napredek.

## Usklajevanje cele baze

`TiKvUsageStore::database_usage` z istim posnetkom TiKV prebere CPU in kapaciteto. CPU prebere le dani interval. Kapaciteto se po lastniku in uri stránkovo prebere iz zgodovine sprememb te baze; neto sprememba pred začetkom obdobja se uporabi za obnovo stanja. Med stránkami se ohrani le stanje izračuna tekočega lastnika in zbrane odčitke uporabnikov.

Na primer, prejšnji mesec je bilo vpisanih 24 bajtov, prvega dne tega meseca ni bilo nobene operacije, vendar pa ves dan še velja zasedba 24 bajtov·dana. Ob pozadinskem branju se to obdobje dopolnitveno izračuna, ne pa da bi se za mirovano bazo urno zapisovali. Zgodovinske spremembe služijo tudi za obnovo začetnega stanja in morajo biti v celoti ohranjene do uvedbe prenosnih zapisov.

Povrnjena vrednost razvršča `Share` po številki uporabnika. CPU pripada izvajalcu, kapaciteta lastniku. Nepovezane postavke se vodijo ločeno. Branje rabe se ne zapiše v TiKV; več zgodovinskih sprememb zahteva več branj za ponovni izračun.

## Osvežitev

- `UsageCollector::flush_in` povrne čas do naslednje oddaje. Registrirana vpisna stran v mirovanju čaka le do naslednjega celega ure UTC, namesto da bi za vsako organizacijo ločeno zagnala časovnik. Vse organizacije istega zbiralnika delijo enak rok.
- Postavke in napredek vpisovanja za PostgreSQL so v `<prefix>_pg`, za Valkey pa v `<prefix>_valkey`. Spremembe vsakega ciljnega ključnega prostora se razvrstijo po ključih in oddajo v blokih. Ob ponovni oddaji že oddanih serij se preskočijo končani bloki. Interval ponovnih oddaj je manjša vrednost med nastavljenim obdobjem in 5 sekundami, brez čakanja na nove zahtevke.
- Pri mešanem razporejanju PostgreSQL in Valkey vsak ločeno sešteje rabe vseh delovnih jedrov. Oba delita pogled na upraviteljski strani, napredek oddaje pa vodita ločeno. Upraviteljski pogled služi le opazovanju in se ne more ponovno uvrstiti v obračun.

Ko je vrsta polna, PostgreSQL ponovno poskusi pred naslednjim merjenjem. Če je ob ponovnem poskusu še vedno polna, se zavrnejo nove stavki, da vgrajeni kličujoči stranski ne čakajo sami nase, da sprosti vrsto v isti nalogi. Valkey ob preklapljanju identitete ali baze ohrani staro pripadnost in čaka, da se v vrsti sprosti mesto, nato odda. Čakalni čas se ne šteje v CPU. Ob neuspešnem trajnem zapisovanju in ko čakane CPU postavke dosežejo prag, zbiralnik ustavi vzemanje novih podatkov iz vrste in ponovno odda po prvotnih serijah. Ob izklopu PostgreSQL se s `finish_input` izprazni preostali podatki v vrsti, nato pa se odda zadnja serija. Ponovna oddaja serij lahko obdeluje le še obnovljive zapise, ne more pa povrniti nepredanih podatkov v pomnu pred nenormalnim izhodom procesa.

## Zapiši samo rabo shrambe, ki se je spremenila

Vsak proces ločeno sešteva lokalne spremembe kapacitete. CPU se privzeto skupno oddaja na minuto. Ko neto sprememba shrambe doseže 128 MB, se odda na meji minute. Preostale spremembe čakajo do naslednjega celega ure UTC. Baze brez sprememb ne ustvarijo zapisa. Normalen izhod, izrecno osvežitev in pritisk kapacitete omogočajo zgodnjo oddajo.

## Odstranjevanje podvojenih vnosov med vozli

Odstranjevanje podvojenih vnosov velja le za ponovne oddaje iste serije. Dva vozla, ki vsako porabi 5 milisekund, skupaj znašata 10 milisekund, tudi če sta vrednosti enaki. Dva vozla, ki vsako doda 80 MB, ostaneta na svojem stroju in se oddata na celo uro; za ugotavljanje, ali je prečrtana meja 128 MB, se ne zažene poizkov med vozli.

Dva vozla, ki vsako doda 128 MB, skupaj pomenita povečanje za 256 MB. TiKV v isti transakciji skupno prebere napredek oddaje in spremenjene vrstice, nato pa po zlitju atomsko zapiše. Ponovni poskus ob časovni omeji ponovno uporabi izvorno številko serije. Končane bloke se preskoči, konfliktno bloke pa ponovno prebere. Vsaka vpisna stran mora imeti lastno številko vozla, vsaka poslovna sprememba pa se predloži le eni vpisni strani.

- Lokalni proračun uporabi neto spremembo, ki jo poroči seja, in jo določi uri ob zbiranju. PostgreSQL začasno obračunava podatke vrstic; pri izbrisu indeksov pa manjka v celoti velikost izvirne vrednosti. Pri Valkey nadpisovanje nizov neto razliko izračuna glede na staro dolžino, ki jo je transakcija pisanja prebrala; pri serijskem nastavljanju istega ključa šteje le zadnja vrednost. Kapaciteta z neznano pripadnostjo se vodi ločeno. Spremembe, ki so se pred poročanjem seje že izničile, se ne morejo povrniti.
- Ko so posamezne spremembe na voljo, s `StorageBatch::record` posreči lastnika, čas oddaje in število bajtov pred in po spremembi. Po potrjenih minutah izvira se kliče `advance`, nato pa `flush` zbiralnika. Za isto serijo sprememb se izbere le en vir.
- `TiKvUsageStore::storage_usage` glede na začetno kapaciteto in potrjene polne urne intervale povrne končno kapaciteto in skupno število bajt-milisekund. Poizkov preskoči mirovano obdobje in neposredno izračuna po stanju in intervalu. Povečanje za 100 MB, nato čiščenje po pol uri; če sta obe spremembi že poročeni, se obračuna 50 MB·uro.

## Preverjanje, ali je poročanje popolno

Vsako vozlo vsakega dvigala uporabi eno vrsto napredka oddaje. Ob zagonu storitve se kliče `register_writer`, ki v TiKV zabeleži časovni žig tega procesa. Delovna jedra začnejo sprejemati poslovne zahtevke šele po dokončani registraciji. Številke serij se ločeno povečujejo po ciljnem ključnem prostoru; pri ponovnem predvajanju ni odvisnosti od vrstnega reda obdelave drugih dvigal. Med vrtinasto izdajo mora vsaka hkrati delujoča vpisna stran imeti lastno številko vozla.

Ob vsaki celi uri `flush_metered` najprej obdeluje že uvrščene podatke, napredek pa posodobi šele po oddaji vseh blokov. Tudi če to vozlo nima rabe, se posodobi le ta vrsta. Zbiratelj potrjuje po predanih pripetkih. CPU, ki se odda po zaprtju obdobja, se uvrsti v še nezaprto uro; proračun kapacitete se zabeleži ob trenutku zbiranja. Spremembe, ki se še niso oddale ali so se že izničile, se ne morejo povrniti.

`source_progress` povrne številko vozla in stanje. Ura je končna vrednost, ki ni vključena v potrjeni interval.

- `Starting` pomeni, da je številka vozla registrirana in da se usklajuje potrjevalni čas vseh vozlov tega dvigala. V tem času se ne more zapiševati rabe. Neuspešno usklajevanje se lahko ponovi z isto številko vozla, ne da bi se iz niča ustvaril primanjkljaj.
- `Active` pomeni, da je vpisovanje dovoljeno. Ob prekinitvi povezave vozla napredek ostane na zadnjem potrjenem položaju.
- `Closed` pomeni, da je oddaja zaustavitve končana. Če še obstajajo pisalni konci, ni treba čakati na zaprta vozlišča. Ko so vsa zaprta, se lahko največ prebere zadnja potrjena urna točka.
- `Gap` pomeni izredni prevzem, zaustavitev brez izpraznjevanja ali izgubo zapisov o zmogljivosti. Zbiranje se lahko nadaljuje, ponovni zagan pa ne bo vrzeli samodejno odpravil.
- `Unknown` pomeni, da obstajajo neregistrirani zapisi o pisanju. Če ni nobenih registriranih zapisov ali je vir neznan, se potrditev zavrne.

`confirmed_usage` v istem posnetku TiKV prebere porabo vseh vozlišč tega pogonskega sistema in porabo posamezne baze podatkov. Kot čas potrditve se vzame najmanjša vrednost med aktivnimi in nesporočili vozlišči. Vozlišča v postopku registracije lahko ta čas le omejujejo, vendar ne morejo samostojno dokazati, da je poraba enaka nič. Vrzel na enem vozlišču prepreči vsem organizacijam v istem pogonskem sistemu objavo naslednjih časovnih obdobij. Pri odpravljanju težav najprej preverite številko vozlišča, čas in izvorne podrobnosti, ohranite napredek oddajanja ter zaustavite obračunavanje za prizadeta časovna obdobja. Popravek vrzeli in ponovna potrditev še nista povezana.

Tokrat je bil spremenjen binarni format napredka oddajanja. Med prototipnim usklajevanjem se uporablja prazen preskusni prostor ključev. Branje starega formata povzroči napako, zato starih paketov ni mogoče ponovno predvajati tako, da bi samo izbrisali vrstice napredka.

Neposredno usklajevanje v višji plasti je potrebno za neposlane podatke v pomnilniku, ponovno zbiranje istega dogodka z več vozlišči ter ponovno predvajanje po ponovnem zaganju z drugo številko paketa. Ocenjeni podatki se ne uporabljajo neposredno za obračunavanje.

## Primer branja

`examples/read_cpu.rs` prikazuje, kako zaupanja vredno ozadje prebere en potrjen interval. Primer bere le obstoječi prostor ključev in ne ustvarja virov. Končni uporabniki morajo podatke poizvedovati prek avtoriziranega vmesnika za branje računov in ne smejo posredovati poverilnic TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Izpis najprej naštredi napredek vozlišč, katerih imena se začnejo z `source`, nato pa vsaka vrstica zaporedoma prikazuje številko uporabnika baze podatkov in število nanosekund CPU. Številka uporabnika 0 pomeni, da uporabnik ni dodeljen. Številčenje ur se začne z Unix epoch; čas potrditve v primeru je treba nadomestiti z dejanskim končnim časom, do katerega so vsi viri oddali poročila.
