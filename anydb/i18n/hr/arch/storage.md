# Sloj za pohranu objekata

Sloj za pohranu objekata trajni je temelj cijelog sustava. Dizajniran je na principu vršnjak-čvorova, ne ovisi o vanjskim uslugama za postizanje konsenzusa, podatke pohranjuje pomoću korekcijskih kodova i hijerarhijskog prozirnog kompresiranja te podržava online vruće proširenje bez prekida rada.

## Kompatibilnost s protokolom S3

- Standardna su sučelja spremna za korištenje odmah iz kutije:

  Vanjski interfejs nativno je kompatibilan s protokolom S3 i podržava potpisivanje i autenticaciju, upload u segmentima, kontrolu verzija, kriptiranje na strani poslužitelja, strategije pristupa, CORS podešavanja i automatsko čišćenje po životnom ciklusu.

  Postojeći S3 klijenti i alati u svim jezicima mogu se direktno povezati bez ijedne izmjene.

- Ujednačena optimizacija za velike i male objekte:

  Mali se objekti automatski spakuju i spajaju prije pisanja, čime se izbjegava preopterećenje indeksa zbog masovnog broja malih datoteka; veliki objekti koriste strujno čitanje i pisanje, a cijela datoteka ne kešira se u memoriju.

  Meta podaci spremišta i objekata koriste distribuirani sloj ključ-vrijednost, a stvarni blokovi podataka izravno se upisuju u sloj za pohranu objekata.

## Pohrana korekcijskim kodovima

- Fleksibilno podešavanje prema veličini klastera:

  Korekcijski kod dijeli podatke na `K` podatak-blokova, zatim izračuna `M` kontrolnih blokova – ukupno `K+M` segmenata – koje se raspoređeno pohranjuju na različite čvorove ili diskove.

  Bez obzira na to jesu li oštećeni podatak-blokovi ili kontrolni blokovi, sve dok istovremeno nije oštećeno više od `M` segmenata, bilo koje preostale `K` segmente dovoljne su za potpunu rekonstrukciju izvornih podataka.

  Primjerice, kod `2+1` (ukupno 3) bilo koji jedan oštećen segment nadoknađuje se s preostalih 2; kod `4+2` (ukupno 6) čak i ako istovremeno otkažu bilo koja 2 segmenta, rekonstrukcija je u potpunosti moguća.

  Samostalni čvor prema zadanoj postavci piše izravno (`1+0`), bez ikakve dodatne redundancije.

  Što je više čvorova u klasteru, kontrolni se blokovi mogu rasporediti na više podatak-blokova, čime se snižava trošak po jedinici efektivno pohranjenih podataka.

  Mali klaster s 3 čvora može se konfigurirati s `2+1` – zahtijeva samo 1,5× prostora i štedi 50 % diskova u odnosu na trostruku replikaciju; za 6 i više diskova preporučuje se `4+2`, koji uz isti 1,5× prostora tolerira istovremeni kvar dva diska; veliki klasteri s 10 i više diskova mogu koristiti `8+2` ili `16+4` – zahtijevaju samo 1,25× prostora i štede više od 58 % diskova u odnosu na trostruku replikaciju.

- Preskakanje sporih diskova i paralelno čitanje:

  Sustav u stvarnom vremenu prati zdravstveno stanje svakog diska i automatski preskače spore ili pokvarene diskove.

  Tijekom čitanja podaci se paralelno povlače s više diskova; čim se skupi `K` segmenata, podaci se odmah rekonstruiraju u cijelosti, bez usporavanja ukupnog odgovora zbog jednog sporog diska.

- Pozadinsko samo-ozdravljanje i automatsko predavanje prvenstva:

  Pozadinski proces redovito obilazi i popravljene oštećene ili nedostajuće segmente podataka.

  Kada se detektira opterećenje čitanja i pisanja u produkciji, zadaci samo-ozdravljanja automatski se usporavaju i predaju prvenstvo, bez oduzimanja propusnosti poslovnog prometa.

## Hijerarhijsko prozirno kompresiranje

- Kompresiranje prema stupnju topline podataka:

  Osnovni sloj integrira `mzstd` (Zstandard) i LZ4, obje implementirane u čistom Rustu.

  Vrući podaci kompresiraju se s maksimalnom brzinom radi niske latencije; topli i hladni podaci koriste `mzstd` s visokim omjerom kompresije i podrškom za zajedničke rečnike. Za tipične podatke poput zapisa u bazama, JSON-a, dnevnika i teksta dodatna ušteda prostora obično iznosi od 50 do 75 %.

- Automatsko preskakanje nekomprimibilnih podataka:

  Automatski prepoznaje već komprimirane formate poput JPEG, PNG, WebP, MP4, GZIP te šifrirane podatke s visokom entropijom. Ako kompresija nije učinkovita, podaci se upisuju nepromijenjeni, bez nepotrebnog opterećenja procesora; i kada je učinak kompresije zanemariv, pohranjuje se izvorni sadržaj.

- Naknadno sniženje troškova:

  Korekcijski kod u kombinaciji s prozirnim komprimiranjem, u usporedbi s konvencionalnim nekomprimiranom trostrukom replikacijom, za uobičajene tekstualne i struktuirane podatke tipično smanjuje zauzeće diskova na četvrtinu do osminu izvornog volumena.

## Online vruće proširenje i sigurno odvajanje

- Online aktivacija novog poola (npr. s `2+1` na `8+2`):

  Konfiguracija `K+M` postojećih poolova fiksirana je na disku; proširenje ne zahtijeva poništavanje starih diskova i ponovno izračunavanje podataka.

  Nakon proširenja klastera s manjeg na veći, nove se strojeve jednostavno dodaju u novi pool s širim omjerom koji štedi prostor (npr. `8+2`). Sustav predinspekcijom provjerava jesu li svi novi čvorovi dostupni, broj diskova li i adrese li se bez sukoba, nakon čega se atomski aktivira – cijeli proces bez prekida.

  Svaki čvor pozadinski stalno prati promjene topologije klastera; kod dodavanja ili uklanjanja čvorova ili promjene adresa veze se automatski osvježavaju u vrućem načinu, bez potrebe za ponovnim pokretanjem usluge.

- Usmjeravanje novih podataka težinama:

  Težina pisanja može se neovisno podesiti za svaki pool. Nakon aktiviranja novog poola povišava mu se težina, pa novi podaci automatski teku u pool s učinkovitijim iskorištavanjem prostora, dok stari podaci ostaju u izvornom poolu i normalno se čitaju.

- Ograničeno praznjenje i sigurno povlačenje starih poolova:

  Za povlačenje starog `2+1` poola ili zamjenu starih strojeva, težina starog poola postavi se na 0, čime ulazi u stanje praznjenja.

  Pozadinski proces s ograničenom brzinom migrira stare podatke u novi pool, uz podršku za nastavak s prekidne točke i provjeru sadržaja. Nakon preklopa indeksa stari se podaci brišu; kod istovremenog pisanja sustav se automatski oprema da ne bi došlo do sukoba. Nakon potpunog praznjenja staru se pool ili stari strojevi sigurno mogu povući ili reciklirati.

## Protokoli konsenzusa i konzistentno usmjeravanje

- QuePaxa svjedok konsenzusa:

  Na temelju vlastitog [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) upravlja članovima klastera, pripadnošću segmenata i prebacivanjem primarnog/rezervnog čvora, bez ovisnosti o neovisnom klasteru za metapodatke.

  U uobičajenim uvjetima jedan krug mrežnog putovanja dovoljan je za potvrdu; kod mrežnih oscilacija ili kvara čvora sustav automatski konvergira na alternativnog lidera, sprječavajući podijeljeni mozak (split-brain).

- MementoHash konzistentno usmjeravanje:

  Na temelju [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) segmenti se ravnomjerno preslikavaju na čvorove, bez potrebe za održavanjem teških virtualnih prstenova.

  Pri dodavanju ili uklanjanju čvora migrira se samo maleni dio pogođenih podataka, čime se izbjegava masovna migracija podataka na cijelom klasteru prilikom proširenja.

## Lokalni direktoriji i izravno pisanje na gol disk u Linuxu

Za razvoj i lagana razmještaja sustav izravno čita i piše lokalne direktorije – spreman za korištenje odmah iz kutije.

Produkcijski klasteri na Linuxu mogu izravno preuzeti gol diskove, zaobilazeći datotečni sustav i smanjujući dodatne troškove.

## Sljedeći koraci

- [Sloj relacijske baze podataka](./db.md): distribuirani ključ-vrijednostni motor izgrađen na sloju za pohranu objekata, dvostupanjski keš i PostgreSQL-kompatibilna implementacija.
- [Otvorivanje i razmještavanje pohrane objekata](../storage/provision.md): konfiguracija poolova za pohranu i pristupnih ključeva.
- [Čitanje, pisanje i klijentska integracija](../storage/usage.md): korištenje AWS CLI i SDK-a za rad s objektima.
- [Online proširenje i operativno održavanje](../storage/ops.md): predinspekcija, priključenje novog poola, usmjeravanje težinama i praznjenje starog poola.
- [Referenca konfiguracijskih datoteka](../deploy/config.md): puni opis postavki `obj.nt` i `s3.nt`.
